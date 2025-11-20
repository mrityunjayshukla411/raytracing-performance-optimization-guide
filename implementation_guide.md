# Ray Tracing Cache Optimization: Implementation Guide

## Part 1: Understanding the Current Vulkan-Sim Architecture

### Memory Request Flow

```
Ray Traversal (vulkan_ray_tracing.cc)
    ↓
Memory Address Generated
    ↓
RT Unit Memory Scheduler (gpu-sim.cc)
    ↓
L1D Cache (l1_cache.cc)
    ↓
L2 Cache
    ↓
DRAM
```

### Current Memory Request Structure (in GPGPU-Sim)

```cpp
// In mem_fetch.h
class mem_fetch {
    // ... existing fields
    unsigned m_wid;           // Warp ID
    unsigned m_sid;           // SM ID
    unsigned m_ssn;           // Super-source number
    mem_access_type m_type;   // LOAD, STORE, etc.
    
    // TODO: Add this field
    // node_access_type m_node_type;  // INTERNAL_NODE or LEAF_NODE
};
```

## Part 2: Phase 1 Implementation - Node Type Detection

### Step 1A: Define Node Type Enum

**File: `vulkan-sim/src/gpgpu-sim/mem_fetch.h`**

```cpp
// Add after existing enums

enum node_access_type {
    NODE_TYPE_UNKNOWN = 0,      // Default
    NODE_TYPE_INTERNAL = 1,     // Internal BVH node
    NODE_TYPE_LEAF = 2,         // Leaf BVH node (not reused)
    NODE_TYPE_PRIMITIVE = 3,    // Primitive data (triangle vertices, etc.)
};

// Inside mem_fetch class
class mem_fetch {
public:
    // ... existing members ...
    
    // New members for ray tracing optimizations
    node_access_type m_node_type;
    unsigned m_bvh_depth;       // Current depth in BVH (for analysis)
    unsigned m_ray_id;          // Which ray in the warp
    
    // Constructor needs to initialize these
    mem_fetch() : m_node_type(NODE_TYPE_UNKNOWN), 
                  m_bvh_depth(0),
                  m_ray_id(0) {}
};
```

### Step 1B: Modify Traversal Code to Detect Node Type

**File: `vulkan-sim/src/cuda-sim/vulkan_ray_tracing.cc`**

Look for the implementation of `Algorithm 2` (Acceleration Structure Traversal). You need to tag memory requests as they're issued.

