# Performance tuning

Two knobs that govern how the conversion engine uses host resources: how many jobs run in parallel and how aggressively each job uses memory.

## Why it matters

The defaults are conservative — they're tuned for a small VPS running everything in one container alongside a couple of background tasks. If your host has more CPU + RAM than that, you're leaving throughput on the floor. If you're on a tight host, the defaults already protect you.

You change these in **Server settings → Performance**.

<!-- SCREENSHOT: /admin/server with Performance section expanded. -->

## Max concurrent conversions

How many conversion jobs the worker pool runs at once. Default **3**, range **1–16**.

| Value | When to pick it |
|---|---|
| **1** | Single-CPU host, sequential processing only. Worst-case minimum hardware load. |
| **3** *(default)* | A typical 2–4 CPU VPS. Leaves room for FastAPI request handling + cleanup task without contention. |
| **6–8** | 8 CPU host where the workload is mostly I/O-bound (audio/video transcoding waiting on FFmpeg). |
| **12–16** | Burst-capable host where conversion latency matters more than steady-state CPU use. Risk: spinning up 16 ffmpeg processes can OOM a small container even if "available CPU" looks fine. |

The setting **applies on restart**. The underlying `ThreadPoolExecutor` isn't resizable while running (stdlib limitation), so saving a new value here changes the row but the live pool stays at its boot-time size. The UI labels this explicitly.

## Streaming safety divisor

Divides available RAM to compute the in-memory budget per conversion. Default **4** (75% headroom), range **2–8**.

The engine looks at this when deciding whether a given file is small enough to load fully into memory or whether it has to fall back to the streaming code path:

```
in_memory_budget = available_ram / safety_divisor
threshold(format) = in_memory_budget / format_multiplier
```

The format multiplier is per-category (image=8×, pdf=4×, office_zip=3×, video/audio=1×, …) and reflects how much working memory a whole-file conversion of that format typically needs.

| Divisor | Effect | Pick when |
|---|---|---|
| **2** | Aggressive — engine uses up to half of available RAM in-memory before streaming. Faster on big files. | Dedicated host with lots of RAM and no neighbours competing for it. |
| **3** | Balanced — ~33% RAM used in-memory. | Modest VPS where you want throughput but also want headroom for FastAPI + the cleanup sweep. |
| **4** *(default)* | Conservative — 25% RAM in-memory. Plenty of headroom. | The default for a reason — works on every host shape. |
| **5–8** | Very conservative — streaming kicks in early. Slower on large files but kindest to memory. | Tiny / very contended host. Containers with low memory limits. Mixed workloads where another process might spike. |

This setting **takes effect on the next conversion** — no restart needed. The web layer pushes the new value into the engine's runtime override on every settings PATCH.

## What "streaming" vs "in-memory" actually means

Neither path rejects a job. The difference is:

- **In-memory path** — engine reads the whole input into RAM, processes it, writes the output. Fast for files that fit; OOM for files that don't.
- **Streaming path** — engine reads/writes in 1 MB chunks. Slower (more I/O syscalls) but RAM use is bounded regardless of file size.

A "too conservative" divisor just means more jobs take the slow path. Nothing fails, jobs just complete in seconds-to-minutes instead of milliseconds-to-seconds for the borderline-sized files. Sized correctly it's invisible.

## Reading the current value

The setting persists across restarts (it's a column on `server_settings`). The engine reads it at boot from `web/main.py` lifespan and re-reads on every PATCH. Two places to verify:

- **In the UI** — the Performance section shows the current value in the input.
- **In logs** — there's no dedicated log line, but `psutil` reports available RAM via the streaming-threshold calculation. If you want to verify, watch a large conversion: streaming-path jobs emit `bytes_progress` events; in-memory ones complete in a single done event.

## Pairing with the other limits

Performance interacts with two other server settings:

- **Max file size** (`Limits` section) — caps the input size before performance even comes into play. A 10 GB input is rejected at upload regardless of divisor.
- **Per-role daily / rate limits** — cap how many jobs a user can submit. Performance caps how fast the queue drains.

If you're seeing queue depth grow, the bottleneck is **Max concurrent conversions** (process more in parallel). If you're seeing individual jobs slow, the bottleneck is **Streaming safety divisor** (let big jobs use more RAM) or actual CPU contention.

## Capacity planning shortcuts

- **Watch worker thread CPU during a queue burst.** If they're consistently pinned at 100%, you're CPU-bound — increasing concurrency just causes thrashing. If they idle, you can raise concurrency.
- **Watch `/proc/meminfo` MemAvailable.** If it drops below 25% during a conversion burst, lower the divisor's denominator (i.e. raise the value from 4 toward 8 to be more conservative) or drop concurrency.
- **Disk I/O matters more than people expect** for office/zip formats — the engine unpacks them to a temp dir. SSD-backed hosts can run higher concurrency than spinning-disk hosts.

## Troubleshooting

**OOM kills during heavy use** — raise the divisor (more conservative), lower concurrency, or both. The engine's RAM use is the product of `concurrency × per-job-budget`, so reducing either knob helps.

**Conversions feel slower after a Performance change** — likely you raised the divisor (more streaming, less in-memory). Drop it back toward the default unless you're seeing OOMs.

**Changed Max concurrent but nothing happened** — that one requires a restart. Click Save settings, then go to Network section → Restart server.

**Logs show 'streaming_threshold' even on tiny files** — the floor is 64 MB regardless of available RAM. Files at/above that threshold for their category use streaming. Below it, in-memory. This is intentional — we never pathologically stream a 5 MB JPEG just because the host is currently low on free memory.

## Next

→ **[Database providers](Operator-Database-Providers)** or **[Output retention](Operator-Output-Retention)**
