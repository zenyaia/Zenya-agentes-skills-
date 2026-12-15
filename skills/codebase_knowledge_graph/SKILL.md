# Codebase Knowledge Graph

Adapted on 2026-12-14 from Lum1104/Understand-Anything at commit 0d4ee57, MIT licensed, covering its nine skills. The upstream plugin, dashboard and analysis scripts were not imported or run.

## Scope the map before scanning

- Confirm the target directory, the question the map must answer, and the areas to exclude, such as tests, generated files and vendored code.
- Warn that a first full analysis of a large codebase is expensive, and scope to a subdirectory when the question allows it.
- Report progress by phase and batch on large work, so the user always knows the current state.
- Keep generated graph data in a dedicated folder inside the project, and never overwrite source files with analysis output.

## Build the graph in layers

- Inventory files, languages and entry points first, then extract structure such as functions, classes, imports and dependencies.
- Summarise each node in plain language tied to its source, and record relationships with the evidence behind them.
- Group nodes by architectural layer, such as interface, service, data and utility, and keep the legend visible.
- Add the business view separately, mapping code to domains, flows and steps in the language of the operation.
- For a knowledge base, extract links and categories first, then surface entities, claims and implicit relationships as their own layer.
- Update incrementally after the first map, reanalysing only changed files and recording the commit or date the graph describes.

## Make the graph teach

- Order a guided tour by dependency, so a newcomer learns the system in a sequence that builds.
- Support search by name and by meaning, and answer questions from the graph with paths back to source files.
- Explain one file or function in context, naming its callers, callees and the flow it belongs to.
- Analyse diff impact before a commit, naming the parts a change touches and the ripple paths to check.
- Generate an onboarding guide from the tour when a new person or agent must start safely.
- Adjust detail to the reader, giving a manager the domain view and an engineer the structural view.

## Verify the map

- Validate graph integrity, checking orphan nodes, broken links and summaries that drift from source.
- Spot check high impact nodes against the code, and label inferred relationships as inferred.
- State coverage plainly, including excluded areas, languages not parsed and stale areas after code changes.

## Limits and source

- The upstream dashboard and pipeline need their plugin built with Node and pnpm, so maps here are produced with local tools and delivered as data plus a readable page or report.
- Never run upstream installers, hooks or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading repositories, diffs and pull requests that feed the graph.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
