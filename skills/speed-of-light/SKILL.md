---
name: speed-of-light
description: Optimize latency, throughput, memory footprint, or allocations against the physical hardware floor (Muratori speed-of-light method + Cloudflare live-count layout and lifetime allocation). Use for performance engineering, profiling flat profiles, sizing hot data structures/caches, or checking how close code is to hardware limits. Pairs with benchmark-checklist to vet measurements. Skip for ordinary features with no stated budget or measured miss.
---

# Speed of Light

Start from the fastest possible solution to the problem. Identify the minimum work, data movement and dependencies required, then estimate what the hardware could achieve at peak. Measure the gap between that and the current implementation. Use the profiler to explain the gap.

Pair every measurement you report or act on with `benchmark-checklist` (limiter, release/prod tuning, limits, errors, repeatability, end-to-end relevance, and proving the work ran).

## 1. Compute the Hardware Floor First

Before editing code, pick a representative workload (realistic data size, type mix, and concurrency — not a toy loop) and compute a numeric floor from this machine's real limits.

1. **Measure or look up the machine's actual rates:** core count and clock (`nproc`, `lscpu`), L1/L2/L3/DRAM bandwidth, disk throughput/IOPS, NIC bandwidth, and network RTT across the full required path. When unsure, run a 5-second probe instead of guessing orders of magnitude.
2. **Estimate the minimum cost of the required work.** Treat existing implementations as baselines, even the fastest ones.
   - **Data movement:** `(minimum bytes read + written) / bandwidth` at each tier the working set must cross (L1, L2, L3, RAM, disk, network).
   - **Dependency chain:** Sum the unavoidable waits along the critical path, such as network round trips, synchronization barriers and durable writes. Count overlapping waits only once.
   - **Compute:** `minimum required operations / peak throughput` (account for execution tier: interpreted/boxed per-item loops cost ~50–100× a native loop).
3. **Set the floor:** `floor = max(data movement, dependency chain, compute)`. Write this table down before touching code.

Distinguish physical limits from imposed constraints such as API quotas, worker limits and storage budgets. Before accepting a constraint as the bottleneck, ask whether a different design could avoid it.

For fixed-duration jobs that each occupy one of `W` identical workers, elapsed time is at least `max(longest job time, sum of job times / W)`. Consider this bound alongside available RAM and peak memory per worker when choosing worker counts to try. When independent jobs outnumber workers, consider scheduling the longest first using recent timings to reduce idle time near completion.

## 2. Measure End-to-End and Compute `actual / floor`

1. Measure the plain, direct implementation end-to-end on the representative workload under the exact same output and error contract.
2. Compute **`gap = actual / floor`**.
3. **Sanity-check the harness first:** if a simple operation sits 50×–1000× above the floor, suspect the benchmark harness, debug build, untuned settings, or accidental I/O before redesigning the code.
4. When tail latency matters, measure environmental noise separately from application work. For example, compare per-core stalls and interrupts before pinning a latency-critical thread. Trace slow requests across stages. Stage p99s don't add because different requests can be slow at different stages.

## 3. Explain the gap

Look for costs large enough to explain the missing time. A small end-to-end gap can hide a large one in a single stage. Prioritize changes by how much of the gap they could realistically close.

### Architecture and repeated work

- **Break serial dependency chains:** replace `request → wait → compute → request → wait` chains by gathering everything an operation needs up front. Create a serial dependency only when a later input truly cannot be known in advance.
- Look for work repeated across pipeline stages, such as tests rebuilding binaries, workers reloading datasets or kernels recomputing shared intermediates.
- **Diagnose flat profiles:** large programs rarely spend 90% of time in one function. When a profile is flat, count copies, allocations, serializations, locks, syscalls, thread handoffs and wake-ups across the entire pipeline — a small cost paid in every stage dominates total time.
- **Fix the execution tier:** move hot per-element loops out of interpreted or heavily boxed layers into compiled/vectorized primitives or bulk libraries.
- **Fix shared formats early:** fix boundary-crossing layouts and batching shapes first; no later tuning pass can recover a format that forces random seeks or N round trips. Compare bytes read, seeks and decoding work per query. A columnar layout can speed up scans of a few fields while scattering a single row across many blocks.

