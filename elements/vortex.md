# Vortex — thumbnail ring hero

**What it does:** two medium-large rings of tangential thumbnails with
brightness falloff and pseudo-3D tunnel tilt, slow spin, drag-to-spin
with inertia, staggered ring entrance. Center stays clear for the
hero number. 

**How it's used in the whole:** the "you logged 128 things" hero
card — thumbnails orbiting the dot-matrix 128.
Also `introLattice()` (diagonal thumbnail stream, title zone cleared)
for the intro card.

**Usage:**
```js
Vortex.run(canvasEl, {images:[...]})   // canvas/img, exact 3:2
introLattice(canvasEl, images)
```

**Specs:** rings r 148/228, 12/16 tiles, tile w 96/112, exact 3:2
aspect (never squash), brightness 1/.5, tangential rotation `a+.5`,
tilt `transform(.88,.10,0,1,0,0)`, entrance stagger 220ms/ring, spin
.132 rad/s; real drag suppresses tap nav. More rings/smaller tiles =
scrapbook; gradient must show around it. See DESIGN.md §9.
