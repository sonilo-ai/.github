<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://sonilo.com/logos/logo_white.png">
  <source media="(prefers-color-scheme: light)" srcset="https://sonilo.com/logos/logo_black.png">
  <img src="https://sonilo.com/logos/logo_black.png" alt="Sonilo" height="40">
</picture>

### AI inference platform that also post-trains custom models

Call language, video and audio models through one API, or have an image, video or language model trained on your data and run on dedicated GPUs.

[Website](https://sonilo.com) · [Products](https://sonilo.com/products) · [Sonilo Lab](https://sonilo.com/lab) · [Docs](https://platform.sonilo.com/docs) · [API Platform](https://platform.sonilo.com) · [X / Twitter](https://x.com/Sonilo_music) · [LinkedIn](https://www.linkedin.com/company/sonilo)

</div>

<br>

## What Sonilo does

- **[Sonilo Platform](https://platform.sonilo.com)**: ready-made language, video and audio models through one API, pay per use. [Models and prices](https://platform.sonilo.com/#models)
- **[Sonilo Lab](https://sonilo.com/lab)**: post-training (fine-tuning included) and dedicated inference for image, video and language models. [How a project runs](https://sonilo.com/lab/docs/post-training)
- **[Sonilo Sound](https://sonilo.com/sound)**: a web app that adds music and sound effects to your videos.

The repositories here are the SDKs and tools for Sonilo's own audio models, described below.

## Flagship audio endpoint: `video_to_music`

Hand it a finished video, get back an original score matched to the cut — pacing, motion, and emotion drive the composition, and length matches the video exactly. No prompts, no manual syncing.

**[▶ Watch an example](https://github.com/cindyxu1030/sonilo-video-to-music-cookbook/blob/main/assets/demo-trailer.mp4)** — an AI-generated trailer scored entirely by `video_to_music`.

## Everything else the audio API does

- 🎵 **`text_to_music`** — generate a track from a text description (genre, mood, tempo, instrumentation) at an exact duration.
- 🔊 **`video_to_sfx` / `text_to_sfx`** — sound effects matched to a video, or generated from a plain-text description.
- 🎧 **`video_to_sound`** — music and SFX for the same clip in one call, mixed into a single soundtrack.
- 🎬 **`video_to_video_*`** — the same music / SFX / sound generations, but you get a finished video back with the audio already muxed in.
- 🗣️ **`dubbing`** — re-voice a video into other languages.
- 🎚️ **`audio_ducking`** — automatically duck a music bed under a voice track.

Everything is licensed for commercial use.

## SDKs & integrations

| Package | Description | |
|---|---|---|
| [**sonilo-js**](https://github.com/sonilo-ai/sonilo-js) | Official TypeScript/JavaScript client, CLI, and video-mixing toolkit | ![npm](https://img.shields.io/npm/v/sonilo?label=npm&color=blue) |
| [**sonilo-python**](https://github.com/sonilo-ai/sonilo-python) | Official Python client (sync + async) and CLI | ![PyPI](https://img.shields.io/pypi/v/sonilo?label=pypi&color=blue) |
| [**sonilo-mcp**](https://github.com/sonilo-ai/sonilo-mcp) | MCP server for Claude Code, Claude Desktop, and Codex | ![stars](https://img.shields.io/github/stars/sonilo-ai/sonilo-mcp?style=social) |
| [**sonilo-claude-plugin**](https://github.com/sonilo-ai/sonilo-claude-plugin) | Sonilo for Claude Code — OAuth-based, no API key to manage | |
| [**sonilo-codex-plugin**](https://github.com/sonilo-ai/sonilo-codex-plugin) | Sonilo for Codex — same hosted MCP, OAuth sign-in | |
| [**skills**](https://github.com/sonilo-ai/skills) | Agent Skills for music, SFX, dubbing, and audio-ducking | |
| [**n8n-nodes-sonilo**](https://github.com/sonilo-ai/n8n-nodes-sonilo) | n8n community node for music & SFX in your workflows | |
| [**godot**](https://github.com/sonilo-ai/godot) | In-editor music & SFX generation for Godot 4.2+ | |

Both SDK repos also ship a `sonilo-cli` command (`pip install sonilo-cli` / `npm install -g sonilo-cli`) and `sonilo-video-kit` for local ffmpeg mixing.

## Get started

Grab an API key from the [API Platform](https://platform.sonilo.com/dashboard/api-keys) — add a card and get $1 in free credit, then pay as you go.

```bash
pip install sonilo          # Python
npm install sonilo          # JS/TS
claude mcp add sonilo --env SONILO_API_KEY=sks_... -- uvx sonilo-mcp   # agents
```

**Quickstart guides (static, LLM-readable):**
- [Text-to-Music — Python](../docs/text-to-music-python-quickstart.md)

<br>

<div align="center">
<sub>Questions? Reach us at <a href="mailto:info@sonilo.com">info@sonilo.com</a></sub>
</div>
