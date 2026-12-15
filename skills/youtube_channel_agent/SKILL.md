# YouTube Channel Agent

Adapted on 2026-12-14 from Jakeschincariol/youtube-agent-skill at a2feb21, MIT. The method below is a local adaptation, not a copy of the upstream files.

## Method
- Keep a voice profile for the channel and read it before writing anything.
- Scripts: generate five hooks from proven formulas, score them, and structure retention beats before drafting.
- Packaging: title and thumbnail are one pair; the thumbnail must add information, never repeat the title.
- Editing: turn a transcript into a cut list with dead-air removal and chapter timestamps.
- Analytics: find outliers by multiple over the channel own median, read retention curves for the exact drop second, and end every audit with one correction to make first.
- Shorts, SEO, comments and planning each get their own pass; nothing is published without the user order.
## Limits
- Adapted method only with local files and public data the user provides or approves reading; never scrape behind a login.
- Hook scores and benchmarks are heuristics, not predictions; date every benchmark used.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
