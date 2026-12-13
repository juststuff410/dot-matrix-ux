# Dot grid — the Dot Matrix surface

**What it does:** renders the entire background as one dot lattice. Gray
base dots, the liquid multi-color gradient, and (conceptually) the hero
numbers are the same dots at different energies — gradient-zero *is* the
gray dot, so alignment bugs are impossible by construction.

**How it's used in the whole:** sits behind every card (`#dotgrid`,
z-index 0). Each card declares a preset (`data-field="hero"` etc.); on
card change the field retracts, slides, and regrows into the next
config. Amplitude follows card type: big-number/narration 0.95–1.05,
chart 0.35–0.65, map/quiet 0.35–0.5.

**Usage:**
```js
// loop auto-starts on load
DotGrid.set('hero', +1);            // preset + slide direction
DotGrid.set({pal:1, amp:.8, anchors:CORNERS(1.2,.6,.3,1),
             safe:[.5,.5,.46,.3]}, 1);   // custom field
```
Requires `<canvas id="dotgrid">` inside `#app`, plus the core
clock/jobs snippet (included in `dot-grid.html`).

**Specs:** pitch 16px, base r=1.05 alpha .13; radius `1.05+3.3·min(1,val)`;
asymmetric corner anchors (TL strongest, TR a bit, BL least, BR
medium-large), spread .62; liquid sine flow visibly moving within 2s;
edge weight grows dots toward edges, never a full-circle halo;
text-safe ellipse suppresses field behind readable text; 5-stop cyclic
palette blend (no hard wrap). Loop is interval-driven (33ms), never rAF
— see DESIGN.md §5, §11.
