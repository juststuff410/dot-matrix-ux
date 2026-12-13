# Dot Matrix — design rules & specifications

The named style for story-style data pieces.
**Dot Matrix** = one dot lattice is the whole surface: background, gradient,
and hero numbers are the same dots at different energies. Everything else
(type, maps, charts) sits on that surface, one neon accent per card.

Template: `template.html` (plug & play). This file is the spec — exact
values, constraints, do/don't. If a build disagrees with this file, the
build is wrong until this spec is updated.

---

## 1. Principles

1. **One dot system.** Background dots, gradient fields, and dot-matrix
   numbers share one lattice/geometry. Never layer a separate gradient
   element over a dot pattern — misalignment is guaranteed (v3–v5).
2. **Gradient-zero = gray dot.** A dot with no field energy *is* the base
   gray dot. Dots never disappear and get replaced.
3. **Number is the focal point.** Gradient lives at the edges/corners;
   dots stay small behind readable text. If text fights the field, the
   field loses.
4. **One neon per card.** Each card picks one accent; gradient palette may
   be multi-color but the hero number/labels use the card's neon.
5. **No spoilers.** Counts start centered and grow (never pre-shifted for
   final width); captions/subtext that reveal the total appear only
   *after* the count finishes; routes appear only when driven (never
   faint future outlines).
6. **Motion carries momentum.** Springs/gimbals, ease-out landings, holds
   to process. Nothing stops dead, nothing overshoots.
7. **Fewer words, numbers speak.** Plain lowercase copy, sparse. A design
   that over-explains reads as AI-made.
8. **Verify in frames, not assurances.** Screenshot/audit every claim
   (clipping, cursor, flow). Frame-diff proves animation; audits prove
   layout.

## 2. Tokens

| Token | Value | Use |
|---|---|---|
| `--bg` | `#0a0a0c` | app background |
| body bg | `#050506` | letterbox outside app |
| `--panel` | `#101013` | panels/buttons |
| `--frame` | `#2b2b30` | frame border, map borders |
| `--ink` | `#f2f2f0` | primary text |
| `--dim` | `rgba(242,242,240,.72)` | secondary text (never dimmer for body copy) |
| `--orange` | `#ff7300` | primary neon |
| `--teal` | `#2ee6c8` | neon |
| `--pink` | `#ff5ca8` | neon |
| `--purple` | `#b79bff` | neon |
| `--cyan` | `#2ee2ff` | neon |
| `--lime` | `#b6f34a` | neon |
| title gradient | `92deg, #ff7300 → #ff5ca8 38% → #b79bff 68% → #2ee2ff` | display title only |

Fonts: **Bricolage Grotesque 800** (titles/display, italic for hero title),
**Plus Jakarta Sans 500/700/800** (everything else). Embedded woff2 in
template; no external requests.

## 3. Layout / frame

- App: `100vw × 100dvh` edge-to-edge portrait; on wide screens constrain
  to 9:16 (`min(100vw,56.25dvh)`). No letterboxing on phones.
- Card padding: `66px top / 34px sides / 74px bottom` (+ safe-area insets).
  Map cards: 28px sides. Text never within 28px of card edge.
- Frame: inset `30px top / 12px sides / 14px bottom`, `1.5px solid
  var(--frame)`, radius `14px`, pointer-events none.
- Corner tabs: angled `clip-path` parallelogram (10px slant), transparent
  background, border knocked out behind text via `::before` bg strip.
  Top-left = title (accent word orange), bottom-right = name/date.
  **Tab text colors must match** (orange accent both; no lime mismatch).
- Story bars: top `12px`, sides `16px`, gap `4px`, height `3.5px`,
  radius `3px`, upcoming `rgba(242,242,240,.18)`, fill white.
  Current segment fills **continuously/linearly across the whole card
  duration**, completing exactly at advance. One shared HOLDS array
  drives bar fill + auto-advance.
