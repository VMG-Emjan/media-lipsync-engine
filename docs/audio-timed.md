# Audio-timed runs

[← Back to README](../README.md)

## Audio-timed runs (sync to a recording)

Text timing is self-paced. To sync to a real recording you pass `line_timings` —
per-line word spans on the audio's clock — and the engine fits the syllables to them:

```python
res = tool.execute({
    "script_path": ..., "character_dir": "character", "output_dir": "out",
    "line_names": {2: "G1-1", 3: "G1-2"},                     # 1-based entry index -> GIF name
    "line_timings": {                                          # entry index -> spans
        3: {"words": [{"start": 0.42, "end": 0.64}, ...], "source": "voice.m4a"},
    },
})
```

Get the word spans from `faster-whisper` (model `small`, `language="tr"`,
`word_timestamps=True`). **Pitfall:** Whisper stretches the first word after a pause
back into the silence — correct each GIF-start onset with
`ffmpeg -af silencedetect=noise=-35dB:d=0.3` (use the `silence_end` as the true onset).
When ASR splits/merges a word so its span count != the script line's word count, the
line falls back to text timing — merge/split the spans so the counts match.
The full recipe, with every deviation handled, is in `agent/lipsync-animator.md`.
