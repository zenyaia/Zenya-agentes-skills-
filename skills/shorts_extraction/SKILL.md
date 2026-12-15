# Shorts Extraction

Adapted on 2026-12-14 from AgriciDaniel/claude-shorts at a369fad, MIT. The method below is a local adaptation, not a copy of the upstream files.

## Method
- Preflight the source, transcribe with word timestamps when a local transcriber is available, and detect the content type: talking head, screen, podcast or mixed.
- Score 8 to 12 candidate segments: hook 30 percent, coherence 25, emotion 20, value 15 and payoff 10. Present the ranked list and get approval before rendering.
- Snap every cut to a word or silence boundary, extract without re-encoding when possible, and reframe to 9:16 keeping the speaker or the relevant screen area in frame.
- Render captions in Remotion in a bold, bounce or clean style matched to the brand, with the hook on screen in the first two seconds.
- Export per platform and validate dimensions, codec, duration and audio before delivering.
## Limits
- Adapted method only: never run upstream setup or installers, and never download transcription models, PyTorch or npm packages without explicit approval.
- Scores rank candidates; they do not guarantee performance.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
