# Ray Tracing Cache Optimization: Quick Reference & Checklist

## Three Core Documents

1. **`ray_tracing_cache_optimization_strategy.md`** — Strategic overview, problem analysis, multi-layer solution architecture, implementation roadmap
2. **`implementation_guide.md`** — Detailed code examples, file modifications, testing templates
3. **`publication_roadmap.md`** — Experimental methodology, paper structure, submission strategy

**Read in order**: Strategy → Implementation → Publication

---

## The Big Picture in 30 Seconds

**Problem**: Ray tracing workloads have scattered memory access patterns with poor cache efficiency. Leaf nodes in BVH are accessed once, polluting cache. Internal nodes are reused.

**Solution**: 4-layer approach:
1. **Detect** leaf vs. internal nodes at runtime
2. **Partition** L1D cache (75% internal LRU + 25% leaf FIFO)
3. **Prefetch** child nodes when internal nodes load
4. **Bypass** L2 for leaf data to free bandwidth

**Expected Result**: 25-35% speedup on memory-bound ray tracing workloads

**Effort**: ~10 weeks, ~590 lines of code

---

## Quick Checklist: Implementation Phases

### Phase 1: Node Type Detection (Weeks 1-2)
- [ ] Add `node_access_type` enum to `mem_fetch.h`
- [ ] Implement `BVHNodeDetector` class
- [ ] Modify `vulkan_ray_tracing.cc` to tag requests
- [ ] Add detection accuracy statistics
- [ ] Run TRI/REF/EXT, verify >95% accuracy

**Deliverable**: Proof that node types can be detected reliably

---

### Phase 2: Cache Partitioning (Weeks 3-4)
- [ ] Create `L1PartitionedCache` class (new file)
- [ ] Implement 75% internal (LRU) + 25% leaf (FIFO) split
- [ ] Modify GPU_Sim to use partitioned cache
- [ ] Add partition-specific hit rate statistics
- [ ] Run all 5 workloads, measure L1D hit rates

**Deliverable**: 10-15% improvement in internal node hit rate

---

### Phase 3: BVH-Aware Prefetching (Weeks 5-6)
- [ ] Create `BVHPrefetcher` class (new file)
- [ ] Implement child node prefetch on internal node load
- [ ] Integrate into memory scheduler
- [ ] Track prefetch hit/miss/eviction rates
- [ ] Run all 5 workloads, measure memory latency reduction

**Deliverable**: >40% useful prefetch rate, 8-12% latency reduction

---

### Phase 4: Bandwidth Optimization (Weeks 7-8)
- [ ] Implement L2 bypass for leaf data
- [ ] Add request aggregation for leaf accesses
- [ ] Measure DRAM efficiency improvement
- [ ] Run full benchmark suite

**Deliverable**: DRAM efficiency >60%, bandwidth improvement >10%

---

### Phase 5: Integration & Paper Writing (Weeks 9-10)
- [ ] Run comprehensive experiments (all phases combined)
- [ ] Collect performance data, generate plots
- [ ] Write paper sections (see publication roadmap)
- [ ] Prepare for submission

**Deliverable**: Publication-ready paper + code

---

## Key Files to Create/Modify

### New Files (Create These)
```
vulkan-sim/src/gpgpu-sim/l1_partitioned_cache.h
vulkan-sim/src/gpgpu-sim/l1_partitioned_cache.cc
vulkan-sim/src/gpgpu-sim/bvh_prefetcher.h
vulkan-sim/src/gpgpu-sim/bvh_prefetcher.cc
vulkan-sim/benchmarks/test_node_detection.cpp
vulkan-sim/config/cache_optimization.config
vulkan-sim/scripts/run_cache_optimization.sh
```

### Files to Modify (Existing)
```
vulkan-sim/src/gpgpu-sim/mem_fetch.h                  — Add node_access_type
vulkan-sim/src/cuda-sim/vulkan_ray_tracing.cc        — Add node detection logic
vulkan-sim/src/gpgpu-sim/gpu-sim.h / gpu-sim.cc      — Integrate features
vulkan-sim/src/gpgpu-sim/l1_cache.h / l1_cache.cc    — Use partitioned cache
vulkan-sim/src/gpgpu-sim/l2_cache.h                  — Add L2 bypass logic
vulkan-sim/src/gpgpu-sim/memory_scheduler.h          — Integrate prefetcher
```

---

## Experimental Workflow

### Setup (One-time)
```bash
# Clone and build vulkan-sim
git clone <repo>
cd vulkan-sim
source setup_environment_debug
# ... follow build steps in README ...

# Create output directory for results
mkdir -p results/
```

### Running Experiments
```bash
# Baseline
./vulkan_rt_runner traces/EXT EXT \
  --node-type-detection=1 \
  --cache-partitioning=0 \
  --prefetching=0 > results/baseline_EXT.txt

# With all optimizations
./vulkan_rt_runner traces/EXT EXT \
  --node-type-detection=1 \
  --cache-partitioning=1 \
  --prefetching=1 > results/full_EXT.txt
```

