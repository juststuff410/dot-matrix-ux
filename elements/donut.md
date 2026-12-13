# Donut — persona slices

**What it does:** ring chart with white padded labels around it and
percentage lines below.

**How it's used in the whole:** "who are you?" persona card —
regular / weekend / wanderer / night owl / explorer.
Finale-adjacent; keep gradient gentle.

**Usage:**
```js
Donut.run(canvasEl, {slices:[{label:'regular',value:28,color:'#ff5ca8'},...]})
```

**Specs:** ring R≈84–96, stroke 30, labels **white** (not
slice-colored), label radius R+38, real padding — nearest label
clearance matches the rest; clamp labels inside canvas. See
DESIGN.md §9.
