# Typewriter + cursor

**What it does:** types text character by character over pre-laid
invisible spans (zero layout shift), with a separate cursor element.
Also types the big gradient display title, italic caret included.

**How it's used in the whole:** intro sequence (eyebrow → gradient
title → sub), narration cards, stat subtext. The cursor behavior is a
signature detail: solid while typing, blink only when idle.

**Usage:**
```js
Typewriter.run(spanEl, 'let’s take a look.', {cursor:cursorEl, cps:17, delay:350})
Typewriter.run(spanEl, [['plain ',0],['highlight',1]], {cursor:cursorEl})
Typewriter.title(h1El, cursorEl, {delay:950})
```
Markup: `.typewrap > span + .cursor` (see `typewriter.html`).

**Specs:** cursor never a `|` char, never width-animated, integer-px
placement, gap 3px, scale-aware (divide rect deltas by ancestor
scale); **solid white while letters are added** (through final-char
frame), hard blink idle only (`1.06s steps(1)`, 72% duty), no fade;
while typing force inline opacity + cancel WAAPI animations (virtual
clock pauses CSS anims in render). Speeds: narration 17cps, sub 26cps,
title 15cps. See DESIGN.md §7.
