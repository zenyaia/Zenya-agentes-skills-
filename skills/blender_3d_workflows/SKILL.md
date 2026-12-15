# Blender 3D Workflows

Adapted on 2026-12-14 from EL4CTEO/blender-skills at commit ab56338, MIT licensed, covering its 32 specialist modules from core routing to workflow recipes.

## Establish the target first

- Confirm whether the work is a live open scene, a saved blend file or a new asset, and never reset a live session to get a clean context.
- Record units, frame range, camera, exact object names, linked libraries and the delivery format before changing anything.
- Work on a copy and keep the source intact, passing each saved working file to the next stage.
- Route to the specialist that owns the next decision, such as hard surface modeling, sculpting, retopology and UV, PBR materials, geometry nodes, rigging, animation, camera framing, lighting, rendering, compositing or export.

## Build with checks between stages

- Finish geometry with topology, UV, weight and missing texture checks plus multi angle previews before materials are judged.
- Reserve headline and safe areas in the camera across the whole shot, and report the tightest frame at each edge.
- Light for the delivery background and brand palette, and keep a removable grade separate from the scene lighting.
- For animation, sample the full clip rather than the rest pose, and check loop boundaries and deformation at the worst frame.
- Reimport every export and compare dimensions, morphs and animated vertices against the source before calling it delivered.
- State plainly which render, import and target engine checks actually ran, and which remain outstanding.

## Use it for brand work

- Prefer a real product mockup with depth, perspective and shadow over a flat pasted rectangle when the brief asks for 3D.
- Keep official logos as flat official artwork placed in the scene, and never ask a generator or a model to redraw a known mark.
- Render proof stills before a sequence, and confirm render time and resolution against the deadline and the machine.

## Limits and source

- Blender is not installed in this workspace, so this skill currently plans, briefs and quality checks 3D work, and execution needs Blender installed here or the work done on a machine that has it.
- The upstream pack targets Blender 5.2 LTS and 5.3, so confirm the installed version before using version specific guidance.
- Never run upstream installers or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
