# Social Visibility Engagement

## Pick profiles and posts worth appearing on

- Choose profiles from the niche and ideal customer profile the user currently targets, including companies already prospected, and read the actual post or Reel before writing anything.

- Skip a profile the user removes from the round and replace it with another niche, instead of keeping a target the user already rejected.

- Never repeat the same profile in the same day across rounds, and skip opt outs and anyone who asked not to be contacted.

## Write short comments that fit the post

- Show the profile list and example comment texts for approval before the first round, including any call to action model, then reuse the approved length and tone without asking again for every comment.

- When the user approves a humor and call to action model, build each comment from a joke about the specific post, the service pain that post makes visible and one light invitation naming the user business or profile. Vary the wording by niche and post so the round never reads as the same pasted ad.

- Keep price and result promises out of visibility comments, and claim only functions the user has confirmed the service actually performs. A light invitation to visit the profile is not permission to promise replies, bookings or recovered customers.

- When no call to action model has been approved yet, keep the comment objective and about the post until the user approves examples with a sales invitation.

## Run the round inside platform limits

- Confirm the total daily volume before scheduling recurring rounds, stating profiles per round and rounds per day as one daily total, since a per round number read as a per day number triples the activity.

- Like the post as well as commenting when the user asked for both, space each account by the interval the user set, and stop the round at the first platform limit signal in a structured status or error field.

- Check what the available route can actually do before promising a round. When the connector cannot like or create a top level comment on another profile, use `browser.browse` on the site as the user account and verify each like and comment landed before moving to the next account.

- Report each round after it finishes with the profiles, post links and exact texts posted, and name any comment whose delivery could not be verified instead of counting it as done.

## Reply to comments on the user's posts

- Answer comments on the user's own posts inside the reply model the user approved, short and objective, peer to peer for a company in the same field and with a light question for an ideal customer profile company.

- Post those replies without asking for approval each time once the user has approved posting without per reply approval, and alert the user only when a comment shows clear buying interest or uses the keyword the user tracks.

- Keep the reply inside the approved model wording. A new situation the model does not cover goes back to the user instead of becoming an invented reply.

- Record which posts were actually checked for replies and which were inaccessible in a monitoring round. An empty notification list does not prove a post has no reply, so retry an inaccessible post once in a later round and report the gap instead of calling the round all clear.

- Stop every platform call in a monitoring round at the first rate limit signal, including resolving post IDs for the next part of the round. Record which part was checked, which part was not and which posts still lack a resolved ID, then resume the unchecked part next round instead of reporting the round complete or all clear.

- Read a rate limit from the structured status or error field of the response, never from a substring search across the whole payload. Post and media IDs can contain the digits of a limit code by chance, and aborting on those digits wastes the round and then needs a corrective rerun. When a call fails, quote its actual error text in the round record before deciding whether it was a limit, a missing entity or a connector gap.

- Keep a known gap register for posts the connector repeatedly cannot resolve or load, with the post, the exact error and the last attempt. Retry those on a slower cadence than every monitoring round, exclude them from the checked count, and state coverage as checked out of total so a persistent gap is neither re-probed all day nor hidden inside an all clear.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading profiles, posts and comments and replying to comments on the user's own posts.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Comment on a recent post with real discussion instead of the newest post by habit, since an active thread keeps the comment visible longer.

- Rotate niches across rounds when one niche starts repeating the same profiles, and retire profiles that never engage after several rounds.
