# What's inside

[← Back to README](../README.md)

## What's inside

```
lipsync-agent/
├── agent/lipsync-animator.md      # the subagent contract (all rules + conventions)
├── skill/syllable-lipsync.md      # the skill (grammar, pitfalls, workflow)
├── engine/tools/                  # the actual code, importable as `tools.*`
│   ├── base_tool.py               #   only dependency of the engine
│   └── character/syllable_lipsync.py   # the engine: SyllableLipsync + write_timetable
├── character/                     # Guven assets so it runs out of the box
│   ├── *.png                      #   17 pose PNGs (naturel, point1, huray, ...)
│   └── Mouth Animations/          #   9 mouth overlays (agiz1..9) + letter_map.json
└── examples/
    ├── run_lipsync.py             # minimal text-timed run
    └── sample_script.txt
```
