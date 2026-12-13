# Frame + corner tabs

**What it does:** the thin bordered frame around every card with
angled parallelogram tabs — title top-left, name/date bottom-right —
border line knocked out behind the tab text.

**How it's used in the whole:** constant chrome that makes 16 separate
cards feel like one object. Transparent tab background; the accent
word (e.g. orange `big`) repeats in both tabs.

**Usage:** CSS-only — copy the `#frame` markup + CSS from
`frame-tabs.html`.

**Specs:** inset 30px top / 12px sides / 14px bottom, `1.5px solid
--frame`, radius 14px; tab slant 10px `clip-path`, padding 4px 16px
6px, 12.5px/700; **tab text colors must match** (orange accent both —
no lime mismatch). See DESIGN.md §3.
