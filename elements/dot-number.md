# Dot number — dot-matrix hero numbers

**What it does:** draws numbers/times as 5×7 dot-matrix glyphs with a
soft glow, and counts up to a target. The hero stat of most cards.

**How it's used in the whole:** big-number cards (42 hours, 2048 points,
128 things), record units, peak hour (`19:00`). Caption revealing the
total appears only *after* the count finishes — no spoilers.

**Usage:**
```js
DotNum.count(canvasEl, 2048, {color:'#2ee6c8'})
DotNum.draw(canvasEl, '19:00', {color:'#b6f34a', cell:13})
```

**Specs:** cell hero 21 / medium 15 / small 13, dot r=`0.40·cell`;
two-pass glow (shadowBlur `0.85·cell` alpha .55, then solid); **2-cell
pad, clearRect before translate** (else glow smears into a rectangle);
count monotonic easeOut ~1700ms, delay ~140ms, no parked zero;
**starts centered and grows** — digit gain slides existing digits right
while the new digit fades in (320ms); **no commas, ever** (`2048`).
See DESIGN.md §6.
