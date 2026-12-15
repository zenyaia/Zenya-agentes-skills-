# Visual HTML Explainer

Adapted on 2026-12-14 from nicobailon/visual-explainer at commit 916b212, MIT licensed, covering its main skill and ten command templates. The upstream kit, templates, MCP server and exporters were not imported or run.

## Choose the page shape

- Use a visual page when a diagram, comparison, diff review, plan review, recap or data story would be painful as terminal text.
- Answer in chat when the answer is short, and offer the page once when a complex answer would read better as figures.
- Route by job, using compare for options, diff review for changes, plan review for requirements against a plan, project recap for state, state machine for event replay, and slides or video only when the user asks for those formats.
- Keep the user brand and design system in charge of colours and type, and use a neutral calm register only when no brand applies.

## Make figures carry the meaning

- Put the answer in the first viewport as one figure plus one sentence, with no decorative hero.
- Give each figure one claim, stated in its caption, and let labels inside the figure replace paragraphs about it.
- Draw the mechanism rather than the name, and give every arrow a verb such as writes, polls or approves.
- Draw the difference between options, showing the box or edge each option adds or removes.
- Encode state with shape, position and pattern as well as colour, and never by colour alone.
- Give every number a picture, using bars for comparison, a line for trend, a waffle for share and a dimension line for a span.
- Turn repeated cases into small multiples of the same mini diagram instead of a table of sentences.
- Animate only when motion explains a process, a state change or cause and effect, and keep static facts still.

## Write and build the page

- Lead with the takeaway in headings, keep one idea per sentence, and name things by what the reader sees.
- Build one self contained HTML file with inline styles and scripts, so it opens offline and can be shared as a single artifact.
- Keep code in a scroll container, long paths wrapping safely, and tables readable at mobile width.
- Avoid generic generated looks such as gradient blobs, glass panels, neon accents, emoji markers and numbered labels without a real order.

## Verify before delivery

- Open or render the page and inspect the first screen plus every figure for overflow, overlap and unreadable labels.
- Check that each figure states its claim, draws the mechanism and matches the source facts.
- Fix defects with small edits and render again, rather than rewriting the whole page.
- Deliver the page file with a one line summary, and say plainly when a visual check could not run.

## Limits and source

- Video export and slide conversion need extra tooling chosen for the job, and the HTML page remains the source of truth.
- Never run upstream installers, MCP servers or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
