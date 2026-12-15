# Design Reference Libraries

Adapted on 2026-12-14 from public descriptions of HorizonX, Inspora, Affect UI, Bencho, 60fps.design, Board UI, Land-book, SaaSpo and Footer.design. This is an original routing and adaptation method. No third-party code, screenshot, asset, template or paid catalogue content was copied or installed.

## Route each source to one job

| Source | What it really offers | Reach for it when | Access and licence boundary |
| --- | --- | --- | --- |
| HorizonX (`horizonx.so`) | Premium Figma UI kits/templates plus React, Tailwind and Next.js components, dashboards, landing/SaaS sections, GSAP/motion, 3D/WebGL, shaders, textures, mockups and interactive tools. | A polished starting pattern is needed for a dashboard, SaaS page, hero, bento section, design system or visual effect. | Primarily subscription-based, with limited free material reported. Commercial use depends on an active plan and its licence. Treat previews as reference only until the user expressly approves any subscription, download or MCP connection. |
| Inspora (`inspora.design`) | Curated recent visual work across web, branding, product, motion, illustration, 3D and print, with category, colour and style tags and links back to creators. | Fresh visual direction, mood, branding, illustration, 3D or motion references are needed before choosing a layout. | Free to browse; saving may require an account and some placements are sponsored. Featured work belongs to its creators. Never reuse the work, screenshots or assets; credit and source-link any reference discussed. |
| Affect UI (`affectui.com`) | React components, blocks, screens, illustrations and motion for AI products and SaaS, especially agent runs, tool calls, traces, handoffs, approvals, chat, inputs, charts and feedback. Items are presented as self-contained TSX with internal styles. | Designing an AI-agent, chat, copilot, approval, activity-log or SaaS interface where state and feedback matter as much as appearance. | A free/open-source subset and a paid Pro catalogue were reported; counts and terms change. Verify the individual item and licence before any use. Do not install through CLI/MCP or copy source unless the current task expressly authorises that implementation route. |
| Bencho (`bencho.dev`) | Live React micro-interaction blocks organised largely by gesture, plus interface sounds, credited interaction finds and a tuning canvas. | One tactile moment must feel excellent: press, hover, drag, slide, swipe, select, type, reorder, confirm, upload, command or feedback. | A free MIT-licensed subset and paid Pro source/MCP were reported. The Bencho name, site, photographs and Pro material are not covered by the free licence. Prefer recreating the interaction principle; inspect any candidate source and licence before reuse. |
| 60fps.design (`60fps.design`) | Screen recordings and storyboards of shipped app interactions, filterable by gesture, pattern, effect and element; especially strong for mobile onboarding, sheets, tabs, rewards, success states and shared-element transitions. | Motion timing, gesture physics, continuity, state change or a premium mobile interaction needs evidence from real products. | Free highlights with paid Pro/MCP options reported. Recordings and app assets belong to their owners and the curation to 60fps. Use for motion analysis only; never bulk-download, mirror, train on, or reproduce an app's brand, copy or assets. |
| Board UI (`boardui.com`) | React and Tailwind design system for dashboards and agentic interfaces: base components, blocks, charts, tables, forms, overlays, composer, thinking/progress states, task lists and templates, with semantic tokens. | Building or redesigning a data-heavy dashboard, CRM-like panel, admin tool, AI chat or multi-agent interface that needs one coherent system. | Free MIT-licensed subset and paid Pro components/templates reported. Verify the exact item, dependencies and licence. Do not run its CLI/MCP or import source without an explicit implementation decision. |
| Land-book (`land-book.com`) | Human-curated website gallery with full pages and separate views for sections, motion, OG images, mobile and headlines; filters include page type, colour, style, industry, platform and typography. | Comparing real landing pages or one weak section such as hero, pricing, testimonial, feature, footer or headline. | Free browsing is limited and Pro expands filters/downloads/boards. Templates and sponsored entries are separate commercial offers. Screenshots are reference only; open and credit the original site when discussing a specific example. |
| SaaSpo (`saaspo.com`) | SaaS-specific gallery of landing, pricing, product, about, customer and other pages, plus sections and OG images, filterable by page type, industry, style, assets and stack. | Structuring a SaaS marketing site, pricing page, product story, feature section, integration section or conversion flow. | Browsing is reported as free, with sponsored placements/submissions. It is a screenshot/reference gallery, not a source of reusable code or assets. Verify claims on the original product site. |
| Footer.design (`footer.design`) | Footer-only inspiration organised by visual approach, including typographic, small type, illustrative, grid, flat, animated, cards, bright, dark and large type. | The ending of a site needs a memorable brand moment, clearer link architecture, contact route or final conversion step. | Treat as a curated reference gallery. The featured footers and assets belong to their creators/brands. Extract hierarchy and organisation principles, not artwork, copy or exact composition. |

