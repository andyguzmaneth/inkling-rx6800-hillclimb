# Measurement traps we hit

Each one changed or voided a conclusion during the run.

## 1. Host load voids GPU speed runs

The server is partly host-bound (sampling, graph launch, drafter glue). An unrelated CPU job (11 to 12 cores busy, load average 15 to 18 on 16 vCPUs, host RAM under pressure) ran during one night of experiments.

| Measurement during that job | Value | Quiet reference |
|---|---|---|
| R6 chat panel greedy / T0.8 (production args) | 109.5 / 116.7 | 129.8 / 128.9 |
| R6 no-drafter decode median | 83.5 | 95.0 |
| same binary between two reps (F6 at 16K) | 139.8 vs 87.3 | within 1% |
| same binary between two reps (no drafter at 8K) | 76.9 vs 39.7 | within 1% |

Every A/B of that batch was voided. Raw for the voided batch: `raw/methodology/k-iq2s2-ab6.log` (per-prompt numbers jump, for example prose 61.0 vs 92 in a quiet run). From then on the GPU queue logged the load average at the start and end of each job, and a speed job with load >= 4 was void and rerun. Raw: `raw/methodology/gpu-queue-excerpt-20261208.log` (lines with `load=`), `raw/gpu-sampling/g-samp-ab.log` (two runs voided at load 4.7 to 7.2 by our own parallel builds).

## 2. Identity checks need a prompt longer than one ubatch

Our first identity checks used 4 short prompts (200 greedy tokens) and a 9-prompt logprob probe (122 to 363 tokens). All of those fit in one ubatch (768). So they cannot detect a change that depends on the ubatch split.

`-ub 768 -b 768` and `-ub 1024 -b 1024` passed every short check (text, top-5 logprobs, 9-prompt probe). On a 30K code prompt (128 greedy tokens, top-5 logprobs) both differed from the control (first token difference at 41 and 92). The control against itself on the same prompt was identical. Raw: `raw/prefill/p-prefill2-ctl2.run`.

From wave 4 on, every identity check also ran a 30K code prompt and a 30K wiki prompt.

## 3. A tracer inflated a host-side estimate about 7x

A host timeline taken with bpftrace uprobes on the HIP runtime showed a 40 to 54 ms stall every 256 tokens (graph re-capture when the padded KV length grows). The estimate was +2.2% panel from fixing it.

Measured without a tracer (client-side stream timestamps and in-process timers): **6 to 8 ms** per event. Upper bound of any fix: 0.4% panel, below noise. The fix was built and gave 0. The likely cause: the re-capture issues about 1,100 launches, and each probe hit costs microseconds. Raw: `raw/methodology/g-rebuild-j3.log`, `raw/methodology/g-rebuild-gaps.log` (per-event excess in ms), `raw/methodology/g-rebuild-j4.log` (identity and speed of the attempted fix).

Use in-process timestamps (or none) to size host gaps. Use the tracer only for counts and order.

## 4. Repetitive benchmark prompts inflate speculative decode

Same R6 server, same args, greedy:

| Prompt | Decode tok/s |
|---|---|
| one sentence repeated 48 times (577 tokens), 128 generated, median of 3 | **186.8** |
| 6-prompt chat panel, 400 tokens each, mean | 129.8 |
| 60K tokens of real source code, 128 generated | 100.7 (also slower from depth) |

The drafter predicts a repeated sentence almost perfectly. A number from such a prompt is not comparable with a chat or code number. Raw: `raw/power/lp-bench-r6.log`, `raw/gpu-sampling/g-samp-ab.log`.

## 5. Job cutoffs must be absolute timestamps

A night driver had a rule "do not start a job after 11:30". It compared the time of day only. Started at 19:26, it skipped every step (19:26 is "after 11:30"). Fixed to the absolute timestamp 2026-12-09 11:30 UTC and restarted.

## 6. Log board power per job

Each speed job in the later waves logged average and peak board power and mean sclk. This showed the clock cap held (mean sclk 1969 to 1985 MHz) and that no job reached the 186 W cap (peaks 160 to 168 W). See [`power.md`](power.md).

## 7. Other traps from earlier rounds

- **Frozen binaries only.** A rebuild during a GPU job swaps the libraries under a running server. Every measured build was a copied bin directory.
- **Decode and verify graphs differ.** Fusions that matched in the 1-token decode graph silently failed to match in the 4-token verify graph (rollback snapshots change the node pattern). Profile both.
- **Bit-identity on HIP.** `__fmul_rn` / `__fadd_rn` and `#pragma clang fp contract(off)` did not stop `a*b+c` from becoming an FMA on gfx1030. An empty asm barrier on the product did.
- **CUDA byte intrinsics on HIP** (`__vcmpne4`, `__vsub4`) are software emulations. Plain integer math was faster.
- **Text identity is weaker than logit identity.** Identical greedy text on short prompts hid logprob differences on longer prompts (see [`gates.md`](gates.md)).
