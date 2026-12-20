# Spoken Video Finishing

## Lock the brief before generation

- Ask the user to confirm the voice type, language, brand name pronunciation and any word to avoid before you generate speech.

- Write the pronunciation guide in the brief with phonetic spelling for brand names, product names and acronyms.

- Replace an acronym with its full spoken phrase when the voice model mispronounces the acronym.

- Record the approved visual direction, background and text style for each card in the brief so later scenes in this video keep the same choices while the next video varies the layout.

- Show the exact script to the user before production when the user asked to review copy first or when the script carries claims, names or calls to action.

## Fit the script to each scene

- Count the words in each scene against the scene length and shorten the script before generation when the words cannot fit with natural pauses.

- Split a long sentence into short parts and keep one idea in each part.

- Add a pause after each part so the voice does not cut the last word of a scene.

- Keep the approved call to action in the final scene and check that its text and speech match exactly.

## Sync speech and mouth movement

- Generate the avatar speech from the exact approved script when lip sync matters and do not fix a mismatch by stretching the clip alone.

- Regenerate the speaking segment with the same voice when the mouth movement does not match the audio.

- Keep the image and the audio on the same timeline point after regeneration so the scene does not drift.

- Listen to the full narration once and mark every mispronounced word, cut word and missing pause before you render the final file.

## Vary the layout and prove the frames

- Compare the new composition against the previous video and against any reference before rendering, and change the layout when it repeats the last piece. Take structure and editing rhythm from a reference, and change the copy and internal images so the result is an adaptation rather than a copy.

- Send a still preview or contact sheet of each scene or card in the chat before the full render when the layout is new, and freeze the cards the user approves so later rounds change only what was flagged.

- Use the official asset file for a third party app icon or logo and check it at full size in the preview, since a redrawn or generic icon reads as the wrong product on a phone.

- Extract frames and check background contrast and text legibility at phone size before rendering. Drop patterned or lined backgrounds for a plain light one when the pattern competes with the words.

- Match each drawing or illustration to the exact spoken line in its scene, and keep the final call to action card uncrowded, with the phrase alone when drawings take the space the phrase needs.

- Verify every offer and claim in the script against what the user confirmed the business actually offers before the preview. A feature that exists in the product or panel is not proof it is sold, so remove any unconfirmed claim instead of presenting it for the user to catch.

- Attach the preview stills with the message that announces them and give a plain status while a long render runs, instead of announcing a finished piece before the file is in the chat.

## Audition the sound before the final render

- Build a scene by scene sound map before rendering, naming the effect, its start point and its volume for every scene, including entry and exit effects and any call or typing sound.

- Send each candidate effect to the user as its own playable audio clip in the chat when the user wants to approve sound, and wait for the keep or remove decision on each one before closing the video.

- When the user points to a reference video for its sound, match the effect type and placement scene by scene instead of substituting a different effect, and say plainly when an exact sound cannot be reused and a close local equivalent is used instead.

- Remove an effect the user rejected from every scene it appears in, then list the effects that remain so the user can audition the final set without asking again.

- Attach the actual audio clips in the chat with the message that announces them, instead of only describing them and leaving the user to ask where they are.

## Check text, sound and motion

- Render each text card and check that every letter fits inside its card or field with no cut or overflow.

- Remove motion that shakes the screen, zooms the whole frame or moves text out of its card.

- Choose one sound effect for each card entrance and change the effect for the next video instead of repeating the last one, unless the user pointed to a reference whose sound is to be matched.

- Check transition duration and effect volume against the narration on the rendered file, since a page transition that is too fast and a typing effect that is too quiet only show up in playback.

- Add background music only when the brief asks for it, keep it under the narration when it is used, and remove it entirely when the user says no background music instead of lowering it.

- Match the voice gender, accent and pace to the brief and do not carry a choice from a different project into this one without user confirmation.

## Verify the final file

- Watch the final file from start to end and check pronunciation, word completion, lip sync, text fit, sound timing and call to action.

- Fix a failed check by regenerating only the affected part when the tool supports it and recheck that part in full.

- Attach the file in the chat and present it as ready only after every check passes, naming any part you could not verify.

- Offer the approved copy, caption and call to action with the file so the user can review the complete package.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Test a short sample with the brand name and one acronym before you render the full video.

- Use a narrated motion design without an avatar when lip sync keeps failing and the message does not need a face.

- Ask for a real product clip when generated visuals would misrepresent the product.

## Export QA gate (added 2026-12-20)

Method adapted from reading plasdigital/edicao-video-kit-aluno (no licence
file; nothing copied). A browser preview is not proof the MP4 is right; run
this gate on the exported file before calling it ready:

- Streams: probe audio and video durations; a difference beyond ~0.1 s means
  a cut or concat went wrong. Compare against the planned duration too.
- Transition frames: the defect lives in the transition, not the still
  scene. Extract frames at each scene entry/exit (±0.25 s) into one mosaic
  and inspect: cut face, text off-screen, empty scene between scenes, zeroed
  number, letter outside its card.
- Loudness: measure integrated loudness and true peak on the final file;
  internet reference is about -16 LUFS integrated and true peak below
  -1 dBTP. Reference, not guarantee: the limiter alone does not prove the
  peak after encoding, and listening still decides.
- Speech to the end: re-transcribe the export and compare the last phrases
  with the script/transcript — the reliable way to catch a clipped final
  sentence or a surviving error marker.
- Report split: state what was checked by measurement (streams, frames,
  loudness, re-transcription) and what only the user's listening confirms
  (lip sync, effect fatigue, voice clarity, phone speaker vs headphones).
  Never say "checked" without the measured items.

## Sound restraint and event map (added 2026-12-20)

- Sound follows a visual change and keeps the voice in front; music and
  paid effect banks are not required — effects can be synthesized locally
  (own synthesis, never third-party samples) as 48 kHz WAV.
- Start by scoring at most every other scene change; ordinary motion entries
  stay silent. A click only where a cursor really clicks. Two or three
  timbres matched to distinct actions are a repertoire, not a quota; vary
  duration/texture/volume so the same whoosh never repeats in sequence.
- Event list uses final-timeline times after cuts, never reference-video
  seconds. One audio composition path only: effects in the render timeline
  or one SFX track mixed at the end — never both, or effects double.
- Duck or lower effects under important syllables; check mono, headphones
  and speaker. Zenya rule stands: each effect is auditioned in chat and
  approved before closing; what the user removes comes out everywhere.
- Deliver the event map and the synthesis script with the editable project
  so levels can be adjusted later without re-editing blind.

## Preference ledger by exact version (added 2026-12-20)

- Keep a small ledger per project: reference examples liked/rejected with
  file, time range and concrete reason; and per exact version, what to
  preserve, what to change, and whether it was actually approved. A sent
  version is not an approved version until the user says so.
- Point fix starts from the exact version named, changes only the flagged
  element, and produces a new copy for comparison; compare duration, image
  and audio against the base before delivering.
- This ledger complements memory: memory holds the standing Zenya rules
  (slim/clean, white background default, Zênia, no spoken CRM, whole
  letters); the ledger holds this piece's feedback so the next round does
  not re-ask what was already decided.
