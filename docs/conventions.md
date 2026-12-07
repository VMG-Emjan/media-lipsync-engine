# Standing conventions

[← Back to README](../README.md)

## Standing conventions (baked into the agent)

- GIFs named `G<char#>-<seq>` in script order (Guven1 -> G1-1, G1-2, …; Guven2 -> G2-1).
- Always emit `TimeTable.md` **and** `TimeTable.pdf` (Sahne column) after a run.
- Verify before declaring done: 0 ms drift (frame delays sum == manifest duration_ms)
  and no cross-frame pixel change outside the mouth box `[150,170,200,210]`.

The neutral pose is `naturel.png`; mouths heal from it (baked mouth removed, animated
mouth composited over the `mouth_region`). Edit `character/Mouth Animations/letter_map.json`
to retune which letter maps to which mouth.

> Note: character/mascot sprite images are not included in this repository for privacy reasons. Add your own sprites with the same file names to run it.