- Card transition: opacity `.45s` + translateX `26px`, `cubic-bezier(.22,1,.36,1)`.
- Rise-in: `translateY(22px)→0`, `.85s`, same easing, stagger via `--d`.
- Credit line pinned to very bottom (`30px`), 12.5px, dim.

## 4. Typography

| Role | Spec |
|---|---|
| Hero title | Bricolage 800 italic, `clamp(58px,17.5cqw,86px)` (68px video), lh .95 |
| Card title | Bricolage 800, `clamp(28px,8.4cqw,38px)` (33px video), lh 1.05 — **same style on every card** |
| Narration | Jakarta 600, `clamp(23px,6.6cqw,30px)`, lh 1.45, max-width 300px |
| Label | Jakarta 600 15px dim |
| Sub/caption | Jakarta 500 14.5px dim, lh 1.6, max-width ~290px |
| Unit under number | Jakarta 800 21px ink |
| Attribution | 8px, `rgba(242,242,240,.55)`, embedded in map corner |

- Italic gradient text needs overhang room: `padding:0 .2em 0 .06em;
  margin:0 -.2em 0 -.06em` or the final S shears.
- `text-wrap:balance` on titles/subs. Titles bigger than date subtext —
  always. Compress/sandwich elements rather than shrinking titles.

## 5. Dot grid (background field)

- Pitch **16px**, base dot r=1.05, alpha .13, `#f2f2f0`.
- Field value per dot: Σ Gaussian corner anchors × liquid flow × edge
  weight × text-safe suppression. Radius `1.05 + 3.3·min(1,val)`,
  alpha `.13 + .67·min(1,val·1.6)`.
- Anchors asymmetric: **TL strongest, TR a bit, BL least, BR
  medium-large** (rotate variants per card). Spread .62 (narration .70).
  Anchor centers drift ±.055/±.045 (slosh).
- Liquid flow: traveling sine interference (see template) — must be
  *visibly* moving within 2s. Verify by frame-diff, it regresses silently.
- Edge weight `.32+.78·edge²` — dots grow toward edges, calm center.
  **Never a full-circle halo** pointing at the middle.
- Text-safe ellipse per card: inside, value × `pow(e,3)·.62`.
- Color: 5-stop palette, cyclic smoothstep blend (last stop → first;
  no hard wrap switch), indexed by `u·.35+v·.30+val·.55+t·.018`.
- Amplitude by card type: big-number/narration **0.95–1.05**, chart
  **0.35–0.65**, map/record/quiet **0.35–0.5**, intro **0.45**.
  Big-number-card amount (0.95) is the reference "perfect".
- Card change: field retracts (dip to .22 at 32% of 1100ms) then regrows
  into next config + slide impulse `∓3.4` decaying .90/.94.
- Loop is **interval-driven (33ms), never rAF** (see §Render).

## 6. Dot-matrix numbers

- Glyphs 5×7, cell pitch = cell size, dot r = `0.40·cell`.
- Cell: hero 21, medium 15, small/labels 13; clamp so
  `cell ≤ (appWidth−56)/(cols+4)`.
- Glow: two passes — shadowBlur `0.85·cell` at alpha .55, then solid.
  **2-cell pad on all sides; clearRect BEFORE translate.** (Clearing
  after translate left the top/left pad uncleared → glow accumulated
  into a hard rectangular smear. v4 photo.)
- Count-up: monotonic `easeOut`, ~1700ms (hero 2000), delay ~140ms —
  no visible parked zero, no scramble/flicker.
- **Starts centered, grows.** No padStart/constant width (spoils digit
  count). Digit gain: width springs (`dispCols += (cols−dispCols)·.16`),
  existing digits slide right, new left digit fades in over 320ms.
- **No commas, ever.** `2048` not `2,048`. Flat integers when the
  spec says flat (e.g. `9`, not `9.4`).
- Caption/subtext revealing the total: delay until count end + ~150ms.

## 7. Typewriter + cursor

- Text pre-laid as invisible per-char spans in word wrappers → **zero
  layout shift** (measured 0.00px). Cursor is a separate absolutely
  positioned element; never a `|` character, never width-animated.
