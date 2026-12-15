# Remotion Video Production

Adapted on 2026-12-14 from remotion-dev/skills at commit 5aa7ec5, covering its 14 modules. The method below is a local adaptation, not a copy of the upstream files.

## Route the work

- Choose Remotion when the video is templated, data driven or likely to repeat with new copy, numbers, screenshots or languages.
- Choose a simpler editor or ffmpeg route for a one off cut of existing footage, and say why before building a project.
- Load the motion design skill for timing and easing, the marketing skill for hook and script, and the spoken video skill when narration or an avatar carries the piece.
- Map the upstream modules to the task before coding, using create and markup for a new composition, captions for subtitles, multimedia for metadata and trimming, maps for routes, elements for reusable components, render for export, studio for preview, docs for current APIs, and license, upgrade, interactivity and SaaS only when the task names them.

## Build the composition

- Confirm format, duration, frame rate, safe areas, copy, voice, music rights and the exact call to action before writing scenes.
- Model time in frames from one timing table, so scene starts, captions, audio cues and transitions cannot drift apart.
- Build each scene as a small component driven by props, and keep brand tokens, type scale and spacing in one shared place.
- Animate with frame based interpolation and spring motion, and check the first, middle and last frame of every scene as stills before a full render.
- Keep text whole inside its card with margin at the final export size, and never let a transition crop letters or logos.
- Use official logo files at high resolution, blur real client data in product screenshots, and invent no metric, price, channel or result.
- Add captions as timed data rather than burned guesses, and check caption timing against the actual voice track.

## Preview, render and verify

- Preview the composition and inspect contact sheets of scene stills before rendering the full file.
- Render only when the user asked for the file or the approved piece needs it, then probe the output for duration, dimensions, frame rate and audio.
- Watch or sample the rendered file at scene boundaries, and fix sync, overflow, silence and abrupt cuts in the source before rendering again.
- Deliver the video file itself with its duration and format, and keep the project so the next version reuses the template.

## Limits and source

- Node is available in this workspace, but a Remotion project still needs its packages installed per project, which takes time and network access.
- Check the current Remotion license terms before commercial scale use, since the skills repository carried no root license file and the product has its own terms.
- Never run upstream installers or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
