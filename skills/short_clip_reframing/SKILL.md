# Short Clip Reframing

Adapted on 2026-12-14 from louisedesadeleer/clipify at 4cf39e7, MIT. The method below is a local adaptation, not a copy of the upstream files.

## Method
- Choose the mode: dialogue finds spoken moments from a transcript, action cuts on impact transients, hybrid combines both.
- Pick 3 to 5 moments with a clear hook and payoff; present the list before rendering when the choice is subjective.
- Reframe 16:9 to 9:16 with hard-cut pans that follow who is speaking, or split-screen when two speakers matter; keep faces and captions inside safe areas.
- Burn word-by-word captions in an opus, karaoke or minimal style matched to the brand, timed from word timestamps.
- Optional time-warp only where it does not distort speech; verify sync and caption timing on the rendered file.
## Limits
- Adapted method only: never run upstream scripts or install transcription tools or models without explicit approval; when no transcriber is installed, use a known script or manual timestamps and say so.
- Work on copies in the project folder; never overwrite the source video.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
