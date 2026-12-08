# inkling-rx6800-hillclimb

Raw data and per-stage results of a speed hill-climb of **Inkling 2 Mini** on **one AMD Radeon RX 6800 (16 GB, gfx1030, RDNA2)** with a llama.cpp fork on the HIP backend.

The run followed the [inference-optimisation skill](https://github.com/sybil-solutions/inference-optimisation-skill): ceilings first, one change per experiment, interleaved controls, medians, identity checks, gates before any change went to production.

The llama.cpp fork code is not public. **Fork not published yet.** Each change is described in words in [`results/changes.md`](results/changes.md).

## Rig

| Item | Value |
|---|---|
| GPU | AMD Radeon RX 6800, Navi 21, gfx1030 (RDNA2), 16 GB GDDR6 (16,368 MiB usable), 512 GB/s spec, 128 MB Infinity Cache |
| GPU limits | Board power cap 186 W (the driver minimum). Shader clock (sclk) capped at **2000 MHz** for power-supply reasons (stock boost is 2344 MHz). Every number from round 2 on is at the 2000 MHz cap. |
| Host | Linux VM with the GPU passed through, 16 vCPUs (Ryzen 9 9900X host), 20 GB RAM |
| Driver / runtime | amdgpu kernel driver, ROCm 7.2.4 (HIP), `-DGGML_HIP=ON -DAMDGPU_TARGETS=gfx1030 -DGGML_HIP_NO_VMM=ON` |
| Baseline engine | the same fork on the Vulkan backend (RADV) |

Measured peaks on this card at the 2000 MHz cap (`raw/prefill/p-prefill2-peak.log`): int8 dot4 57.5 TOPS, packed fp16 15.15 TFLOPS (own kernel), hipBLAS f16 20 to 24.4 TFLOPS, hipBLAS int8 19.6 to 27.0 TOPS. Memory bandwidth was **not** measured with a copy test. The ceilings use the 512 GB/s spec value. The best measured kernels read at 378 GB/s (expert down mat-vec) and about 460 GB/s (output head).

## Model

| Item | Value |
|---|---|
| Model | Inkling 2 Mini, looped MoE: 24 physical layers, layers 6 to 17 run 3 times (48 layer visits per token), 128 experts, **6 active** (override, native 8), 4 global-attention layers (5, 11, 17, 23), the rest sliding-window 1024, vocab 200K |
| Quant | 13 GB GGUF: experts IQ4_NL (9.17 GB) plus IQ2_S gate_up on the 12 loop layers (2.61 GB), dense tensors IQ4_NL / Q8_0, output head IQ4_NL (0.26 GB) |
| Adapter | rank-1 attention LoRA at scale 2 |
| Drafter | DFlash2 drafter (`incoai/Inkling-2-Mini-DFlash2`), converted to Q8_0 (538 MB), `--spec-draft-n-max 3` |
| Production args (R6) | `-np 1 -fa on -ub 768 -b 2048 -c 65536 -ctk f16 -ctv f16 -ngl 99 --spec-type draft-dflash2 --spec-draft-n-max 3 --spec-draft-n-ubatch 128` plus a 45K-row draft head shortlist (env var) |

Why 6 experts: tool-call accuracy was the deciding gate (4 experts 10/20, 5: 12/20, 6: 16/20, 8: 16/20). 6 experts cost about 3% decode against 5.

## Headline

All rows at sclk 2000 MHz unless marked. "No drafter" = single-stream greedy decode, median of 3 x 256 tokens on a short prompt. "Panel" = mean over a fixed 6-prompt chat panel (400 tokens each) with the DFlash2 drafter, greedy and T0.8. `pp4k` = 4K-token cold prefill.

| Stage | What changed | Experts | No drafter tok/s | Panel greedy / T0.8 tok/s | pp4k tok/s |
|---|---|---|---|---|---|
| **R0** | Vulkan baseline, stock clock | 5 | **22.6** | n/a | 415 |
| R1a | Vulkan: make the strided SCALE input contiguous (194 graph splits to 2) | 5 | 43.2 | n/a | 423 |
| R1b | Vulkan: f16 KV instead of q8_0 | 5 | 46.7 | n/a | 566 |
| R1c | HIP backend, HIP graphs, stock clock | 5 | 55.6 | 77.7 / 69.4 (stock clock) | 1007 |
| R1d | Same, clock capped at 2000 MHz | 5 | 51.5 | 70.9 / 65.2 | about 1040 |
| R2 | 8 fusions and 2 graph-sharing changes, all output-identical | 5 | 61.5 | 86.6 / 80.0 | about 1080 |
| R2 e6 | 6 experts (quality decision) | 6 | 59.7 | 81.5 / 76.3 | about 990 |
| R3 | grouped mat-vec for projections, verify-graph conv fusion | 6 | 62.6 | 85.9 / 80.6 | 990 |
| R4 | 9 merged tracks (fusions, MoE kernel, host path, drafter graph) | 6 | 74.8 | 105.0 / 98.5 | 1054 |
| R5 | quant kernels, prefill kernels, 8 more fusions | 6 | 92.7 | 123.2 / 115.4 | 1224 |
| **R6** | host gap cuts, verify tail kernels, draft head shortlist, 64K context | 6 | **94.6** | **129.0 / 120.9** | 1227 |
| **R7** | second pass on the IQ2_S MoE mat-vec, sliding-window flash-attention launch changes (both output-identical) | 6 | **97.2** | **135.4 / 135.0** (1) | 1233 |

(1) R7 panel runs used probabilistic draft acceptance at T0.8. R6 on the same args, same session: 129.8 / 128.9. Greedy numbers are comparable across rows.

R0 to R6: no-drafter decode **22.6 → 94.6 tok/s (4.2x)** with the clock lowered by 15%, context 32K → 64K, quality gates unchanged. Of that, 51.5 → 94.6 (1.84x) is at the fixed 2000 MHz cap, mostly from fewer kernel launches.

The physical decode ceiling without speculation is about 190 to 240 tok/s (about 2.1 GB read per token at 512 GB/s, see [`results/ceilings.md`](results/ceilings.md)). R0 ran at about 10 to 12% of it. R6 runs at about 40 to 50%.

Per-stage detail: [`results/stages.md`](results/stages.md). Gates: [`results/gates.md`](results/gates.md).

## Method

- **Interleaved controls.** Control, candidate, control (A/B/A or A/B/A/B). A candidate is accepted only if it beats both neighbours and regresses nothing by more than about 1% (noise here was about 1%, much lower than the skill's 5 to 10%, because the GPU was clock-capped and serialized).
- **Medians.** Decode = median of 3 greedy 256-token runs (screen). Chat panel = 6 fixed prompts x 400 tokens, greedy and T0.8 with a fixed seed, reported as the mean of the 6 prompts.
- **Identity checks** for every change claimed lossless, as separate facts:
  1. greedy text of 4 short prompts x 200 tokens, with and without the drafter;
  2. top-5 logprobs of every generated token on the same prompts;
  3. a 9-prompt logprob probe through the chat endpoint (prompts of 122 to 363 tokens);
  4. from wave 4 on, a 30K-token code prompt and a 30K wiki prompt (128 greedy tokens, top-5 logprobs), because prompts shorter than one ubatch cannot show changes to the ubatch split.
- **Serialized GPU queue.** Every GPU job went through one `flock` wrapper that also checked the clock cap. One job at a time. Frozen binary copies only (never a build directory that might be rebuilt during a job).
- **Host-load guard.** From wave 5 the queue logged the load average at start and end of each job. A speed job with load >= 4 is void and was rerun.
- **sclk capped at 2000 MHz** for every number from round 2 on. Decode scaled almost linearly with clock (2344: 55.4, 2000: 51.5, 1700: 47.7, 1500: 44.5 tok/s), which is how we knew decode was dispatch bound, not bandwidth bound.
- **Gates** before every production switch: tool calls (20), Spanish (20), needle at 30K (4), refusals (40), GSM (40), MATH (30), HumanEval (41). Then one 45 to 60 minute soak with mixed long and short requests.

## Results files

| File | Content |
|---|---|
| [`results/stages.md`](results/stages.md) | Per-stage A/B tables, launch counts per token |
| [`results/changes.md`](results/changes.md) | Every accepted change described in words, with its measured gain and disable switch |
| [`results/gates.md`](results/gates.md) | Quality gates per stage, soaks |
| [`results/ceilings.md`](results/ceilings.md) | Decode and prefill ceilings |
| [`results/depth-profile.md`](results/depth-profile.md) | Per-op decode profile at 2K / 30K / 60K context |
| [`results/kv-q8-fa.md`](results/kv-q8-fa.md) | q8_0 KV: why it was slow, and a flash-attention kernel that reads q8_0 directly |
| [`results/gpu-sampling.md`](results/gpu-sampling.md) | Negative result: device-side top-k sampling |
| [`results/speculative.md`](results/speculative.md) | Drafter: draft length, draft ubatch, draft head shortlist, probabilistic acceptance |
| [`results/prefill-sweep.md`](results/prefill-sweep.md) | ubatch / batch sweep with power and VRAM, prefill ceiling |
| [`results/startup-ttft.md`](results/startup-ttft.md) | Cold and warm start, TTFT |
| [`results/power.md`](results/power.md) | Board power per job |
| [`results/methodology-traps.md`](results/methodology-traps.md) | Measurement traps we hit |
| [`raw/`](raw/) | Selected raw logs that back the numbers, see [`raw/README.md`](raw/README.md) |

## What is not here

- The fork source. It is not published yet.
- Bandwidth measured with a copy test. The ceilings use the spec value.
- Concurrent (cN) numbers for the final build. Multi-slot serving was measured on R3 and R4 builds only (np 4: 138 to 141 tok/s aggregate at 4 clients, about 37 per stream, with drafting off while more than one slot is busy).

## License

MIT, see [`LICENSE`](LICENSE).
