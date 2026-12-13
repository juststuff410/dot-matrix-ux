# Route map — reveal + camera

**What it does:** draws many GPS routes onto a satellite backdrop,
revealing them in order with an accelerating cadence while a
spring-damped camera starts zoomed in and zooms out to full extent.
City labels under the routes; counter reaches N/N with a hold.

**How it's used in the whole:** "every single one" and highlight
sequence cards — the data centerpiece. Normalized 0..1 world coords;
project lon/lat → world once (Web Mercator) for real geo.

**Usage:**
```js
RouteMap.reveal(canvasEl, {routes:[{pts:[[x,y],...],color}], labels:[...],
  backdrop:(g,proj,w,h,span)=>{/* draw satellite imagery */},
  onCount:(n,total)=>{}})
```

**Specs:** routes appear **only when reached** (no faint future
outlines), reveal done at 80% of card, hold ≥2s at N/N; camera =
precomputed keyframes (cumulative extent, look-ahead backward
max-filter decay ~0.86, monotonic span, centers smoothed 6 passes)
chased by critically-damped spring k=20; pre-zoom before outliers;
route layers pre-rendered to one world canvas (one drawImage/frame),
thick twin crossfaded in when zoomed out; satellite **one uniform
grade across zoom tiers**, tiers crossfade; attribution embedded in
map element, 8px, static; city-scale labels (not county), 9.5px,
stable span bands. See DESIGN.md §8.
