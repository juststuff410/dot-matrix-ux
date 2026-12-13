# Title typography

**What it does:** the type scale — one bold title style on every
card, italic gradient hero title, plain narration, bold unit under
hero numbers.

**How it's used in the whole:** consistency is the point (v9): night
hours, points, highlights, year, records all share the same title
style. Titles always bigger than date subtext; compress elements
rather than shrinking titles.

**Usage:** CSS-only — copy classes from `title-typography.html`.
Fonts: Bricolage Grotesque 800 (titles/display), Plus Jakarta Sans
500/700/800 (everything else); embedded in `template.html`.

**Specs:** hero title Bricolage 800 italic `clamp(58px,17.5cqw,86px)`
lh .95, gradient `92deg #ff7300 → #ff5ca8 38% → #b79bff 68% →
#2ee2ff`; card title `clamp(28px,8.4cqw,38px)` lh 1.05; narration
Jakarta 600 `clamp(23px,6.6cqw,30px)` lh 1.45 max-width 300px; unit
800 21px under number. Italic gradient text needs overhang room
(`padding:0 .2em 0 .06em; margin:0 -.2em 0 -.06em`) or the final S
shears. `text-wrap:balance` on titles/subs. See DESIGN.md §2, §4.
