# Follow-cam — record route chase

**What it does:** chases a single route's head with a spring/gimbal
camera inside a borderless squircle, then pulls back to full-route
framing and holds still.

**How it's used in the whole:** record cards — longest drive, longest
time, highlight. Title → squircle map → dot number + bold unit
underneath (`36 / units`).

**Usage:**
```js
RouteMap.follow(canvasEl, {pts:[[x,y],...], color:'#ff7300'})
```

**Specs:** spring stiffness k 42→16 as pull-back completes,
smootherstep draw ~2690ms, **~1.9s still hold** at full route,
ease-out landing (momentum never dies dead); squircle radius 18px
concentric with frame (inner = outer − inset), no colored border, no
glow shadow, as large as layout allows; attribution embedded, static.
See DESIGN.md §8.
