# Ray Tracing Cache Optimization: Fundamental Solution Strategy

## Problem Statement

Ray tracing workloads exhibit:
1. **Scattered memory access patterns** with low spatial and temporal locality
2. **Single-access leaf nodes** that pollute cache without benefiting from reuse
3. **Divergent warp accesses** preventing coalescing
4. **Low SIMT efficiency** (35% in RT units) due to ray divergence and tail effects
5. **Memory bottleneck**: All workloads memory-bound but underutilizing resources (roofline shows they're far from bounds)

The paper shows most cache misses are **compulsory** (data never reused), meaning leaf nodes actively harm cache efficiency.

## Root Cause Analysis

From Vulkan-Sim observations:
- **RT unit loads**: Show cache thrashing despite being only ~40% of accesses (EXT workload)
- **Shader loads**: Show more misses but mostly compulsory (cold misses)
- **DRAM efficiency**: Only 46% despite constant memory requests
- **Low row buffer locality** and bank-level parallelism due to incoherent access patterns

The fundamental issue: **We're wasting cache space and bandwidth on single-access leaf data while upper BVH levels (which have reuse) compete for the same resources.**

## Multi-Layer Solution Architecture

### Layer 1: Hardware-Level Node Type Detection (Foundation)

**Goal**: Identify leaf vs. internal nodes at the microarchitectural level without software hints.

#### Approach 1A: Pointer Validity Checking (Most Feasible)

Internal nodes ALWAYS have valid child pointers pointing into the BVH. Leaf nodes point to:
- BLAS root addresses (TLAS leaves)
- Primitive data (BLAS triangle/procedural leaves)

**Implementation in vulkan-sim's RT unit:**

1. **Extend the traversal logic** (in `vulkan_ray_tracing.cc` or RT unit model):
   - After loading a node at address `node_addr`:
   - Extract pointer field and compare against known BLAS/TLAS base addresses
   - A pointer that points "upward" or "sideways" in the tree = leaf node
   - A pointer that points to a valid child range = internal node

2. **Marker bit approach** (lighter weight):
   - When building BVH in Mesa, set a high-order bit in the address of leaf nodes
   - During traversal, this bit is preserved in memory
   - RT unit can check this bit with zero latency penalty

3. **Node size inference**:
   - Internal nodes are 64 bytes, leaves are 64 or 128 bytes
   - The RT unit already knows the next node type from traversal logic
   - Use this implicit knowledge to tag memory requests

#### Approach 1B: Instruction-Level Tagging (Parallel Implementation)

In `Algorithm 2` (Acceleration Structure Traversal from the paper):
- Lines 2-3: TLAS internal node traversal → tag as "internal"
- Lines 5-6: TLAS leaf detection → tag as "leaf"  
- Lines 8-9: BLAS internal node traversal → tag as "internal"
- Lines 11-19: Triangle/procedural leaf access → tag as "leaf"

**Implementation:**
- Modify `traverseAS()` instruction to propagate node type via a 2-bit field in memory request metadata
- Extend GPGPU-Sim's memory request structure with this field
- Route leaf requests differently through memory hierarchy

### Layer 2: Intelligent Cache Hierarchy (Core Optimization)

#### Strategy 2A: Leaf-Oblivious Cache with Partitioning

**Concept**: Partition L1D cache to segregate internal and leaf accesses.

```
L1D Cache (64KB)
├─ Internal Node Partition (48KB, 75%)  ← Higher priority, LRU
└─ Leaf Node Partition (16KB, 25%)      ← Lower priority, FIFO or direct bypass
```

**Why this works:**
- Internal nodes accessed 1.5-4× per ray (from Table IV: avg 1.5-73 nodes/ray)
- Leaf nodes accessed exactly once
- Separating them prevents leaf evictions of internal nodes

**Implementation in GPGPU-Sim:**

1. Modify `l1_cache.h`:
   - Add `cache_partition_type` field to cache request
   - Override replacement policy based on partition

2. Modify memory scheduler in RT unit:
   - When issuing load, check node type
   - Set partition hint in request metadata
   - Internal → standard LRU, Leaf → FIFO-with-bypass

3. Add statistics:
   - Track partition hit/miss rates separately
   - Measure eviction patterns

#### Strategy 2B: Streaming Cache for Leaf Nodes (Optional Add-on)

A small **streaming buffer** (8-16 entries, ~1KB) that acts as a write-through cache for leaf data:
- Leaf loads go to streaming buffer first (ultra-fast, 1 cycle)
- Internal loads go to L1D (standard cache)
- No eviction conflicts between the two

This is inspired by streaming prefetchers but dedicated to leaf data.

#### Strategy 2C: Dedicated RT Cache (Most Aggressive)

From Figure 15 in the paper: dedicated RT cache shows 10-15% improvement.

Extend this: **RT-cache hierarchy specialized for BVH access patterns**

```
Dedicated RT Cache (16KB, 2-way assoc)
├─ Partition A: Internal Nodes (12KB, LRU)
├─ Partition B: Leaf Nodes (4KB, MRU-1 → bypass to L2)
```

### Layer 3: Prefetching Strategy (Aggressive Optimization)

#### Approach 3A: BVH-Aware Prefetching

**Insight**: When loading an internal node with 6 children, prefetch the child nodes speculatively.

**Implementation:**
```
When internal node loaded at address X:
  - Extract child pointers from node data
  - Issue prefetch requests for all 6 children to L2
  - Prefetch to L2 only (not L1, to avoid pollution)
  - Low priority, non-blocking
```

**Conservative variant** (if aggressiveness is a concern):
- Only prefetch the most-likely child based on ray direction
- Or prefetch only when multiple rays converge

#### Approach 3B: Divergence-Aware Prefetching

Multiple rays in a warp will access different parts of the BVH. Coordinate prefetching across warps:

```
For warp W with rays R0...R31:
  - Each ray on different traversal path
  - Collect all next-node addresses from all rays
  - Batch prefetch to L2
  - Reduces bandwidth waste vs. individual requests
```

### Layer 4: Memory Bandwidth Optimization

#### Approach 4A: Request Coalescing & Compression

From the paper: DRAM efficiency is only 46%. Multiple rays request the same BVH root node (which is coherent). **Exploit this coalescing:**

- RT memory scheduler already merges identical requests (mentioned in paper)
- **Extend**: Add request **aggregation window** (32-64 cycles)
- Collect all leaf-access requests for X cycles
- Compress repeated leaves into single burst request
- Reduces DRAM row buffer misses

#### Approach 4B: Selective Bypass

Leaf nodes are single-access → **bypass L2 cache entirely for leaf data**:

```
Leaf load request:
  L1D → [miss] → L2 → [miss] → DRAM → Return directly to RT unit
  (Do not allocate L2 cache line for leaf data)

Internal node load:
  L1D → [miss] → L2 [allocate] → [miss] → DRAM → L2 [allocated]
```

This frees up L2 bandwidth for internal nodes and prefetch traffic.

### Layer 5: Execution Model Optimization (Complementary)

#### Approach 5A: Warp Persistence & Load Balancing

From results: tail effects cause 59% of threads to idle. **Repack warps** when rays complete:

- When a ray finishes traversal early, don't idle the thread
- Immediately assign a new ray from a waiting queue
- Reduces warp occupancy fragmentation

#### Approach 5B: Specialized BVH Traversal Microcode

Instead of generic `traceRayEXT` loop, use specialized traversal microcode:

```
RTZ (Ray Traversal Zero-latency):
  1. Load node (initiate early prefetch for children)
  2. Compute intersection tests (pipelined)
  3. Prefetch next nodes (while computing)
  4. Branch to next traversal step (overlap fetch latency)
```

This hides memory latency by overlapping computation.

---

## Implementation Roadmap

### Phase 1: Foundation (Weeks 1-2)
**Goal**: Instrument vulkan-sim to detect and tag node types

- [ ] Implement Approach 1B (instruction-level tagging)
  - Modify `Algorithm 2` implementation in `vulkan_ray_tracing.cc`
  - Add metadata to memory requests indicating "internal" vs "leaf"
  - Create baseline statistics showing this tagging is accurate

**Deliverable**: Proof that we can reliably identify node types at runtime

### Phase 2: Cache Partitioning (Weeks 3-4)
**Goal**: Segregate internal and leaf cache accesses

- [ ] Implement Approach 2A (L1D partitioning)
  - Fork L1D cache into two logical partitions
  - Different replacement policies
  - Measure improvement over baseline

- [ ] Run full benchmark suite (Table IV workloads)
- [ ] Analyze hit rates, eviction patterns, performance

**Deliverable**: Cache partitioning working with 10-20% improvement on memory-bound workloads

### Phase 3: Prefetching (Weeks 5-6)
**Goal**: Add BVH-aware prefetching

- [ ] Implement Approach 3A (child node prefetching)
  - When internal node loads, extract child pointers
  - Issue L2 prefetch requests
  - Tune prefetch aggressiveness

- [ ] Add statistics: prefetch hit rate, L2 utilization
- [ ] Benchmark again

**Deliverable**: Prefetching reducing memory latency by 15-25%

### Phase 4: Bandwidth Optimization (Weeks 7-8)
**Goal**: Improve DRAM efficiency

- [ ] Implement Approach 4B (selective bypass)
  - Leaf data bypasses L2
  - Measure DRAM efficiency improvement
  
- [ ] Optional: Implement Approach 4A (request aggregation)
  - Batch leaf requests across multiple rays
  - Analyze DRAM row-buffer hit rate improvement

**Deliverable**: DRAM efficiency increased to 60%+

### Phase 5: Integration & Validation (Weeks 9-10)
**Goal**: Combine all optimizations and measure overall impact

- [ ] Integrate phases 1-4
- [ ] Run full test suite
- [ ] Generate performance plots
- [ ] Write up results for paper

**Deliverable**: Publication-ready results showing 20-35% performance improvement

---

## Measurement Plan

### Key Metrics to Track

1. **Cache Metrics**:
   - L1D hit rate (overall, internal vs. leaf)
   - L2 hit rate (overall, internal vs. leaf)
   - Cache eviction patterns (what's being evicted?)
   - Prefetch accuracy (% of prefetches that hit before eviction)

2. **Memory Metrics**:
   - DRAM efficiency (% of cycles with data transfer)
   - DRAM bandwidth utilization (GB/s vs. max)
   - Row buffer hit rate
   - Bank-level parallelism

3. **Performance Metrics**:
   - Execution time (cycles)
   - RT unit occupancy
   - SIMT efficiency (% threads active)
   - Memory request latency distribution

4. **Workload-Specific**:
   - For each workload in Table IV, track all above
   - Identify which optimizations help which workloads

### Baseline Comparisons

1. **Original vulkan-sim** (current state from paper)
2. **With node-type detection** (Phase 1 only)
3. **With cache partitioning** (Phases 1-2)
4. **With prefetching** (Phases 1-3)
5. **Full optimization** (Phases 1-5)

---

## Technical Deep Dives

### How to Detect Node Type Reliably

**Method 1: Pointer range checking**

```cpp
// In RT unit memory scheduler
bool is_leaf_node(uint64_t node_addr, uint64_t data_ptr) {
    // TLAS internal: data_ptr points to another TLAS node
    // TLAS leaf: data_ptr points to BLAS root (different range)
    // BLAS internal: data_ptr points to another BLAS node
    // BLAS leaf: data_ptr points to primitive/AABB data
    
    if (is_in_blas_range(data_ptr) && !is_in_tlas_range(node_addr)) {
        return false; // Internal node
    }
    if (is_in_primitive_range(data_ptr)) {
        return true; // Leaf node
    }
    // ... more cases
}
```

**Method 2: Marker bits**

When Mesa builds BVH, set bit 63 in child pointers if they're "exit pointers" (leaves):
```
TLAS leaf node has pointers with bit 63 set = points to BLAS root
BLAS leaf node has pointers with bit 63 set = points to primitives
```

During traversal, check this bit: `bool is_leaf = (pointer >> 63) & 1;`

### Cache Partitioning Implementation

In GPGPU-Sim, modify `l1_cache.cc`:

```cpp
class L1DPartitionedCache : public CacheCore {
private:
    CacheCore* internal_partition;  // 48KB, 75% of space
    CacheCore* leaf_partition;      // 16KB, 25% of space
    
public:
    void access(const CacheRequest& req) {
        if (req.is_leaf_access) {
            // Use leaf partition (FIFO replacement, shorter TTL)
            leaf_partition->access(req);
        } else {
            // Use internal partition (LRU replacement)
            internal_partition->access(req);
        }
    }
};
```

### Prefetching Implementation

In RT unit's memory scheduler:

```cpp
void issue_memory_request(const RayTraversalState& ray) {
    // Load internal node
    CacheRequest load_req = create_request(ray.next_node_addr);
    issue(load_req);
    
    // If this is an internal node with children, prefetch them
    if (!is_leaf(ray.next_node)) {
        for (int i = 0; i < 6; i++) {
            uint64_t child_addr = ray.next_node.child[i];
            CacheRequest prefetch_req = create_prefetch_request(child_addr);
            prefetch_req.priority = LOW;
            prefetch_req.target = L2; // Don't fill L1
            issue(prefetch_req);
        }
    }
}
```

---

## Expected Outcomes & Success Criteria

### Conservative Estimates
- **Phase 1**: 0% (baseline measurement)
- **Phase 2**: 10-15% speedup (cache partitioning alone is modest)
- **Phase 3**: Additional 8-12% (prefetching)
- **Phase 4**: Additional 5-8% (bandwidth)
- **Phase 5**: Total 20-30% speedup, DRAM efficiency 70%+

### Optimistic Estimates
- Combined effect: 35-50% speedup
- Reason: Compounding benefits across layers

### Realistic Target
- **25-35% performance improvement**
- **DRAM efficiency: 65-75%** (up from 46%)
- **SIMT efficiency: 45-50%** (up from 35%, limited by divergence)
- **L1 hit rate increase: 20-30% absolute**

### Paper Contribution

This work would be publishable at a top-tier venue (ISCA/MICRO/ASPLOS) because:

1. **Novel approach**: No prior work specifically targets leaf-node cache behavior in ray tracing
2. **Fundamental insight**: Identifying single-access leaves as a bottleneck is original
3. **Comprehensive solution**: Multi-layer approach is thorough
4. **Rigorous evaluation**: Using Vulkan-Sim allows detailed architecture studies
5. **Real impact**: 25-35% speedup is significant for GPU ray tracing

---

## Potential Challenges & Mitigation

### Challenge 1: Node Type Detection Accuracy
**Risk**: Pointer checking might misidentify some nodes
**Mitigation**: 
- Use multiple detection methods (pointers + instruction tags)
- Validate detection against ground truth during simulation
- Have fallback to conservative "assume leaf" behavior

### Challenge 2: Prefetch Latency
**Risk**: Prefetch requests might conflict with critical loads
**Mitigation**:
- Use separate prefetch queue with lower priority
- Implement prefetch backpressure (don't prefetch if memory is saturated)
- Make prefetch target L2 only (won't clog L1)

### Challenge 3: Cache Partition Sizing
**Risk**: 75/25 split might not be optimal for all workloads
**Mitigation**:
- Make partition size configurable
- Run sensitivity analysis (try 70/30, 80/20, etc.)
- Report which split is best per workload

### Challenge 4: Interaction with ITS/FCC
**Risk**: Your optimizations might interfere with existing case studies
**Mitigation**:
- Implement as independent optimization layer
- Ensure compatible with both ITS and FCC
- Measure combined effect (ITS + FCC + your optimizations)

---

## Code Organization in Vulkan-Sim

Key files to modify:

1. **`vulkan-sim/src/cuda-sim/vulkan_ray_tracing.cc`**
   - Add node type detection logic
   - Tag memory requests with node type
   - Implement prefetching logic

2. **`vulkan-sim/src/gpgpu-sim/gpu-sim.h / gpu-sim.cc`**
   - Extend memory request structure to include node type
   - Route requests to appropriate cache partition

3. **`vulkan-sim/src/gpgpu-sim/l1_cache.h / l1_cache.cc`**
   - Implement partitioned cache (or wrapper around existing)
   - Different replacement policies per partition

4. **`vulkan-sim/src/gpgpu-sim/mem-fetch-allocator.h`**
   - Handle prefetch request queuing
   - Implement prefetch priority system

5. **New file: `vulkan-sim/src/gpgpu-sim/bvh_aware_prefetcher.h`**
   - Standalone prefetcher module
   - Could be reused for other applications

---

## Next Steps

1. **Week 1**: Review this plan with me, identify any gaps
2. **Week 2**: Set up vulkan-sim build environment, create feature branches
3. **Week 3+**: Implement Phase 1, validate approach with microbenchmark
4. **Then**: Proceed through phases sequentially

Ready to dive in?
