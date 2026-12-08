# Changes, described in words

The fork is not published yet. This file describes each accepted change so the method can be reproduced. Every change has an environment switch that disables it. Unless marked otherwise, each was output-identical to its base on the identity checks in the README (greedy text, top-5 logprobs, 9-prompt probe, and from wave 4 a 30K prompt).

Gains are measured alone against the build before it, at 2000 MHz. "NOD" = no-drafter decode, "panel" = chat panel with the drafter.

## Backend and baseline (R1)

| Change | Gain |
|---|---|
| Vulkan: make the two halves of the fused gate_up contiguous before the activation. The Vulkan backend rejected SCALE on a strided view, so 96 sites per token ran on the CPU (194 graph splits). | 22.6 → 43.2 NOD |
| f16 KV instead of q8_0 (4 global-attention layers only) | +8% NOD, +37% prefill |
| HIP backend (ROCm 7.2.4) with HIP graphs. Needed 3 missing HIP type mappings in the vendor header. The fork's CUDA fusions for this model run on HIP unchanged. | +19% NOD, +76% prefill |
| DFlash2 drafter: cherry-pick of upstream PR #33073, load the drafter's embedding norm, crop drafter logits to the real vocab size | panel 55 → 78 tok/s at stock clock |

## R2: first fusions

| Change | Gain |
|---|---|
| Fused activation chain: 11 elementwise ops (cont, scale, tanh, sigmoid, mul) → 1 kernel | +3.7% NOD |
| Top-k MoE routing fusion extended to this model's eps normalization (sum, scale, divide), with the unfused reduction order kept | +3.4% NOD |
| One shared zero constant per graph instead of one per layer | +0.8% NOD |
| Fused rank-1 LoRA: 4 launches per layer visit (including a K=1 hipBLAS GEMM) → 1 | +3.3% NOD |
| Fused relative-bias table: pad, small GEMM, subtract → 1 kernel, only for 32 tokens or fewer (it slowed prefill otherwise) | +3.2% NOD |
| Reuse the q8_1 quantized copy of a mat-vec input across the 5 or 6 mat-vecs that read the same input | +4.1% NOD |
| Build the rollback slot order once per verify graph instead of in every conv state store | +5.5% panel |
| Fused conv-state snapshot store in verify graphs, with an alias-safe variant that loads all inputs before writing | +5.0% panel |

## R3

| Change | Gain |
|---|---|
| Build the attention projections adjacent in the graph, and run consecutive mat-vecs with the same input, type and K as one grouped launch with the same per-row code | +4.9% NOD (1,868 → 1,668 launches) |
| Fused dynamic K/V conv in verify graphs (needed an asm barrier to stop FMA contraction for bit-identity) | +2.8% panel |

## R4: wave 1, nine tracks

| Change | Gain alone |
|---|---|
| The attention prep chain of each layer visit in one launch (358 launches fewer per token) | +7.2% NOD, +4% panel |
| Loop controllers batched for q, k and v, gathers hoisted | +4.1% NOD, +2.3% panel |
| Norm and sigmoid kernels write the q8_1 input of the next mat-vec directly | +3.6% NOD, +2% panel |
| Small upstream fusion ports (MIX split, MIX + norm, prefill conv) | +1.3% NOD, +5.6% prefill |
| Host path: skip a sampler clone, stage and batch input uploads, in-place inputs | +1.25% NOD, +1.7% panel |
| Sigmoid gate inside the flash-attention combine kernel | +1.2% NOD |
| Faster IQ2_S dot product, 6 rows per block in the multi-token MoE kernel | +0.8% NOD, +7.5% panel |
| Drafter graph diet: fused conv, grouped q/k/v (drafter launches 301 → 151) | +2.4% panel |
| Serving options (busy-slot speculation limit, prefill chunking while others decode), off by default | multi-client only |

## R5: waves 2A, 2B, 2C

| Change | Gain |
|---|---|
| IQ4_NL and Q8_0 mat-vec at 1 token: batched loads, DPP warp sum | +2.4% NOD |
| Prefill: MoE MMQ column skip, tile width 64, IQ2_S sign trick, relative-bias table in one tiled launch | +16% prefill |
| IQ2_S expert kernel, new formulation | +3.3% NOD |
| Controller kernels at 4 tokens | +0.9% NOD |
| Conv fusions at the production prefill and verify shapes | +6% drafter-config prefill |
| Relative-bias table at decode | +2.0% NOD |
| q8_1 epilogues: every remaining producer writes the q8_1 input, 139 → 1 quantize launch per token | +5.7% NOD |
| Tail fusions: LoRA + conv, MoE weight + conv | +5.4% NOD |
| Embedding and verify prologue glue | +0.2% NOD |
| Layout-independent MIX fusion (the fuse decision no longer depends on allocator aliasing) | +1.6% NOD. Changes logprobs on 2 of 9 probe prompts against R4 (max 0.067), so R5 became the new identity baseline after gates |

## R6

| Change | Gain |
|---|---|
| Draft head shortlist file validation (fail closed, keep the full head) | 0, fixes a crash on a bad list |
| Host gaps: queue the drafter injection before the target sync, skip empty syncs, exact fast top-k on the host | +1.0% NOD, +1.7% panel |
| Verify-only tail kernels that issue all loads first; fused controller pairs | +1.3% NOD |
| Draft head shortlist, 45K rows (env var) | +2.3% panel greedy, +2.4% T0.8 |
| `-c 65536 --spec-draft-n-ubatch 128` (no code change) | context 32K → 64K at equal speed |

## R7

<<R7>>

## Built, measured, not merged

| Change | Result |
|---|---|
| Persistent megakernel prototype with in-kernel barriers | works, +12 to 22% on realistic chains, dropped for targeted fusions |
| 29 ROCm / HIP runtime env knobs | none helps |
| More mat-vec warps or rows per block on RDNA2 | -3 to -13% |
| MoE expert dedup across verify tokens | -40% |
| Requantized experts (Q2_K on loop gate_up) | +4% decode, -13% prefill, worse HumanEval |
| Faster graph re-capture every 256 tokens | 0 (the stall was 6 to 8 ms, not 54) |
| Device-side top-k sampling | -0.2% panel, -8.6% NOD, see [`gpu-sampling.md`](gpu-sampling.md) |
| Flash attention reading q8_0 KV directly | +7.2% / +14.2% at 60K, -3% at 2K, lossy, not gated yet, see [`kv-q8-fa.md`](kv-q8-fa.md) |
