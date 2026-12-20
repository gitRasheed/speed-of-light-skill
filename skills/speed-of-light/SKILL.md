---
name: speed-of-light
description: Optimize latency, throughput, memory footprint, or allocations against the physical hardware floor (Muratori speed-of-light method + Cloudflare live-count layout and lifetime allocation). Use for performance engineering, profiling flat profiles, sizing hot data structures/caches, or checking how close code is to hardware limits. Pairs with benchmark-checklist to vet measurements. Skip for ordinary features with no stated budget or measured miss.
---

# Speed of Light

Start from the fastest possible solution to the problem. Identify the minimum work, data movement and dependencies required, then estimate what the hardware could achieve at peak. Measure the gap between that and the current implementation. Use the profiler to explain the gap.

Use `benchmark-checklist` to vet measurements.

## 1. Compute the Hardware Floor First

Before editing code, pick a representative workload (realistic data size, type mix, and concurrency — not a toy loop) and compute a numeric floor from this machine's real limits.

1. **Measure or look up the hardware limits relevant to the workload**, such as compute throughput, bandwidth at each memory tier, storage latency or network RTT across the full required path.
2. **Estimate the minimum cost of the required work.** Treat existing implementations as baselines, even the fastest ones.
   - **Data movement:** `(minimum bytes read + written) / bandwidth` at each tier the working set must cross (L1, L2, L3, RAM, disk, network).
   - **Dependency chain:** Sum the unavoidable waits along the critical path, such as network round trips, synchronization barriers and durable writes. Count overlapping waits only once.
   - **Compute:** `minimum required operations / peak throughput` for the relevant operation and precision.
3. **Set the floor:** `floor = max(data movement, dependency chain, compute)`. For measured or benchmarked work, print this table in your message or log before editing for auditability.

Distinguish physical limits from imposed constraints such as API quotas, worker limits and storage budgets. Before accepting a constraint as the bottleneck, ask whether a different design could avoid it.

For fixed-duration jobs that each occupy one of `W` identical workers, elapsed time is at least `max(longest job time, sum of job times / W)`. Consider this bound alongside available RAM and peak memory per worker when choosing worker counts to try. When independent jobs outnumber workers, consider scheduling the longest first using recent timings to reduce idle time near completion.

## 2. Measure End-to-End and Compute `actual / floor`

1. Measure the plain, direct implementation end-to-end on the representative workload under the exact same output and error contract. For parallel code, also time a single-threaded version free to pick its own algorithm and layout.
2. Compute **`gap = actual / floor`**.
3. Check surprising results against the assumptions behind both the benchmark and the theoretical floor.
4. When tail latency matters, measure environmental noise separately from application work. For example, compare per-core stalls and interrupts before pinning a latency-critical thread. Trace slow requests across stages. Stage p99s don't add because different requests can be slow at different stages.

## 3. Explain the gap

Look for costs large enough to explain the missing time. A small end-to-end gap can hide a large one in a single stage. Prioritize changes by how much of the gap they could realistically close.

### Architecture and repeated work

- **Break serial dependency chains:** replace `request → wait → compute → request → wait` chains by gathering everything an operation needs up front. Create a serial dependency only when a later input truly cannot be known in advance. When only the latest value matters, sample it after independent work and time through to the visible output.
- Look for work repeated across pipeline stages, such as tests rebuilding binaries, workers reloading datasets or kernels recomputing shared intermediates.
- **Diagnose flat profiles:** large programs rarely spend 90% of time in one function. When a profile is flat, count copies, allocations, serializations, locks, syscalls, process launches, thread handoffs and wake-ups across the entire pipeline — a small cost paid in every stage dominates total time.
- **Count shared helpers by caller:** On hot shared helpers, count calls and sizes by caller, and hoist repeated setup once per batch.
- **Fix the execution tier:** move hot per-element loops out of interpreted or heavily boxed layers into compiled/vectorized primitives or bulk libraries.
- **Fix shared formats early:** fix boundary-crossing layouts and batching shapes first; no later tuning pass can recover a format that forces random seeks or N round trips. Compare bytes read, seeks and decoding work per query. A columnar layout can speed up scans of a few fields while scattering a single row across many blocks.

### Data layout and allocation

- **Weigh layout by live count.** Prioritize by `bytes wasted per item × peak live items` and `allocations per operation × operations per second`.
- **For write-once data, reclaim unused capacity** once its final size is known.
- **Audit struct and union sizes.** Inspect actual layouts and allocator size classes for padding, spare capacity and rare large variants. Moving a variant out of line can trade padding for extra allocations and cache misses. Consider build-time size assertions for layout-sensitive structures.
- **Match layout to access patterns.** For sequential access, try contiguous buffers with offsets or length prefixes. Omit fields the reader can cheaply reconstruct.
- **Allocate by lifetime.** Consider a shared arena for allocations that die together. For variable-length records, try reusable scratch space and one exact-size copy when the data becomes immutable.
- **Count allocations per operation.** Verify that the counter captures a known allocation and excludes unrelated work.
- **Measure size and speed together.** Tighter layouts can improve both, but some workloads benefit from trading computation for memory. Compare steady-state resident memory after warmup.

### Loops and generated code

- **Move dispatch outside hot loops** where possible, allowing the compiler or JIT to inline and vectorize across calls.
- **Inspect generated assembly or IR** when a performance gap remains unexplained. Look for unnecessary memory traffic, register spills, hidden allocations, bounds checks, deoptimization and missed SIMD opportunities.

## 4. Stopping, Exactness, and Honesty

- **Stop when the performance target is met.** If you're near the hardware floor but still over budget, reconsider what work is truly necessary. A different algorithm, representation or batching strategy may lower the floor itself.
- **Exactness and fallback:** an optimization, pushdown, or metadata shortcut must preserve the exact outputs, errors, and accepted inputs of the plain path (never reject unread/skipped data the plain path accepts, and never saturate out-of-range bounds onto valid values). Prove differential equivalence against the plain reference on hand-picked edge cases, and fall back to the exact path whenever equivalence is uncertain.
- Key caches on everything that can affect the result. An overly broad key wastes computation. An incomplete key can silently return incorrect results. Count hits across runs or paths that should share results; trace unexpected misses to key drift or cache/`visited` resets.

**Report behavior changes before speedups.** Give the workload, relevant before and after measurements, estimated floor, remaining gap and any tradeoffs.
