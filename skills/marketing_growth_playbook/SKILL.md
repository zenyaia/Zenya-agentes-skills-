# Marketing Growth Playbook

Adapted on 2026-12-14 from coreyhaines31/marketingskills at commit 913b902, MIT licensed, mapping its 53 modules into one routed playbook. Saved user rules on claims, prices, channels, caps and opt outs always win over generic tactics.

## Start from product truth

- Build or read the product marketing context first, covering product, audience, jobs, pains, competitors, differentiation, objections, customer language, voice and proof.
- Use verbatim customer language where it exists, and mark every unproven claim, price, result and integration as unconfirmed rather than publishing it.
- Choose the module by job, using copywriting and copy editing for pages, social and video for organic content, ads and ad creative for paid media, seo audit, ai seo, schema and site architecture for search, cro, signup and onboarding for conversion, analytics, attribution and conversion tracking for measurement, and prospecting, cold email, revops and sales enablement for outbound and sales.
- Keep strategy modules in their lane, using marketing plan, ideas, psychology, customer research, competitors, pricing, offers and launch when the decision itself is the deliverable.

## Create content that earns attention

- Lead with a specific hook tied to a real pain, number or story, and avoid generated sounding formulas filled with generic claims.
- Build social around a few content pillars, one niche and one idea per piece, with a clear keyword or action call to action.
- Choose video format by job, using programmatic video for repeatable templates, screen recording for proof, avatar or voice for explanation, and generated footage only where filming is impractical.
- Write ad creative in angles and hooks that can be tested, and judge winners by measured conversion rather than taste alone.

## Measure and improve honestly

- Define the conversion, tracking event and decision rule before spending, and check that tracking fires before judging a campaign.
- Read tests with sample size and time window in view, and never declare a winner from noise.
- Respect platform limits, consent, caps and opt outs in every outbound or social routine, and stop when a platform signals spam or a limit.
- Log what was tried, what the numbers showed and what changes next, so the next piece starts from evidence.

## Limits and source

- Partner tool integrations in the upstream repository were not connected, and no marketing account data is read without the relevant connector and user approval.
- Never run upstream installers, CLI tools or scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading and publishing approved organic content.

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for Meta ad account reading and campaign work within its permissions.

- [Ryze AI](/opt/hatch/connectors/ryze_ai/CONNECTOR.md) for marketing account analysis when its plan allows the needed data.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
