# Text-to-Music Python Quickstart

> **Canonical URL:** https://sonilo.com/docs/text-to-music-python-quickstart  
> This file is a static, LLM-readable mirror maintained in the
> [sonilo-ai/.github](https://github.com/sonilo-ai/.github) repository so that
> AI agents can reliably parse it without requiring JavaScript rendering.

Generate a 30-second licensed music track from a text prompt using the
[Sonilo Python SDK](https://github.com/sonilo-ai/sonilo-python) in under a
minute.

---

## Prerequisites

- Python 3.8+
- A Sonilo API key — grab one free from the
  [API Platform](https://platform.sonilo.com/dashboard/api-keys) (no credit
  card required to start; every generation endpoint has free runs).
- Sufficient account balance for real generation. If your account has no usable
  balance, Sonilo returns **HTTP 402 Payment Required** instead of audio.

---

## 1 — Install the SDK

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install sonilo
```

---

## 2 — Set your API key

```bash
export SONILO_API_KEY="sks_..."
```

Keep the key server-side; never expose it to the browser or commit it to
version control.

---

## 3 — Generate a track

```python
import os
import sonilo

client = sonilo.Sonilo()
# Reads SONILO_API_KEY from the environment automatically.

try:
    track = client.text_to_music.generate(
        prompt="30 second instrumental, no vocals, warm cinematic synths, steady beat",
        duration=30,
    )
except sonilo.InsufficientBalanceError:
    # HTTP 402 — account has no usable credits.
    print("Generation requires available balance. Add credits at https://platform.sonilo.com/dashboard/billing")
    raise

output_path = "output.mp3"
with open(output_path, "wb") as f:
    f.write(track.audio)

# Validate that the file is non-empty.
file_size = os.path.getsize(output_path)
if file_size == 0:
    raise RuntimeError("output.mp3 is empty — generation may have failed silently.")

print(f"Saved {output_path} ({file_size:,} bytes)")
```

---

## Error handling reference

| HTTP status | Meaning | Recommended action |
|---|---|---|
| `200` | Success | Read `track.audio` bytes |
| `402` | Insufficient balance | Prompt the user to add credits |
| `401` | Bad or missing API key | Check `SONILO_API_KEY` |
| `403` | Access denied | Verify key permissions |
| `429` | Rate limited | Retry with exponential back-off |

---

## Next steps

- **SDK docs:** https://github.com/sonilo-ai/sonilo-python
- **All endpoints:** https://platform.sonilo.com/docs
- **Agent instructions:** https://sonilo.com/llms.txt
- **Full agent reference:** https://sonilo.com/llms-full.txt
- **OpenAPI spec:** https://sonilo.com/openapi.json
