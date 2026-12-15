# Algorithmic Art with p5

Adapted on 2026-12-14 from anthropics/skills algorithmic-art at commit c82f95b. Create original work and never copy a living artist style or a reference piece.

## Write the philosophy before the code

- Name the generative movement in one or two words and describe how noise, particles, forces and time express it.
- Find the subtle conceptual seed in the request and weave it into parameters and behaviour rather than literal imagery.
- Decide what the viewer should feel, what accumulates or changes over time, and where controlled chaos must stay bounded.

## Build a reproducible system

- Seed every random and noise source, and expose seed plus the few parameters that truly change the piece.
- Let the philosophy choose the algorithm, such as flow fields for organic emergence, phase interference for harmonic order, or recursive subdivision for self similarity.
- Tune palette, density, line weight and composition as one system, and check balance at thumbnail size and at full size.
- Keep performance smooth when animated, and provide a still export of the approved seed.
- Present an interactive viewer with seed and parameter controls when exploration is part of the deliverable, styled to the project rather than a borrowed template.

## Apply it to brand work

- Constrain generative backgrounds to the approved brand palette and keep them quiet behind text, logos and product screenshots.
- Generate several seeds, present a contact sheet, and freeze the approved seed so later exports match.
- Check that no generated shape imitates a known logo, letterform or third party mark.

## Limits and source

- The upstream template and branding were not imported, so viewers are built in the project identity instead.
- Never run upstream scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
