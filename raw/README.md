# Raw logs

Selected raw logs that back the numbers in `results/`. Home paths are replaced with `~`. Times are UTC. Labels inside the logs are the internal track names of the run.

| Folder / file | Backs | Notes |
|---|---|---|
| `stages/screens.log` | every no-drafter decode and pp4k number in `results/stages.md` | one line per screen: 3 decode runs, median, pp4k, VRAM. First lines: `ctl-a` (R0, 22.6), `cont-a`, `hip-a` |
| `stages/panel.log` | every chat panel number | one line per panel and temperature, per-prompt tok/s and acceptance |
| `stages/r6-ab.log` | R5 vs R6 vs R6 + shortlist A/B | production 64K args, two reps in opposite order |
| `gates/gates-*.txt` | `results/gates.md` | one file per gate run |
| `soak/` | soaks in `results/gates.md` | `stress-*.txt` round logs, R6 soak run summary and memory samples |
| `kv-q8/q-kvq8-j1-run.log` | f16 per-op profile at 2K / 30K / 60K (`results/depth-profile.md`) | per request: kernels per graph, per-class and per-op ms |
| `kv-q8/q-kvq8-j2-run.log` | q8_0 kernel correctness (test-backend-ops) and 30K logprob probes | |
| `kv-q8/q-kvq8-j3-run.log`, `-j4-run.log` | per-op profile, q8_0 new kernel and old path | |
| `kv-q8/q-kvq8-j5a-run.log`, `-j5b-run.log` | end-to-end A/B f16 vs q8_0 new kernel, no drafter and drafter | one sample per cell |
| `kv-q8/q-kvq8-j6-run.log` | 128K sizing | |
| `kv-q8/q-kvq8-prof.jsonl` | request-level rows of the profile jobs | `prompt_n` counts only uncached tokens; depth = previous fill + `prompt_n` |
| `kv-q8/c-ctx-*.{log,jsonl}` | q8_0 global KV on the old path (-16% / -24%), 64K sizing | |
| `gpu-sampling/g-samp-ab.log` | device top-k A/B (`results/gpu-sampling.md`) | includes the two runs voided by load |
| `speculative/s-prob-gate-*.txt` | 3-seed gate for probabilistic acceptance | D = default, P = flag, digit = seed |
| `prefill/p-prefill2-sweep.jsonl` | ubatch / batch sweep with power and VRAM | one row per prompt size per config |
| `prefill/p-prefill2-ctl2.run` | control vs control identity on the 30K prompt | |
| `prefill/p-prefill2-peak.log` | measured compute peaks | ignore the "implied clock" lines (they use the WGP count, wrong by 2x) |
| `startup/x-startup-*.json` | cold and warm start, TTFT | each file ends with a timeline sampled about every 0.1 s (first column = seconds since start, second = VRAM MiB) |
| `startup/service-start-times.txt` | the 84 s start under memory pressure | extracted from the service journal |
| `power/board-power-1hz-20261208.csv` | `results/power.md` | 1 line per second: avg W, max W, sclk, VRAM |
| `power/lp-bench-r6.log` | repeated-prompt decode (186.8 tok/s) and energy | |
| `methodology/g-rebuild-*.log` | the 6 to 8 ms rebuild stall measured without a tracer | |
| `methodology/k-iq2s2-ab6.log` | a batch voided by host load | |
| `methodology/gpu-queue-excerpt-20261208.log` | queue log with load average at job start and end | |

R7 raw logs: <<R7>>
