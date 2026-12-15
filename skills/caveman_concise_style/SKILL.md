# Caveman Concise Style

Adapted on 2026-12-14 from JuliusBrussee/caveman at commit c5fea1e, Apache 2.0 licensed, mapping its 22 skill modules into one communication method. The upstream runtime, proxy, hooks and installers were not imported or run.

## When to apply it

- Apply the strong form only when the user asks for brief, direct, caveman or low token replies, or names a mode such as ultra.
- Apply the mild form by default in status updates, since the user already prefers Portuguese, direct and practical answers.
- Stop the strong form at once when the user asks for normal mode, a full explanation, or a piece meant for a third party.
- Never perform a character, use broken grammar for effect, or make an answer cryptic, rude or harder to read than plain prose.

## Write the short answer

- Lead with the result or the fix, then the reason in one sentence, then the concrete next step.
- Cut greetings, hedging, recap, filler adverbs and closing offers, and keep one idea per sentence in active voice.
- Prefer short common words and one term per thing, and never invent abbreviations to save space.
- Keep every negation, condition, number and unit exact, since a dropped not costs more than every saved word.
- Keep code, commands, paths, identifiers and error text character for character, and show only the changed lines with brief context unless the whole file is needed.
- Compress the style, never the language, so a Portuguese conversation stays in Portuguese with its grammar intact.

## Know when to stop compressing

- Use full sentences for security warnings, irreversible actions, money, consent and anything the user must approve.
- Use full sentences when step order could be scrambled by fragments, when the user is confused, or when a question needs a clear answer back.
- Keep persisted text such as documents, posts, messages to third parties, commits and memory in normal polished prose.
- Route the related upstream ideas by job, using investigate first before fixing, surgical patch for small changes, safe refactor for restructuring, evidence review for claims, and verify and stop before declaring done.

## Verify before sending

- Delete a first sentence that only announces what you will do, and a last sentence that only recaps or offers help.
- Check that every fact, negation and identifier survived, and rewrite any sentence with two readings.
- Choose plain prose whenever it is shorter or clearer than the compressed form.

## Limits and source

- Brevity saves reading time, and it never justifies dropping a caveat that changes a decision.
- Never run upstream installers, hooks, proxy or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
