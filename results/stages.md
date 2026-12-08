# Per-stage results

All numbers are medians or means of interleaved runs on the same day. Raw rows: `raw/stages/screens.log` (no-drafter screen) and `raw/stages/panel.log` (chat panel). Labels in those files are given in brackets.

Arg sets:
- **NOD**: no drafter. Single-stream greedy decode, 3 x 256 tokens, median, plus a 4K cold prefill (`pp4k`).
- **F6**: production args with the DFlash2 drafter, n_max 3. Chat panel of 6 prompts (prose, explain, code, refactor, Spanish, math), 400 tokens each, greedy and T0.8 seed 42.

## R0 → R1: baseline and backend (stock clock, 5 experts, 32K context)

| Run | Change | Decode tok/s | pp4k | Note |
|---|---|---|---|---|
| ctl-a | Vulkan baseline | 22.6 / 22.6 / 22.6 | 415 | 11,532 graph nodes, **194 graph splits per token** |
| cont-a | `ggml_cont` on the fused gate_up halves before the activation | 43.2 / 43.2 / 43.2 | 423 | splits 194 → 2. Greedy text identical on 4 prompts |
| q1 | f16 KV instead of q8_0 | 46.7 | 566 | +8% decode, +37% prefill (only 4 KV layers) |
| hip-a | HIP backend, HIP graphs on | 55.6 / 55.5 / 55.7 | 1007 | +19% decode, +76% prefill against Vulkan best |
| q2 | `-ub 1024` | same | 1147 | later reverted to `-ub 768`: 1024 does not fit with the drafter |

The 194 splits came from a SCALE on a strided view. The Vulkan backend rejects SCALE on non-contiguous input, so each of 96 sites per token went to the CPU and back.

Clock sweep at R1c config, no drafter: 2344 MHz 55.4, 2000 MHz 51.5, 1700 MHz 47.7, 1500 MHz 44.5 tok/s. The bandwidth floor at that point was about 4 ms per token against 19.4 ms measured. Decode was dispatch bound.

## R2: fusions at 2000 MHz, 5 experts

Control at stage start: 51.4 to 51.6 (8 runs). Every accepted change: greedy text identical on 4 prompts.

| Exp | Change | Candidate | Control | Delta | Verdict |
|---|---|---|---|---|---|
| e1 | drop the Vulkan contiguous copy on HIP | 50.8 / 50.9 | 51.4 / 51.6 | -1.2% | reject |
| e2 | no LoRA at all (upper bound only) | 54.0 | 51.5 / 51.5 | +4.9% | not a candidate |
| e3 | LoRA merged into weights (lossy) | 53.4 / 53.4 | 51.2 to 51.5 | +3.8% | not adopted (e9 is lossless and faster) |
| e4 | fused activation chain (11 ops → 1 kernel) | 53.4 / 53.3 | 51.4 / 51.5 | +3.7% | accept |
| e5 | top-k MoE fusion extended to the model's eps normalization | 55.2 / 55.3 | 53.4 / 53.5 | +3.4% | accept |
| e6 | more mat-vec warps on RDNA2 (2, 4, 8) | 52.4 / 48.3 | 55.3 | -5 to -13% | reject |
| e7 | one shared zero constant per graph | 55.7 / 55.6 | 55.2 / 55.2 | +0.8% | accept |
| e9 | fused rank-1 LoRA (4 launches per visit → 1) | 57.5 / 57.4 | 55.6 / 55.6 | +3.3% | accept |
| e10 | fused relative-bias table (replaces a 24-column sgemm) | 59.1 / 59.1 | 57.3 / 57.4 | +3.2% | accept |
| e11 | reuse the q8_1 copy of a mat-vec input across consumers | 61.5 / 61.6 | 59.1 / 59.1 | +4.1% | accept |
| e12 | more warps for IQ types | 59.9 / 58.8 | 61.5 | -3 to -4% | reject |
| e13 | build the rollback slot order once per verify graph | panel 82.6 / 76.2 | 78.3 / 72.3 | +5.5% / +5.4% | accept |
| e14 | fused conv-state snapshot store in verify graphs | panel 86.6 / 80.0 | 82.5 / 76.1 | +5.0% / +5.1% | accept |

R2 result: decode 51.5 → 61.5 (+19%). Panel 70.9 / 65.2 → 86.6 / 80.0, faster than the stock-clock panel (77.6 / 71.6).

e13 and e14 did not show in decode profiles at all. Verify graphs (4 tokens, with rollback snapshots) are different graphs. They had 3,056 launches against 1,868 for decode.

## Expert count (quality decision, not speed)

Tool-call gate, greedy, 20 prompts: 4 experts 10, 5 experts 12, 6 experts 16, 8 experts 16. Templates and fusions made no difference. 6 experts: decode 61.5 → 59.7 (-3%), panel 86.5 / 79.8 → 81.5 / 76.3. Gates at 6 experts: `raw/gates/gates-r3-e6.txt`.

## R3 (6 experts, 2000 MHz)

| Exp | Change | Candidate | Control | Delta |
|---|---|---|---|---|
| r3-e1 | attention projections built adjacent and run as ONE grouped mat-vec launch (same per-row code) | 62.6 / 62.6 | 59.7 / 59.6 | +4.9% (launches 1,868 → 1,668) |
| r3-e2 | fused dynamic K/V conv in verify graphs | panel 86.0 / 80.5 | 83.6 / 78.2 | +2.8% / +2.9% |
| r3-e4 | IQ2_S MoE batch limit 4 → 3 | panel 78.3 / 75.5 | 85.8 / 80.5 | reject |
| r3-e5 | MoE expert dedup across the 4 verify tokens | panel 51.0 / 47.8 | 85.8 / 80.5 | **-40%**, reject |

