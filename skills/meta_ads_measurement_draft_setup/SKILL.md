# Meta Ads Measurement, Lead Form and Draft Setup

## Resolve assets and session before building

- Resolve the ad account, business portfolio, Page, Instagram account, messaging destination and dataset or pixel first, and confirm the account can actually select each asset it will need. An asset the user owns is not proof the ad account holds advertising permission for it, and an empty asset list is a permission finding to report, not a reason to publish around it.

- Treat reconnecting an expired ad account connection and activating the right account as two separate states. After a reconnect, read back which business portfolio and ad account are actually active, how many accounts are active under each, and whether leads that arrived from ads are now identified with their campaign. A green checklist can sit beside unidentified leads when the active account belongs to a different portfolio than the one that ran the ads, so name that mismatch and never switch the activation without the user choosing which account is correct.

- Use the Meta connector route by default and follow its campaign, audience and signals guidance. Use `browser.browse` on Ads Manager or Events Manager only when the user explicitly asks for the website for this task, and say which route the work is running on.

- Check for an existing pixel or dataset before creating one, since a second pixel on the same site counts events twice. Report the existing dataset, whether it has ever received events and whether the domain is added and verified, as three separate facts.

- Never tell the user they can leave or switch off their device until the destination session is authenticated, inside the manager and the work is actually running there. A session on the user device does not transfer to a cloud browser, and a fresh session can demand login approval or a confirmation code that only the user can give.

- When the user has to leave before that point, checkpoint the exact state instead. Name what is saved, what is paused, what still needs their verification or upload and where the summary will wait, and keep every campaign unpublished in the meantime.

## Configure measurement and prove events arrive

- Extend the existing pixel setup on every page of the live site version without adding a second base snippet, and map each event to a real user action, such as page view, lead form submit and messaging click. Keep other measurement tags already on the page intact and say so when another platform review is running on the same site.

- Treat code confirmed on the live page and events received by Meta as different states. Prove receipt in test events or diagnostics by triggering each action, and report a processing delay as unproven until an event actually appears.

- Add domain verification, advanced matching and the dataset connection to the ad account as their own checklist items, and prepare any site file the user must upload themselves with the exact step that remains theirs.

- Plan the Conversions API as the server twin of the pixel, not a replacement. Browser and server copies of one event carry the same event name and event ID for deduplication, customer information goes only with the advertiser consent behind it, and access tokens live in secure storage, never in chat or page code.

- Turn off automatic events without code when they would duplicate the events you mapped, and never invent a value parameter for an offer sold at a quoted price. Say which objective the pixel actually serves, since a message campaign optimizes on conversations and the pixel mainly builds remarketing pools there.

## Qualify in the lead form and bridge it into the CRM

- Show the exact qualification questions before building the form, and keep them to the smallest set that separates a qualified lead from an unqualified one. When the user wants interest and contact consent, use short yes or no questions for those two decisions instead of diagnostic questions about volume, team size or current tools.

- Wire the conditional logic so a no answer ends the form as unqualified and a yes path reaches the contact step, then read the saved logic back question by question. A form that collects a no answer into the sales queue has not qualified anyone.

- Check for a native CRM integration before adding an automation bridge, and name the bridge tool, its plan limits and what each run consumes. Accepting lead ads terms, connecting the Page and granting the bridge access are user steps to request explicitly, never steps to assume done.

- Map every form field into the CRM card before the first test, including the qualification answers, source tag, destination column and an entry timestamp field when the user wants to see when the lead landed. Verify the card in the exact existing column the user named, with the answers visible inside it, not only a successful bridge run.

- Update the sales agent prompt for the new source in the same change. A lead who already answered yes twice must not be asked the same questions again, and the agent wording must match how the lead actually arrived.

- Mark every test lead as a test in the card and in the report, and check the name, email and origin before announcing a new lead. A test submitted with the business own email is not a customer, and a random test number needs the user instruction behind it.

## Return qualified leads as conversions without duplicating them

- Add the qualified lead return as its own branch so the CRM delivery stays intact if the conversion call fails. Send the conversion only for the qualification state the user defined, with the click identifier and event identifiers the platform needs, and prove it in the platform test event tool before calling it active.

- Choose one route per conversion. When a bridge already returns the qualified lead to Meta, do not also configure the CRM native pixel return for the same event, since two routes teach the platform from duplicated conversions.

- Explain primary and secondary conversion actions in plain words before changing either one. A primary action steers bidding and a secondary action only observes and reports, so a new offline signal starts secondary beside the proven primary until real volume justifies promoting it.

- Never fire a false conversion into a live ad account to prove the pipe. Verify the mapping, identifiers and test event route, and state plainly that final proof waits for the first real qualified lead or meeting.

- Build campaign reporting from what the CRM actually holds, such as leads by source tag and column, and say which media metrics stay in Ads Manager. A dashboard that cannot show spend or clicks must not be presented as a media report.

## Build audiences without exposing the list

- Ask the advertiser for the customer list source and consent attestation before creating a customer audience, and set only what they answer. Guessing the common value makes a false statement in their name.

- Deduplicate the supplied files where they already live and report record counts before and after, plus how many carry each identifier type. Never paste raw rows into chat or a tool call, and upload identifiers hashed only through the connector route, or through the Ads Manager file upload when the list runs to thousands.

- Report a new customer audience as empty or filling with its match state, never as size zero. Create a lookalike only from a settled source audience at the percentage the user chose, confirm the geography the platform returns instead of asking for a country, and report its filling state separately.

- Keep prospecting lists, opt outs and customer lists distinct. A researched lead file the user hands over for an audience is data for that audience only, not permission to message those people.

## Build the draft and verify what saved

- Build the campaign paused or as a draft for the user to review when that is the instruction, and treat publishing, activating and spending as separate decisions that need their own approval. A budget amount entered only because the editor requires one to save is a placeholder, and the report names it as such beside the budget range still awaiting the user decision.

- Verify each ad set after saving, not just the campaign shell. Read back the targeting, destination number or page, creative source, welcome message and keyword, and tracking parameters, since a creative that fails to attach can silently take its keyword with it.

- When existing posts cannot be selected as creatives, stop at the permission finding and name the asset that is missing. Do not force a publish, substitute a different post or report the draft complete while a named field did not save.

- Close with a done and pending list that separates saved and verified work from filling audiences, unreceived events, domain verification, asset permission, an active account mismatch after a reconnect and budget choice. Schedule a read only recheck when states are still settling, and keep that recheck free of publishing, activation and edits.

## Available connectors

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for ad accounts, Pages, Instagram accounts, datasets, audiences, paused campaign creation and current Meta help and policy.

- [Ryze AI](/opt/hatch/connectors/ryze_ai/CONNECTOR.md) for cross channel spend and traffic reads when it is connected.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep a dated setup log of dataset, domain, event receipt, audience and draft states, so a later session resumes from verified facts instead of rebuilding what already exists.

- Judge a message campaign by cost per qualified conversation and meeting once it runs, not by raw conversation count, and keep the qualification keyword per ad set so the CRM can attribute origin.
