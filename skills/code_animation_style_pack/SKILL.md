# Code Animation Style Pack

Adapted on 2026-12-15 from artemnovitckii/claude-animation-skills at commit e225238, MIT licensed (16 skill folders). Method rewritten locally; no upstream text, templates, engines, fonts or scripts are copied or run.

## What this adds

- A catalogue of self-contained animated-explainer styles rendered entirely in code, each driven by a small declarative spec (idea, words, numbers, colours) fed into a reusable scene template: flat-vector space explainer, paper-collage map explainer, line-art growth metaphor, stick-figure story, exploded product breakdown with labels, single-line count-up graph, hairline minimal steps, self-drawing map route, voxel/block build, low-poly 3D scene, retro game-world scenes, life-sim cutaway, quiet horizon launch film and voice-timed 3D cartoon explainer. The value is the style-to-story matching and the spec-driven reuse, not any one look.
- A two-tier production expectation: quick silent vertical pieces (spec in, animation out, contact sheet with platform safe area marked) versus full explainer reels (script, voiceover, word timings, timed captions) that deserve a working session and approval rounds. State which tier a request is before building.
- A shared-kit idea: people, props, rooms and worlds are reusable parts; changing words/numbers is cheap, a new story reuses the kit and needs scene-writing rounds. Keep Zenya kits as our own components in Remotion, with official colours DeepPurpura #030316, MagnumPurple #C783FE and white, slim/clean layouts and varied composition.
- Voice-timed animation where narration exists: word timings drive captions and reveals, pronunciation is directed in the script (Zenya spoken as Zênia, no CRM acronym in speech), and captions follow reading rhythm without covering the hero visual.

## Build and verify

- Implement locally at zero cost first: remotion_video_production for templated vertical video, gsap_web_animation for 2D web-style scenes, motion_design_lottie for timing, viral_hooks for the opening, and vertical_video_editing for safe areas and finish checks. Three-dimensional scenes need a library chosen and approved for that job; do not assume one is installed.
- Match style to message and brand before choosing novelty: for Zenya, prefer clean explainer, breakdown, graph and minimal-step shapes over game parody looks, unless the user expressly asks for that exception.
- Deliver a contact sheet with safe areas alongside the video, check stills for cropped text and label collisions, and probe duration, dimensions, frame rate and audio before presenting.
- Numbers in graph/count-up pieces are exactly the user confirmed values, or visibly labelled illustrative; never invent growth, followers, revenue or results.
- Never publish without the user approval required by the standing rules.

## Limits

- Adapted method only: never run upstream installers, setup scripts, engines or package installs, and never download voice models, fonts or assets without the user explicit decision; local text-to-speech or paid voice/API use needs that same decision on service and budget.
- Style names that evoke third-party games, studios or creators are descriptive shorthand only: no logos, game files, footage, characters or trade dress of Sony, EA, Roblox, Anthropic, Vox, Mojang, Kurzgesagt, Dan Koe, Zack D. Films or similar are reproduced, and no affiliation is implied.
- Fonts, maps and data used in a real piece need their own licence/source check at that time; nothing upstream is bundled into Zenya work.
