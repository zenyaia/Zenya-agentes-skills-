# Evaluate a Marketing Tool Against the Incumbent System

## Audit the incumbent before recommending the new tool

- Clarify the job before designing the architecture. Confirm whether the user means their own campaigns or competitor campaigns, and whether the outcome is sending, pipeline management, attribution, a recurring ranking or something else.

- Read the saved map of the incumbent system first, then audit the exact capabilities in question live and read only before comparing. Check the CRM, the email sending path, automations, campaign sync, reporting and attribution in the panel the user already runs, not only in the new tool.

- Report existence, configuration and proven use as three separate states. An email area and a send block in a flow do not prove a connected domain, a registered sender or a single delivered message, and a campaign dashboard does not prove any contact is attributed to a campaign.

- Check what the incumbent cannot do with the same care. Look for the missing list or segment campaign screen, the missing inbox channel, the missing reply metric and the plan or permission gate, and mark anything the screens do not settle as unverified instead of absent.

- Verify the new tool on the user account itself before writing a plan around it. A connected account can still have unfinished setup, the wrong timezone and currency, a default pipeline, one active channel and a native campaigns feature blocked by plan or permission.

- Compare only the verified delta. Never present the new tool as the answer for a capability the incumbent already has, and name the cost of a second CRM plainly, including duplicated contacts, mirrored fields and which system stays the source of truth.

- Stop selling the new tool the moment the user rejects it or says to do everything in the incumbent. Pivot the same plan into the incumbent, and treat disconnecting the new tool as a separate choice for the user, not as part of the pivot.

## Prove the attribution chain before ranking campaigns

- Treat each tracking layer as its own fact. UTM and click identifier capture into the form and CRM, analytics and ad tags, the incumbent native site script, trackable links, ad account sync, funnel stage mapping and offline conversion returns can each work or fail while the others look fine.

- Never call tracking installed or placed from code on the page alone. Prove the script token is present without copying its value, the domain is authorized, an event was actually received and a contact landed linked to its campaign.

- Escalate a broken native script the day it is found. An empty token with no generate or regenerate control is a platform support blocker, and the report says the ranking is empty for that reason instead of letting the user discover it later.

- Check the trackable links area itself before claiming links exist. An empty area means no link was created, and each channel and campaign needs its own named link with a test click that lands on the right card.

- Reconcile the numbers before presenting a ranking. When the dashboard shows spend and sales while the current campaigns are drafts or limited, identify the period, the synced account and whether old campaigns explain the gap, and hold the ranking until the source is settled.

- Show coverage beside every ranking. State how many contacts carry a campaign and how many do not, and segment imported or prospected contacts apart from site and ad leads so they do not silently empty or skew the result.

- Rank only on fields the data actually holds, such as spend, leads, qualified leads, meetings, proposals, closed deals, revenue and the cost ratios those fields support. Keep test leads marked as tests and never fire a false conversion into a live account to prove the pipe.

## Present the decision

- Lead with what the incumbent already does, what is configured but unused and what is genuinely missing. Put the cheapest incumbent fix first, such as connecting the email domain or repairing attribution, before any upgrade or second tool.

- Give the external tool a role only for a proven gap, with its plan gate and cost as a user decision. When there is no proven gap, say the missing piece is configuration inside the incumbent and name the next step there.

- Close with done, pending and blocked in plain words. Name the support ticket, the empty link area or the unmapped funnel columns as blockers with an owner, instead of presenting a dashboard shell as a working report.

## Available connectors

- [HubSpot](/opt/hatch/connectors/hubspot/CONNECTOR.md) for checking the connected account, its objects and its plan or permission gates before planning around it.

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for ad account, dataset and campaign reads that feed the attribution check.

- [Ryze AI](/opt/hatch/connectors/ryze_ai/CONNECTOR.md) for cross channel spend and traffic reads when it is connected.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep a dated capability map of the incumbent with existence, configuration and proven use per feature, so the next tool comparison starts from verified facts instead of memory.

- Run the first ranking on the channels already producing data, such as organic, prospecting and site leads, and add paid campaigns only when they run with real spend.
