# Requirements

[← Back to README](../README.md)

## Requirements

- Python 3.10+
- `pip install Pillow`  (GIF/plate compositing — the only hard dep)
- **Audio-timed runs only:** `pip install faster-whisper` + an `ffmpeg` binary on PATH
  (for transcription + silence detection). Text-timed runs need neither.