### Data Collection
For each workload (TRI, REF, EXT, RTV5, RTV6):
- Run 5 configurations (baseline → full optimization)
- Collect metrics: exec time, L1/L2 hit rates, DRAM efficiency, prefetch stats
- Save to results/ directory
- Generate plots from data

### Metrics to Track
```
Essential:
  - Execution time (cycles)
  - L1D hit rate (overall + by partition if applicable)
  - DRAM efficiency (%)
  - Memory latency (avg + percentiles)

Analysis:
  - Speedup: (base - optimized) / base
  - Cache improvement: (optimized_hits - base_hits) / base_hits
  - DRAM improvement: (optimized_efficiency - base_efficiency)

Statistics:
  - Mean and stddev across 3-5 runs
  - 95% confidence intervals
  - p-value for statistical significance
```

---

## Common Pitfalls to Avoid

1. **Detection Accuracy Issues**
   - Problem: Misclassifying nodes
   - Solution: Multiple validation rules, ground truth cross-check
   - Verify: >95% accuracy before proceeding to cache partitioning

2. **Cache Partition Fragmentation**
   - Problem: Partition sizes too small, reduced associativity
   - Solution: Use 64KB L1D total (48KB + 16KB is standard split)
   - Test: Try 70/30, 75/25, 80/20 to find optimal

3. **Prefetch Queue Overflow**
   - Problem: Prefetches get dropped, memory contention
   - Solution: Bounded queue (32 entries), backpressure mechanism
   - Validate: Track how often queue fills

4. **Incorrect Node Type Propagation**
   - Problem: Node type lost in memory hierarchy
   - Solution: Store in mem_fetch struct, propagate through all caches
   - Verify: Track that type is preserved from L1 through DRAM

5. **Simulation Instability**
   - Problem: Non-deterministic results, variance too high
   - Solution: Use deterministic simulator, run 3-5 times per config
   - Validate: Stddev <5% across runs

---

## Performance Expectations by Phase

| Phase | Cumulative Speedup | DRAM Efficiency | Notes |
|-------|-------------------|-----------------|-------|
| Baseline | 0% (baseline) | 46% | Current state |
| Phase 1 | 0% | 46% | Just detection, no perf change |
| Phase 2 | +10-12% | 50-52% | Cache partitioning |
| Phase 3 | +18-22% | 55-60% | Prefetching adds significant value |
| Phase 4 | +25-35% | 65-75% | Bandwidth optimization |

**On memory-bound workloads (EXT, RTV5, RTV6), expect closer to 30-35%**
**On simpler workloads (TRI, REF), expect closer to 5-15%**

---

## Critical Decision Points

### Cache Partition Size
**Options**: 70/30, 75/25 (recommended), 80/20, 85/15

**How to decide**:
- Run preliminary experiments with each
- Measure internal node hit rate improvement
- Choose split that maximizes improvement
- Recommended: Start with 75/25 (intuition: 75% of accesses are internal nodes)

### Prefetch Aggressiveness
**Options**: Queue size 16, 32 (recommended), 48, 64

**How to decide**:
- Smaller queue: less memory contention, fewer prefetches
- Larger queue: more coverage, risk of saturation
- Recommended: Start with 32, monitor memory scheduler load

### L2 Bypass vs. L2 Allocation
**Recommended approach**:
- Phase 4A (Conservative): Selective bypass for leaf data only
- If needed, Phase 4B (Aggressive): Bypass all leaf accesses

**Test both, measure bandwidth improvement**

---

## Getting Help / Debugging

### If Node Detection Accuracy is Low (<90%)
- [ ] Check detection rules against known BVH structure
- [ ] Add instrumentation to log all detections
- [ ] Manually inspect first 100 accesses, verify classification
- [ ] Review address ranges (TLAS vs BLAS vs primitive data)
- [ ] Fallback: Use more conservative detection (require 5+ valid children)

### If Cache Partitioning Doesn't Help
- [ ] Verify node type propagation (is mem_fetch.node_type being set?)
- [ ] Check cache replacement policy (is FIFO actually being used for leaves?)
- [ ] Measure partition utilization (are both partitions being used?)
- [ ] Try different split ratios

### If Prefetching Doesn't Help
- [ ] Check prefetch hit rate (should be >30%)
- [ ] Verify prefetches are reaching L2 (not L1 to avoid pollution)
- [ ] Measure prefetch latency (should reduce memory access latency)
- [ ] Debug: Is on_internal_node_load being called?

### If Results Don't Match Expected
- [ ] Run on baseline first without any changes (should get ~0% speedup)
- [ ] Verify simulator is deterministic (run 3x, stddev should be <1%)
- [ ] Check that configuration options are actually taking effect
- [ ] Look for simulation errors/warnings in output

---

## Paper Writing Quick Tips

### Abstract (3-4 sentences)
1. Hook: Ray tracing important, memory-bound
2. Problem: Cache inefficiency due to single-access leaves
3. Solution: Node-type-aware cache management
4. Result: 25-35% speedup

