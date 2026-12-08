# q8_0 KV: why it was slow, and a flash-attention kernel that reads q8_0 directly

Only the global-attention layers (8 of 48 layer visits) are affected. A new switch sets their KV type separately. The sliding-window layers stay f16.

## 1. q8_0 global KV on the existing path (R5, measured loser)

Raw: `raw/kv-q8/c-ctx-summary.log`, `raw/kv-q8/c-ctx-long.jsonl`.

| Fill | f16 KV, no drafter | q8_0 global KV, no drafter | Delta |
|---|---|---|---|
| 30K | 71.8 tok/s | 60.3 tok/s | **-16%** |
| 60K | 61.9 tok/s | 47.1 tok/s | **-24%** |

Memory: KV -47%, but the target compute buffer grew by about 450 MiB at 112K context.

Cause, from reading the dispatch code and the per-op profile:
- The 4-token verify path (tile kernel) **converted the whole quantized global KV to an f16 buffer on every step**. That is the extra compute buffer, and most of the verify cost.
- The 1-token decode path used the vec q8_0 kernel, which on RDNA2 loads 34-byte q8_0 blocks with 2-byte loads and reads V one row per warp iteration.

Earlier, at 32K with 5 experts on Vulkan and on HIP, q8_0 KV for all layers was also slower than f16 (46.7 vs 43.2 tok/s Vulkan, 55.6 vs 52.4 HIP). That matches the skill's existing note about q8_0 KV on models with few KV layers.

## 2. New kernel: flash attention that reads q8_0 (or q4_0) blocks directly

Described in words (fork not published yet):
- One block = one KV head x its 3 GQA query heads x 1, 2 or 4 query tokens. 128 threads, 64-key tiles.
- K and V tiles are staged in LDS as raw quantized blocks (coalesced 8-byte loads, odd dword stride, next tile prefetched in registers). No f16 conversion and no extra buffer.
- K·Q: 4 lanes per key, f32 dot after int8 (or nibble) convert, block scale, reduce over 4 lanes. Online softmax with mask, indexed relative bias and attention sinks. It uses the same split and combine path as the existing vec kernel.
- 137 to 251 VGPRs depending on token count and type, no spills. LDS 21.5 to 31.1 KB.
- Applies only to: f32 Q, K and V both q8_0 or both q4_0, head size 128, GQA 3, 1 to 4 query tokens, KV length a multiple of 64, no ALiBi, no softcap. Everything else falls through to the old path. One env switch restores the old path.
- `test-backend-ops` flash-attention cases (q8_0 / q4_0, 1 to 4 tokens, KV 512 / 4096, sinks on and off, indexed bias): 32 of 32 pass with the new kernel, 32 of 32 pass without it.

## 3. Per-op result (node profiler, graphs off, kernel ms per graph)

Raw: `raw/kv-q8/q-kvq8-j1-run.log` (f16), `-j3-` (q8 new), `-j4-` (q8 old), `q-kvq8-prof.jsonl`.

| Decode (1 token), fill 2K / 30K / 60K | f16 | q8_0 new kernel | q8_0 old path |
|---|---|---|---|
| kernels per graph | 16.41 / 18.63 / 20.87 | 17.16 / 18.61 / 20.21 | 17.42 / 21.73 / 26.43 |
| FA_global | 0.40 / 2.57 / 4.75 | 0.37 / 1.81 / 3.34 | 0.62 / 4.92 / 9.54 |

| Verify (4 tokens), fill 30K / 60K | f16 | q8_0 new | q8_0 old |
|---|---|---|---|
| kernels per graph | 29.35 / 34.90 | 28.32 / 31.37 | 34.10 / 45.20 |
| FA_global | 5.25 / 10.72 | 3.37 / 6.31 | 8.10 / 20.12 |

Per global visit at 60K: decode 418 us (f16 594), verify 789 us (f16 1,340). That is about 55% of bandwidth on decode, so the kernel still has headroom.

Shallow cost: with q8_0 global KV an existing f16-only attention-prep fusion does not apply on those 8 visits. Dense and other kernels grow by 0.75 ms per graph at 2K (17.16 vs 16.41).

## 4. End-to-end A/B (production args, HIP graphs on, 256 greedy tokens)

Raw: `raw/kv-q8/q-kvq8-j5a-run.log` (no drafter), `raw/kv-q8/q-kvq8-j5b-run.log` (drafter).

| Mode | Fill | f16 (R6) tok/s | q8_0 new kernel tok/s | Delta |
|---|---|---|---|---|
| no drafter | 2K | 87.7 | 85.1 | **-3.0%** |
| no drafter | 30K | 73.0 | 75.3 | +3.2% |
| no drafter | 60K | 62.6 | 67.1 | **+7.2%** |
| drafter | 2K | 151.2 | 147.0 | -2.8% |
| drafter | 30K | 128.1 | 135.9 | +6.1% |
| drafter | 60K | 107.3 | 122.5 | **+14.2%** |

**One sample per cell. Not yet repeated with interleaved controls.** Prefill equal within 0.5%. Draft acceptance equal (177 to 182 accepted of 217 to 232 drafted).

VRAM at 64K after the drafter run: q8_0 15,277 MiB, f16 15,965 MiB (**-688 MiB**).

## 5. Quality: lossy

30K long-prompt probes, 128 greedy tokens, top-1 logprob absolute difference (mean / max), first token where the text differs:

| Pair | 30K code prompt | 30K wiki prompt |
|---|---|---|
| q8_0 old path vs q8_0 new kernel, no drafter (same KV bytes) | 0.0070 / 0.097, token 41 | n/a |
| f16 vs q8_0 new, no drafter | 0.0195 / 0.303, token 93 | 0.206 / 0.355, token 4 |
| f16 vs q8_0 new, drafter | 0.0176 / 0.211, token 92 | n/a |
| q8_0 new decode kernel vs verify kernel | 0.0102 / 0.095, text equal | n/a |

The wiki text stays coherent but differs from token 4. Gates (needle, GSM, HumanEval) were not run yet on q8_0 KV. It is not in production.

## 6. 128K sizing (load plus one short warm request)

| Config | Result |
|---|---|
| 128K, q8_0 global KV, draft ubatch 64 | does not start: drafter weights (501 MiB) do not fit after the target |
| 128K, q4_0 global KV, draft ubatch 64 | load 15,728 MiB, warm 15,740 MiB |
| 128K, q8_0 global KV, draft ubatch 128 | does not start |

Raw: `raw/kv-q8/q-kvq8-j6-run.log`. Fill peak, decode at depth and gates for q4_0 are not measured yet.
