# UI UX Design System

Adapted on 2026-12-14 from nextlevelbuilder/ui-ux-pro-max-skill at commit 8b1c526, MIT licensed, including its companion areas of design system, UI styling, brand, banner design, slides and multi domain design. The searchable upstream database and its search script were not imported or run.

## Work in priority order

- Fix accessibility first, with contrast of at least 4.5 to 1 for body text, visible focus, keyboard paths, labels for icon controls and meaningful alt text.
- Protect touch and interaction next, with targets near 44 pixels, clear spacing, loading feedback and no hover only paths.
- Hold performance and layout stability, reserving space for media, lazy loading below the fold and avoiding horizontal scroll.
- Match style to product type, keep one consistent visual system, and use real SVG icons rather than emoji as interface icons.
- Build mobile first with fluid layout, readable type, semantic colour tokens and no fixed width containers that overflow.

## Build a system, not screens

- Extract product type, audience, style keywords and the real implementation stack before recommending anything, and never assume a stack.
- For a new page or product, define pattern, palette, typography, spacing, effects and anti patterns as one design system before components.
- Tune variance, motion and density deliberately, using spacious low density for marketing pages and denser layouts for dashboards.
- Keep page overrides subordinate to the master system, and read the existing master before regenerating or replacing it.
- Export tokens as CSS variables or design token JSON when the project will reuse them, instead of copying hex values by hand.

## Check the details that break trust

- Give forms visible labels, errors beside the field, helper text and progressive disclosure instead of placeholder only labels.
- Keep navigation predictable with clear back behaviour, deep links and a small number of primary destinations.
- Give charts legends, tooltips and accessible colours, and never encode meaning by colour alone.
- Run a final pass on contrast in both themes, safe areas, focus order, reduced motion and small screen layout before delivery.

## Limits and source

- Recommendations here come from the adapted rules, not from a live query of the upstream database, and any claim about a specific upstream style or palette needs verification first.
- Never run upstream installers or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- [Figma](/opt/hatch/connectors/figma/CONNECTOR.md) for inspecting designs, components and variables before implementation.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
