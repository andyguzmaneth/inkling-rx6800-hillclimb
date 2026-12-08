# Prefill: ubatch / batch sweep with power and VRAM

R6 build, production args with the drafter (64K, f16 KV, draft ubatch 128). Code-corpus prompts with exact token counts, cold (cache off). Control (ub 768, b 2048) at the start, middle and end. Board power sampled every 0.1 s during each request. Raw: `raw/prefill/p-prefill2-sweep.jsonl`.

| ub / b | 4K | 16K | 32K | 60K | vs control 4K / 16K / 32K / 60K | Peak VRAM MiB | Headroom MiB | Max load | Avg W | Peak W | Mean sclk MHz | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 768 / 2048 (control) | 1256 | 1136 | 999 | 813 | 1.000 | 15,973 | 395 | 2.04 | 147 | 162 | 1970 | production |
| 768 / 768 | 1252 | 1158 | 1021 | 824 | 0.996 / 1.020 / 1.022 / 1.013 | 15,941 | 427 | 2.41 | 147 | 163 | 1969 | lossy on long prompts |
| 768 / 1536 | 1246 | 1153 | 1017 | 821 | 0.992 / 1.015 / 1.018 / 1.009 | 15,967 | 401 | 2.10 | 146 | 163 | 1969 | not identity-tested |
| 1024 / 1024 | 1334 | 1190 | 1018 | 804 | 1.062 / 1.047 / 1.018 / 0.989 | 16,136 | 232 | 2.06 | 147 | 168 | 1977 | lossy on long prompts |
| 1024 / 2048 | 1316 | 1174 | 1007 | 791 | 1.047 / 1.034 / 1.007 / 0.973 | 16,158 | 210 | 2.26 | 145 | 163 | 1985 | headroom too low |
| 1536 / 2048, 1536 / 3072 | n/a | n/a | n/a | n/a | n/a | n/a | 12 | n/a | n/a | n/a | n/a | out of memory at load |
| 256 / 2048 | about -35% | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | reject |

Headroom rule: reject below 200 MiB.

## Identity

| Check | 768 / 768 | 1024 / 1024 |
|---|---|---|
| 4 short prompts, text and top-5 logprobs, drafter | identical | identical |
| 9-prompt logprob probe (122 to 363 tokens) | identical | identical |
| 30K code prompt, 128 greedy tokens, top-5 logprobs | **different from token 41** | **different from token 92** |
A repeat of the control (768 / 2048) against itself on the same 30K prompt was identical. So the long-prompt differences come from the setting, not from run-to-run noise.

The short-prompt checks cannot see a ubatch change: those prompts fit in one ubatch at any of these settings. Only the 30K prompt shows it. Raw: `raw/prefill/p-prefill2-ctl2.run`.

Verdict: production stays at 768 / 2048. The best candidate (1024 / 1024, +4.7 to +6.2% at 4K to 16K) is lossy on long prompts and has 232 MiB of headroom.

## Prefill ceiling and profile

See [`ceilings.md`](ceilings.md). Measured R6 prefill is 18 to 21% of the ISA-arithmetic ceiling at every length. At 32K: flash attention 36.5%, MoE 29.9%, dense 13.5%. Measured peaks (`raw/prefill/p-prefill2-peak.log`): int8 dot4 57.5 TOPS, packed fp16 15.15 TFLOPS (own kernel, half of the ISA arithmetic, not explained), hipBLAS f16 20 to 24.4 TFLOPS, hipBLAS int8 19.6 to 27.0 TOPS at the model shapes, MMQ on the MoE shapes 15 to 17 TOPS.

## Prefill history

| Build | pp4k tok/s (no drafter) |
|---|---|
| R0 Vulkan | 415 |
| R1b Vulkan, f16 KV | 566 |
| R1c HIP | 1007 |
| R3 (6 experts, ub 768) | 990 |
| R4 | 1054 |
| R5 | 1224 |
| R6 | 1227 |
