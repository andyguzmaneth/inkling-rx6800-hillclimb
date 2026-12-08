# Board power

Board power cap: **186 W** (the driver's minimum cap; the default is 203 W). Shader clock capped at 2000 MHz. Both limits are there because the power supply tripped at stock clock under sustained load (a stress run tripped after about 450 s at stock; the same stress survived 2,034 s at the 2000 MHz cap).

## Passive logger

A logger read the board's average power every 0.1 s and wrote one line per second: average W, max W, sclk, VRAM. Raw: `raw/power/board-power-1hz-20261208.csv` (17:28 to 22:46 UTC, 19,039 seconds of samples).

| Measure | Value |
|---|---|
| seconds with GPU busy (avg > 60 W) | 9,460 |
| busy average W, median / mean | 144.7 / 143.4 |
| highest 1 s average | 162 W |
| highest instantaneous sample | 168 W |
| idle, median | 7.6 W |
| max sclk seen | 2000 MHz |

No sample reached the 186 W cap. The workload stays power-bound below the cap and clock-bound at the 2000 MHz limit.

## Per job

Each speed job in the prefill sweep logged average and peak W: averages 145 to 147 W, peaks 162 to 168 W, mean sclk 1969 to 1985 MHz (see [`prefill-sweep.md`](prefill-sweep.md)).

Energy, llamaperf-style bench on R6 production (raw `raw/power/lp-bench-r6.log`):

| Run | Avg W | Max W | Energy |
|---|---|---|---|
| short repeated prompt, 128 tokens generated | 141 | 155 | 0.345 Wh per 1K generated tokens |
| 4K prompt, prefill only | 147 | 160 | 0.033 Wh per 1K prompt tokens |
| 60K prompt, prefill + 128 tokens | 144 | 160 | 0.051 Wh per 1K prompt tokens |
