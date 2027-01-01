<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://sonilo.com/logos/logo_white.png">
  <source media="(prefers-color-scheme: light)" srcset="https://sonilo.com/logos/logo_black.png">
  <img src="https://sonilo.com/logos/logo_black.png" alt="Sonilo" height="40">
</picture>

### Run ready-made models, or train your own

Sonilo is an AI inference platform. Call models through one API, run your own model on dedicated GPUs, or have one trained on your data.

[Website](https://sonilo.com) · [Products](https://sonilo.com/products) · [Models and prices](https://platform.sonilo.com/#models) · [Docs](https://platform.sonilo.com/docs) · [Get API key](https://platform.sonilo.com/dashboard/api-keys) · [Talk to us](https://sonilo.com/lab/contact)

</div>

<br>

## What Sonilo does

- **[Model APIs](https://platform.sonilo.com)**: add text, video and sound to your app. Language, video, image and audio models with one key and one balance. Pay only for what you use.
- **[Dedicated inference](https://sonilo.com/lab/inference)**: run your own model on GPUs reserved for you, on its own endpoint. Bring a model you already have, or train one with us first.
- **[Post-training](https://sonilo.com/lab/post-training)**: train an image, video or language model on your data. Only you can use it, and your data is never used to train models for anyone else.
- **[Sonilo Sound](https://sonilo.com/sound)**: upload a video and get music and sound effects that match it. No code needed.

## Models on the API

| Type | Models |
|---|---|
| Language | GPT-6, Kimi K3.1 Pro, DeepSeek V4, MiniMax M4, GLM 5, Qwen3.8, Hy4 |
| Video | Seedance 2.5, Seedance 2.0, MiniMax H3, HappyWan |
| Image | Seedream 5, GPT Image 2, FLUX 3 |
| Audio | Sonilo Music, Sonilo Sound Effects, Sonilo Video Translation |

Every model ID, limit and price is on the [model list](https://platform.sonilo.com/#models).

## Get started

[Sign up](https://platform.sonilo.com/sign-up) and get $1 in free credit, then pay as you go. Until you add money, the credit works for music, sound effects, and selected language and image models.

**Language models** work with the OpenAI SDK. Change the address, the key and the model ID:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.sonilo.com/v1",
    api_key=os.environ["SONILO_API_KEY"],
)
response = client.chat.completions.create(
    model="kimi-k3.1-pro",
    messages=[{"role": "user", "content": "Hello"}],
)
print(response.choices[0].message.content)
```

GPT models use the [Responses API](https://platform.sonilo.com/docs/gpt) instead.

**Video and image models** run as jobs over plain HTTP: [generate a video](https://platform.sonilo.com/docs/video), [generate an image](https://platform.sonilo.com/docs/image).

**Audio models** have their own SDKs ([Python quickstart](../docs/text-to-music-python-quickstart.md)):

```bash
pip install sonilo     # Python
npm install sonilo     # JavaScript / TypeScript
```

**AI agents** can use every model through the hosted [MCP server](https://platform.sonilo.com/mcp). Sign in with your Sonilo account; there is no API key to create:

```bash
claude mcp add --transport http sonilo https://api.sonilo.com/mcp  # Claude Code
codex mcp add sonilo --url https://api.sonilo.com/mcp  # Codex
```

## What the audio API does

- **Video to music**: an original score that follows the cuts and mood of your video, at the same length. [Watch an example](https://github.com/cindyxu1030/add-music-to-video/blob/main/assets/demo-trailer.mp4)
- **Text to music**: a track from a description, at the length you choose.
- **Sound effects**: matched to a video, or made from a description.
- **Music and sound effects together**: one balanced mix for the same video.
- **Video translation**: new voices in other languages, with lip sync.
- **Audio ducking**: lowers the music while someone is speaking.

You can get an audio file, or your video back with the new sound in it. Audio made through the API is licensed for commercial use.

## Repositories

**SDKs and command line, for the audio models**

| Repository | What it is | |
|---|---|---|
| [sonilo-python](https://github.com/sonilo-ai/sonilo-python) | Python SDK, command line and video mixing kit | ![PyPI](https://img.shields.io/pypi/v/sonilo?label=pypi&color=blue) |
| [sonilo-js](https://github.com/sonilo-ai/sonilo-js) | JavaScript / TypeScript SDK, command line and video mixing kit | ![npm](https://img.shields.io/npm/v/sonilo?label=npm&color=blue) |

**AI agents**

| Repository | What it is |
|---|---|
| [skills](https://github.com/sonilo-ai/skills) | Agent skills for music, sound effects, video translation and ducking |
| [sonilo-mcp](https://github.com/sonilo-ai/sonilo-mcp) | Local MCP server for the audio models. It can read files straight from your computer |
| [sonilo-claude-plugin](https://github.com/sonilo-ai/sonilo-claude-plugin) | Plugin for Claude Code |
| [sonilo-codex-plugin](https://github.com/sonilo-ai/sonilo-codex-plugin) | Plugin for Codex |
| [sonilo-gemini-extension](https://github.com/sonilo-ai/sonilo-gemini-extension) | Extension for Gemini CLI and Google Antigravity |
| [sonilo-grok-plugin](https://github.com/sonilo-ai/sonilo-grok-plugin) | Plugin for Grok Build |

**Other tools**

| Repository | What it is |
|---|---|
| [n8n-nodes-sonilo](https://github.com/sonilo-ai/n8n-nodes-sonilo) | Music and sound effects in n8n workflows |
| [godot](https://github.com/sonilo-ai/godot) | Music and sound effects inside the Godot 4.2+ editor |
| [sound-prompt-bank](https://github.com/sonilo-ai/sound-prompt-bank) | Tested prompts for sound effects and music |

<br>

<div align="center">
<sub><a href="mailto:info@sonilo.com">info@sonilo.com</a> · <a href="https://x.com/sonilo_ai">X</a> · <a href="https://www.linkedin.com/company/sonilo">LinkedIn</a> · <a href="https://discord.gg/TV5dBQpPUz">Discord</a></sub>
</div>