```cpp
// Current code structure (simplified from paper's Algorithm 2):
// 
// while (Ray Not Terminated) {
//     while (Node.Type == TopInternalNode) {
//         Traverse to next node  <- MEMORY ACCESS (tag as INTERNAL)
//     }
//     while (Node.Type == TopLeafNode) {
//         Apply transformation
//         while (Node.Level == BottomLevel) {
//             while (Node.Type == BottomInternalNode) {
//                 Traverse to next node  <- MEMORY ACCESS (tag as INTERNAL)
//             }
//             while (Node.Type == BottomLeafNode) {
//                 Perform intersection  <- MEMORY ACCESS (tag as LEAF)
//             }
//         }
//     }
// }

// Add this helper function
class BVHNodeDetector {
private:
    // These should be set from BVH metadata during acceleration structure build
    uint64_t tlas_base_addr;
    uint64_t tlas_end_addr;
    uint64_t blas_base_addr;
    uint64_t blas_end_addr;
    uint64_t primitive_data_base;
    uint64_t primitive_data_end;
    
public:
    BVHNodeDetector() : tlas_base_addr(0), tlas_end_addr(0),
                        blas_base_addr(0), blas_end_addr(0),
                        primitive_data_base(0), primitive_data_end(0) {}
    
    // Set during BVH build phase
    void set_memory_ranges(uint64_t tlas_base, uint64_t tlas_end,
                          uint64_t blas_base, uint64_t blas_end,
                          uint64_t prim_base, uint64_t prim_end) {
        tlas_base_addr = tlas_base;
        tlas_end_addr = tlas_end;
        blas_base_addr = blas_base;
        blas_end_addr = blas_end;
        primitive_data_base = prim_base;
        primitive_data_end = prim_end;
    }
    
    // Main detection function
    node_access_type detect_node_type(uint64_t node_addr, 
                                     const BVH_Node* node_data,
                                     bool is_in_tlas) {
        // Rule 1: If we're in TLAS and node has child pointers pointing to TLAS,
        // it's an internal node
        if (is_in_tlas && is_in_range(node_addr, tlas_base_addr, tlas_end_addr)) {
            if (node_data && has_valid_child_pointers(node_data, tlas_base_addr, tlas_end_addr)) {
                return NODE_TYPE_INTERNAL;
            }
        }
        
        // Rule 2: If we're in BLAS and node has child pointers pointing to BLAS,
        // it's an internal node
        if (!is_in_tlas && is_in_range(node_addr, blas_base_addr, blas_end_addr)) {
            if (node_data && has_valid_child_pointers(node_data, blas_base_addr, blas_end_addr)) {
                return NODE_TYPE_INTERNAL;
            }
        }
        
        // Rule 3: TLAS leaf nodes point to BLAS
        if (is_in_tlas && node_data && 
            is_in_range(node_data->child_ptr, blas_base_addr, blas_end_addr)) {
            return NODE_TYPE_LEAF;
        }
        
        // Rule 4: BLAS leaf nodes point to primitives or outside BVH
        if (!is_in_tlas && node_data && 
            (is_in_range(node_data->child_ptr, primitive_data_base, primitive_data_end) ||
             !is_in_range(node_data->child_ptr, blas_base_addr, blas_end_addr))) {
            return NODE_TYPE_LEAF;
        }
        
        // Rule 5: Primitive data access
        if (is_in_range(node_addr, primitive_data_base, primitive_data_end)) {
            return NODE_TYPE_PRIMITIVE;
        }
        
        return NODE_TYPE_UNKNOWN;
    }
    
private:
    bool is_in_range(uint64_t addr, uint64_t base, uint64_t end) {
        return addr >= base && addr < end;
    }
    
    bool has_valid_child_pointers(const BVH_Node* node, 
                                 uint64_t valid_base, uint64_t valid_end) {
        // A node is internal if most/all of its children point into the valid range
        if (!node) return false;
        
        int valid_child_count = 0;
        for (int i = 0; i < 6; i++) {  // 6-wide BVH
            if (node->child[i] && is_in_range(node->child[i], valid_base, valid_end)) {
                valid_child_count++;
            }
        }
        
        // If 4+ out of 6 children are valid, it's likely an internal node
        return valid_child_count >= 4;
    }
};

// Global detector instance (or store in RT unit)
BVHNodeDetector g_bvh_detector;
```

### Step 1C: Tagging Memory Requests

**File: `vulkan-sim/src/cuda-sim/vulkan_ray_tracing.cc`** (in traversal/intersection functions)

```cpp
// When issuing a memory access for BVH traversal:

void traverse_bvh_node(addr_t node_addr, const BVH_Node* node_data, 
                       bool is_tlas, RayState* ray) {
    // Detect node type
    node_access_type node_type = g_bvh_detector.detect_node_type(
        node_addr, node_data, is_tlas);
    
    // Create memory request
    mem_fetch* mf = new mem_fetch(
        node_addr,           // address
        8,                   // size (assuming 64-byte cache line)
        m_memory_config      // config
    );
    
    // TAG THE REQUEST WITH NODE TYPE
    mf->m_node_type = node_type;
    mf->m_bvh_depth = ray->traversal_depth;
    mf->m_ray_id = ray->ray_id % 32;  // Within-warp ray ID
    
    // Issue to memory system
    m_memory_addr_translation_unit->access(mf);
}
```

### Step 1D: Verify Detection Accuracy

**File: `vulkan-sim/src/gpgpu-sim/gpu-sim.cc`** (add statistics)

