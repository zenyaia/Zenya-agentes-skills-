# After Effects Expressions and Scripts

Use when the user works in Adobe After Effects on his own PC and wants
expressions, ExtendScript/JSX automation, composition setup, .aep template
adaptation or render-queue preparation ready to paste or run there.

After Effects does not run in this environment. Local delivery stays Remotion
(remotion_video_production) with measured motion (measured_motion_direction),
kinetic type (kinetic_type_motion), Lottie direction (motion_design_lottie) and
the branded pack (branded_motion_graphics_pack). This skill only adds the
After Effects side: code and instructions the user applies on his machine.
Never promise a render, preview or template conversion from here.

## Zenya rules on top

- Colors only DeepPurpura #030316, MagnumPurple #C783FE and white; green/red
  only on functional call elements. No invented purples.
- Slim and clean: white or plain dark background, breathing room, one large
  visual per card, strong title, purple only as detail or keyword.
- Real system only; no invented prices, results, channels or integrations.
- Official logo in high resolution, text fully inside cards, layouts varied.
- Sound: discreet, chosen per piece; when cloning a reference, match its
  measured character and timing instead of inventing generic effects.

## Expressions to generate

Write expressions in the modern JavaScript engine dialect, one property at a
time, with the property path and where to paste it. Prefer measured values
over decoration.

- Entrance with overshoot: easeOutBack on position/scale driven by time and
  the layer in-point, amplitude and period as named constants at the top.
- Continuous float: small sine drift on position and rotation, phase offset
  per layer index so cards never move in sync.
- Word-anchored pulses: keyframe markers or a slider control holding the
  measured word times; scale/opacity pulse with exponential decay after each
  marker, so highlights land on the spoken word.
- Counter and progress: linear() mapped from comp time to value, clamped,
  formatted with toFixed and a suffix; never show a metric the user did not
  confirm.
- Loop and trim paths: loopOut("cycle") or loopOut("pingpong") only on
  elements designed to loop; trim-paths percentages eased, not linear.
- Responsive layout: anchor expressions referencing comp width/height and
  safe margins so 1080x1920 and 1080x1350 variants keep text inside cards.

Always deliver the expression with: target property, paste location, the
constants to tweak, and the expected visual result in one line.

## ExtendScript / JSX automation

Generate .jsx files the user runs via File > Scripts > Run Script File, with
app.beginUndoGroup/endUndoGroup, guards for an open project, and no network,
file deletion or external calls. Typical jobs:

- Build a composition from a spec: size, fps, duration, background solid in
  official colors, text layers with font fallbacks (Gilroy, then Poppins),
  shape layers for pills and cards, expressions attached.
- Batch variants: duplicate a comp per headline/cover, swap text and colors
  from a list, keep naming predictable for the render queue.
- Template adaptation: open the user's .aep, list comps and text layers,
  replace placeholder text/colors/logo, flag missing fonts and footage
  instead of silently substituting.
- Render queue: add comps with output paths and templates named, H.264
  settings noted; the user presses Render on his machine.

Validate every generated script for JavaScript syntax before delivering
(node --check or equivalent) and state that After Effects APIs were not
executed here.

## Handoff format

Deliver: the .jsx or expression text, exact paste/run steps, what to check
visually (text inside cards, logo quality, seams, safe zones), and what stays
local in Remotion instead. Cost zero; any template, plugin or font purchase
is the user's decision, presented with free options first.
