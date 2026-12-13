# Intro lattice — diagonal thumbnail stream

**What it does:** diagonal stream of thumbnails drifting behind the
intro title, title zone cleared by an elliptical fade + radial scrim.

**How it's used in the whole:** intro card backdrop under the typed
gradient title — thumbs close to text, little empty space, center
free. Exact 3:2 thumbnails, never squashed.

**Usage:**
```js
introLattice(canvasEl, images)   // canvas/img, exact 3:2
```

**Specs:** tile 138×92, rotation −0.42, clear-zone threshold .52 ramp
.26 (quicker fade = less empty space), depth brightness falloff.
See DESIGN.md §9.
