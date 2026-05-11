# API reference: WebSocket — live job progress

The `/ws/jobs/{id}` WebSocket endpoint pushes conversion progress events in real time. Use this instead of polling `/api/v1/jobs/{id}` if you want low-latency UI updates without the request overhead.

The Vitriol web UI uses this for the per-row progress bar on the conversion playlist.

## Connection

```
WS /ws/jobs/{id}?token=<api-key-or-access-token>
```

The token is passed as a query parameter because the WebSocket spec doesn't support custom headers from browser clients. Server-side it's validated against the same API-key + JWT logic as the REST endpoints.

```javascript
const proto = location.protocol === "https:" ? "wss:" : "ws:";
const ws = new WebSocket(
  `${proto}//app.vitriol.rocks/ws/jobs/42?token=vit_a1b2c3d4_...`
);
```

For server-side clients (e.g., a CLI):

```bash
wscat -c "wss://app.vitriol.rocks/ws/jobs/42?token=vit_..."
```

## Authorization

Same gates as the REST endpoints:
- Own jobs: always allowed
- Others' jobs: requires `view_others_files` capability (admin-tier)

Without auth → `403`. With a token that doesn't match the job's owner and lacks the cap → `403`.

## Event stream

The server pushes JSON-encoded events as the conversion progresses. Each event has a `type` field:

### snapshot

Sent on connection — the current state of the job, regardless of whether anything has changed since the last update. Lets late-arriving clients catch up without waiting for the next progress tick.

```json
{
  "type": "snapshot",
  "status": "running",
  "progress": 0.42,
  "warnings": []
}
```

If the job was already in a terminal state (`done` / `failed` / `cancelled`) when the WebSocket connected, the snapshot carries that state and the connection closes immediately after.

### progress

Sent each time the engine reports forward progress. `progress` is a float `0.0`–`1.0`.

```json
{ "type": "progress", "progress": 0.85 }
```

Frequency depends on the format handler — some emit every byte chunk processed, others only at coarser milestones. Don't assume any specific tick rate; just use whatever values come through.

### warning

Non-fatal issues during conversion (substitutions, fallbacks, etc.). The conversion continues.

```json
{
  "type": "warning",
  "message": "PDF page 3 missing fonts; substituted Helvetica"
}
```

Warnings are accumulated on the job row and visible via `GET /api/v1/jobs/{id}` after completion.

### done

Terminal event. The output is ready to download.

```json
{
  "type": "done",
  "bytes_out": 234567
}
```

The connection closes shortly after.

### failed

Terminal event. The conversion errored.

```json
{
  "type": "failed",
  "error": "Stone embedding failed: not enough capacity in 32x32 target"
}
```

### cancelled

Terminal event. The job was cancelled (via `DELETE /api/v1/jobs/{id}` or by the user).

```json
{ "type": "cancelled" }
```

### ping

Keep-alive sent ~every 30 seconds if no other events have been sent.

```json
{ "type": "ping" }
```

Just discard these.

## Connection lifecycle

```
Client connects
  ↓
Server sends snapshot
  ↓
Server streams progress events (and possibly warnings)
  ↓
Server sends terminal event (done | failed | cancelled)
  ↓
Server closes the connection
```

Don't keep the connection open after a terminal event — the server closes it anyway.

## Client patterns

### Browser

```javascript
const proto = location.protocol === "https:" ? "wss:" : "ws:";
const ws = new WebSocket(`${proto}//${location.host}/ws/jobs/${jobId}?token=${apiKey}`);

ws.addEventListener("message", (e) => {
  const event = JSON.parse(e.data);

  switch (event.type) {
    case "snapshot":
    case "progress":
      updateProgressBar(event.progress);
      break;

    case "warning":
      console.warn(event.message);
      break;

    case "done":
      onConversionComplete(jobId, event.bytes_out);
      ws.close();
      break;

    case "failed":
      onConversionFailed(jobId, event.error);
      ws.close();
      break;

    case "cancelled":
      onConversionCancelled(jobId);
      ws.close();
      break;
  }
});

ws.addEventListener("close", () => {
  // Optional: poll once to ensure we didn't miss a terminal event
  // (rare race when WS drops before the final message)
});
```

### Python with `websockets`

```python
import asyncio
import json
import websockets

async def watch_job(host, api_key, job_id):
    url = f"wss://{host}/ws/jobs/{job_id}?token={api_key}"
    async with websockets.connect(url) as ws:
        async for raw in ws:
            event = json.loads(raw)
            t = event["type"]

            if t == "progress":
                print(f"  {event['progress']*100:.0f}%")
            elif t == "done":
                print(f"  done — {event['bytes_out']} bytes")
                return True
            elif t == "failed":
                print(f"  failed — {event['error']}")
                return False
            elif t == "cancelled":
                print("  cancelled")
                return False

asyncio.run(watch_job("app.vitriol.rocks", "vit_...", 42))
```

## Reconnection

If the connection drops mid-conversion (network hiccup, server restart, etc.), reconnect and you'll get a fresh `snapshot` event with the current state — no events are buffered server-side between connections.

If the conversion completed during the disconnection window, the snapshot will be the terminal event and the connection closes immediately.

## Multiple watchers

You can have multiple WebSocket connections to the same job ID — Vitriol's pub-sub broker fans out events to every connected client. Useful for sharing progress with a teammate via screen-share + their own client.

Each connection authorizes independently.

## Cancellation

To cancel from the WebSocket side, you can't — WS is read-only. Use the REST endpoint:

```http
DELETE /api/v1/jobs/{id}
```

The WS will then receive a `cancelled` event and close.

## Errors specific to this surface

| Error | Cause |
|---|---|
| `403 Forbidden` (handshake fail) | Token missing, invalid, or no permission to view this job |
| `404 Not Found` (handshake fail) | No job with that ID |
| `1011 Internal Error` (close code) | Server-side bug — check container logs |
| `1006 Abnormal Closure` (client-side) | Network drop. Reconnect; you'll get a fresh snapshot. |

## Not implemented

- Resuming from a sequence number / cursor — events are not durably logged
- Server-pushed events for non-job state (notifications, user signed in, etc.)
- Multiplexed connections (one WS for multiple jobs)

If you need any of these, today the workaround is one WS per job + polling other state.

## Next

→ Back to **[API overview](Reference-API)** or browse the full **[Wiki home](Home)**
