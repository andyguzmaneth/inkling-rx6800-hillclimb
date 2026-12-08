# Startup and TTFT

R6 production args (64K, drafter, 13 GB GGUF plus 0.5 GB drafter). Start = process start to `/health` ok. Cold = page cache of the model, drafter and LoRA files dropped first (`posix_fadvise(DONTNEED)`, residency checked < 5%). Raw: `raw/startup/x-startup-*.json`.

| Run | Start to health ok | Disk read | Note |
|---|---|---|---|
| cold, mmap (default) | **8.08 s** | 12,970 MiB | host load 0.08 |
| cold, `-lm none` (no mmap) | 6.35 s | 12,969 MiB | -21% cold |
| warm, mmap | **2.92 s / 2.91 s** | 0 | page cache hit |
| warm, `-lm none` | 2.83 s | 0 | |
| warm, `--no-warmup` | 2.84 s | 0 | no gain |

Warm start phases: target context ready 1.38 s, drafter loaded 1.48 s, slots ready 2.79 s.

## Under memory pressure

Same service, same args, started while an unrelated CPU job was running (host load 15 to 17, host RAM about 19 of 20 GB in use, swap in use): **84 s** from service start to listening (service journal: start 05:26:43, listening 05:28:07, raw `raw/startup/service-start-times.txt`). The model's page cache had been evicted by memory pressure. A start right after a host reboot took 11.6 s.

Some earlier test servers in the same conditions did not reach health within a 180 s wait.

## TTFT (warm server)

| Request | Prompt tokens | TTFT |
|---|---|---|
| first short request | 42 | about 0.30 s (302 ms prompt) |
| same prefix again | 4 new, 38 cached | 26 ms |
| agent-style turn 1 | 277 | 0.37 s prompt, then 32 tokens in 0.22 s |
| agent-style turn 2 | 19 new, 273 cached | 0.18 s |

Prefix cache in real use (7 days of the service journal): 85% of prompt tokens were cache hits (token-weighted), median 96% per request. Prefill was still 39% of busy time.
