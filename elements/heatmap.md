# Heatmap — peak-hour grid

**What it does:** day × hour intensity grid with staggered cell
entrance and axis labels.

**How it's used in the whole:** "your peak hour" card — spreads
vertically to fill available space; gradient toned down (lots to read).

**Usage:**
```js
Heatmap.run(canvasEl, {grid:[[0..1,...],...], rowLabels:[...],
                       colLabels:[...], color:'#b6f34a'})
```

**Specs:** cells 11.5×15, gap 4.2, radius 3, label column 46px,
stagger `(i+j)·36ms`; time axis never cramped. See DESIGN.md §9.