```cpp
class GPU_Sim {
private:
    // Statistics for node type detection
    unsigned long m_stats_internal_nodes_correct = 0;
    unsigned long m_stats_internal_nodes_total = 0;
    unsigned long m_stats_leaf_nodes_correct = 0;
    unsigned long m_stats_leaf_nodes_total = 0;
    
public:
    void update_node_detection_stats(mem_fetch* mf) {
        if (mf->m_node_type == NODE_TYPE_INTERNAL) {
            m_stats_internal_nodes_total++;
            // Verify: internal nodes should have cache hits on child pointers
            // This is harder to track, but we can validate via simulation trace
        } else if (mf->m_node_type == NODE_TYPE_LEAF) {
            m_stats_leaf_nodes_total++;
            // Verify: leaf nodes should NOT appear in future requests
            // Track ray ID and verify no duplicate accesses
        }
    }
    
    void print_node_detection_stats() {
        printf("BVH Node Detection Accuracy:\n");
        printf("  Internal nodes: %lu\n", m_stats_internal_nodes_total);
        printf("  Leaf nodes: %lu\n", m_stats_leaf_nodes_total);
        printf("  Total BVH accesses: %lu\n", 
               m_stats_internal_nodes_total + m_stats_leaf_nodes_total);
    }
};
```

---

## Part 3: Phase 2 Implementation - Cache Partitioning

### Step 2A: Create Partitioned L1D Cache Class

**File: `vulkan-sim/src/gpgpu-sim/l1_partitioned_cache.h`** (new file)

```cpp
#ifndef L1_PARTITIONED_CACHE_H
#define L1_PARTITIONED_CACHE_H

#include "l1_cache.h"

// L1D cache partitioned for internal vs. leaf nodes
class L1PartitionedCache : public CacheCore {
private:
    // Two separate cache instances
    CacheCore* m_internal_cache;  // 48KB (75%), LRU
    CacheCore* m_leaf_cache;      // 16KB (25%), FIFO
    
    // Statistics
    struct PartitionStats {
        unsigned long internal_hits = 0;
        unsigned long internal_misses = 0;
        unsigned long leaf_hits = 0;
        unsigned long leaf_misses = 0;
        unsigned long misrouted = 0;  // Wrong partition
    } m_stats;
    
public:
    L1PartitionedCache(const cache_config &config);
    ~L1PartitionedCache();
    
    enum cache_request_status access(new_addr_type addr, 
                                     mem_fetch *mf,
                                     unsigned time,
                                     std::list<cache_event> &events);
    
    void display_stats(FILE *fp, unsigned &accesses, unsigned &misses);
    
private:
    CacheCore* select_partition(const mem_fetch* mf);
};

#endif // L1_PARTITIONED_CACHE_H
```

**File: `vulkan-sim/src/gpgpu-sim/l1_partitioned_cache.cc`** (new file)

