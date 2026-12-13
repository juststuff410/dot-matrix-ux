# Story engine — cards, holds, tap nav

**What it does:** the story aspect itself. Cards stack full-screen;
tap right/left, swipe, or arrow keys move between them with a slide
transition; story bars fill per card; `?video` auto-advances for the
deterministic render.

**How it's used in the whole:** every piece is a sequence of
`<section class="card" data-hold="ms" data-field="preset">`. One
shared `HOLDS` array drives bar fill + video advance. `CARD_INIT`
wires each card's animation in one line. Card change also triggers
the dot-grid retract/regrow + slide impulse in the full template.

**Usage:** copy `story-engine.html`; add cards, set `data-hold`,
wire `CARD_INIT`. Real drags (vortex) suppress tap nav in template.

**Specs:** transition opacity .45s + translateX 26px
`cubic-bezier(.22,1,.36,1)`; rise-in translateY 22px .85s stagger
`--d`; tap zones: left 30% = back; swipe threshold 42px; holds sized
so content finishes + breathes (map ≥2s end hold). App fills portrait
edge-to-edge (`100dvh`), 9:16 constraint only on wide screens.
See DESIGN.md §3, §10, §11.