### Data layout and allocation

- **Weigh layout by live count:** multiply `bytes_wasted_per_item × peak_live_items` and `allocs_per_op × ops_per_sec`. Leave low-cardinality structures alone; target high-cardinality records and hot caches.
- **Freeze write-once data at exact size:** once data stops changing, strip mutable-container overhead (spare capacity, growable headers, owning wrappers) into fixed exact-size slices, arrays, or byte buffers.
- **Audit struct and union sizes (`sizeof` / layout dump):**
  - A tagged union pays for its largest variant on every instance. When the distribution is skewed, move rare large variants out of line.
  - Alignment padding is a hidden field. Pack booleans/flags and order fields largest-to-smallest.
  - Pin critical struct sizes with build-time size assertions where the language supports them.
- **Collapse parallel lists and redundant fields:** merge parallel small lists into one contiguous run with compact integer offsets; omit fields reconstructible from context already in hand at read time (such as a cache key).
- **Flatten pointer jungles into contiguous buffers:** boxing trades padding for heap fragmentation, allocator size-class rounding, and cache misses. When per-item pointers multiply, flatten variable-length payloads into one contiguous byte buffer (e.g., length-prefixed records).
- **Allocate by lifetime, not by object:** group data that dies together into one arena/region freed at once, using indices instead of pointers. For hot loops building variable-length blobs, assemble into a caller-owned reusable scratch buffer and copy out once at exact final size.
- **Count allocations per operation:** wrap or instrument the allocator (`GlobalAlloc`, `testing.AllocsPerRun`, `tracemalloc`, jemalloc stats), and verify that the counter captures a known allocation and excludes unrelated work.
- **Measure size and speed after every step:** tighter layout and fewer allocations normally make code **both smaller and faster**. Treat "slower to save memory" as a warning sign that the layout is still wrong. In production, judge resident memory by steady-state **plateaus**, not post-restart dips.

### Loops and generated code

- **Keep hot loops statically resolvable:** select the implementation once per batch outside the loop so the compiler or JIT can inline, collapse, and vectorize through calls.
- **Inspect emitted assembly or IR for the hot loop** when a gap stays unexplained: check memory traffic, hidden allocations, bounds checks, register spills, branch predictability, and whether SIMD actually vectorized.
- **Work backwards from the actual runtime:** on JIT/GC runtimes, verify what the runtime emits (monomorphic struct shapes vs. heterogeneous arrays, escape analysis) rather than guessing from C intuition.

## 4. Stopping, Exactness, and Honesty

- **Physics stopping rule:** stop when the direct path meets the budget **or** approaches the hardware floor within measurement uncertainty. **Refuse extra layers** (caches, batchers, write buffers, worker pools) on top of a path already near the floor — they add failure modes, ordering hazards, and state without beating physics.
- **Exactness and fallback:** an optimization, pushdown, or metadata shortcut must preserve the exact outputs, errors, and accepted inputs of the plain path (never reject unread/skipped data the plain path accepts, and never saturate out-of-range bounds onto valid values). Prove differential equivalence against the plain reference on hand-picked edge cases, and fall back to the exact path whenever equivalence is uncertain.
- Key caches on everything that can affect the result. An overly broad key wastes computation. An incomplete key can silently return incorrect results.
- **Report behavior changes before speedups:** if an optimization alters outputs, numerical residuals, step counts, tolerances, errors, or accepted inputs, report the exact difference (old vs. new) **before** quoting any speedup factor.
- **Name every tradeoff:** never give up speed without naming what you get back (safety, determinism, required ordering, simplicity).

## 5. Output

Report concisely in order:
1. **Floor table:** representative input, machine limits, data/latency/compute bounds, and numeric floor.
2. **Behavior/output delta** (explicitly `none` if identical — always before speedup numbers).
3. **Before vs. after:** end-to-end latency/throughput, `actual / floor` gap, memory/item and allocations/op, plus `benchmark-checklist` vetting summary.
4. **Remaining gap or stop reason:** what explains the remaining gap, or why the direct path is at the floor/budget and further layers were refused.
