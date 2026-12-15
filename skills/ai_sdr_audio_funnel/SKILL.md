# AI SDR Audio Funnel

## Verify the real sending mechanism first

- Inspect the agent, creative library and automation editor before you promise dynamic audio replies, and name which mechanism actually sends each audio.

- Check which account and key each path uses, since a connected text to speech account may cover generated files while calls or agent replies bill to the platform account.

- Verify the plan covers voice cloning and commercial use before you upload a sample or generate a set, and stop before any subscription or credit spend the user has not approved.

- Fall back to prerecorded audio creatives triggered individually when the agent cannot speak dynamically, and say that limit plainly instead of presenting the workaround as native audio chat.

## Confirm whose voice it is

- Confirm the sample owner by name before cloning, and never infer the owner from a quoted message, a file name or an earlier sample in the thread.

- Get explicit consent for another person's voice and the exact use, and record the scope the user states without widening it to other agents or channels.

- Stop every cloning route at once when the user withdraws consent or says not to clone, then verify no voice was saved and no credit was spent before you report the stop.

- Ask for a clean one to two minute sample when a short clip clones poorly, and judge similarity on one short test before generating the full funnel.

## Zenya panel procedure (owner instruction, 2026-12-14)

- Upload each audio in Recursos > Criativos > Áudios.
- Build the dispatch funnel (fluxo de criativos) with the audios in sequence.
- In the agent, add the action "Enviar funil de Criativos" and select that funnel.
- Always put a delay of 3, 5 or 7 seconds between audios — never one audio right after another.

## Gate the sequence on replies

- Put the sequence state inside the agent prompt when the user wants the agent to control pacing, with one audio sent, then a full stop until the client replies.

- Trigger each audio through its own flow or action when the agent cannot attach a creative directly, so no single trigger can fire the whole sequence.

- Send follow up audio only after the silence window the user set and only as many times as the user set, and keep links, dates, prices and confirmations in text unless the user says otherwise.

- Audit the whole agent prompt for blocks that contradict the new audio rules, such as a price block beside a no price stage, and surface the conflict instead of silently keeping both.

- Tell the user when pacing rests on prompt rules with no hard system lock against two triggers in a row, and name what would make the gate enforceable.

## Test like a client conversation

- Test only on the user's own number first, and confirm that number from memory or the user before any send.

- Simulate the real pacing in the test by sending one audio, waiting for a reply, then sending the next, instead of blasting the full sequence to prove delivery.

- Check each delivered audio for order, voice similarity, pronunciation of the brand name and cut words, and keep unapproved audios registered but outside the live sequence.

- Leave welcome flows and client facing automations unchanged until the user approves the gated test, and report exactly which flows are active and which are not.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a stock voice for the first pacing test and clone only after the sequence works, so voice quality and gating are judged separately.

- Keep a text version of every audio script beside the creative, so a later voice change regenerates the set without rewriting the funnel.