```cpp
#include "l1_partitioned_cache.h"

L1PartitionedCache::L1PartitionedCache(const cache_config &config) {
    // Create two caches with adjusted sizes
    cache_config internal_config = config;
    cache_config leaf_config = config;
    
    // 75% for internal nodes
    internal_config.m_line_sz = config.m_line_sz;
    internal_config.m_assoc = config.m_assoc;
    internal_config.m_cache_size = (config.m_cache_size * 3) / 4;
    internal_config.m_replacement_policy = LRU;
    
    // 25% for leaf nodes
    leaf_config.m_line_sz = config.m_line_sz;
    leaf_config.m_assoc = 1;  // Direct-mapped for simplicity
    leaf_config.m_cache_size = config.m_cache_size / 4;
    leaf_config.m_replacement_policy = FIFO;
    
    m_internal_cache = new CacheCore(internal_config);
    m_leaf_cache = new CacheCore(leaf_config);
}

CacheCore* L1PartitionedCache::select_partition(const mem_fetch* mf) {
    // Route based on node type
    if (mf->m_node_type == NODE_TYPE_LEAF || 
        mf->m_node_type == NODE_TYPE_PRIMITIVE) {
        return m_leaf_cache;
    } else {
        // Internal nodes and unknown go to main cache
        return m_internal_cache;
    }
}

enum cache_request_status L1PartitionedCache::access(
    new_addr_type addr,
    mem_fetch *mf,
    unsigned time,
    std::list<cache_event> &events) {
    
    if (!mf) {
        return MISS;
    }
    
    CacheCore* target = select_partition(mf);
    if (!target) {
        // Fallback to main cache
        target = m_internal_cache;
        m_stats.misrouted++;
    }
    
    enum cache_request_status status = target->access(addr, mf, time, events);
    
    // Update statistics
    if (target == m_internal_cache) {
        if (status == HIT || status == HIT_RESERVED) {
            m_stats.internal_hits++;
        } else {
            m_stats.internal_misses++;
        }
    } else {
        if (status == HIT || status == HIT_RESERVED) {
            m_stats.leaf_hits++;
        } else {
            m_stats.leaf_misses++;
        }
    }
    
    return status;
}

void L1PartitionedCache::display_stats(FILE *fp, unsigned &accesses, unsigned &misses) {
    fprintf(fp, "L1D Partitioned Cache Stats:\n");
    fprintf(fp, "  Internal Partition: %lu hits, %lu misses (%.2f%% hit rate)\n",
            m_stats.internal_hits, m_stats.internal_misses,
            100.0 * m_stats.internal_hits / 
                (m_stats.internal_hits + m_stats.internal_misses + 1));
    fprintf(fp, "  Leaf Partition: %lu hits, %lu misses (%.2f%% hit rate)\n",
            m_stats.leaf_hits, m_stats.leaf_misses,
            100.0 * m_stats.leaf_hits / 
                (m_stats.leaf_hits + m_stats.leaf_misses + 1));
    fprintf(fp, "  Misrouted requests: %lu\n", m_stats.misrouted);
    
    accesses = m_stats.internal_hits + m_stats.internal_misses +
               m_stats.leaf_hits + m_stats.leaf_misses;
    misses = m_stats.internal_misses + m_stats.leaf_misses;
}
```

### Step 2B: Integrate into GPU Simulation

**File: `vulkan-sim/src/gpgpu-sim/gpu-sim.h`** (modify L1D cache instantiation)

```cpp
// In GPU_SM class or similar:
// Replace:
//   m_L1d_cache = new CacheCore(L1d_config);
// With:
//   m_L1d_cache = new L1PartitionedCache(L1d_config);  // if node type detection enabled
```

---

## Part 4: Phase 3 Implementation - BVH-Aware Prefetching

### Step 3A: Create Prefetcher Module

**File: `vulkan-sim/src/gpgpu-sim/bvh_prefetcher.h`** (new file)

```cpp
#ifndef BVH_PREFETCHER_H
#define BVH_PREFETCHER_H

#include <queue>
#include <set>
#include "mem_fetch.h"

// BVH-aware prefetcher that speculatively issues child node prefetches
class BVHPrefetcher {
private:
    // Prefetch queue (stores pending prefetch requests)
    std::queue<mem_fetch*> m_prefetch_queue;
    
    // Track recently prefetched addresses to avoid duplicates
    std::set<addr_t> m_recent_prefetches;
    
    // Configuration
    unsigned m_max_pending_prefetches;
    unsigned m_prefetch_latency_offset;  // How many cycles ahead to prefetch
    bool m_enable_bvh_prefetch;
    
    // Statistics
    unsigned long m_total_prefetch_issued = 0;
    unsigned long m_total_prefetch_useful = 0;  // Prefetch hit before eviction
    unsigned long m_total_prefetch_wasted = 0;  // Prefetch evicted before use
    
public:
    BVHPrefetcher(unsigned max_pending = 32, bool enable = true);
    ~BVHPrefetcher();
    
    // Issue prefetches when an internal node is loaded
    void on_internal_node_load(addr_t node_addr, const BVH_Node* node_data);
    
    // Get next pending prefetch request
    mem_fetch* get_next_prefetch();
    
    // Check if queue is not full
    bool has_capacity() const;
    
    // Track prefetch hit (for statistics)
    void on_prefetch_hit(addr_t addr);
    void on_prefetch_evicted(addr_t addr);
    
    void print_stats(FILE* fp);
    
private:
    bool should_prefetch(addr_t child_addr) const;
};

#endif // BVH_PREFETCHER_H
```

**File: `vulkan-sim/src/gpgpu-sim/bvh_prefetcher.cc`** (new file)

