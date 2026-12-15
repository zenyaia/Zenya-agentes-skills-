# Herk Review-Gated Editing Pipeline

Adapted on 2026-12-15 from nateherkai/herk-edit-kit at commit 10511e5af86fc47756ea89803b397422e2d89284, MIT License for the original kit material (bundled HyperFrames skills Apache-2.0, GSAP and fonts under their own licenses, example media/brand assets without third-party rights, per its THIRD_PARTY_NOTICES). Original kept read-only in `~/workspace/agent-skills-import/src4/herk-edit-kit/`; method below is an own-words adaptation, no upstream code, cards or copy reused. Inventoried 30 SKILL.md files = 15 unique skills mirrored for two assistants (cut-silences, cut-mistakes, edit-video, gsap, hyperframes, hyperframes-cli, hyperframes-registry, hyperframes-video-beats, make-a-video, motion-showreel, short-form-edit, short-form-video legacy, style-library, video-storytelling, website-to-hyperframes).

## What this adds beyond existing skills
- `aggressive_video_cutting` and `reel_talking_head_edit` already cut silences/retakes and caption; this adds the staged, review-gated pipeline discipline: silence pass first, mistake pass second, each producing an edit decision list plus a re-timed transcript that the next stage consumes, so timing never drifts.
- `vertical_video_editing` / `short_clip_reframing` cover format; this adds beat planning for motion graphics over talking head (coverage/pacing of visual beats, lower thirds, full-screen takeovers, transcript-synced callouts) and a style-library registry idea: reusable cards with manifests, design tokens and editable slots, selected by filter instead of rebuilt.
- `viral_hooks` covers openings; this adds hook-plus-payoff planning tied to the actual footage and a preflight/validation habit (beat-sync check, footage/plan validation, media smoke test) before render.
- A notes-become-rules loop: every user correction on an edit is written back as an explicit rule in the playbook/skill, so the same note is never given twice.

## Method
- Preserve the source recording untouched; work in a per-project folder and route a single requested operation to its specialist step instead of running the whole pipeline.
- Stage 1, silences only: from a word-level transcript, trim dead air before/after speech and over-long inter-word pauses down to a natural breath, never zero-gap; do not touch words in this pass. Cut between phrases, never inside one.
- Stage 2, mistakes, review-gated: propose every stutter, repeated word, false start and retake cut with surrounding context and a reason; render only approved cuts, keep the clean take, and re-time the transcript after each stage.
- Plan visual beats against the transcript: each graphic supports the spoken line, does not cover the speaker unnecessarily, and pacing coverage is checked so long stretches are neither bare nor overloaded; one persistent visual world the camera moves through beats a pile of unrelated cards.
- Reuse before rebuilding: pick cards/templates from a registry by style and slot needs, customize tokens and copy, and replace every placeholder name, handle or statistic with verified Zenya copy before any publish.
- Sound: captions precise to the voice, B-roll that moves and proves the line, music under speech, effects synced to visible events, and an audio review pass at the end.
- Preflight before claiming done: validate plan and footage, check beat sync, probe the render (duration, dimensions, fps, audio), watch boundaries, and record lessons as rules.
- For Zenya: slim/clean, official colors only (DeepPurpura #030316, MagnumPurple #C783FE, white), official logo in high resolution, text whole inside cards, real system functionality only, no invented price/metric/result, copy approved before production, pronunciation "Zênia" and "sistema de gestão" instead of the CRM acronym in spoken pieces.
- Zero-cost local first: local ffmpeg/Remotion and a supplied or locally produced transcript; transcription/generation APIs are optional extras, never prerequisites.

## Limits
- Never run upstream installers, setup, npm/npx, sync or helper scripts, and never copy its card library, templates, example media or brand assets into Zenya work; placeholder statistics in cards are illustrative and must never ship.
- ElevenLabs transcription, Kie.ai or any paid generation/credits/API key only with the user's explicit decision on service and budget; never collect keys in chat.
- The legacy short-form scaffold is maintenance-only upstream; for new Zenya reels use `reel_talking_head_edit` / `vertical_video_editing` with the beat and review-gate habits above.
- Never publish without the user's approval; a reviewed draft is not a published piece.
