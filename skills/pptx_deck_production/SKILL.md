# PPTX Deck Production

Adapted on 2026-12-14 from anthropics/skills pptx at commit c82f95b, Apache 2.0 licensed. The upstream helper scripts were not imported or run, and the documents skill owns the local production route.

## Structure the argument first

- Give each slide one message, open with the main point, preview the sections, and close with a decision or next steps.
- Size a live deck to the talk, and let a pre read carry more of the narrative on the slide.
- Map content onto varied layouts, and never put every section on the same title and bullets frame.
- Put speaker notes in the notes field, never in a text box on the slide.

## Build an editable deck

- Set the slide size before adding slides, and remember coordinates past the edge are written rather than clamped.
- Build on a theme with named layouts and placeholders, so the deck can be restyled in one place and edited in PowerPoint.
- Use scheme colours and theme fonts consistently, with one dominant colour, supporting tones and one sharp accent.
- Keep charts native when PowerPoint can chart them, with titles, data labels, palette colours and a quiet frame.
- Avoid accent stripes, decorative colour bars, centred body text, low contrast and text below readable sizes.
- When editing a template, do structural work before content edits, delete whole unused groups, and check for leftover placeholder text.

## Prove the file

- Extract slide text and check order, typos, missing content and placeholder leftovers.
- Validate the package structure, and baseline validation against the original when the deck came from a template.
- Convert slides to images and inspect every one for overflow, overlap, alignment, margins and contrast.
- Remember font substitution can distort preview fit, so leave slack on fonts outside the safe Office set.
- Deliver the deck file itself and say which checks actually ran.

## Limits and source

- Python pptx tooling is not installed in this workspace, so production uses the documents route or a library approved for the job.
- Never run upstream scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for storing and sharing the finished deck when the user asks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
