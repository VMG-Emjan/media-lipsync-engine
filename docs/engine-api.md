# Calling the engine directly

[← Back to README](../README.md)

## Calling the engine directly

```python
import sys; sys.path.insert(0, "engine")
from tools.character.syllable_lipsync import SyllableLipsync, write_timetable

tool = SyllableLipsync()
res = tool.execute({
    "script_path": "myscript.txt",
    "character_dir": "character",      # poses at top level, mouths in "Mouth Animations"/
    "output_dir": "out",
    # optional: "default_pose": "naturel",
    #           "pose_aliases": {"Natural": "naturel", "Hurray": "huray"},
})
assert res.success, res.error
write_timetable("out/manifest.json")   # -> TimeTable.md + .pdf
```
