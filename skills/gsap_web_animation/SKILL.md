# GSAP Web Animation

Adapted on 2026-12-14 from greensock/gsap-skills at commit aed9cfd, covering core, timeline, ScrollTrigger, plugins, utils, React, frameworks and performance. The upstream repository is MIT licensed and states GSAP and its plugins are free, including commercial use.

## Choose the animation system

- Prefer GSAP for sequenced timelines, scroll driven scenes, SVG motion and animation that must pause, reverse, scrub or respond to input.
- Prefer plain CSS for a single hover or fade that needs no sequencing or runtime control.
- Load the motion design skill first to set emotional intent, duration and easing, then implement that decision in GSAP.
- Register each plugin once, and import only the plugins the page actually uses.

## Build timelines that stay controllable

- Sequence with one timeline and position labels instead of chained delays, so the whole scene can be retimed in one place.
- Animate transform aliases and autoAlpha before layout properties, and avoid animating width, height, top or left.
- Set explicit start and end states for entrances that repeat or reverse, and watch immediate rendering when several from tweens target one property.
- Scope selectors to the component or section, and clean up contexts, ScrollTriggers and listeners when a framework component unmounts.
- Refresh ScrollTrigger after fonts, images and layout changes settle, and test pinning and scrubbing at mobile and desktop widths.
- Use stagger budgets that finish quickly, and keep no more than a third of the visible elements moving at once.

## Protect the experience

- Honor reduced motion with a still or gently faded state that keeps every message and control usable.
- Keep content readable before animation runs, so a script failure never leaves a blank page.
- Check keyboard focus, touch targets and text contrast after motion is added, since movement can hide all three.
- Test in a real browser at the widths the user cares about, and confirm the animation runs there rather than only in code.

## Limits and source

- GSAP runs in the browser, so a static export or a page that blocks scripts needs a CSS or still fallback.
- Never run upstream installers or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
