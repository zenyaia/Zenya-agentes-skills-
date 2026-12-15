# Raw Take Reel Editor

Adapted on 2026-12-15 from kurbaitaev/ghost-editor at commit 3f0fd7d, MIT licensed (1 root SKILL.md plus 1 bundled publishing skill, 20 style recipes and a large script library). Method rewritten locally; no upstream text, scripts, recipes, media libraries or installers are copied or run.

## What this adds

- A full raw-take-to-reel pipeline discipline beyond cutting silences: normalise the take, transcribe every attempt with word timings, map restart phrases, choose the best fluent take of each sentence (later takes usually win, one-breath runs stay whole), cut on word boundaries with small breath margins, then audit the rough cut by re-transcribing it to catch merged restarts, fillers and clipped words a first transcript hides.
- Face-aware layout: track where the face, chin and card band sit, then place captions, cards and reactions around the face inside platform safe areas, never covering it. Captions say only what the speaker said; reactions/memes land on or just after the punchline, never before it.
- A named-style recipe system: many distinct editorial looks (clean OS/phone-UI, list over B-roll, podcast cards, screen-behind-head tutorial, vector explainer, whiteboard, step deck, product page, caption news, news package, telestrator, data story, paper collage and more) plus one-word presets, each recipe being a reusable builder so a new reel is a short generator, not new code. For Zenya, translate any chosen look into DeepPurpura #030316, MagnumPurple #C783FE and white, slim/clean, official logo, varied layouts — a style name is a structure, not permission to copy another creator surface.
- Approval gates with evidence: an approval sheet with a frame at every cut/beat before building out, scored B-roll candidates shown before use, a phone-size preview before the master render, and a final QA summary (pauses, sound levels, caption size, B-roll budget, face coverage, A/V lengths). At most a few fix-and-rerender rounds, then report what remains.
- Cost discipline for agent work: one fresh helper/context per reel, generator files as the state instead of long transcripts, overview contact sheets instead of single frames, and little new code per reel — reusable parts go into the shared kit.

## Build and verify

- Implement with existing local skills at zero cost first: aggressive_video_cutting and reel_talking_head_edit for take/pause work, vertical_video_editing and short_clip_reframing for framing, remotion_video_production and motion_design_lottie for scenes/captions, color_grading for the plate, viral_hooks for the opening. This skill adds take-selection audit, face-aware placement, recipe/preset organisation and QA gates on top of them; it does not replace them.
- B-roll and pictures: prefer the user own footage and licensed/CC0 sources with a manifest; every insert is checked against the spoken line and people rules the user actually set, conformed to the speaker plate, and shown for approval. Never invent people rules, metrics, prices or claims.
- Sound: voice level consistent, effects discreet under the voice, music only with a clear licence; Zenya spoken pieces keep pronunciation Zênia and avoid the CRM acronym in speech.
- Never publish or schedule anywhere without the user explicit approval of the exact file, caption and time; a preview/dry-run always comes first.

## Limits

- Adapted method only: never run upstream installers, update checks, setup scripts, script library, media-library downloads or publishing integration, and never connect an API key, cloud vision check, voice service or social scheduler without the user explicit decision on service, data sent and budget.
- Upstream assumes a Mac/Apple-silicon toolchain with heavy optional downloads; none of that is installed here by this adaptation. Transcription, face tracking, matting or denoise tools are chosen per job from what is already available locally, or proposed first with cost/size stated.
- Demo clips, memes, music, emoji and style assets from upstream are not reused; Zenya pieces use own or clearly licensed material only.
