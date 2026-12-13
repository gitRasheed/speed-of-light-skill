# Speed of Light

[Speed of Light](skills/speed-of-light/SKILL.md) is a performance engineering skill for coding agents. Before touching code, the agent estimates how fast the workload could physically run on the machine, measures the current code against that bound, and uses a profiler to explain the gap.

It applies to hot loops, caches, services, GPU kernels, and CI pipelines, and pairs with `benchmark-checklist` to vet measurements.

## What Speed of Light does

You ask an agent to speed up a script that scans **500 MB of newline-delimited JSON** on one core to count errors by status code. It runs in **12.5 seconds** (`40 MB/s`).

Without a floor, the agent profiles the script, sees `json.loads` at 64% of CPU, swaps in a faster JSON parser, and cuts runtime to **4.0 seconds**. A 3× speedup looks like a win, so it stops.

Speed of Light estimates what the hardware can physically do first.

| Limit | Estimate | Floor |
| --- | --- | ---: |
| Sequential read from NVMe (3 GB/s) | `500 MB / 3,000 MB/s` | 0.17 s |
| Memory bandwidth (30 GB/s) | `500 MB / 30,000 MB/s` | 0.02 s |
| Single-core scan (2 cycles/byte at 3 GHz) | `1.0B cycles / 3.0 GHz` | 0.33 s |

The floor is **0.33 seconds**. Even after the 3× speedup, the script still sits **12× above what the machine can do**. That gap rules out micro-tuning and points at the real cause: decoding every field and allocating a dictionary per line in Python when the query only needs one field.

Moving the scan to a compiled pass that extracts only the status field brings runtime close to the floor. Once the direct path approaches that bound, the skill stops and refuses extra caches, queues, or worker pools on top of it.

## Install

```bash
npx skills add https://github.com/gitRasheed/speed-of-light-skill --skill speed-of-light -g
```

<details>
<summary>Sources</summary>

- Casey Muratori on [optimizing against hardware peak](https://youtu.be/8xBJPa_480Q), [flat profiles](https://www.youtube.com/watch?v=hpj6r6CjJf8), and [lifetime allocation](https://castbox.fm/channel/id6162815)
- Cloudflare on [reducing memory use and allocations in the 1.1.1.1 DNS cache](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/)

</details>
