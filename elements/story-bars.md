# Story bars — segmented progress

**What it does:** IG-story-style progress segments across the top, one
per card. Completed = solid, current fills continuously across the
whole card duration, upcoming = dim.

**How it's used in the whole:** the pacing contract of the piece. One
shared `HOLDS` array (from each card's `data-hold`) drives both the
bar fill and video auto-advance, so they can never drift apart. In the
app, tap/swipe nav updates segments instantly; current bar fills over
the card duration and holds full until tap.

**Usage:** see `story-bars.html` — build segments from `HOLDS`, drive
fill with `runJob('bar', HOLDS[cur], t => width = t*100%)`.

**Specs:** top 12px, sides 16px, gap 4px, height 3.5px, radius 3px,
upcoming `rgba(242,242,240,.18)`, fill white, JS width (no CSS
transition — frame-exact under virtual clock). See DESIGN.md §3.
