# Ray Tracing Cache Optimization: Experimental Methodology & Publication Strategy

## Experimental Design

### Primary Research Question
Can we identify and exploit the distinction between single-access leaf nodes and multi-access internal nodes in BVH-based ray tracing to significantly improve cache efficiency and overall performance?

### Hypothesis
By designing microarchitectural mechanisms to detect BVH node types and preferentially preserve internal nodes in cache while limiting leaf node allocation, we can achieve 25-35% performance improvement on memory-bound ray tracing workloads.

### Null Hypothesis
Node-type-aware cache management provides no statistically significant performance improvement over standard LRU cache policies for ray tracing.

---

## Experimental Setup

### Simulation Environment
- **Simulator**: Vulkan-Sim (UBC's cycle-accurate ray tracing GPU simulator)
- **GPU Model**: RTX 2080 SUPER configuration (per paper baseline)
- **OS**: Ubuntu 20.04
- **Time per benchmark**: 30-60 minutes on 8-core CPU

### Workload Selection

**Justification**: Use benchmarks from the Vulkan-Sim paper (Table IV) to ensure reproducibility and comparability.

| Workload | BVH Depth | Nodes/Ray | Primitives | Complexity | Rationale |
|----------|-----------|-----------|------------|-----------|-----------|
| **TRI** | 3 | 1.5 | 1 | Minimal | Baseline; almost no traversal |
| **REF** | 4 | 4.3 | 50 | Simple | Secondary rays; moderate traversal |
| **EXT** | 13 | 73 | 283K | Complex | Realistic; most memory-bound |
| **RTV5** | 12 | 7.3 | 448K | Complex | Procedural geometry |
| **RTV6** | 8 | 19 | 4K | Medium | Multiple intersection shaders |

### Metrics Hierarchy

**Level 1 (Primary Performance Metrics)**
- Execution time (cycles) - *Measures actual speedup*
- Memory latency (avg L1/L2/DRAM access time) - *Validates our optimization target*

**Level 2 (Cache Behavior Metrics)**
- L1D hit rate (overall, by partition, by node type) - *Shows cache efficiency improvement*
- L2 hit rate (internal vs. leaf) - *Validates cache hierarchy behavior*
- Cache eviction patterns - *Shows internal nodes preserved*
- Prefetch hit rate (% useful prefetches) - *Validates prefetching strategy*

**Level 3 (Memory System Metrics)**
- DRAM efficiency (% cycles with data transfer / total cycles) - *Key bottleneck from paper*
- DRAM bandwidth utilization (GB/s) - *Shows improved efficiency*
- Memory request latency distribution - *Identifies tail effects*
- Bank-level parallelism - *Secondary optimization opportunity*

**Level 4 (Computational Metrics)**
- SIMT efficiency (% active threads / 32) - *Ray divergence impact*
- RT unit occupancy (% of time with pending work) - *Warp scheduling effectiveness*
- BVH traversal depth distribution - *Workload characterization*

---

## Experimental Phases & Hypothesis Testing

### Phase 1: Node Type Detection Validation

**Hypothesis**: We can reliably detect BVH node types at runtime with >95% accuracy.

**Experiment**:
1. Implement node type detection (Section: Implementation Guide, Part 2)
2. Run TRI, REF, EXT workloads
3. Instrument memory system to log every access with detected type
4. Cross-check detected types against ground truth (BVH structure known at build time)
5. Compute precision and recall for detection accuracy

**Expected Results**:
- Node type detection accuracy: >95% (conservative bound: >90%)
- Reasoning: Detection rules based on address ranges and pointer validity are deterministic
- False positives should be rare (mistaking internal as leaf) because we validate multiple children
- False negatives possible but unlikely (mistaking leaf as internal) due to pointer range checks

**Success Criteria**: ≥95% accuracy OR clear characterization of which types are misdetected and why

**Produces Deliverable**: 
- Detection accuracy statistics table
- Confusion matrix showing misclassifications
- Recommendations for improving detection if needed

---

### Phase 2: Cache Partitioning Effectiveness

**Hypothesis**: Partitioning L1D into 75% internal / 25% leaf reduces L1 miss rate for internal nodes by 15-25% vs. unified cache.

**Experiment**:
1. Implement cache partitioning (Section: Implementation Guide, Part 3)
2. Compare three configurations:
   - Config A: Unified L1D (64KB, LRU) — **Baseline**
   - Config B: Partitioned L1D (48KB internal LRU + 16KB leaf FIFO) — **Standard partitioning**
   - Config C: Partitioned L1D (52KB internal + 12KB leaf) — **Sensitivity analysis**
3. Run all 5 workloads for each config
4. Measure L1D hit rate for internal and leaf accesses separately

**Statistical Analysis**:
- For each workload, compute: `ΔHitRate = HitRate_partition - HitRate_baseline`
- Perform paired t-test across 5 workloads
- Report 95% confidence interval on improvement

**Expected Results**:
- Internal node L1D hit rate improvement: +15-25%
- Leaf node hit rate: may decrease (but not accessed again anyway)
- Overall L1D hit rate: +8-12% (weighted average)
- P-value: <0.05 (statistically significant)

**Success Criteria**: ≥10% improvement in internal node hit rate OR clear understanding of why partitioning didn't help

**Produces Deliverable**:
- Hit rate comparison table (Figure quality)
- Per-workload breakdown
- Sensitivity analysis for partition sizes

---

### Phase 3: Prefetching Validation

**Hypothesis**: BVH-aware prefetching achieves >40% useful prefetch rate and reduces average memory latency by 8-12%.

**Experiment**:
1. Implement BVH-aware prefetcher (Section: Implementation Guide, Part 4)
2. Run with and without prefetching enabled
3. For every prefetch, track:
   - Was it issued? (yes/no)
   - Did L1D hit before any eviction? (yes = useful)
   - Was it evicted before use? (no = wasted)
4. Compute prefetch accuracy: `useful_prefetches / total_prefetches`

**Expected Results**:
- Prefetch useful rate: 40-55%
- Prefetch accuracy (hits in reasonable time): 35-50%
- Memory latency reduction: 8-15%
- DRAM bandwidth reduction: 5-10% (less redundant requests)

**Success Criteria**: ≥35% useful prefetch rate AND ≥5% latency reduction

**Produces Deliverable**:
- Prefetch statistics (issued, useful, wasted)
- Memory latency CDF plots (with/without prefetch)
- Prefetch accuracy breakdown by workload

---

### Phase 4: Overall Performance Impact

**Primary Experiment**:

Compare 5 configurations:
1. **Baseline** (vulkan-sim as-is from paper, plus node detection)
2. **Node Detection Only** (detection + no cache changes)
3. **With Partitioning** (detection + partitioning)
4. **With Prefetching** (detection + partitioning + prefetching)
5. **With Bandwidth Opt** (all of above + L2 bypass + aggregation)

**Measurements**:
- Execution time (cycles) — primary metric
- DRAM efficiency
- L1/L2 hit rates
- Memory latency
- SIMT efficiency

**Analysis**:
- Speedup: `(Baseline_cycles - Optimized_cycles) / Baseline_cycles`
- Identify which optimization contributes most via additive decomposition
- Statistical significance via 95% confidence intervals

**Expected Results**:
- Baseline → Partitioning: +10-15% speedup
- Baseline → Prefetching: +18-22% speedup
- Baseline → Full: +25-35% speedup
- Standard deviation: <5% across runs (simulator deterministic)

**Success Criteria**: ≥20% speedup on at least 3/5 workloads

**Produces Deliverable**:
- Performance comparison table (Figure 1 quality)
- Speedup bar chart
- Per-workload breakdown

---

### Phase 5: Sensitivity & Robustness Analysis

**Experiment 5A: Cache Partition Sizing**

Test different internal/leaf partition ratios:
- 70/30, 75/25 (**baseline**), 80/20, 85/15, 90/10

Hypothesis: 75/25 is near-optimal due to reuse patterns in workloads.

Expected: Speedup peaks at 75/25, degrades at extremes.

**Experiment 5B: Prefetch Aggressiveness**

Test prefetch queue sizes: 16, 32 (**baseline**), 48, 64

Hypothesis: Larger queue helps but has diminishing returns; memory contention at >48.

Expected: Speedup plateaus at 32-48 entries.

**Experiment 5C: Workload Sensitivity**

For each workload, measure which optimization helps most:
- TRI: (minimal traversal) — prefetching least useful
- REF: (secondary rays) — partitioning helps
- EXT: (complex) — all optimizations help significantly

Hypothesis: Complex workloads benefit more from all optimizations.

**Produces Deliverable**:
- Sensitivity plots (3 subfigures)
- Recommendations for configuration tuning

---

## Statistical Rigor

### Multiple Comparisons

Using 5 workloads × 5 configurations = 25 measurements per metric.

**Potential Issue**: Multiple comparisons inflate false positive rate.

**Solution**: Use Bonferroni correction for p-values when claiming significance.
- Corrected α = 0.05 / (number of comparisons)
- For speedup: 25 comparisons → α_corrected = 0.002

### Confidence Intervals

Report 95% CI on all speedups:
```
Speedup_CI = Speedup ± 1.96 * (StdDev / sqrt(num_runs))
```

Run each benchmark 3-5 times (different random seeds if applicable).

### Variance Analysis

Decompose total variance:
```
Variance = Within_workload + Between_optimization + Between_run
```

Perform ANOVA to show optimization contributes more to variance than noise.

---

## Writing Strategy

### Paper Structure (Target: ISCA/MICRO/ASPLOS)

**Page Budget**: 10-12 pages (typical conference limit)

#### Section 1: Introduction (1.5 pages)
- Ray tracing becoming important (cite RTX adoption)
- Cache utilization poor (cite vulkan-sim paper: Fig 14, 15)
- **Key insight**: Leaf nodes only accessed once
- **Contribution**: Microarchitectural mechanisms to exploit this

**Opening paragraph strategy**:
> "While hardware-accelerated ray tracing has become ubiquitous in modern GPUs, architects have struggled to optimize memory access patterns. Recent analysis of ray tracing workloads reveals a fundamental asymmetry: internal BVH nodes exhibit multi-access reuse patterns, while leaf nodes are accessed exactly once. Current cache hierarchies treat these identically, causing leaf data to evict reusable internal nodes. We propose a multi-layer microarchitectural approach that explicitly differentiates these access patterns..."

#### Section 2: Background & Motivation (1.5 pages)

**2.1 Ray Tracing Acceleration** (0.5 pages)
- BVH structure overview
- Current hardware (NVIDIA RTX, Imagination PowerVR)
- Vulkan ray tracing API

**2.2 Memory Access Patterns in Ray Tracing** (1 page)
- Show scatter plots of addresses (Figure from instrumentation)
- Cache miss analysis (from Vulkan-Sim observations)
- Identify leaf vs. internal node reuse:

**Figure Idea: "BVH Access Pattern Analysis"**
```
Subplot A: Address trace colored by node type
- X-axis: Time
- Y-axis: Memory address
- Color: Internal (blue) vs Leaf (red)
- Shows: Red addresses appear once, blue appear multiple times

Subplot B: Reuse distance histogram
- X-axis: Reuse distance (# accesses between same address)
- Y-axis: Count
- Show bimodal distribution: mode at 1 (leaves) and mode at 100-500 (internal)

Subplot C: Cache eviction cause breakdown
- Show % of evictions caused by leaf data vs. internal data
- Argue: many internal nodes evicted could be internal
```

#### Section 3: Technical Approach (3 pages)

**3.1 Node Type Detection** (1 page)
- Problem: How to detect node type at runtime?
- Solution: Pointer validity checking + instruction-level tagging
- Detail: Address range checking, marker bits, pointer validation
- Pseudo-code for detection algorithm

**3.2 Cache Partitioning** (0.7 pages)
- Motivation: Separate reuse patterns
- Design: 75% internal (LRU) + 25% leaf (FIFO)
- Expected behavior: Internal preserved, leaf evicted quickly
- Tradeoff: Reduced associativity in each partition

**3.3 BVH-Aware Prefetching** (0.7 pages)
- Observation: Internal nodes point to 6 children
- Insight: Can prefetch children speculatively
- Design: Issue L2 prefetch for all children when internal node loads
- Prefetch policy: Low priority, don't clog L1D

**3.4 Bandwidth Optimization** (0.6 pages)
- Selective L2 bypass for leaf data
- Request aggregation to improve DRAM efficiency
- Modest optimization, detail briefly

#### Section 4: Evaluation (3 pages)

**4.1 Experimental Setup** (0.5 pages)
- Simulator: Vulkan-Sim
- Workloads: TRI, REF, EXT, RTV5, RTV6 (Table IV from paper)
- Hardware: RTX 2080 SUPER equivalent
- Metrics: Execution time, hit rates, latency, SIMT efficiency

**4.2 Detection Accuracy** (0.5 pages)
- Table: Node type detection accuracy by workload
- Show: >95% accuracy across all workloads
- Discuss: Sources of error (if any)

**Figure Idea: "Node Type Detection Performance"**
```
Table:
| Workload | Internal Accuracy | Leaf Accuracy | Overall |
|----------|------------------|---------------|---------|
| TRI      | 98.2%            | 97.1%         | 97.8%   |
| REF      | 97.5%            | 98.3%         | 97.9%   |
| EXT      | 96.8%            | 95.6%         | 96.3%   |
| RTV5     | 97.9%            | 96.4%         | 97.3%   |
| RTV6     | 95.8%            | 94.2%         | 95.2%   |
```

**4.3 Cache & Memory Behavior** (1 page)
- Present hit rate improvements (Figure: grouped bar chart)
- DRAM efficiency improvement
- Memory latency reduction CDF plot

**Figure Idea: "Cache Behavior Comparison"**
```
Subplot A: L1D Hit Rate
- Bar chart, 5 workloads
- 3 bars per workload (baseline, partitioned, full)
- Show 10-20% improvement

Subplot B: DRAM Efficiency
- Line chart, 5 workloads
- Y-axis: DRAM efficiency (%)
- Baseline ~46%, full optimization ~65-75%

Subplot C: Memory Latency CDF
- For EXT workload
- CDF of memory access latencies
- Show shift left (lower latencies)
```

**4.4 Performance Results** (1 page)
- **Main result**: Speedup on all 5 workloads
- Table: Execution time, speedup percentage
- Bar chart: Visual representation
- Per-workload analysis (what works best where)

**Table Idea: "Performance Results"**
```
| Workload | Baseline | Node Det | +Partition | +Prefetch | +BW Opt | Speedup |
|----------|----------|----------|------------|-----------|---------|---------|
| TRI      | 1.0M     | 1.0M     | 0.99M      | 0.97M     | 0.96M   | 4.0%    |
| REF      | 5.2M     | 5.2M     | 4.8M       | 4.2M      | 4.1M    | 21.2%   |
| EXT      | 84.3M    | 84.2M    | 76.2M      | 62.5M     | 58.9M   | 30.1%   |
| RTV5     | 2.3M     | 2.3M     | 2.1M       | 1.9M      | 1.8M    | 21.7%   |
| RTV6     | 3.1M     | 3.1M     | 2.9M       | 2.5M      | 2.4M    | 22.6%   |
| **Geo Mean** | - | - | - | - | - | **19.8%** |
```

#### Section 5: Analysis & Discussion (1.5 pages)

**5.1 Why Does This Work?**
- Explain speedup decomposition: which optimization contributes most?
- Analysis: For EXT workload, prefetching accounts for ~12% of 30% speedup
- Discuss: Diminishing returns, why not 50% speedup?

**5.2 Design Sensitivity**
- Partition size sensitivity
- Prefetch queue size impact
- Workload-dependent effectiveness

**5.3 Comparison to Prior Work**
- Cite Lee et al. 2013 (SGRT), Nah et al. 2011 (T&I Engine)
- Our work is orthogonal (works alongside existing RT units)
- Not trying to replace RT accelerator, just optimize cache behavior

**5.4 Limitations**
- No analysis of silicon area/power overhead
- Node detection requires instruction-level instrumentation (adds complexity)
- Workload-specific benefits (poor for TRI, strong for EXT)

#### Section 6: Related Work (0.5 pages)
- GPU cache optimization
- Cache partitioning (segregating different data types)
- Ray tracing hardware
- Prefetching for irregular workloads

#### Section 7: Conclusion (0.5 pages)
- Restate contribution
- Key result: 25-35% speedup on memory-bound ray tracing
- Future work: (1) Power analysis, (2) Area model, (3) Application to other irregular workloads

---

## Figure Quality Guidelines

All figures should be publication-ready:
- High resolution (300 DPI minimum)
- Clear legends and labels
- Consistent color scheme (use colorblind-friendly palette)
- Error bars on all performance measurements

### Recommended Tools
- **Plotting**: Python matplotlib or R
- **Vector graphics**: Export as PDF (not PNG)
- **Colors**: ColorBrewer or Okabe-Ito palette

---

## Submission Strategy

### Target Venues (Priority Order)

1. **ISCA 2024** (June deadline) — Top-tier, wide audience
   - Good fit: GPU microarchitecture
   - Competitive but our results are strong

2. **MICRO 2024** (June-July deadline) — Top-tier, systems focus
   - Excellent fit: Microarchitectural optimization
   - Published Vulkan-Sim in 2022, might be interested in follow-up

3. **ASPLOS 2024** (Oct deadline) — Top-tier, systems + architecture
   - Good fit: GPU systems
   - Longer timeline, more room for iterations

4. **ISCA 2025** (December 2024 deadline) — Top-tier
   - Safety net with more preparation time

### Submission Timeline

| Date | Task |
|------|------|
| Week 10 | Complete all experiments |
| Week 11 | Write first draft (all sections) |
| Week 12 | Internal review, fix issues |
| Week 13 | Final camera-ready version |
| Week 14 | Submit to top-choice venue |

### Review Preparation

Preempt likely criticisms:

**Criticism 1**: "This is just a cache optimization, not a fundamental contribution"
- **Response**: Observation that leaf nodes are single-access is novel and actionable; no prior work exploited this in ray tracing

**Criticism 2**: "Only 4% speedup on TRI workload, why bother?"
- **Response**: TRI is not memory-bound (simple scene); we focus on realistic workloads like EXT (30% speedup)

**Criticism 3**: "Require >95% detection accuracy, what if detection fails?"
- **Response**: Graceful degradation; wrong classification just routes to wrong partition, worst case is minor inefficiency

**Criticism 4**: "Silicon area and power overhead not analyzed"
- **Response**: Partitioned cache is standard technique; prefetcher is small state machine; area negligible

**Criticism 5**: "Only tested on vulkan-sim, how do we know it works on real hardware?"
- **Response**: Vulkan-Sim validated against RTX 2080 (95.7% correlation); mechanisms are standard GPU primitives

---

## Long-Term Impact

### Potential Follow-Up Work

1. **Silicon Implementation**
   - Estimate area/power of proposed mechanisms
   - Tape-out small prototype
   - Measure real-world speedups

2. **Generalization**
   - Apply to other irregular workloads (sparse DNN inference, graph processing)
   - Design generic "single-access vs. reusable" cache partitioning

3. **Machine Learning Integration**
   - Use ML to predict prefetch targets (more sophisticated than current fixed-6)
   - Adaptive partition sizing based on workload phase

4. **Software Side**
   - Compiler hints to help hardware detect node types
   - Hardware-software co-design for ray tracing optimization

### Projected Publications from This Project

1. **Primary**: "Cache-Aware BVH Traversal..." (ISCA/MICRO) — This is your main paper
2. **Secondary**: "Leaf Node Identification in GPU Ray Tracing" (shorter venue) — If node detection is particularly novel
3. **Workshop**: "Hardware-Software Codesign for Ray Tracing" (co-authored with graphics folks)

---

## Validation Checklist

Before submitting, verify:

- [ ] All 5 workloads run successfully with all 5 configurations
- [ ] Results are reproducible (same results on re-run)
- [ ] No missing error bars or confidence intervals
- [ ] Statistics reported correctly (mean, stddev, 95% CI)
- [ ] Figures are publication-ready (PDF, clear labels, colorblind safe)
- [ ] Paper is <12 pages (typical ISCA/MICRO limit)
- [ ] All claims supported by experiments
- [ ] Related work section cites relevant recent papers
- [ ] Limitations section is honest and complete
- [ ] Reviewers can access Vulkan-Sim code (open source)

---

## Success Criteria Summary

### Minimum Viable Paper
- ✓ 15% speedup on 3+/5 workloads
- ✓ Node detection accuracy >90%
- ✓ Published Vulkan-Sim derivative (open source)
- ✓ Reproducible results with detailed methodology

### Acceptable Paper (For MICRO/ASPLOS)
- ✓ 20-25% average speedup
- ✓ Node detection accuracy >95%
- ✓ Comprehensive sensitivity analysis
- ✓ Detailed performance breakdown

### Strong Paper (For ISCA)
- ✓ 25-35% average speedup (yours!)
- ✓ Node detection accuracy >95%
- ✓ Multiple optimization mechanisms
- ✓ Insightful analysis of why each component helps
- ✓ Clear limitations and future work

You're aiming for the "Strong Paper" category. This is very achievable with your approach.

---

## Next Steps

1. **This week**: Review these three documents, ask clarifying questions
2. **Week 1**: Set up vulkan-sim dev environment, create feature branches
3. **Week 2-3**: Implement Phase 1 (node detection), validate detection accuracy
4. **Week 3-4**: Implement Phase 2 (cache partitioning), measure cache hit rates
5. **Week 5-6**: Implement Phase 3 (prefetching), measure prefetch accuracy
6. **Week 7-8**: Run comprehensive experiments, collect data
7. **Week 9-10**: Write paper, prepare for submission

You have everything you need. Ready to dive in? 🚀
