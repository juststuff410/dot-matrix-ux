# Dot Matrix — story style library

Reusable UX library for story-style data pieces.
**Dot Matrix** is the named style: one dot lattice is the whole
surface — background, liquid gradient, and hero numbers are the same
dots at different energies. One neon per card, no spoilers, momentum
motion, fewer words.

## Layout

- **`template.html`** — plug-and-play full demo, 10 cards, placeholder
  data, fonts embedded, runs standalone. Copy it and swap the cards.
- **`DESIGN.md`** — the spec: principles, tokens, exact
  sizes/timing/colors per element, do/don't, render pitfalls,
  hard-won lessons. Read before changing anything.
- **`elements/`** — each element separated: standalone demo `.html`
  (plug-and-play, minimal) + `.md` (what it does, how it's used in
  the whole, usage, specs).

## Elements

| Element | What it does | Demo | Doc |
|---|---|---|---|
| Dot grid | one-lattice background + liquid gradient field | [dot-grid.html](elements/dot-grid.html) | [dot-grid.md](elements/dot-grid.md) |
| Dot number | dot-matrix hero numbers, centered count-up | [dot-number.html](elements/dot-number.html) | [dot-number.md](elements/dot-number.md) |
| Typewriter | typed text, solid-typing/blink-idle cursor | [typewriter.html](elements/typewriter.html) | [typewriter.md](elements/typewriter.md) |
| Story bars | segmented progress, continuous fill | [story-bars.html](elements/story-bars.html) | [story-bars.md](elements/story-bars.md) |
| Frame + tabs | bordered frame, angled corner tabs | [frame-tabs.html](elements/frame-tabs.html) | [frame-tabs.md](elements/frame-tabs.md) |
| Vortex | thumbnail ring hero, drag-to-spin | [vortex.html](elements/vortex.html) | [vortex.md](elements/vortex.md) |
| Route map | routes reveal in order, spring camera | [route-map.html](elements/route-map.html) | [route-map.md](elements/route-map.md) |
| Follow-cam | single-route gimbal chase in squircle | [follow-cam.html](elements/follow-cam.html) | [follow-cam.md](elements/follow-cam.md) |
| Sunburst | radial month bars, chronological sprout | [sunburst.html](elements/sunburst.html) | [sunburst.md](elements/sunburst.md) |
| Heatmap | day × hour intensity grid | [heatmap.html](elements/heatmap.html) | [heatmap.md](elements/heatmap.md) |
| Donut | persona ring, white padded labels | [donut.html](elements/donut.html) | [donut.md](elements/donut.md) |
| Story engine | cards, holds, tap/swipe nav, video advance | [story-engine.html](elements/story-engine.html) | [story-engine.md](elements/story-engine.md) |
| Motion | springs, easings, momentum, holds | [motion.html](elements/motion.html) | [motion.md](elements/motion.md) |
| Intro lattice | diagonal thumbnail stream, clear title zone | [intro-lattice.html](elements/intro-lattice.html) | [intro-lattice.md](elements/intro-lattice.md) |
| Finale card | share panel + word-rise sign-off | [finale-card.html](elements/finale-card.html) | [finale-card.md](elements/finale-card.md) |
| Title typography | one title style everywhere, gradient hero | [title-typography.html](elements/title-typography.html) | [title-typography.md](elements/title-typography.md) |

Element demos use system-font fallback; `template.html` embeds
Bricolage Grotesque + Plus Jakarta Sans. JS components are globals
with sensible defaults — copy the component block + core snippet from
any element demo into your file.

## Quick start

1. Copy `template.html`.
2. Replace demo cards (marked `▼ DEMO CARDS`) — each card is
   `<section class="card" data-hold="5000" data-field="hero">`.
   `data-hold` = ms on screen (drives story-bar fill + video advance).
   `data-field` = dot-grid preset: `intro | narr | hero | chart | quiet`.
3. Wire each card in `CARD_INIT` (bottom of file) — one line per card.
4. Set frame tabs, finale stats, credit. Done.

Tap/swipe/arrow-keys navigate. `?video` = 1080×1920 render stage with
auto-advance on the same holds schedule (deterministic frame-stepped
render; pitfalls in DESIGN.md §11).

## Rules that matter most

Full spec in `DESIGN.md`. The short list:

- One dot lattice; gradient-zero = gray dot. Never layer gradients.
- One neon per card; gradient at edges, dots small behind text.
- No commas in dot numbers; counts start centered; captions after counts.
- Cursor solid while typing, blink idle only, no fade.
- Routes appear only when reached; camera precomputed + spring; hold at end.
- Exact thumbnail aspect; attribution embedded in map, static.
- Verify in frames (clipping audit 390×844 + 393×852, frame-diff flow).

## Provenance

Refined across many iterations of a story-style data piece with live
reviews. Template verified: zero console errors, clipping audit clean
at 390×844, all 10 cards screenshotted.
