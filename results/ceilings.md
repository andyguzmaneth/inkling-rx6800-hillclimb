# Ceilings

## Decode, no speculation (bandwidth)

Tensor sizes from the GGUF. 48 layer visits per token (layers 6 to 17 run 3 times).

| Component | GB per token |
|---|---|
| Routed experts: (12 x 0.573 + 36 x 0.409) x 5/128 | 0.84 |
| Other tensors (attention, router, norms, conv), read per visit: about 0.511 x 48/24 | about 1.0 (upper bound) |
| Output head | 0.26 |
| KV at 32K (4 global layers) | about 0.03 |
| **Total** | **about 2.1** |

These numbers are for 5 experts, the first config. 6 experts add about 0.17 GB.

At 512 GB/s (spec, not measured): about 240 tok/s. At about 80% of spec: about 190 tok/s.

- R0 (22.6 tok/s) ran at about 10 to 12% of this ceiling. The graph had 11,532 nodes and 194 CPU round trips per token.
- R1c at 2000 MHz (51.5 tok/s): 19.4 ms per token against a bandwidth floor of about 4 ms. Decode tok/s moved almost linearly with the shader clock, so the limit was dispatch, not bandwidth.
- R6 (94.6 tok/s): about 40 to 50% of the ceiling.

Per-kernel bandwidth at R5 (event-timed, graphs off): expert down mat-vec 378 GB/s (74% of spec), IQ2_S expert gate_up 310 GB/s (61%), output head about 460 GB/s.

## Decode with the drafter

Spec step model from the R3 profile: step time W = 29.8 ms = draft 3.46 ms + 12.45 ms fixed + 3.5 ms per verified row. tok/s = E[accepted + 1] / W. Acceptance by draft position: 0.66 / 0.45 / 0.29. n_max 3 was best at every build. On R5 the step was about 21.6 ms at a 123 tok/s panel.

## Prefill (compute)

7.37 GFLOP per token for the linear layers (64% in MoE), plus attention: 12,288 FLOP per (query, key) pair per layer visit, 8 global visits and 40 sliding-window visits.

Ceiling = int8 part at the int8 peak + attention at the packed fp16 peak + f32 GEMMs at the fp32 peak, ISA arithmetic at 2000 MHz.

| Prompt | Ceiling tok/s | Measured tok/s (R6) | Measured / ceiling |
|---|---|---|---|
| 4K | 6,646 | 1,210 to 1,264 | 18 to 19% |
| 16K | 5,825 | 1,104 to 1,115 | 19% |
| 32K | 5,047 | 919 to 1,015 | 18 to 20% |
| 60K | 4,096 | 770 to 850 | 19 to 21% |

At 32K the profile is: flash attention 36.5%, MoE 29.9%, dense 13.5%, f32 GEMMs 6.6%. Gap to the ceiling at measured peaks: attention 2.7x, MoE 3.8x, dense 3.1x. The int8 lever is already applied: all MoE and dense projections run the dp4a MMQ kernel. The MMQ kernel reaches 15 to 17 TOPS of a measured 57.5.

## TTFT and startup

See [`startup-ttft.md`](startup-ttft.md). Short-prompt TTFT (42 tokens, first request) is about 0.30 s. Warm start is about 2.9 s.
