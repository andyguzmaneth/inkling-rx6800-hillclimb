# Quality gates and soaks

Gates run on the drafter config (F6) of each build, at 2000 MHz. Raw: `raw/gates/gates-*.txt`.

| Gate | R3 (32K) | R4 (32K) | R5 (32K) | R6 + shortlist (64K) | R7 |
|---|---|---|---|---|---|
| tool calls, greedy, 20 | 16/20 | 16/20 | 16/20 | 16/20 | <<R7>> |
| Spanish, 20 | 20/20 | 20/20 | 20/20 | 20/20 | <<R7>> |
| needle at 30K (30,040 tokens), 4 cases | 4/4 | 4/4 | 4/4 | 4/4 | <<R7>> |
| refusals, 40 (lower is better) | 0/40 | 0/40 | 0/40 | 0/40 | <<R7>> |
| GSM, T0.6 seed 1, 40 | 39/40 | 39/40 | 39/40 | 39/40 | <<R7>> |
| MATH, T0.6 seed 1, 30 | 29/30 | 29/30 | 29/30 | 29/30 | <<R7>> |
| HumanEval, T0.6 seed 1, 41 | 41/41 | 41/41 | 41/41 | 41/41 | <<R7>> |
| server errors | 0 | 0 | 0 | 0 | <<R7>> |
| needle prefill / decode tok/s | 828 / 77.4 | n/a | n/a | 975.6 / 99.2 | <<R7>> |

The same 4 tool-call prompts fail in every build, with the same reasons.

R4 is not logit-identical to R3 on prompts of about 250 tokens and more. Greedy logprobs differ by up to 0.07 on 2 of 9 probe prompts, and seeded T0.6 sampling gives other text on 10 of 41 HumanEval problems. Gate scores are equal. The cause is proven: one change moved the graph allocator layout, which changed which chains the fusion matcher could fuse. With all fusions disabled on both builds, R3 and R4 give identical logprobs. R3 against its own unfused graph differs by 0.09 to 0.25. From R5 on the identity baseline is R5. R6 output equals R5 output on every identity check.

## Probabilistic draft acceptance, multi-seed gate (R5)

Rule written before any result: enable only if each set's mean with the flag is within the default's seed spread.

| Set | Default seeds 1/2/3 | Mean | Flag seeds 1/2/3 | Mean | Threshold | Result |
|---|---|---|---|---|---|---|
| GSM40 | 39 / 39 / 40 | 39.33 | 38 / 39 / 37 | 38.00 | 38.33 | fail by 0.33 |
| MATH30 | 29 / 29 / 30 | 29.33 | 30 / 30 / 28 | 29.33 | 28.33 | pass |
| HE41 | 41 / 39 / 41 | 40.33 | 40 / 40 / 39 | 39.67 | 38.33 | pass |

Raw: `raw/speculative/s-prob-gate-*.txt`. By the rule, the flag was not enabled in R5 or R6 gates. The operator enabled it in production later, as a separate decision.

## Soaks

| Build | Duration | Traffic | Result | Raw |
|---|---|---|---|---|
| R2 at 2000 MHz | 2,034 s | same stress as a run that tripped the power supply at stock clock after about 450 s | survived, board power max 155 W | `raw/soak/stress-sclk2000.txt` |
| R3 | 3,764 s | 9 rounds | survived | `raw/soak/stress-soak-r3.txt` |
| R4 | 3,701 s | 10 rounds | survived | `raw/soak/stress-r4.txt` |
| R5 | 3,883 s | 13 rounds | survived | `raw/soak/stress-r5.txt` |
| R5 at 64K | 1,953 s | 44 requests, 2K to 65K prompts, cancels, 5 over-range | pass, VRAM peak 16,121 of 16,368 MiB | n/a |
| R6 + shortlist, 64K | 53 min | 64 requests 200, 8 over-range 400 | pass, 0 errors, VRAM peak 16,021 MiB | `raw/soak/r6-soak-*` |
| R7 | <<R7>> | <<R7>> | <<R7>> | <<R7>> |
