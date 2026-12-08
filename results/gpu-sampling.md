# Negative result: device-side top-k for sampling

The skill says "keep sampling on the GPU" (a CPU sampler cost about 3 ms per step on another stack). Here the host sampler was already cheap, and moving its top-k to the GPU lost.

## Host cost before the change (R6)

- The context copied the full logits of every output row to the host: 201,024 x 4 B = 0.8 MB per row, 3.2 MB per 4-row verify step.
- The host sampler already had a fast exact top-k (nth_element on 8,192 + AVX2 scan + partial sort, added in R6). Host accept time in the dominant step: **about 160 us** (161 / 160 us greedy, 165 / 125 us T0.8). Step period about 19.4 ms.

## The change (built, measured, not merged)

- Graph: after the logits, a top-64 node and a get_rows of the 64 values. No new input leaves, so the earlier buffer layout is unchanged.
- Kernel: stage 1, one block per 4,096 columns, bitonic sort of 64-bit keys in LDS, keep 64. Stage 2, one block per row merges the survivors. Order-preserving float keys, ties broken by lower column, NaN sorts first.
- Context: copies only 64 ids and values per row. Any reader of the full logits triggers a lazy full copy.
- Sampler: takes the top k+1 of the 64 candidates and applies the same rule as the host fast path. Exact by construction for greedy and for temperature sampling.

## Identity

Text and top-5 logprobs identical to R6 on every check (4 prompts with and without drafter, 9-prompt probe, shortlist on and off). A self-check mode compared 798 device results with the full row: 0 different, 2 refused (ties, full-row fallback). Seeded T0.8 chat panel: 23 of 24 prompt runs identical. One run differed on one prompt and the repeat with the same seed was identical. Not explained.

## Speed (production args, interleaved R6, a1, a1, R6)

Raw: `raw/gpu-sampling/g-samp-ab.log`.

| Run | Load start / end | Panel greedy | Panel T0.8 seed 42 | Panel T0.8 seed 1 | No-drafter decode at 64K |
|---|---|---|---|---|---|
| R6 rep1 | 1.96 / 2.85 | 129.82 | 128.90 | 131.21 | 95.0 |
| device top-k rep1 | 2.04 / 1.77 | 129.53 | 129.49 | 130.97 | 86.8 |
| device top-k rep2 | 2.02 / 1.89 | 129.52 | 128.69 | 130.99 | 86.8 |
| R6 rep2 | 2.13 / 2.08 | 129.82 | 128.95 | 131.22 | 95.0 |

Device top-k vs R6: panel **-0.14 to -0.23%**, no-drafter decode **-8.6%** (11.53 vs 10.53 ms per token). Two more runs of an opt-in variant were void (load 4.7 to 7.2) and are not used.

Step timeline (2 reps per build, opposite order):

| | R6 | device top-k |
|---|---|---|
| host accept, dominant step, greedy (us) | 161, 160 | 5, 6 |
| host accept, T0.8 (us) | 165, 125 | 10, 7 |
| step period median, greedy (us) | 19,384 / 19,381 | 19,454 / 19,509 |

Profile (graphs off): the top-64 kernel is **0.188 ms per verify graph** (the generic radix top-k: 0.070 ms). Dropping the 3.2 MB copy saved less than the kernel costs. Net: host -155 us, GPU about +260 us per step.

The -8.6% on no-drafter decode is larger than the kernel time explains. **The cause was not diagnosed.**

## What would be needed

A top-64 kernel under about 30 us for 1 to 4 rows of 201K columns, and the no-drafter regression explained first. Before moving sampling to the GPU, measure what the host sampler costs per step on your stack.
