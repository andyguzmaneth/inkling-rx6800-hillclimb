# Speculative decoding with the DFlash2 drafter

Drafter: `incoai/Inkling-2-Mini-DFlash2`, converted to Q8_0 (538 MB). The fork first needed upstream llama.cpp PR #33073 (embedding norm in the drafter). Without the embedding norm, acceptance was exactly 0%.

## Draft length (HIP, stock clock, 6-prompt chat panel, 400 tokens, control 55.3 to 55.4 no drafter)

| n_max | Panel greedy | Panel T0.8 | Note |
|---|---|---|---|
| 2 | 71.6 | 67.1 | never below control |
| **3** | **77.7** | **69.4** | never below control on any prompt |
| 4 | 74.7 | 69.8 | prose and Spanish drop to 46 to 50 |
| 5 | 77.0 | 71.3 | code 106, prose 48 |
| 7 | 75.4 | 70.2 | prose 48 |

n_max 3 stayed best when re-swept at R2, R3 and R4 (R4: n 4 / 5 / 6 gave 85.9 / 83.7 / 84.9 against 105.0). Confidence cutoffs (p-min), tree verify, block reuse, ngram speculation and other drafter quants all lost.

## Draft ubatch: 1 GB of VRAM for nothing

The drafter has an encoder, so the context reserves logits for min(ubatch, 2048) rows: 2 x 201,024 x 4 B = 1.53 MiB per row. With the target's ubatch of 768, the **drafter compute buffer was 1,213 MiB**. Measured: 1,213 / 404 / 202 / 101 MiB at drafter ubatch 768 / 256 / 128 / 64.

`--spec-draft-n-ubatch 128` (an existing option): **-1,011 MiB compute buffer**. Identity: text and logprobs identical, 9-prompt probe identical. Speed: prefill at 4K / 12K / 30K / 60K and decode equal within 0.5%. Panel on R5, A/B/A/B: 122.1 / 123.0 / 123.0 / 123.2 greedy (32K ctl, 64K + du128, ctl, 64K + du128). This freed the room that took context from 32K to 64K with f16 KV.

## Draft head shortlist

The drafter projects onto the target's output head (201,024 rows, IQ4_NL). The shortlist copies 45,000 rows once (55.6 MiB) and maps candidate ids back with a small table. The target still verifies against the full vocabulary, so target output cannot change. Text identical, logprobs identical (one probe prompt shows the known draft-dependent drift class from R4).

| Measurement | Result |
|---|---|
| draft time per step | -0.58 to -0.64 ms (drafter graph 3.53 ms, of which the head was 0.674 ms) |
| draft acceptance E | -0.5% |
| panel, R4 base, A/B/A | +2.1% greedy, +2.4% T0.8 |
| panel, R6 vs R6 + shortlist, 2 reps opposite order | +2.3% greedy, +2.4% T0.8 (126.0 → 128.95, 118.0 → 120.85) |
| first sweep, token-weighted, over the drafter-graph changes alone | +1.5% |
| VRAM at 64K | -118 MiB (the draft logits buffer is 45K wide instead of 201K) |

The gain is small because the draft head was small against the step: 0.67 ms of a drafter graph inside a step of about 20 to 24 ms. A first version loaded padding ids from a bad list and crashed. The loader now validates the file and falls back to the full head.

## Drafter graph diet

Fusing the drafter's conv chain and grouping its q/k/v projections: drafter launches 301 → 151, draft time 3.52 → 3.02 ms, panel +2.4% greedy, +1.8% T0.8. Drafts identical, target output identical.

## Probabilistic draft acceptance (`--spec-draft-sampling probabilistic`)

| Measurement | Result |
|---|---|
| panel T0.8, R4, A/B/A | 98.3 → 105.3 (+7.1% panel mean, E +7.3%, step time unchanged) |
| panel T0.8, R5, D/P/D/P/D | 115.3 / 123.3 / 115.3 / 123.5 / 115.2 (+7.0%) |
| greedy | unchanged (-0.2%, noise) |
| T0.3 | +1.4% E, -2.5% panel mean (inside trajectory noise) |

**This changes the sampled text at T > 0.** In theory it keeps the target distribution (standard speculative sampling), but that was checked by code reading only. A pre-registered 3-seed gate rule failed on GSM by 0.33 problems (see [`gates.md`](gates.md)). It was not on in the R5 or R6 gates. The operator enabled it later in production as a separate decision.

## Other drafters

No drafter beat the incoai DFlash2 drafter on short context. A fine-tuned variant gave +7 to +11% acceptance on 4K to 16K code prompts, but only with a different global rope base, and it cost 1 to 3% on short chat. Not shipped.
