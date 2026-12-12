# Speed of Light

[Speed of Light](skills/speed-of-light/SKILL.md) helps a coding agent estimate how fast a workload could run on the available hardware, then use a profiler to explain the gap. It applies to hot loops, GPU kernels, services and CI pipelines.

## How it works

1. **Estimate the floor.** Identify the minimum computation, data movement and waits the problem requires. Use the relevant hardware rates to estimate a lower bound on elapsed time. Account separately for constraints like API quotas and worker limits.
2. **Measure the gap.** Run a representative workload end to end, check the measurements with `benchmark-checklist` and compare elapsed time with the estimate using `actual / floor`.
3. **Explain the gap.** Look for costs large enough to account for the missing time. A flat profile can hide work repeated across stages, from tests rebuilding the same binary to workers reloading a dataset.
4. **Verify and stop.** Compare outputs, errors and accepted inputs against the original implementation. Report any differences before quoting a speedup. Stop when the target is met. If the current design is near its limit and still too slow, revisit which work is necessary.

## Example

Suppose a request must wait 100 ms for a response before it can start computing. The computation takes 50 ms, and you estimate it could take as little as 1 ms. The whole request takes 150 ms against a lower bound of 101 ms, a gap of about 1.49×. The compute stage alone is 50× above its estimated floor. That's where to look first.

## Install and use

```bash
npx skills add https://github.com/gitRasheed/speed-of-light-skill --skill speed-of-light -g
```

Invoke with `/speed-of-light` or `$speed-of-light`.

## Sources

- Hardware-floor optimization, flat profiles, serial dependency chains, static dispatch, and lifetime allocation: Casey Muratori's talks and interviews ([The Pragmatic Engineer](https://youtu.be/8xBJPa_480Q), ["The Root of the Root of All Evil"](https://www.youtube.com/watch?v=hpj6r6CjJf8), [Software Unscripted](https://castbox.fm/channel/id6162815))
- Live-count struct layout, exact-size frozen data, contiguous wire buffers, reusable scratch buffers, and allocation counting: [Cloudflare 1.1.1.1 DNS cache memory optimization](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/)
