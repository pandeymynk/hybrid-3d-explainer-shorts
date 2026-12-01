# Hybrid 3D Explainer Shorts Skill

Create viral vertical (`9:16`, `1080×1920`, `30 fps`) **How-It-Works Engineering Shorts** inside **Antigravity** (and compatible Agent Skills hosts) — combining a photorealistic handheld-object opening hook, a procedural Blender `5.x` EEVEE 3D cutaway synchronized frame-for-frame to audio beats, and an animated 3D Subscribe outro.

![Procedural 3D Subscribe Outro Preview](docs/outro-preview.jpg)

## What It Builds

1. **Beat 1 (`Real Hook`):** Photorealistic `9:16` opening portrait holding the real object + slow push-in + cyan X-ray scanner wipe (`ShaderNodeEmission`, zero glare).
2. **Beats 2–4 (`Blender 3D Cutaway Story`):** Instant cut onto a procedural **BlueprintGrid** studio stage showing hidden mechanisms moving in sync with the exact frame cut timestamps (`beats.json`) from your synthesized or pre-recorded narration.
3. **Beat 5 (`3D Subscribe Outro`):** Matching BlueprintGrid stage (`106` frames / `3.53s`) with custom `--brand`, `--tagline`, `--cta`, `--done-label`, optional `--logo` PNG (or procedural 3D chrome/gold gear medallion), pointer cursor click, shockwave ring, ringing bell, and synthesized click + chime SFX.

---

## Prerequisites

Install the free core tools:

| Tool | Purpose | Install |
|---|---|---|
| **Blender (`4.x` / `5.x`)** | Renders 3D cutaway & animated outro (`BLENDER_EEVEE`) | [blender.org](https://www.blender.org/download/) · macOS: `brew install --cask blender` |
| **FFmpeg + FFprobe** | Audio mastering (`-14 LUFS`), frame concat, MP4 mux | macOS: `brew install ffmpeg` · Ubuntu: `sudo apt install ffmpeg` |
| **Python 3 (`3.10+`)** | Narration/SFX script & JSON beat timestamps | Preinstalled or `brew install python` |

Optional (for voice cloning & SFX audio synthesis via [`scripts/synthesize_voice.py`](scripts/synthesize_voice.py)):

```bash
pip install numpy soundfile
# On Apple Silicon Macs, if cloning a custom 5-10s voice sample locally:
pip install mlx mlx-audio
```

Verify your setup anytime:

```bash
bash scripts/check_env.sh
```

---

## Installation

### Option 1: Skills CLI

```bash
npx skills add pandeymynk/hybrid-3d-explainer-shorts -g -y
```

### Option 2: Download Release `.zip`

1. Download **[`hybrid-3d-explainer-shorts.zip`](https://github.com/pandeymynk/hybrid-3d-explainer-shorts/releases/latest/download/hybrid-3d-explainer-shorts.zip)** from Releases.
2. Unzip it into your global Antigravity skills folder (`~/.agents/skills/`) or your project folder (`.agents/skills/`):

```bash
mkdir -p ~/.agents/skills
unzip hybrid-3d-explainer-shorts.zip -d ~/.agents/skills/
```

### Option 3: Git Clone

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/pandeymynk/hybrid-3d-explainer-shorts.git ~/.agents/skills/hybrid-3d-explainer-shorts
```

---

## Quick Start Prompt

Once installed, open Antigravity and ask in plain language:

> *"Use `hybrid-3d-explainer-shorts` to build a 30-second 9:16 Short explaining how a **ballpoint click pen** locks and unlocks — brand **EXPLAINER LAB**, tagline **3D MECHANICS**."*

Antigravity follows [`SKILL.md`](SKILL.md) to:
1. Draft a tight 4-beat visual script using [`references/storytelling_formula.md`](references/storytelling_formula.md).
2. Synthesize or process voiceover + outro SFX (`-14 LUFS`, `48 kHz`) with [`scripts/synthesize_voice.py`](scripts/synthesize_voice.py) and export cut timestamps (`cuts: [1, c2, c3, c4]`).
3. Create/normalize the `1080×1920` opening photo hook.
4. Build the Blender cutaway following [`references/blender_templates.md`](references/blender_templates.md), render 5 mandatory diagnostic previews first, then render main + outro frames (`scripts/render_subscribe_outro.py`).
5. Mux into a final `1080×1920` `yuv420p` `.mp4` with [`scripts/mux_short.sh`](scripts/mux_short.sh).

---

## Repository Structure

```text
hybrid-3d-explainer-shorts/
├── SKILL.md                          # Core Antigravity skill instructions
├── examples/
│   └── sample_beats.json             # 4-beat + CTA JSON template
├── references/
│   ├── storytelling_formula.md       # Pacing, script structure & upload checklist
│   └── blender_templates.md          # Blender 5.x EEVEE / AgX cutaway patterns
├── scripts/
│   ├── check_env.sh                  # Environment checker
│   ├── synthesize_voice.py           # Chatterbox MLX TTS / --base-wav + outro SFX mixer
│   ├── render_subscribe_outro.py     # Customizable 3D Subscribe outro generator
│   └── mux_short.sh                  # Final MP4 mux & ffprobe check
├── docs/
│   └── outro-preview.jpg             # Procedural 3D outro preview frames
├── LICENSE
└── README.md
```

---

## License

[MIT](LICENSE)
