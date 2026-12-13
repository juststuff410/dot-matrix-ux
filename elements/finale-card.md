# Finale share card

**What it does:** closing share-card panel (title + stat row) with a
word-by-word rise sign-off, accent line, delayed replay, credit
pinned to the very bottom.

**How it's used in the whole:** last card of every piece — the
screenshot-able summary. Gradient gentle (freeze zone: don't redesign
what works).

**Usage:** copy markup/CSS from `finale-card.html`; swap stats.

**Specs:** panel `rgba(242,242,240,.03)`, border 1.5px `--frame`,
radius 18px, padding 26px 24px; sign-off Bricolage 800 24px,
word stagger ~150ms, accent line orange; replay delayed 2s; credit
12.5px dim at bottom 30px. See DESIGN.md §9.
