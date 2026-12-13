# Sunburst — radial month bars

**What it does:** radial bars sprouting in array (chronological)
order, peak highlighted, value + label clear of bar ends.

**How it's used in the whole:** "your year in things" — one bar per
month, January→August. The most polished chart card; gradient stays
light behind it.

**Usage:**
```js
Sunburst.run(canvasEl, {values:[{label:'JAN',value:4,color:'#2ee6c8'},...]})
```

**Specs:** stagger 110ms in array order (check index math — a month
sprouted last once), peak in lime, labels ≥21px clear of bar ends.
See DESIGN.md §9.
