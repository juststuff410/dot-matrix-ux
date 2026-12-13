# Motion — springs, easings, holds

**What it does:** the movement language: critically-damped springs,
momentum, ease-out landings, end holds. Nothing stops dead, nothing
overshoots.

**How it's used in the whole:** map camera (spring k=20 chasing
precomputed keyframes), follow-cam (k 42→16), digit-width spring,
gradient slide impulse, card transitions, rise-ins. Tweening rule:
precompute targets/keyframes, spring-chase them — never per-frame
fitBounds/recalculation (camera jank).

**Usage:**
```js
springStep(cam, target, dt, 20)   // cam:{x,y,vx,vy}, critically damped
runJob('name', durMs, t => {...}) // t 0..1, Infinity = ambient
easeOut(t); smoother(t); clamp01(t)
```

**Specs:** easings `cubic-bezier(.22,1,.36,1)` entrances, `easeOut`
counts, `smootherstep` camera/reveal; **no overshoot easing, ever**;
springs `c=2√k`; every sequence ends with a hold (map ≥2s, records
~1.9s); one timeline per card — captions depend on count completion,
not independent setTimeout. See DESIGN.md §10.