Catalogue sizes, prices, free limits and licence terms change. Verify them on the official source before recommending a purchase, download, installation or production reuse.

## Research before designing

- Start from the product truth: audience, primary job, real content, conversion action, brand constraints and implementation stack. A reference never supplies product facts, metrics, prices, integrations or proof.
- Choose three to five references maximum and give each one job only: one for layout, one for typography, one for component behaviour, one for motion and, when needed, one for the footer. Do not blend nine sites into one visual collage.
- Prefer the narrowest source first. Use SaaSpo for SaaS page structure, Land-book for a specific web section, Inspora for fresh direction, 60fps for motion evidence, Bencho for one gesture, Affect UI or Board UI for agent/dashboard patterns, HorizonX for a premium kit-level pattern and Footer.design only for the ending.
- Record internally what was borrowed at principle level: hierarchy, spacing rhythm, density, state model, gesture, transition continuity or information grouping. Keep the source name and original link in working notes when a specific reference influenced the direction.
- Separate observation from inference. A screenshot does not prove usability, accessibility, performance, conversion quality or that a pattern is appropriate for the current audience.

## Extract the principle, never the piece

- Describe the reference in abstract terms before building: focal point, reading order, grid, whitespace, type contrast, colour role, component states, motion trigger, duration feel and settle behaviour.
- Change the composition, copy, imagery, iconography, colour application and component details so the result belongs to the current brand and product. Do not trace layouts, reuse screenshots, copy source code, lift illustrations or imitate a recognisable brand treatment.
- For motion, rebuild the timing and continuity with original elements. Preserve the useful idea, such as a shared element staying anchored while context changes, without reproducing the source app's screens or assets.
- For components, specify behaviour and states first: default, hover, focus, active, loading, empty, error, success, disabled and reduced motion. A beautiful idle state is not a finished component.
- For dashboards and agent UI, map the real workflow before styling: who acts, what is waiting, what needs approval, what changed, what failed and what the next safe action is.
- For footers, protect utility before expression: contact route, essential navigation, legal links, accessibility, tap targets and a clear final action must survive any large-type or animated treatment.

## Combine with the existing design skills

- Use `frontend_visual_design` to turn references into a distinctive direction grounded in the subject, critique generic defaults and decide where boldness belongs.
- Use `ui_ux_design_system` as the quality floor for accessibility, touch targets, responsive behaviour, semantic tokens, forms, charts, focus, contrast and reduced motion. Reference-library polish never overrides usability.
- Use `motion_design_lottie` to name the emotional target, signature easing, duration scale, entrance pattern and choreography before implementing anything seen on 60fps.design or Bencho.
- Use `gsap_web_animation` for sequenced web timelines, scroll scenes and controllable transitions. Prefer CSS for a single simple hover or fade, and keep content readable if animation fails.
- When a React implementation is expressly requested, compare Affect UI, Bencho and Board UI by stack fit, licence, accessibility, dependency weight and ownership of source. Present free options first; do not silently add a paid library, MCP server, registry or installer.
- Screenshot desktop and mobile results, inspect transitions frame by frame where motion matters, and remove decoration that does not improve comprehension or action.

## Zenya IA rules that override every reference

- Default to slim and clean: plain light or dark background, generous breathing room, one large visual per card or section, strong title, purple only in a keyword/detail and no visual pollution.
- Use only DeepPurpura `#030316`, MagnumPurple `#C783FE` and white as official colours unless the user expressly requests another identity for a specific piece. Never present an invented purple as official.
- Preserve the official high-resolution Zenya logo and icon. Never redraw, deform, recolour or replace them with a blurry small asset.
- Vary layouts between slides, posts and sections. A reference may inform structure and editing, but copy and internal images must be original.
- Show only confirmed Zenya functions. Never invent prices, setup, results, metrics, channels, integrations, customer data or proof because a reference dashboard contains them.
- Present free routes and real free-plan limits first. Subscriptions, credits, paid downloads, Pro components and any spend require the user's express decision.
- Do not publish, send, install, connect an MCP server or create an account merely because a source was supplied for skill improvement.

## Limits

- These libraries improve research range and pattern recognition; they do not grant access to paid catalogues, private files, source code or commercial rights.
- No account, subscription, MCP connection, package, component or asset from these nine sources was installed or purchased during incorporation.
- A future task that needs an actual component must re-check the item's current licence, dependencies, accessibility and maintenance before implementation.
