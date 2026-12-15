# Motion Design and Lottie

Adapted on 2026-12-14 from LottieFiles/motion-design-skill at commit d77a9fc, MIT licensed. This skill directs motion, and the implementation skills build it.

## Decide before animating

- Name the emotional target, the micro story and the craft approach before choosing any duration or curve.
- Pick one motion personality per project and hold it, using premium restraint for institutional pieces, corporate clarity for product UI, and energetic overshoot only where the brand asks for it.
- Define a signature easing, three durations for quick, standard and slow movement, and one entrance pattern, then reuse them across the piece.
- Give every scene a hero element, a secondary layer and a quiet ambient layer, and remove motion that carries no meaning.

## Time and choreograph

- Keep micro feedback near 80 to 180 milliseconds, card movement near 200 to 350, page or scene changes near 400 to 600, and reserve longer timing for a deliberate reveal.
- Make entrances decelerate and exits accelerate, keep on screen movement smooth at both ends, and make entrances a little longer than exits.
- Scale duration with distance, and keep total stagger under half a second for interface work.
- Move no more than a third of the visible elements at once, lead with the hero, and keep entry directions spatially consistent.
- Use the minimum properties that tell the story, usually position with opacity, adding scale or rotation only for emphasis or depth.

## Apply it to the medium

- Hand the timing table to GSAP for web scenes, to Remotion for frame based video, and to CSS only for simple state changes.
- For a Lottie or dotLottie deliverable, confirm the player, file size budget, loop behavior and reduced motion fallback before producing the file.
- For social video, put the hook and the pain in the first seconds, sync card changes to the voice, and keep sound effects discreet and purposeful.
- Check the result at full speed and frame by frame at transitions, looking for popping, cropped letters, dead time and motion that fights the reading order.

## Limits and source

- No LottieFiles Creator connection is set up here, so rendered Lottie exports need a tool or library chosen and approved for that job.
- Never run upstream installers or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
