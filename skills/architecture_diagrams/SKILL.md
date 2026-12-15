# Architecture Diagrams

Adapted on 2026-12-14 from tt-a1i/archify at commit 3383334, Apache 2.0 licensed, covering its main skill and pull request companion. The upstream renderer, viewer and validators were not imported or run.

## Choose the diagram type by the question

- Use architecture for components and boundaries, workflow for process and gates, sequence for calls over time, and dataflow for pipelines and lineage.
- Use lifecycle for states and retries, ERD for tables and keys, class for types and relations, tree for containment, timeline for events on a clock, and waterfall for where time went.
- Read Mermaid input for topology and meaning, then author a fresh diagram instead of copying its styling.
- Use a one page explainer when the answer needs conclusion, panels, tables and diagrams together, and only when the user asks for a page or accepts the offer.

## Ground the diagram in evidence

- Trace the real repository, documents or system description before drawing, and cite the source behind each component and relationship.
- Show the main journey and the branches that change behaviour, and state the abstraction level and what was deliberately omitted.
- Name nodes for the reader, keep relationship labels short and verbal, and leave room for the labels before fixing positions.
- For an ERD, show every physical column with type and key role, and group tables by functional domain.
- For a pull request, mark what changed on the diagram and separate changed, added and removed parts clearly.
- Ask for missing personal or business facts instead of inventing dates, amounts or rules.

## Build and validate the artifact

- Author the diagram as structured data first, then render one self contained HTML file that works offline in light and dark themes.
- Validate the data against its schema, check routes and crossings, and inspect the rendered page in a browser at reading size.
- Follow the arrows from the starting point through each branch and return, and repair any broken reading path.
- Export a static image for a README or document, and keep the interactive HTML for exploration and sharing.
- Add a guided story or video only when the user asks for a walkthrough, keeping captions tied to the diagram state.

## Diagnose before refactoring

- For repository health, map module coupling, dependency cycles, layer breaks and complexity hotspots with source links.
- Present findings as scoped observations with evidence, and separate measured facts from inference.
- Verify the source again before editing code, and rerun the analysis and project tests after a change.

## Limits and source

- Without the upstream renderer, diagrams here are built with local HTML and SVG tools and checked visually, so exact upstream validation receipts are not available.
- Never run upstream installers or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading repositories and pull requests that ground a diagram.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