R3: decode 62.6, panel 85.9 / 80.6, pp4k about 990.

## R4: nine merged tracks (A/B/A/B/A, NOD)

| Run | Binary | Decode (3 runs) | Median | pp4k |
|---|---|---|---|---|
| 1A | R3 | 62.1 62.2 62.2 | 62.2 | 989 |
| 2B | R4 | 74.7 74.3 74.6 | 74.6 | 1055 |
| 3A | R3 | 62.3 62.3 62.4 | 62.3 | 988 |
| 4B | R4 | 75.0 75.0 74.9 | 75.0 | 1053 |
| 5A | R3 | 62.3 62.3 62.4 | 62.3 | 989 |

R4 / R3: decode +20.1%, pp4k +6.6%, panel 85.0 / 79.3 → 105.0 / 98.5 (+23.5% / +24.2%).

Step by step (each step identical in greedy text, NOD and F6):

| Step | Track | NOD median | pp4k |
|---|---|---|---|
| ctl | R3 | 62.0 | 986 |
| 01 | attention prep in one launch per layer visit | 66.3 | 984 |
| 02 | batched loop controllers, hoisted gathers | 68.9 | 975 |
| 03 | upstream fusion ports | 70.8 | 1044 |
| 04 | norm and sigmoid kernels write the q8_1 mat-vec input | 72.9 | 1048 |
| 05 | sigmoid gate inside the flash-attention combine | 73.0 | 1049 |
| 06 | faster IQ2_S MoE kernel | 73.3 | 1048 |
| 07 | drafter graph diet (NOD unchanged) | 73.2 | 1051 |
| 08 | host path: fewer syncs, batched input uploads | 75.1 | 1057 |
| 09 | serving options (default args unchanged) | 75.0 | 1057 |

## R5: second and third integration

| Step | Change | NOD before → after | pp4k |
|---|---|---|---|
| 10 | quant mat-vec kernels (IQ4_NL / Q8_0, batched loads, DPP warp sum) | 74.9 → 76.4 / 77.0 | 1053 → 1055 |
| 11 | prefill kernels (MoE MMQ column skip, tile width 64, IQ2_S sign trick) | 77.0 → 77.1 | 1056 → **1235** |
| 12 | 4 review fixes | 77.1 → 76.9 / 77.0 | 1230 |
| 13 | IQ2_S expert kernel | 77.2 → 79.7 (+3.3%) | 1235 |
| 14 | controller kernels in verify | 79.7 → 80.4 (+0.9%) | 1236 |
| 15 | conv fusions at production prefill / verify shapes | 80.5 → 80.1 (-0.5%, F6 prefill +6%) | 1237 |
| 16 | relative-bias table | 80.0 → 81.8 (+2.0%) | 1238 |
| 17 | q8_1 epilogues: 139 → 1 `quantize_q8_1` launch per token | 81.6 → 86.3 (+5.7%) | 1232 |
| 18 | tail fusions (LoRA + conv, MoE weight + conv) | 86.4 → 91.1 (+5.4%) | 1234 |
| 19 | embedding / verify prologue glue | 91.0 → 91.2 | 1232 |
| 20 | layout-independent MIX fusion | 91.2 → 92.8 (+1.6%) | 1225 |

Final A/B (order R4, R5, INT2, R5, R4, INT2): R4 75.05, INT2 77.2, R5 92.7 NOD. Panel R4 105.0 / 98.25 → R5 123.2 / 115.4. F6 prefill 4K 986 → 1222.

## R6: host gaps, verify tails, shortlist, 64K

Production args at 64K. Two reps in opposite order (raw: `raw/stages/r6-ab.log`).

| Metric | R5 rep1 / rep2 | R6 rep1 / rep2 | R6 + shortlist rep1 / rep2 | R6 vs R5 | R6 + SL vs R5 |
|---|---|---|---|---|---|
| panel greedy | 122.5 / 123.2 | 126.0 / 126.0 | 128.9 / 129.0 | +2.6% | +4.9% |
| panel T0.8 | 107.1 (one outlier) / 115.3 | 118.0 / 118.0 | 120.8 / 120.9 | +2.3% vs rep2 | +4.8% vs rep2 |
| NOD decode | 92.7 / 92.7 | 94.6 / 94.5 | 94.7 / 94.6 | +2.0% | +2.1% |
| NOD pp4k | 1220 / 1229 | 1227 / 1230 | 1228 / 1227 | | |
| F6 prefill 4K | 1213 / 1217 | 1213 / 1225 | 1225 / 1221 | +0.4% | +0.7% |

Steps: 01 shortlist validation fix (NOD 92.6 → 92.6), 02 host gap cuts (92.7 → 93.5, +1.0%), 03 verify tail kernels and controller pair fusion (93.4 → 94.7, +1.3%). All identical on every identity check.

## R7

<<R7>>

## Launch counts

| Build | Op launches per decode graph | Kernels per decode token | Source |
|---|---|---|---|
| R2 start (HIP) | 2,587 | n/a | profiler |
| R2 end, 6 experts | 1,868 | n/a | profiler |
| R3 | 1,668 | 1,963 | profiler, gdb trace |
| R4 | 1,084 | 1,272 | profiler, gdb trace |
| R5 | 859 | 910 | profiler, gdb trace |

Time model that closes within 1.5% on R4 and R5 (decode, verify and drafter graphs): token time = sum of kernel exec time + launches x 2.6 us. On R5 the launch gaps alone are 2.23 ms of a 10.6 ms decode token (21%).
