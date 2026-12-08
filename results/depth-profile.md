# Decode at depth: per-op profile

Question: why does decode drop from about 88 tok/s at 2K to about 63 tok/s at 60K (no drafter, R6)?

Method: node profiler (HIP events around every launch, HIP graphs off), R6 build, production args at 64K, fills of 2K / 30K / 60K tokens of a code corpus. Kernel ms per decode graph. "FA_global" = flash attention on the 8 global-attention layer visits. Raw: `raw/kv-q8/q-kvq8-prof.jsonl`, `raw/kv-q8/q-kvq8-j1-run.log`.

## No drafter (decode graph, 1 token)

| Fill | Kernel ms per graph | FA_global ms | Growth vs 2K | FA_global share of growth |
|---|---|---|---|---|
| 2K | 16.41 | 0.40 | n/a | n/a |
| 30K | 18.63 | 2.57 | +2.22 | 98% |
| 60K | 20.87 | 4.75 | +4.46 | 98% |

## With drafter (verify graph, 4 tokens)

| Fill | Kernel ms per graph | FA_global ms |
|---|---|---|
| 30K | 29.35 | 5.25 |
| 60K | 34.90 | 10.72 |

**97 to 99% of the slowdown from 2K to 60K is the 8 global-attention visits.** The 40 sliding-window visits, the MoE and the dense layers are flat with depth.

Per global visit at 60K, f16 KV: decode 594 us, verify 1,340 us. At 30K (earlier R5 profile): decode 317 us, about 80% of bandwidth (a global layer at 30K reads about 125 MB). Verify at 30K: 657 us, about 37% of bandwidth. So the verify path, not decode, had the larger kernel gap.

The sliding-window visits are a different case: about 33 us (decode) and 59 us (verify) per visit at any context of 1K or more, against an 8 us bandwidth floor. 40 visits per token.

## End-to-end decode by fill (production args, 256 greedy tokens, R6, f16 KV)

| Fill | No drafter tok/s | With drafter tok/s |
|---|---|---|
| 2K | 87.7 | 151.2 |
| 30K | 73.0 | 128.1 |
| 60K | 62.6 | 107.3 |

One sample each. The drafter numbers use one code prompt, so acceptance is higher than the chat panel. Raw: `raw/kv-q8/q-kvq8-j5a-run.log`, `raw/kv-q8/q-kvq8-j5b-run.log`.

This profile is what pointed at the q8_0 KV kernel work in [`kv-q8-fa.md`](kv-q8-fa.md): the lever at depth is fewer KV bytes per global visit and a better verify kernel.