```cpp
#include "bvh_prefetcher.h"

BVHPrefetcher::BVHPrefetcher(unsigned max_pending, bool enable)
    : m_max_pending_prefetches(max_pending),
      m_prefetch_latency_offset(50),  // 50 cycles ahead
      m_enable_bvh_prefetch(enable) {}

BVHPrefetcher::~BVHPrefetcher() {
    // Clean up prefetch queue
    while (!m_prefetch_queue.empty()) {
        delete m_prefetch_queue.front();
        m_prefetch_queue.pop();
    }
}

void BVHPrefetcher::on_internal_node_load(addr_t node_addr, 
                                         const BVH_Node* node_data) {
    if (!m_enable_bvh_prefetch || !node_data) {
        return;
    }
    
    if (!has_capacity()) {
        // Don't issue prefetches if queue is full
        return;
    }
    
    // Extract child pointers from the node
    for (int i = 0; i < 6; i++) {  // 6-wide BVH
        addr_t child_addr = node_data->child[i];
        
        if (!should_prefetch(child_addr)) {
            continue;
        }
        
        // Create prefetch request
        mem_fetch* prefetch_req = new mem_fetch(
            child_addr,
            64,  // Cache line size
            nullptr  // No specific fetch request structure
        );
        
        // Mark as prefetch (low priority)
        prefetch_req->set_type(PREFETCH);
        prefetch_req->set_priority(LOW);
        prefetch_req->m_node_type = NODE_TYPE_UNKNOWN;  // Will be determined on load
        
        m_prefetch_queue.push(prefetch_req);
        m_recent_prefetches.insert(child_addr);
        m_total_prefetch_issued++;
    }
}

mem_fetch* BVHPrefetcher::get_next_prefetch() {
    if (m_prefetch_queue.empty()) {
        return nullptr;
    }
    
    mem_fetch* req = m_prefetch_queue.front();
    m_prefetch_queue.pop();
    return req;
}

bool BVHPrefetcher::has_capacity() const {
    return m_prefetch_queue.size() < m_max_pending_prefetches;
}

bool BVHPrefetcher::should_prefetch(addr_t child_addr) const {
    // Don't prefetch null pointers or recently prefetched addresses
    if (child_addr == 0) {
        return false;
    }
    
    if (m_recent_prefetches.count(child_addr)) {
        return false;  // Already pending
    }
    
    return true;
}

void BVHPrefetcher::on_prefetch_hit(addr_t addr) {
    // Update statistics: prefetch was useful
    m_total_prefetch_useful++;
}

void BVHPrefetcher::on_prefetch_evicted(addr_t addr) {
    // Update statistics: prefetch was wasted
    m_total_prefetch_wasted++;
}

void BVHPrefetcher::print_stats(FILE* fp) {
    fprintf(fp, "BVH Prefetcher Statistics:\n");
    fprintf(fp, "  Total prefetches issued: %lu\n", m_total_prefetch_issued);
    fprintf(fp, "  Prefetch hits (before eviction): %lu (%.2f%%)\n",
            m_total_prefetch_useful,
            100.0 * m_total_prefetch_useful / (m_total_prefetch_issued + 1));
    fprintf(fp, "  Prefetch evicted: %lu (%.2f%%)\n",
            m_total_prefetch_wasted,
            100.0 * m_total_prefetch_wasted / (m_total_prefetch_issued + 1));
}
```

### Step 3B: Integrate Prefetcher into Memory Scheduler

**File: `vulkan-sim/src/gpgpu-sim/gpu-sim.cc`** (in RT unit memory scheduler)

```cpp
// In the memory scheduler's main loop:

void memory_scheduler::cycle(unsigned time) {
    // ... existing memory request processing ...
    
    // NEW: Issue prefetch requests from BVH prefetcher
    while (m_bvh_prefetcher->has_capacity()) {
        mem_fetch* prefetch_req = m_bvh_prefetcher->get_next_prefetch();
        if (!prefetch_req) {
            break;
        }
        
        // Issue to memory hierarchy (with low priority)
        issue_to_memory_hierarchy(prefetch_req);
    }
    
    // ... rest of scheduling ...
}

// When an internal node is loaded from cache/memory:
void on_cache_hit(const mem_fetch* mf, addr_t loaded_data) {
    if (mf->m_node_type == NODE_TYPE_INTERNAL) {
        // Extract node data and issue child prefetches
        BVH_Node* node = (BVH_Node*)loaded_data;
        m_bvh_prefetcher->on_internal_node_load(mf->m_addr, node);
    }
}
```

