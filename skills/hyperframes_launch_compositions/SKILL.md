# HyperFrames Launch Compositions

Adapted on 2026-12-15 from heygen-com/hyperframes-launches at commit d7ac35069d74a3a437780579b3b7fe2f3eeace5f, Apache License 2.0 for HeyGen-authored composition source/config/docs only (bundled media, brand assets, fonts and third-party software excluded per its README/NOTICE). Original kept read-only in `~/workspace/agent-skills-import/src4/hyperframes-launches/`; method below is an own-words adaptation, no upstream code, assets or copy reused. It contains 0 SKILL.md modules: 20 standalone launch-video projects, used here as worked examples of structure, not as templates to clone.

## What this adds beyond existing skills
- `remotion_video_production` already renders programmatic video and `hypit_video_direction` already directs from a reference; this adds the launch-film project anatomy: one folder per film with a top-level composition, scene-level compositions, a shot-by-shot storyboard, a script, a handoff note and machine-readable metadata (duration, resolution, fps).
- `gsap_web_animation` / `motion_design_lottie` cover animation mechanics; this adds how a product-launch film is decomposed into named beats (hook, diagnosis, missing layer, build, flow, close) before any animation is written.
- Rebrandable/variable templates as a concept: separate the fixed motion system from swappable brand tokens, copy and media slots, so one approved structure can produce variants without redesigning.

## Method
- Write the storyboard before building: format, duration ceiling, voice direction, sound direction, then beat by beat with time window, spoken line, concept, camera move and what the viewer should feel; economy of words, pauses are designed, not leftover.
- Keep one composition per scene and one top-level composition that sequences them; a scene owns its layout and motion, the top level owns order, timing and audio.
- Time voice first: keep a word-level transcript/timing-cue file next to the project and anchor scene changes and reveals to spoken cues, not to guessed seconds.
- Treat captions as their own composition layer with explicit overrides, checked against the voice track, never burned in as an afterthought.
- Verify with stills: render snapshot frames at beat boundaries and a contact sheet, inspect hierarchy, text fit and seams, then watch with sound before calling it done.
- Keep a handoff note per project: what is finished, what is placeholder, where assets came from and what rights they carry; generated renders stay out of the source tree.
- For Zenya: slim/clean, one large visual per scene, official colors only (DeepPurpura #030316, MagnumPurple #C783FE, white), official logo in high resolution, real system screens with client data blurred, no invented price, metric, channel or result, and copy shown to the user before production.
- Implement locally at zero cost first with the existing Remotion/ffmpeg route; the HyperFrames CLI is an alternative renderer only if the user explicitly approves installing/using it.

## Limits
- Never run the upstream CLI, installers, npx packages or project scripts, and never pull its Git LFS media into a Zenya piece: bundled logos, photos, audio, video, screenshots and fonts are not Apache-licensed and belong to their owners.
- Launch examples are other brands' films: borrow decomposition and QA habits only, never their layouts, copy, frames or brand assets; reference is structure inspiration, not reproduction.
- Paid voice, music, generation or cloud rendering only with the user's explicit decision on service and budget; local rendering is the default.
- Never publish without the user's approval; a finished render is a draft until approved.
