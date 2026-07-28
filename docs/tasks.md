# Sonilo Tasks — Async Job Reference

> **URL:** https://sonilo.com/docs/tasks  
> **Purpose:** All Sonilo generation endpoints (music, SFX, dubbing, audio ducking) run as async tasks.  
> This page explains how to submit, poll, and retrieve results.

---

## What is a Task?

When you call a Sonilo generation endpoint, the API immediately returns a **task object** instead of the finished audio.  
You then poll the task URL until `status` reaches `"completed"` (or `"failed"`), and download the output from `result_url`.

This pattern lets you:
- Fire-and-forget long generations without holding an HTTP connection open
- Batch many generations in parallel
- Retry retrieval without re-running the generation

---

## Task lifecycle

```
submitted → processing → completed
                      ↘ failed
```

| Status | Meaning |
|---|---|
| `submitted` | Request accepted; queued for a worker |
| `processing` | Worker is actively running the model |
| `completed` | Output is ready at `result_url` |
| `failed` | Generation failed; see `error` field |

---

## Quick start

### 1. Submit a generation

```python
import sonilo

client = sonilo.Client(api_key="sks_...")

task = client.text_to_music.create(
    prompt="Upbeat lo-fi hip-hop, 90 BPM",
    duration=30,
)
print(task.id)          # "task_abc123"
print(task.status)      # "submitted"
```

### 2. Poll until complete

```python
import time

while task.status not in ("completed", "failed"):
    time.sleep(3)
    task = client.tasks.get(task.id)

if task.status == "failed":
    raise RuntimeError(task.error)

print(task.result_url)  # "https://cdn.sonilo.com/..."
```

### 3. Download the output

```python
import httpx

audio_bytes = httpx.get(task.result_url).content
with open("output.mp3", "wb") as f:
    f.write(audio_bytes)
```

---

## Built-in polling helper

Both SDKs expose a blocking `wait()` helper so you don't have to write the polling loop:

```python
# Python — blocks until done, raises on failure
task = client.text_to_music.create(prompt="...", duration=30)
task.wait()
print(task.result_url)
```

```typescript
// TypeScript — async/await, throws on failure
const task = await client.textToMusic.create({ prompt: "...", duration: 30 });
await task.wait();
console.log(task.resultUrl);
```

---

## API reference

### `GET /v1/tasks/{task_id}`

Retrieve the current state of a task.

**Path parameter**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `task_id` | string | ✓ | The `id` returned when the task was created |

**Response — Task object**

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique task identifier (`task_…`) |
| `status` | string | `submitted` \| `processing` \| `completed` \| `failed` |
| `type` | string | Generation type, e.g. `text_to_music`, `video_to_sfx` |
| `created_at` | ISO 8601 | When the task was queued |
| `updated_at` | ISO 8601 | Last status change |
| `result_url` | string \| null | Signed CDN URL for the output file; present only when `status = "completed"` |
| `error` | string \| null | Human-readable failure reason; present only when `status = "failed"` |
| `metadata` | object | Echo of the original request parameters |

**Example response**

```json
{
  "id": "task_abc123",
  "status": "completed",
  "type": "text_to_music",
  "created_at": "2026-07-28T10:00:00Z",
  "updated_at": "2026-07-28T10:00:45Z",
  "result_url": "https://cdn.sonilo.com/outputs/task_abc123.mp3",
  "error": null,
  "metadata": {
    "prompt": "Upbeat lo-fi hip-hop, 90 BPM",
    "duration": 30
  }
}
```

### `GET /v1/tasks`

List tasks for your account (most-recent first).

**Query parameters**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `status` | string | — | Filter by `submitted`, `processing`, `completed`, or `failed` |
| `type` | string | — | Filter by generation type |
| `limit` | integer | `20` | Max results per page (1–100) |
| `after` | string | — | Cursor for pagination (value of `next_cursor` from a previous response) |

---

## Endpoints that create tasks

Every generation call returns a task object.

| Endpoint | Task `type` |
|---|---|
| `POST /v1/text-to-music` | `text_to_music` |
| `POST /v1/video-to-music` | `video_to_music` |
| `POST /v1/text-to-sfx` | `text_to_sfx` |
| `POST /v1/video-to-sfx` | `video_to_sfx` |
| `POST /v1/video-to-sound` | `video_to_sound` |
| `POST /v1/video-to-video-music` | `video_to_video_music` |
| `POST /v1/video-to-video-sfx` | `video_to_video_sfx` |
| `POST /v1/video-to-video-sound` | `video_to_video_sound` |
| `POST /v1/dubbing` | `dubbing` |
| `POST /v1/audio-ducking` | `audio_ducking` |

---

## Typical completion times

| Type | Typical duration |
|---|---|
| `text_to_music` / `text_to_sfx` | 10–30 s |
| `video_to_music` / `video_to_sfx` | 20–60 s |
| `video_to_sound` | 30–90 s |
| `dubbing` | 30–120 s (depends on video length) |
| `audio_ducking` | 5–20 s |

These are estimates; actual time varies with server load and input size.

---

## Frequently asked questions

**How long are `result_url` links valid?**  
Signed CDN URLs expire after **24 hours**. Download and store the file if you need long-term access.

**What if I lose the task ID?**  
Use `GET /v1/tasks` with an appropriate `status` or `type` filter to find recent tasks.

**Can I cancel a running task?**  
Cancellation is not yet supported. Tasks in `submitted` or `processing` state will always run to completion.

**How do I handle failures in production?**  
Check `task.status == "failed"` and read `task.error`. Transient failures (model overload, etc.) can be retried by submitting a new task with the same parameters.

**Are tasks visible across API keys?**  
No. Tasks are scoped to the API key used to create them.

**Can I use webhooks instead of polling?**  
Webhook delivery is on the roadmap. Subscribe to [status updates](https://sonilo.com/changelog) or watch the GitHub repos for announcements.

---

## Next steps

- [API reference overview](https://sonilo.com/docs) — full endpoint documentation
- [Authentication](https://sonilo.com/docs/authentication) — API key management
- [Python SDK](https://github.com/sonilo-ai/sonilo-python) — `pip install sonilo`
- [TypeScript SDK](https://github.com/sonilo-ai/sonilo-js) — `npm install sonilo`
- [MCP server](https://github.com/sonilo-ai/sonilo-mcp) — use Sonilo from Claude Code, Claude Desktop, or Codex
- [API Platform dashboard](https://platform.sonilo.com/dashboard/api-keys) — get your API key
