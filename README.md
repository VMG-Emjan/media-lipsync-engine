<div align="center">

<img src="docs/assets/logo.svg" alt="Lipsync engine logo" width="120">

# Lipsync Engine

**Write the dialogue, get a talking pixel-art character.**

Turns a dialogue `.txt` into one talking-character GIF per line by mapping Turkish syllables to mouth shapes.<br />
Optionally syncs to a voice recording and always writes a TimeTable for the editor.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square&logo=python&logoColor=white)](docs/requirements.md)
[![Pillow](https://img.shields.io/badge/dependency-Pillow-4493f8?style=flat-square)](docs/requirements.md)
[![Offline](https://img.shields.io/badge/text--timed-offline%2C%20no%20API-f4c430?style=flat-square)](docs/quick-start.md)

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="docs/script-grammar.md"><img alt="Script grammar" src="https://img.shields.io/badge/Script%20grammar-24292f?style=for-the-badge" height="40"></a> <a href="docs/audio-timed.md"><img alt="Audio-timed runs" src="https://img.shields.io/badge/Audio--timed%20runs-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="A dialogue text file is split into Turkish syllables, each mapped to a mouth shape composited on the character pose, producing one GIF per line plus a manifest and TimeTable." width="1000" />

<sub>Dialogue in, GIFs and a TimeTable out, fully local.</sub>

<img src="docs/assets/readme/screen-frames.jpg" alt="Eight frames of one generated GIF: the same character pose with a different mouth shape in each frame and the frame delay under it." width="1000" />

<sub>Real engine output: frames of the GIF for <code>Iste boyle konusan bir karakter!</code> from <code>examples/sample_script.txt</code>. The character is a simple synthetic placeholder drawn for this demo, because the real mascot sprites are not in the repository.</sub>

</div>

## What Lipsync Engine does

Self-contained copy of the **lipsync-animator** agent: turns a dialogue `.txt`
into per-line talking-character GIFs (a pixel-art mascot) by mapping Turkish
syllables to mouth shapes, optionally synced to a voice recording, and emits a
TimeTable for the editor.

Extracted from OpenMontage on 2026-07-28. Runs standalone — the engine only needs
Python + Pillow (no OpenMontage repo, no tool registry).

| Feature | What it means for you |
|---|---|
| Plain-text script | `Guven (pose):text` lines, scene markers, stage directions |
| Syllable visemes | Turkish syllables mapped to 9 mouth shapes via `letter_map.json` |
| Pose healing | The baked mouth is removed from the pose before a new mouth is pasted |
| Text or audio timing | Self-paced from syllables, or fitted to word spans from a recording |
| Editor hand-off | `manifest.json` plus `TimeTable.md` (and `.pdf` with `fpdf2`) |
| Agent contract | `agent/lipsync-animator.md` and `skill/syllable-lipsync.md` hold the rules |

## Get started

```bash
pip install Pillow
python examples/run_lipsync.py
```

Add your character sprites first: pose PNGs in `character/` and mouth overlays `agiz1..9.png` in
`character/Mouth Animations/`, all on one canvas size (see [What's inside](docs/whats-inside.md)).
More: [Quick start](docs/quick-start.md) · [Requirements](docs/requirements.md) · [Calling the engine directly](docs/engine-api.md).

## Showcases

### 1. Run the sample script

<img src="docs/assets/readme/script.svg" alt="Card: the sample script lines and what the engine does with them." width="800" />

<img src="docs/assets/readme/screen-run.jpg" alt="Terminal output: five GIFs written with their durations, poses and text, no warnings." width="800" />

<sub>Real output of the engine on <code>examples/sample_script.txt</code> with synthetic placeholder sprites (scratch output folder shortened to <code>&lt;scratch&gt;</code>; <code>fpdf2</code> was not installed, so the PDF was skipped).</sub>

### 2. One mouth shape per syllable

<img src="docs/assets/readme/frames.svg" alt="Card: the letter to mouth mapping and how the mouth region is healed and replaced." width="800" />

<img src="docs/assets/readme/screen-frames.jpg" alt="Eight consecutive frames of one generated GIF with frame delays." width="800" />

<sub>Real GIF frames from the same run; only the mouth region changes between frames.</sub>

### 3. Hand the TimeTable to the editor

<img src="docs/assets/readme/timetable.svg" alt="Card: the TimeTable columns and where they come from." width="800" />

<img src="docs/assets/readme/screen-timetable.jpg" alt="The generated TimeTable.md with one row per GIF." width="800" />

<sub>Real <code>TimeTable.md</code> written by <code>write_timetable()</code> for that run.</sub>

## How it works

The engine parses the script, splits each spoken line into Turkish syllables, picks a mouth for each syllable,
builds frames on the pose with the mouth region healed from the neutral pose, and writes the GIFs, `manifest.json`
and the TimeTable. Rules: [Script grammar](docs/script-grammar.md) · [Audio-timed runs](docs/audio-timed.md) · [Standing conventions](docs/conventions.md).

## Quality

- The engine ran end to end on `examples/sample_script.txt` (5 GIFs, 0 warnings) with placeholder sprites.
- No automated test suite in the repository; the agent contract defines the checks (0 ms drift, no pixel change outside the mouth box).

## Known limitations

- The mascot sprites are not in the repository, so `examples/run_lipsync.py` needs your own sprites with the same file names.
- Syllable rules are for Turkish.
- Audio-timed runs need `faster-whisper` and `ffmpeg`; the PDF TimeTable needs `fpdf2`.
- The engine writes GIF names like `s1_04_guven_huray.gif`; the `G1-1` names in the conventions come from `line_names`.

## Documentation

| Page | What is in it |
|---|---|
| [What's inside](docs/whats-inside.md) | Folder layout |
| [Requirements](docs/requirements.md) | Python, Pillow and optional tools |
| [Quick start](docs/quick-start.md) | Text-timed run |
| [Calling the engine directly](docs/engine-api.md) | Python API |
| [Script grammar](docs/script-grammar.md) | The `.txt` format |
| [Audio-timed runs](docs/audio-timed.md) | Syncing to a recording |
| [Standing conventions](docs/conventions.md) | Naming, TimeTable and verification rules |
