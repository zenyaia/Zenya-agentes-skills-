# Webapp Testing with Playwright

Adapted on 2026-12-14 from anthropics/skills webapp-testing at commit c82f95b. The upstream helper scripts were not imported or run.

## Choose the approach by app type

- Read static HTML directly to find selectors, and treat the page as dynamic when that fails or scripts build the interface.
- For a dynamic app, start or confirm the server, wait for network idle, and only then inspect the rendered state.
- Reconnoitre before acting, using a screenshot and the rendered DOM to identify real selectors instead of guessing.
- Prefer role, label and text selectors that match what a user sees, and keep CSS selectors as a fallback.

## Test what the user will feel

- Cover the critical path end to end, plus empty, error, loading and success states.
- Screenshot mobile and desktop widths, and check overflow, overlap, cropped text and controls hidden by animation.
- Capture console errors and failed requests, and tie each failure to the step that caused it.
- Verify animation actually runs in the target browser, content stays readable if scripts fail, and reduced motion keeps the page usable.
- Close the browser cleanly and keep test data separate from real accounts and real customer data.

## Report with evidence

- State the exact pages, widths, steps and states checked, with screenshots for visual defects.
- Separate a confirmed defect from an unverified suspicion, and name what still needs a live check.
- Retest only the changed flows after a fix, then run one full critical path before delivery.

## Limits and source

- Playwright for Python is not installed in this workspace, so local scripted testing needs an approved install, while live site checks use the browser route available here.
- Never run upstream scripts from a downloaded copy without a fresh safety review and the user approval for that step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