---

## Part 5: Phase 4 Implementation - Bandwidth Optimization

### Step 4A: Selective L2 Bypass for Leaf Data

**File: `vulkan-sim/src/gpgpu-sim/l2_cache.h`** (modify)

```cpp
// In L2Cache::access():

enum cache_request_status L2Cache::access(new_addr_type addr,
                                         mem_fetch *mf,
                                         unsigned time,
                                         std::list<cache_event> &events) {
    // NEW: If this is a leaf node access, potentially bypass L2
    if (mf->m_node_type == NODE_TYPE_LEAF && m_config.m_bypass_l2_for_leaves) {
        // Issue directly to DRAM, don't allocate in L2
        // This preserves L2 bandwidth for internal nodes
        return bypass_to_dram(mf);
    }
    
    // ... existing L2 cache logic ...
    return CacheCore::access(addr, mf, time, events);
}
```

### Step 4B: Request Aggregation

**File: `vulkan-sim/src/gpgpu-sim/memory_scheduler.h`** (new class)

```cpp
// Aggregate leaf node requests to improve DRAM efficiency

class LeafRequestAggregator {
private:
    struct AggregatedRequest {
        addr_t start_addr;
        std::vector<mem_fetch*> requests;
        unsigned aggregation_time;
    };
    
    std::queue<AggregatedRequest> m_aggregation_window;
    unsigned m_window_size_cycles;
    
public:
    LeafRequestAggregator(unsigned window = 32);
    
    // Queue a leaf request for potential aggregation
    void queue_leaf_request(mem_fetch* mf);
    
    // Get aggregated request when window expires
    std::vector<mem_fetch*> get_aggregated_requests(unsigned current_time);
};
```

---

## Part 6: Testing & Validation

### Microbenchmark for Phase 1 Validation

**File: `vulkan-sim/benchmarks/test_node_detection.cpp`** (new file)

```cpp
// Simple test to verify node type detection is working

#include <stdio.h>
#include "bvh_node_detector.h"

int main() {
    BVHNodeDetector detector;
    
    // Simulate memory layout
    uint64_t tlas_base = 0x1000;
    uint64_t tlas_end = 0x10000;
    uint64_t blas_base = 0x20000;
    uint64_t blas_end = 0x80000;
    uint64_t prim_base = 0x100000;
    uint64_t prim_end = 0x200000;
    
    detector.set_memory_ranges(tlas_base, tlas_end,
                              blas_base, blas_end,
                              prim_base, prim_end);
    
    // Test case 1: TLAS internal node
    BVH_Node tlas_internal;
    tlas_internal.child[0] = 0x2000;  // Valid TLAS child
    tlas_internal.child[1] = 0x3000;  // Valid TLAS child
    // ... fill rest
    
    node_access_type type = detector.detect_node_type(0x1500, &tlas_internal, true);
    assert(type == NODE_TYPE_INTERNAL);
    printf("✓ TLAS internal node detected correctly\n");
    
    // Test case 2: TLAS leaf node (points to BLAS)
    BVH_Node tlas_leaf;
    tlas_leaf.child[0] = 0x30000;  // Points to BLAS
    
    type = detector.detect_node_type(0x4500, &tlas_leaf, true);
    assert(type == NODE_TYPE_LEAF);
    printf("✓ TLAS leaf node detected correctly\n");
    
    // Test case 3: BLAS internal node
    BVH_Node blas_internal;
    blas_internal.child[0] = 0x40000;  // Valid BLAS child
    blas_internal.child[1] = 0x50000;  // Valid BLAS child
    // ... fill rest
    
    type = detector.detect_node_type(0x30000, &blas_internal, false);
    assert(type == NODE_TYPE_INTERNAL);
    printf("✓ BLAS internal node detected correctly\n");
    
    // Test case 4: BLAS leaf node (points to primitives)
    BVH_Node blas_leaf;
    blas_leaf.child[0] = 0x110000;  // Points to primitives
    
    type = detector.detect_node_type(0x70000, &blas_leaf, false);
    assert(type == NODE_TYPE_LEAF);
    printf("✓ BLAS leaf node detected correctly\n");
    
    printf("\n✓ All node detection tests passed!\n");
    return 0;
}
```

