# speed-of-light

A single-file agent skill ([SKILL.md](skills/speed-of-light/SKILL.md)) for performance and memory engineering grounded in physical hardware limits rather than blind profiler tweaking.

## How it works

1. **Compute the hardware floor first.** Measures or looks up the machine's real bandwidth, latency, and compute rates to bound the minimum time the problem can physically take before editing code.
2. **Measure `actual / floor` end-to-end.** Vets every measurement with `benchmark-checklist` and sanity-checks the harness when a simple path sits orders of magnitude above the floor.
3. **Attack by gap magnitude.**
   - **>10× gap:** serial I/O dependency chains, flat-profile pipeline copies/allocations/syscalls, execution tier, and shared data formats.
   - **2×–10× gap:** live-count layout sizing, exact-size frozen structures, union/padding audits, collapsing parallel lists, flattening pointer jungles into contiguous byte buffers, lifetime arenas, and caller-owned scratch buffers.
   - **1.2×–2× gap:** static dispatch outside hot loops, inspecting emitted assembly/IR, and runtime-accurate JIT/GC checks.
4. **Stop at physics and report honestly.** Refuses unnecessary caches, batchers, and worker pools on paths already near the floor, enforces exactness/fallback against the plain reference, and reports any output or error change before quoting a speedup.

## Install and use

```bash
npx skills add https://github.com/gitRasheed/speed-of-light-skill --skill speed-of-light -g
```

Invoke with `/speed-of-light` or `$speed-of-light`.

## Sources

- Hardware-floor optimization, flat profiles, serial dependency chains, static dispatch, and lifetime allocation: Casey Muratori's talks and interviews ([The Pragmatic Engineer](https://youtu.be/8xBJPa_480Q), ["The Root of the Root of All Evil"](https://www.youtube.com/watch?v=hpj6r6CjJf8), [Software Unscripted](https://castbox.fm/channel/id6162815))
- Live-count struct layout, exact-size frozen data, contiguous wire buffers, reusable scratch buffers, and allocation counting: [Cloudflare 1.1.1.1 DNS cache memory optimization](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/)