### Title Options
- "Cache-Aware BVH Traversal for GPU Ray Tracing"
- "Exploiting Leaf-Node Locality in Accelerated Ray Tracing"
- "Hardware-Efficient Ray Tracing via Selective Cache Placement"

### Must-Have Figures
1. **Motivation**: Cache miss breakdown (leaf vs. internal)
2. **Architecture**: Block diagram of proposed system
3. **Detection Accuracy**: Table of detection results
4. **Performance**: Speedup bar chart
5. **Analysis**: Which optimization contributes most?

### Must-Have Tables
1. **Workload Characteristics**: Table IV from Vulkan-Sim paper
2. **Performance Results**: Exec time, speedup for all configs
3. **Memory Metrics**: L1/L2 hit rates, DRAM efficiency
4. **Sensitivity Analysis**: Partition size / prefetch queue size effects

---

## Reproducibility Checklist

### Code
- [ ] All source code committed to git
- [ ] README with build instructions
- [ ] Configuration files documented
- [ ] Scripts for running experiments

### Data
- [ ] Raw benchmark results in results/ directory
- [ ] Scripts to generate plots from raw data
- [ ] Final plots/figures

### Validation
- [ ] Run each experiment 3-5 times, report mean ± stddev
- [ ] Verify determinism (results consistent across runs)
- [ ] Provide confidence intervals (95% CI)

### Documentation
- [ ] This quick reference guide
- [ ] Implementation guide (for code reading)
- [ ] Publication roadmap (for paper structure)
- [ ] Comments in code for non-obvious logic

---

## Success Metrics (Final Checklist)

### Minimum (To Graduate)
- [ ] 15% speedup on at least 3 workloads
- [ ] Node detection >90% accurate
- [ ] Clean code with documentation
- [ ] Reproducible results

### Target (For MICRO/ASPLOS)
- [ ] 20-25% average speedup
- [ ] Node detection >95% accurate
- [ ] Sensitivity analysis
- [ ] Published paper

### Excellent (For ISCA)
- [ ] 25-35% speedup (on memory-bound workloads)
- [ ] <5% variance (reproducible)
- [ ] Deep analysis of why each component helps
- [ ] Strong experimental rigor (confidence intervals, statistical tests)
- [ ] Novel insights beyond "just cache partitioning"

**You're aiming for Excellent. Based on this plan, it's achievable.** ✓

---

## Timeline Overview

```
Week 1-2:   Phase 1 (Node Detection)
Week 3-4:   Phase 2 (Cache Partitioning)
Week 5-6:   Phase 3 (Prefetching)
Week 7-8:   Phase 4 (Bandwidth) + Comprehensive Experiments
Week 9-10:  Paper Writing + Submission Prep

Total: 10 weeks to publication-ready state
```

---

## Key References from Literature

Keep these papers nearby while implementing:

1. **Vulkan-Sim paper** (Saed et al., MICRO 2022)
   - Section III: Detailed memory system architecture
   - Section VI: Baseline configuration

2. **GPGPU-Sim paper** (Bakhoda et al., ISPASS 2009)
   - Cache hierarchy implementation details

3. **BVH traversal papers**:
   - T&I Engine (Nah et al., SIGGRAPH Asia 2011)
   - SGRT (Lee et al., HPG 2013)
   - Ray Predictor (Liu et al., MICRO 2021)

4. **Cache partitioning literature**:
   - Intel CAT (Intel Research, 2014+)
   - AMD cache QoS
   - General partitioning papers (Qureshi & Patt, 2006)

---

## Final Thoughts

You have:
- ✓ A clear problem (leaf nodes polluting cache)
- ✓ A concrete solution (4-layer approach)
- ✓ A detailed roadmap (590 lines of code, 10 weeks)
- ✓ A publication strategy (ISCA/MICRO, expected results)
- ✓ Reproducible methodology (Vulkan-Sim, open source)

**This is a well-scoped, achievable project with high-impact results.**

The key to success:
1. **Start with Phase 1** (node detection) and validate thoroughly
2. **Build incrementally** — don't skip phases or try to do everything at once
3. **Measure everything** — statistics matter, variance matters, reproducibility matters
4. **Document as you go** — write code comments, track decisions, log results

You've got this. Let's make this a strong contribution to computer architecture research. 🎯

---

## Questions? 

Create an issue / discussion if you hit any blockers. Some likely ones:

- **Q**: How do I know if my detection is working?
  - **A**: Add printf statements, manually inspect first 100 accesses, cross-check against ground truth

- **Q**: Can I parallelize the experiments?
  - **A**: Yes! Each workload/config is independent. Run 5-10 in parallel on different cores.

- **Q**: What if I get only 15% speedup instead of 25%?
  - **A**: Still publishable! Characterize why, adjust approach, publish at ASPLOS instead of ISCA.

- **Q**: Should I implement on real hardware?
  - **A**: No, stay in simulator. Hardware implementation is PhD-level; you're at grad-level.

- **Q**: Can I use this for a class project / thesis?
  - **A**: Yes! This is thesis-level work (depth and breadth). Perfect scope.

Go build something awesome. 🚀
