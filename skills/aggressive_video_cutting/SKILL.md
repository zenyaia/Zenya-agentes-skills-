# Aggressive Video Cutting

Adapted on 2026-12-14 from louisedesadeleer/cut-video at cbfd24d, MIT. The method below is a local adaptation, not a copy of the upstream files.

## Method
- Target a cut every 1.3 to 1.5 seconds and a 40 to 60 percent reduction only when the material supports it; presets are aggressive, balanced, sentimental and documentary.
- Calibrate the silence threshold from the recording noise floor, never from a fixed dB value.
- Build a keep list from the transcript: remove silences, fillers, hedges, false starts and retakes; keep laughs and pauses that carry timing or emotion.
- Verify every cut boundary by rechecking a short window around it, and scan the result for repeated phrases that signal a bad join.
- Render with ffmpeg trim and concat so audio stays in sync; never use select filters that drift.
- Offer a review timeline with waveform and deletable segments when the user wants to approve cuts before rendering.
## Limits
- Adapted method only: never auto-install conda, aligners or models, and never upload the user video to a third-party transcription service. Forced alignment is optional; calibrated silence detection plus transcript review is the local fallback.
- Report reduction percentage, median shot length and any join that still sounds abrupt.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