- Cursor size: width `max(3, .16·fontSize)`, height `1.02·fontSize`;
  title caret width `max(5, .085·fs)`, height `.92·fs`, `skewX(-14deg)`
  for italic text.
- **Solid white while letters are being added** (through the final-char
  frame); **hard blink only when idle**: `1.06s steps(1)`, 72% duty.
  No fade/diminish cycle. Hidden before start if delay >600ms; `hide`
  end-mode only when specified — never vanish at line end by default.
- Placement: integer px (subpixel = twitch), gap 3px after last shown
  char, **divide getBoundingClientRect deltas by ancestor scale**
  (video stage ×2.769 put it 2.8× off in render only).
- While typing, force inline `opacity:1; animation:none` and
  `getAnimations().forEach(a=>a.cancel())` — the deterministic
  renderer's virtual clock pauses CSS animations via WAAPI and a paused
  blink at opacity 0 otherwise persists mid-typing.
- Speeds: narration 17cps, eyebrow 16cps, sub 26cps, display title 15cps
  with a beat at the line break.
- Intro sequence: eyebrow types → gradient title types → sub types.

## 8. Maps

- Satellite imagery, **one uniform grade across all zoom tiers**
  (per-tier darkening = grayer hi-res patches + visible bands).
  Tiers crossfade smoothly by camera span; only sharpness changes.
  Reference tiers: wide z10 / full z13 / mid z14 / home z16.
  Darken ~0.55–0.62 for route contrast; attribution
  `imagery © Esri · Maxar · Earthstar Geographics` (or provider).
- Attribution **embedded inside the map element**, 8px, corner, static.
  Never slides/pops between consecutive map cards.
- Route line: the hero — labels/attribution never interfere. Head dot
  white r≈3.4, glow on current route only. Pre-render route layers to
  one world-space canvas (one drawImage/frame; no per-frame glow over
  100+ routes). Thick twin layer crossfaded in as camera zooms out so
  far lines stay visible.
- Reveal: routes appear **only when driven**, accelerating
  (`0.35·rt^1.55 + 0.65·smoother(rt)`), done at 80% of card, then
  **hold ≥2s at final count** (counter must reach N/N).
- Camera: **precomputed keyframes** (cumulative extent, look-ahead span
  via backward max-filter decay ~0.86, monotonic span, centers smoothed
  6 passes) chased by critically-damped spring **k=20**. Pre-zoom
  before outlier routes — view never blows out suddenly. Start zoomed
  in on the first small items; zoom out slowly.
- City labels: **city scale, not county** — nearby places actually
  approached, destination named. 9.5px, letterspaced, uppercase,
  alpha ~.8, drawn **under** routes, stable `[minSpan,maxSpan]` bands
  so labels persist instead of fading/swapping.
- Record map: borderless squircle, radius **18px concentric with frame**
  (inner = outer − inset; same radius ≠ nested fit), no colored border,
  no glow shadow, as large as layout allows.
- Follow-cam: spring chase, stiffness **k 42→16** as pull-back completes,
  smootherstep draw ~2690ms, pull to full-route framing, **~1.9s still
  hold** at full route. Ease-out landing — momentum never dies dead.

## 9. Charts & cards

- **Vortex** (thumbnail ring): 2 medium-large rings (r 148/228,
  12/16 tiles, tile w 96/112, exact 3:2), brightness falloff 1/.5,
  tangential rotation `a+.5`, pseudo-3D tilt `transform(.88,.10,0,1,0,0)`,
  staggered entrance 220ms/ring, slow spin .132 rad/s, drag-to-spin
  with inertia (real drag suppresses tap nav). Center clear + scrim
  for hero number. More rings/smaller tiles = scrapbook; gradient must
  show. 
- **Intro lattice**: diagonal thumbnail stream (138×92, rot −0.42),
  title zone cleared by elliptical fade (threshold .52, ramp .26 —
  thumbs close to text, little empty space), radial scrim.
