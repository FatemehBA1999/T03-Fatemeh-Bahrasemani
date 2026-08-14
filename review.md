# T03-Fatemeh-Bahrasemani — grading

Graded against `../../reference-task/` using `../../grading/CHECKLIST.md`.

- **Commit graded:** `4645056` ("commit 1")
- **Files graded:** `index.html`, `style.css`, `font.css`

## Score: raw **48/100** + curve **+20** (raw <50) = **final 68 / 100** · Band: قابل قبول (60+)

Raw breakdown: Design 34/60 · Code 14/40. Curve tiers (per `grading/CHECKLIST.md`):
raw `<50`→+20 · `50–69`→+15 · `70–79`→+10 · `≥80`→+0. Band is based on the **final**,
post-curve score.

> Genuinely mobile-first (the one media query is `min-width`, base state is single-column)
> and a real attempt at `<label for>`-bound inputs — better instincts than a typical
> submission on both counts. But execution had real bugs: `<html lang="en">` on an
> all-Persian page, three pairs of duplicate `id`s (`county`×2, `number`×2, plus an
> `is="name"` typo instead of `id`) that broke most of the label associations they were
> trying to build, checkboxes instead of a radio group for shipping, zero CSS custom
> properties anywhere, and only one breakpoint total (rather than the reference's three)
> with no sticky sidebar. The `<select>` markup also uses the experimental Chrome-only
> "customizable select" API (`<button><selectedcontent>` inside `<select>`), which is a
> real fidelity risk outside very recent Chrome.

## Breakdown

### A. Design fidelity — 34/60
| # | Item | Score | Note |
|---|------|-------|------|
| A1 | RTL correctness | 5/8 | `dir="rtl"` correct, but `lang="en"` on an entirely-Persian page (ref `index.html:2` is `lang="fa" dir="rtl"`) — a real, screen-reader-visible bug, not cosmetic. Right/left column order is correct (form right, summary left, via RTL grid auto-placement). No explicit `text-align` anywhere — alignment works only via the inherited `dir` default. |
| A2 | Font link valid | 4/4 | Self-hosted `@font-face` (`font.css:1-10`) referencing `assets/fonts/Vazir-Medium.woff` and `Vazir-Bold.woff`, both present in the repo — link resolves. |
| A4 | Design tokens / colors | 3/8 | Primary red `#cc312d`, grey `#f7f7f7`, and both border greys (`#ebebeb`/`#e6e6e6`) appear and match the spec — but as hardcoded literals, not tokens (no `:root` anywhere). Two different "muted text" colors are used inconsistently (`#00000033` in some places, `#14141466` — which matches the reference's `--text-muted` exactly — in others). No radius scale; the reference's pill (`40px`) treatment is never used (inputs are `18px`, the CTA is `26px`). |
| A5 | Responsive breakpoints | 6/14 | Mobile base is genuinely single-column (`grid-template-columns:1fr`, no media query needed) — full credit there. But the 2-col field-row/shipping-option behavior triggers at `768px`, not `560px`; the 2-col form+sidebar grid also triggers at `768px` (not `992px`) and has **no `position:sticky`** on the sidebar; there is no `1200px` tier at all — only one breakpoint exists in the whole stylesheet. |
| A6 | Restyled native controls | 2/8 | `<select>` uses the experimental "customizable select" API (`<button><selectedcontent>` + `@supports (appearance: base-select)`) — a real, if inventive, attempt at a custom caret, but only functions in very recent Chrome; falls back to an unstyled native `<select>` elsewhere. Shipping used `<input type="checkbox">` (not `radio`), no `hidden`, no selected-state class/icon swap. |
| A7 | Component completeness | 11/12 | All blocks present: recipient name/phone, province+city+plaque+postal+address, two priced shipping options, three product rows with qty controls, subtotal/shipping/grand-total, Zibal note + CTA. Docked 1 bullet: neither shipping option was preselected via `checked`. |
| A8 | Visual polish | 3/6 | Inputs (`18px` radius) and the CTA (`26px`) are rounded but not truly pill-shaped like the reference's `40px`; card containers (grey form-column bg, white totals card) are present. No `:focus-visible` anywhere — the one hover rule that exists (`.nav__item_2_footer_left:hover`) only sets `cursor:pointer`, no visual hover treatment. |

### B. Code structure — 14/40
| # | Item | Score | Note |
|---|------|-------|------|
| B1 | Pure HTML+CSS | 6/6 | Zero `<script>` tags. |
| B2 | BEM naming | 2/8 | Double-underscore element separators appear in many class names (`card__header`, `main-nav__item_rigth`) showing BEM awareness, but it's inconsistent (`.card_input_group` uses a single underscore), no `--modifier` class is used anywhere, and several names carry a `_rigth` typo. |
| B3 | CSS custom properties reused | 0/8 | No `:root` block, no `var(--…)` anywhere — every color/radius is a hardcoded literal. |
| B4 | Mobile-first | 5/5 | The one media query is `min-width:768px`; base styles are mobile, correctly following the required direction (breakpoint count/values are graded separately under A5). |
| B5 | Grid/flex overflow guard | 0/4 | No `min-width:0` anywhere in the original CSS. |
| B6 | Semantic markup + labels | 1/6 | No `<main>/<section>/<aside>`. Genuine attempt at `<label for>` binding on every field (better than most submissions), but broken: `id="county"` used twice, `id="number"` used twice, one input has `is="name"` instead of `id`, and the address `<textarea>` had `id=""`. |
| B7 | Icon reuse / DRY | 0/3 | The quantity plus-icon and trash-icon (each a multi-path inline `<svg>`) were pasted byte-for-byte 3× (once per product row) instead of a `<symbol>`+`<use>` sprite. |

## Strengths
- Correctly mobile-first CSS methodology (`min-width` media query, mobile is the unprefixed base) — the strongest part of this submission.
- Real attempt at accessible `<label for>` bindings on every form field, not just visual `<h4>/<h5>` text.
- Custom checkbox styling (`appearance:none` + `:checked::after` checkmark) is a clean, working CSS-only restyle.
- All required components present in the markup — nothing structurally missing.
- Primary/grey/border colors closely match the Figma spec values.

## Gaps found (fixed in the working tree — see below)
1. `index.html:2` — `<html lang="en" dir="rtl">` on an all-Persian page → changed to `lang="fa"`.
2. `index.html` — three pairs of duplicate `id`s broke their own label associations: `id="county"` used on both the province and city `<select>`s, `id="number"` used on both the plaque and postal-code `<input>`s, and the phone `<input>` had `is="name"` (a typo) instead of `id`, while its `<label>` also duplicated `for="name"` from the name field → all seven fields renamed to unique `fld-name`/`fld-phone`/`fld-province`/`fld-city`/`fld-plaque`/`fld-postal`/`fld-address` ids with matching `for` attributes (the address `<textarea>`'s empty `id=""` was included in this fix).
3. `index.html` — shipping options used `<input type="checkbox">` (independently toggleable, neither preselected) instead of a radio group → changed to `<input type="radio" name="ship">` with the first option `checked`; wrapped each option's container in `<label>` so the whole row is clickable; updated the `input[type="checkbox"]` custom-styling rules in `style.css` to also match `input[type="radio"]` so the existing checked-state visual (red fill + checkmark) keeps working.
4. `index.html` — no semantic landmarks → `.container` → `<main>`, `.main-nav__item_rigth` → `<section>`, `.main-nav__item_left` → `<aside>` (class-based selectors, so no CSS changes needed).
5. `index.html` — the plus-icon and trash-icon SVGs were duplicated verbatim 3× (once per product row) → consolidated into a hidden `<symbol id="ic-plus">`/`<symbol id="ic-trash">` sprite near the top of `<body>`, with the 6 call sites replaced by `<use xlink:href="#ic-…">`.
6. `style.css` — `input:focus, select:focus, textarea:focus{outline:none}` removed all focus indication with nothing restoring it → replaced with a `:focus-visible{outline:2px solid #cc312d; ...}` rule (matching the reference's approach) so keyboard focus is visible again without a permanent focus ring on mouse click.
7. `style.css` — no `min-width:0` overflow guard anywhere → added to `.main-nav__list`, `.main-nav__item_rigth`, `.main-nav__item_left`, `.card_input_group`, `.product__items_card__left`.

**Not fixed / left as recommendations** (to keep the diff reviewable and avoid a full rewrite):
- Only one responsive tier exists (`768px`) versus the reference's three (`560/992/1200`), and there's no sticky sidebar — building out the missing tiers and sticky behavior would mean substantially rewriting the layout system, out of scope for a well-scoped fix pass.
- The `<select>` markup still uses the experimental "customizable select" (`<button><selectedcontent>`/`::picker()`) API, which only fully renders in very recent Chrome versions and is a real fidelity risk elsewhere — reworking it to the reference's plain `<select>` + `appearance:none` + background-image caret approach would touch both selects' markup and CSS non-trivially.
- No CSS custom properties were introduced (B3/A4 tokenization) — colors/radii remain hardcoded literals throughout; adding a `:root` token layer and rewiring every call site is a larger, non-bug-fix change.
- No BEM `--modifier` classes were added; naming stayed as the student's existing (inconsistent single-/double-underscore) convention.
- The three product thumbnails are inline `<svg>` wrapping base64-encoded PNGs (a Figma raster export), inflating `index.html` to ~650KB — a valid approach per the checklist, just unusually heavy; left as-is.

## Deviations of note (different but acceptable)
- Right-form/left-summary split relies on CSS Grid auto-placement in an RTL context (first DOM child lands in the visually-right column) rather than an explicit `grid-template-areas`/order — same visual result as the reference, not penalized.
- Custom checkbox-style checkmark (square, not circular) is reused for the now-radio shipping inputs — visually consistent with the rest of the page's icon language (the reference also uses check-squares, not native radio dots), not penalized.

## Status
All fixes above are applied to the working tree (`index.html`, `style.css`) but **not
committed** at grading time — verified via `git status` showing only modified-in-place files,
no new commits, `git rev-parse --short HEAD` still `4645056`. The score above reflects the
**as-submitted** code; a re-grade after these fixes would score meaningfully higher on A1, A6,
A7, A8, B5, B6, and B7. Verification was done by direct HTML/CSS inspection, an HTML-parse
check (parses clean), a CSS brace-balance check (75/75), and grep-based duplicate/id-consistency
checks (all label `for=` targets now match unique `id=`s). Interactive in-browser confirmation
at the 375/768/992/1200px breakpoints was not possible in this session (local browser tooling
failed to load the page) — a manual open-in-browser check is recommended before merge.
