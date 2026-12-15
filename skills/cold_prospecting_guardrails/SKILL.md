# Cold Prospecting Guardrails

## Check the channel before a scheduled send

- Read the connection or account status before the first send of a run and stop the run when the channel needs a user-only action such as a QR scan or a fresh login.

- Keep the prepared recipient list and report the blocked run with the exact blocker so a later run can resume without resending to anyone already contacted.

- Read the recent conversation for each recipient before you write and skip anyone already contacted, already replied or marked as opted out.

## Cap the volume and stop on platform signals

- Use the daily cap the user authorized for that channel and count every outbound message from the account against it, including follow ups, extra batches and messages the account's own automation sends such as welcome, thank you and keyword replies.

- Inspect the account automations before the first send of a run, and pause the ones that can reply to cold prospects, and reserve cap headroom only for an automation the user tells you to keep running that cannot trigger on a refusal or opt out.

- Recount the day total from the threads themselves before any follow up batch, and cancel the follow ups when automation messages have already reached the cap.

- Never tell the user a run needs no approval while approval cards may still appear, and point to the allow always option on the first card when the user wants sends to run without approving each one.

- Personalize each first message with the recipient name and niche and do not send identical mass text to a whole batch.

- Stop all new sends for the day at the first platform limit signal such as a rate limit error, a spam warning or a blocked send and report the count sent and the count left in reserve.

## Protect opt-outs and pause cold automation

- Mark any refusal, not interested reply or do not contact request as a permanent opt-out and never approach that recipient again on any channel.

- Pause or disable automated follow up agents for cold prospects until the user decides otherwise and never let an agent or account automation reply after a refusal or an opt out, including a polite thank you that still counts as a send.

- Check each thread before any follow up and send at most one follow up after the delay the user set and only when the recipient has not opted out.

## Log every batch and report honestly

- Record each approached recipient, the channel, the time, the reply state and any opt out in the log the user keeps for the campaign before you select the next batch.

- Report sent, replied, interested, opted out and blocked counts separately and name any recipient who needs a human decision next.

- Offer a human handoff for interested replies and stop automated replies once a person takes over the thread.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to approve the first small batch and the exact message template before you schedule daily automated sends.

- Move interested recipients to a human owned thread with a clear next step instead of extending automated follow ups.
