<!-- SPDX-FileCopyrightText: 2026 Gwenolé Quellec -->
<!-- SPDX-License-Identifier: MIT -->

# StudyWalk – EvoluPark edition

Python-based, YAML-driven animations helping patients understand what to expect when participating in a clinical study.

```text
    .-.       .-.       .-.
    (o)       (o)       (o)
    /|\       \|/       /|\     Understand the study.
     |         |         |      Know what comes next.
    / \       / >       < \
   [1]-------[2]-------[3]---->
```

The project uses [Manim Community](https://www.manim.community/) for animation, SVG illustrations for characters and environments, and French text-to-speech narration generated with [Edge TTS](https://github.com/rany2/edge-tts) or [Piper TTS](https://github.com/OHF-voice/piper1-gpl).

Each YAML scenario is rendered as a narrated MP4 video using a shared animation engine. The goal is to create and update educational sequences without writing scene-specific Python code.

> This edition is tailored to EvoluPark, a longitudinal clinical study investigating the progression of Parkinson's disease, with dedicated characters, environments, and scenarios illustrating the patient journey.

## Getting started

### Requirements

- Python 3
- FFmpeg and the system libraries required by `Manim`
- Python dependencies listed in `requirements.txt`

On Ubuntu, install the system dependencies if they are not already present:

```bash
sudo apt update
sudo apt install -y ffmpeg pkg-config build-essential \
    python3-dev python3-venv libcairo2-dev libpango1.0-dev
```

Create and activate the virtual environment, then install the Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Render an existing scenario

To render scenario `scenarios/inclusion.yaml`, for instance, pass the scenario name (*without* its `.yaml` extension) to `engine/render.py`:

```bash
python engine/render.py inclusion
```

This will create video `inclusion.mp4`. The default render quality is *medium*. It can be changed as follows:

```bash
python engine/render.py inclusion --low       # Fast preview (480p, 15 fps)
python engine/render.py inclusion --medium    # Standard preview (720p, 30 fps)
python engine/render.py inclusion --high      # Final render (1080p, 60 fps)
python engine/render.py --help
```

`Manim` stores rendered files under `media/videos/` in a quality-dependent subdirectory, and the launcher opens the video after rendering.

The first synthesis of a narration requires an internet connection, either to download a TTS model (with `Piper TTS`), or to run one online (with `Edge TTS`).

> Note: the render command disables `Manim`'s animation cache to avoid an audio-loss issue observed when re-rendering narrated scenes. Generated voice-over MP3 files are cached separately in `.cache/voice/` and reused when the narration text, voice and speech rate have not changed.

## Creating a scenario

StudyWalk separates shared configuration from scenario-specific content:

- **`config/common.yaml`** defines the visual style, logo, voice synthesis settings (local Piper or remote Edge TTS), characters, poses, walking animation frames, furniture types, and spatial anchors.
- **`scenarios/*.yaml`** defines the title and content of each animation, including its background, furniture instances, and ordered sequences of narrated actions.

All scenarios use the same `EvoluParkScene` animation engine.

### Creating a new scenario

1. Create a YAML file such as `scenarios/walking.yaml`, following the structure of `scenarios/inclusion.yaml`.
2. Define its `title` and `scene` properties. The `scene` section contains the background settings, furniture instances, and `sequences`, each with optional narration and a list of actions.
3. Reference existing characters, furniture types, and SVG assets using their definitions in `config/common.yaml`. Asset paths are relative to the project root.
4. Render the scenario using:

   ```bash
   python engine/render.py walking --low
   ```

   Use `--medium` (the default) for regular previews or `--high` for final rendering. The output video is named after the scenario (e.g., `walking.mp4`).

### Characters and animations

The engine currently supports character entry (`enter`), pose changes (`change_pose`, `stop`), sitting on named chairs (`sit_on`), and displaying text (`show_text`).

Character definitions are shared across scenarios in `config/common.yaml`. To add a new static pose, register its SVG under the character's `poses` property.

Walking animations use an ordered list of SVG files under `walking_frames`, with `walk_cycle_length` controlling the distance traveled per gait cycle. When a character enters with `pose: walking`, the engine automatically cycles through these frames during movement.

The `native_facing` property specifies the original orientation of the artwork; the engine mirrors SVGs when necessary. Fractional spatial anchors are used to align seated characters with furniture.

New activities, such as gait assessments, handwriting tests, and home questionnaires, can reuse the same engine as additional action types are implemented.

## Artwork

This project uses two categories of illustrations:

- [Humaaans](https://www.humaaans.com/) — created by **Pablo Stanley**. Used for characters, poses, and some background elements, with adaptations made in Figma.
- Original illustrations — medical equipment, recording devices, furniture, and other scene objects created specifically for the project using AI-assisted image drafting, vectorization, and manual editing.

For further details on artwork sources, adaptations, and licensing, see [assets/CREDITS.md](assets/CREDITS.md).

## Acknowledgments
This project was developed as part of the EvoluPark project, supported by the French National Research Agency (ANR) under grant [ANR-25-PESN-0005](https://doi.org/10.67599/ANR-25-PESN-0005).

License (code): [MIT](LICENSE) — License (artwork): [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
