# Reel Talking Head Edit

Adapted on 2026-12-14 from artemisln/edit-reel at 56631f1, MIT. The method below is a local adaptation, not a copy of the upstream files.

## Method
- Work in three passes: clean cut, captions and motion, sound finish.
- Pass 1: detect silences and retakes, keep the last complete take of each line, trim and join with ffmpeg trim and concat, then crop and scale to 1080x1920 keeping the speaker in the safe area.
- Transcribe with word timestamps when a local transcriber is already available; when the script is known, align captions to the known words and verify against the audio. Review brand names before rendering: Zenya is spoken as Zênia and the acronym CRM is not spoken.
- Pass 2: burn or render word-by-word karaoke captions in the brand type, add subtle 1.08 to 1.10 zooms on emphasis and image overlays only where they explain the line. Keep letters whole inside their cards.
- Pass 3: mix discreet slide or pop effects under the voice, never repeating the same effect back to back and never covering words.
- Companion modes: clean raw footage with team talk removed, join screen recordings for playback capture, record clean product demos, sponsored cuts that never touch the voice, and shot lists from a script.
## Limits
- Adapted method only: never run the upstream scripts, installers or browser automation, and never download a transcription model or package without the user explicit approval.
- Check the first, middle and last frames, caption sync and audio levels before delivering.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
