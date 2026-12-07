# Script grammar

[← Back to README](../README.md)

## Script grammar (in the .txt)

- `Guven (pose):text` — one spoken beat in that pose (colon optional).
- `Guven (pose):` — pose-only static beat (no speech).
- `Sahne 1`, `Sahne 2` … — numeric scene markers (fill the TimeTable "Sahne" column).
- `Intro` / `Outro` / `Giris` / `Kapanis` — named scene markers.
- Leading `(...)` line = stage direction (no GIF). Inline `(...)` = SFX note, stripped
  from speech. Unknown pose names fuzzy-match the closest PNG stem.