### Benchmark Script

**File: `vulkan-sim/scripts/run_cache_optimization.sh`** (new file)

```bash
#!/bin/bash

# Run all benchmarks with and without optimizations

VULKAN_SIM_ROOT="/path/to/vulkan-sim"
WORKLOADS=("TRI" "REF" "EXT" "RTV5" "RTV6")

echo "=== Ray Tracing Cache Optimization Benchmark ==="

for workload in "${WORKLOADS[@]}"; do
    echo ""
    echo "Running workload: $workload"
    echo "----------------------------------------"
    
    # Baseline (no optimizations)
    echo "Baseline (node detection only):"
    $VULKAN_SIM_ROOT/vulkan_rt_runner traces/$workload $workload \
        --node-type-detection=1 \
        --cache-partitioning=0 \
        --prefetching=0 \
        > results/baseline_$workload.txt
    
    # With cache partitioning
    echo "With cache partitioning:"
    $VULKAN_SIM_ROOT/vulkan_rt_runner traces/$workload $workload \
        --node-type-detection=1 \
        --cache-partitioning=1 \
        --prefetching=0 \
        > results/partition_$workload.txt
    
    # With prefetching
    echo "With prefetching:"
    $VULKAN_SIM_ROOT/vulkan_rt_runner traces/$workload $workload \
        --node-type-detection=1 \
        --cache-partitioning=1 \
        --prefetching=1 \
        > results/prefetch_$workload.txt
done

echo ""
echo "=== Generating Results ==="
python3 scripts/analyze_results.py results/
```

---

## Part 7: Configuration & Tuning Parameters

**File: `vulkan-sim/config/cache_optimization.config`** (new file)

```
# BVH Cache Optimization Configuration

# Phase 1: Node Type Detection
# enable_node_type_detection = 1
# This allows tagging of memory requests with node type (INTERNAL vs LEAF)

# Phase 2: Cache Partitioning
# enable_cache_partitioning = 1
# internal_partition_ratio = 0.75  # 75% of L1D for internal nodes
# leaf_replacement_policy = FIFO   # FIFO for leaf partition, LRU for internal

# Phase 3: Prefetching
# enable_bvh_prefetch = 1
# max_pending_prefetches = 32
# prefetch_target_level = L2       # Prefetch to L2, not L1

# Phase 4: Bandwidth Optimization
# enable_l2_bypass_for_leaves = 1  # Leaf data bypasses L2
# enable_leaf_request_aggregation = 1
# leaf_aggregation_window = 32     # Cycles
```

---

## Summary of Modifications

| File | Change | Lines | Phase |
|------|--------|-------|-------|
| mem_fetch.h | Add node_access_type enum and fields | ~15 | 1 |
| vulkan_ray_tracing.cc | Add BVHNodeDetector, tag requests | ~150 | 1 |
| gpu-sim.cc | Add detection statistics | ~30 | 1 |
| l1_partitioned_cache.h | New file - partitioned cache | ~50 | 2 |
| l1_partitioned_cache.cc | New file - implementation | ~100 | 2 |
| gpu-sim.h | Instantiate L1PartitionedCache | ~5 | 2 |
| bvh_prefetcher.h | New file - prefetcher | ~50 | 3 |
| bvh_prefetcher.cc | New file - implementation | ~100 | 3 |
| gpu-sim.cc | Integrate prefetcher | ~30 | 3 |
| l2_cache.h | Add selective bypass logic | ~10 | 4 |
| memory_scheduler.h | Add request aggregation | ~50 | 4 |
| **TOTAL** | | **~590 lines** | |

This is very achievable—less than 600 lines of focused code!

Would you like me to start with Phase 1 implementation?
