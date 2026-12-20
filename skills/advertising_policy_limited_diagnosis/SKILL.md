# Advertising Policy Limited Diagnosis

## Read the exact restriction before changing anything

- Read the policy status on each campaign, ad group, ad, keyword and asset, and record the exact status, restriction text and geography shown, because eligible but limited, under re-review and disapproved need different next steps.

- Separate advertiser verification from ad approval in every report, since a verified advertiser can still have every ad limited by policy.

- Treat a guessed trigger word as a hypothesis until the status text or a controlled change supports it, and say so plainly instead of presenting the guess as the cause.

- Compare a campaign type that delivered with one that did not before drawing a conclusion, because delivery in one format does not prove which term or classification blocked another format.

## Audit every surface the classifier reads

- Audit keywords, ad copy, sitelinks and other assets, the final URL and every landing page section together, including plan names, pricing wording, feature lists and footer text, since one section can keep the classification the ads were cleaned of.

- Check paused history before reporting the account clean, and state whether old keywords and ads still carry the removed terms even when they no longer serve.

- Read the current official policy for the named restriction before the next campaign is built, and turn it into a short pre-launch checklist for copy, keywords and landing page wording that later campaigns reuse.

- Swap a risky term for wording that keeps the same meaning for the buyer, and list each swap with where it was applied so the user can judge whether the offer still reads correctly.

- Prepare negative keyword lists as a guard against irrelevant matching, not as a cure for a policy classification, and get the user decision before applying a broad list that could block wanted intent.

- Record a targeting snapshot whenever you create or audit a campaign, covering age, gender, income, audience segments, location and presence mode, language, devices and schedule. State no segmentation explicitly where a dimension is open, so a later question about who the campaign targets is answered from the record and rechecked live only when it may have changed.

## Choose between editing, appealing and waiting

- Edit first when a real policy problem exists on a surface you control, then request re-review or appeal with the dated facts of what changed.

- Write the appeal around what the business actually is and is not, the verification already completed and the cleanup already made, without claiming a trigger you have not proven.

- Check the formal policy appeal history separately from any support case. A support form that became an escalated email case is not a formal appeal in the policy queue, so cite the open case to avoid a duplicate and name which of the two routes is still missing.

- Never duplicate a limited campaign to route around review, and explain that a copy inherits the same classification and can read as circumvention.

- When the user still orders a new campaign after that warning, state the consequences before creating it and then execute the exact scope without relitigating. Name the summed daily ceiling if every campaign releases together, any geographic overlap with the campaigns kept running and the inherited restriction to expect, keep the existing campaigns untouched, and verify the new campaign status and budget after creation.

- Treat a user decision to delete or pause that campaign as pending until the live account shows it gone or paused. Report the ceiling that still applies while it remains enabled, and do not claim the deletion happened from the decision alone.

- Give no delivery date the platform has not given, and report impressions, clicks, spend and conversions for the exact period checked so zero delivery is visible rather than implied.

- Recheck the live status after each edit, appeal and stated review window, and report whether the restriction text itself changed instead of repeating that the cleanup was done.

## Available connectors

- [Ryze AI](/opt/hatch/connectors/ryze_ai/CONNECTOR.md) for auditing Google Ads and Meta ads spend and search terms when it is connected.

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for Meta ad accounts, policy checks and campaign reads.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google Ads](https://ads.google.com/) for campaign, keyword, asset and policy status when no connector covers the account. Carry the account, campaign names and date range into `browser.browse`, and verify the exact restriction text and delivery figures there.

## Alternatives for better results

- Keep a dated log of status text, edits and appeals for the account, so the next diagnosis starts from what already failed instead of repeating the same word swaps.

- Test one genuinely different clean campaign structure at a time when the user approves it and the platform rules allow it, changing a single factor so the result teaches which surface mattered, and never use the test as a copy that routes around review.
