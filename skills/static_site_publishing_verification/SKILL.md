# Static Site Publishing and Verification

## Bundle the change before anyone uploads

- Collect every pending change that is ready to ship into one versioned package before asking for an upload, so the user does not repeat upload and extract cycles for one file at a time.

- Include the pages, assets, sitemap, robots file, favicon, share image and legal pages the change touches, and list what the package contains and what it replaces.

- Confirm a backup of the current live files exists before replacing them, and say plainly when no backup is confirmed.

- Keep credentials out of chat and out of files. When a hosting login is needed, use the secure credential flow the product offers and return only the step the user alone can do.

## Put the files in the folder the domain serves

- Confirm the exact document root the domain serves before uploading, and check whether extraction will land in that root or in a new subfolder inside it.

- Give manual file manager steps with the exact destination field value, because a destination that still names the subfolder makes move and copy fail or leaves the domain showing the old default page.

- After extraction, sweep permissions on every new and every overwritten file. On hosts where extracted files arrive with restrictive permissions, set web readable files to 644 and folders to 755, then recheck files that were replaced rather than only files that were added.

- Treat a permission fix as unproven until the live URL loads, since a bulk selection can apply to only part of the files and an overwrite can restore restrictive permissions on a file that was already fixed.

## Verify the live site the way a visitor reaches it

- Open the live home page and every changed URL after publishing, including the sitemap and any privacy or terms pages, and confirm each one returns the new content instead of a default page, a 403 or a dead link.

- Check the site at a mobile viewport as well as desktop before calling visual work done, and check reduced motion and low power behavior when animation matters, because motion that runs on desktop can be absent or partial on a phone.

- Walk every section the user asked to animate or restyle rather than sampling the first one, and report any section that stayed static.

- Separate a caching delay from a publishing failure by checking the live file directly before asking for another upload.

## Prove the lead path and the measurement end to end

- Send one test through the live form using the exact field names the form actually sends, and compare them character for character with the names the receiving webhook, transform script and field mapping expect, including language differences between the two sides.

- Confirm the test created the contact and the deal or record in the right pipeline and column with the right tags, not only that the webhook received an event, because an event can arrive and still be rejected by a required field.

- Verify analytics events fire on the live page and that tracking respects the consent choice the site promises, and confirm the sitemap is readable by search tooling only after its live URL loads without a permission error.

- Report what was verified live, what still depends on the user, and what remains unconfirmed, and never present an untested channel, integration or commitment as live.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a host or deployment route Muse can operate directly when the user is choosing one, so publishing and verification do not depend on manual file manager steps.

- Stage the change on a preview URL or a copied folder when the host supports it, and promote it only after the mobile and form checks pass.