- **Sunburst**: radial bars sprout **chronologically** (array order),
  stagger 110ms, peak in lime, value/month labels ≥21px clear of bar
  ends. (v7 bug: March sprouted last — check index math.)
- **Heatmap**: cells 11.5×15, gap 4.2, radius 3, label col 46px,
  stagger `(i+j)·36ms`. Spread vertically to fill available space;
  time axis never cramped.
- **Donut/persona**: ring R≈84–96, stroke 30, labels **white** (not
  slice-colored), label radius R+38, real padding — nearest label
  clearance matches the rest. Percentages below, moved up.
- **Finale**: share card (panel border, radius 18) + word-by-word rise
  sign-off, accent line orange, replay delayed 2s, credit pinned bottom.
- **Hero stat**: title → dot number → caption-after-count. Unit bold
  under number (`36 / units`), never stranded in a corner.

## 10. Motion rules

- Easings: `cubic-bezier(.22,1,.36,1)` entrances, `easeOut` counts,
  `smootherstep` camera/reveal. **No overshoot easing, ever.**
- Springs critically damped (`c=2√k`): map camera k=20, follow-cam
  42→16, digit width .16/frame.
- Every sequence ends with a **hold**: map ≥2s, records ~1.9s, finale
  replay at 2s. Card holds (HOLDS) sized so content finishes + breathes.
- One timeline per card: caption depends on count completion, not an
  independent setTimeout guess.
- Gradient flow, vortex spin, lattice drift are ambient (Infinity jobs);
  everything else finite and frame-exact under virtual clock.

## 11. Render pipeline

- Deterministic frame-stepped render: virtual clock advances
  `performance.now`, rAF, timers per frame (1080×1920, 30fps).
  Stage: `?video` → 390×693 app scaled ×2.769231.
- Pitfalls already handled in template — don't reintroduce:
  1. Add `video` class **before** dot grid sizes itself (late class =
     dots 2.8× too small in video only).
  2. Virtual `cancelAnimationFrame` must cancel **one** callback, not
     the queue; virtual `setInterval` must reschedule. (Both froze the
     gradient in every rendered video, v6.)
  3. CSS animations get WAAPI-paused by virtual clock → cursor inline
     override + cancel (§7). Don't gate video-visible state on CSS anims.
  4. Cursor placement scale-aware (§7).
  5. Clamp job `t ≥ 0` — negative first-frame t → `Math.pow` NaN →
     blank map.
- Clipping audit at **390×844 and 393×852**, all cards, italic glyph
  overflow included: **0 violations** before delivery.
- Verify in rendered frames: cursor opacity = 1.0 on every
  char-increase frame; gradient frame-diff (2s apart, corners change);
  counts centered mid-grow; no commas; map reaches N/N; labels opaque.
- File size: 83s 1080×1920 master ≈ 92MB (dots don't compress).
  CRF21 ≈ 55MB, share CRF26 ≈ 26MB, Discord 720×1280 CRF28 ≈ 12MB
  (limit 20MB). Full song, no loop restart; fade only last ~2.5s.

## 12. Hard-won lessons (don't relearn)

- Separate gradient layer over dot pattern → misalignment forever.
  One lattice or nothing.
- Glow shear/smear = pad too small or clear-after-translate.
- Cursor broken only in video = scale or WAAPI-paused blink, not the
  component. It worked live; believe the live build.
- Static gradient in video = renderer killing the loop, not amplitude.
- Map banding = per-tier grading. One grade, crossfade tiers.
- Stretched thumbnails = anisotropic scale. Exact aspect (3:2),
  object-fit cover equivalent, always.
- Scrapbook ring = too many small rotated thumbs. Fewer, larger,
  mathematical spacing, brightness depth.
- Camera jank = per-frame fitBounds. Precompute keyframes, spring chase.
- Spoilers kill stats: pre-shifted counts, early captions, future routes.
- Stuck on an element after 2 attempts → ask another AI with reference
  image+video attached (clip vortex was one-shot). Be proactive.
- Template is source of truth; fixes applied only to built file get lost
  on rebuild. Regenerate template from app if they diverge.
