# Color Grading

Adapted on 2026-12-14 from santmun/color-grade-skill at cd1cc85, MIT declared in README without a LICENSE file. The method below is a local adaptation, not a copy of the upstream files.

## Method
- Analyze first: exposure, white balance, skin tone position, highlight roll-off and shadow detail.
- Grade one proxy frame or photo, show before and after side by side, and wait for approval before applying to a batch.
- Adjust in order: exposure, white balance, contrast curve, saturation by range, then local protection for skin and highlights. For S-Log3 or other log footage, convert to Rec.709 before creative grading.
- Micro-adjust exposure and white balance per item in a batch; never apply one grade blindly to mixed lighting.
- Verify with a contact sheet and 100 percent crops; check skin, whites and shadow noise before delivering.
- A reusable LUT may be generated locally once a look is approved.
## Limits
- Adapted method only: never install packages or tools silently, and never copy upstream code while the license file is missing.
- Brand colors stay exact: grading never shifts the Zenya DeepPurpura or MagnumPurple in graphics and logos.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
