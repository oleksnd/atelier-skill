# Floor and pre-ship check

Read it twice: right before writing code (the floor) and before saying "done" (the whole file). Each item is a check of the result, not an intention. Details and numbers are in the reference named in brackets.

## Floor: never break

1. Every color and font goes through a token; after the tokens there are no color literals or `font-family` (`build.md`).
2. Never `transition: all`; `width`, `height`, `top`, `left`, `margin` are not animated (`motion.md`).
3. A headline is one weight, one style and one color: no single italic, colored or gradient word inside it. Emphasis comes from a line break or a second line of another size.
4. `overflow-x: clip` on `html` and `body`, never `100vw`; no horizontal scroll at 320–1920.
5. Every interactive element has a visible `:focus-visible`.
6. Every animation has a `prefers-reduced-motion` variant; content is visible with JS off.
7. No invented numbers, testimonials, logos, names, awards or prices.
8. No eyebrows above headings, decorative badges and chips, `01 / 02` numbering without a real sequence, fake "LIVE" and "SCROLL" cues.
9. No lines joined by middle dots (`A · B · C`), arrows glued to links (`Learn more →`), decorative colored dots before captions.
10. No purple-blue gradients, neon on dark, card inside a card, emoji instead of icons, drawn browser window, glass and glow as decoration.
11. The `h1`, one line under it and the main button are fully visible at 1280 × 800 without scrolling; no strip of numbers at the bottom of the first screen.
12. The container is bounded: at 1920 the margins grow, not the lines.
13. A form never fakes success without a real submission (`build.md`).
14. The page and section backgrounds are pure white (`#ffffff`) unless the user or the brief asked for another background or style.
15. Every interactive element has hover (mouse), `:focus-visible` and pressed (`:active`) states; every illustration and product mockup the page has is animated (none added just to animate) (`motion.md`, § 1).
16. No lorem ipsum, "[Name]", TODO, links to `#` or markdown asterisks left on the page.

## Pre-ship check

**First screen**
- In 5 seconds it's clear what this is, for whom and what to do.
- The `h1` names the category and passed the competitor test; next to it one hard fact: a number, a place, a price or a date (`copy.md`).
- There's a signature: the strongest real thing from the brief at its best (`layout.md`).

**Hierarchy and rhythm**
- Squint test: blur the page and you still see what's first, what's second and where the groups are.
- `h2` at least 40 px at 1440; scrolling 1440 × 900 screen by screen, every screen has something large enough to be its reason.
- Spacing from the scale; less inside a group, more between groups; gaps between sections vary.
- 3–6 different compositions, none twice in a row, dense alternating with quiet.
- One corner radius across the page, one shadow, no card inside a card.

**Typography**
- No more than two families; for Cyrillic (or any non-Latin script), every weight covers it.
- Body from 16 px, line height 1.5–1.65, line length up to 65–75ch; headings tighter, tracking slightly negative.
- `text-wrap: balance` on headings, `pretty` on paragraphs, no orphaned single words in headings.
- Numbers in prices and tables use `tabular-nums`.

**Color**
- The color posture is declared and held; the accent only where it belongs.
- Contrast: text ≥ 4.5:1, large ≥ 3:1, controls ≥ 3:1. No gray text on a colored background.
- Background pure white by default; text never pure `#000`; no framework default palette.

**Responsive** (375, 768, 1280, 1440, 1920)
- Nothing overflows or gets cut, the mobile block order makes sense.
- Buttons and touch targets from 44 px, input font from 16 px.
- Long words and the brief's real copy don't break the layout.

**States and shifts**
- Buttons and links have hover, active, focus, disabled; forms have error, sending, success (`build.md`).
- Images have `width`/`height` or `aspect-ratio` and `alt`; fonts have a tuned fallback; `scrollbar-gutter: stable`; bars are `fixed`.

**Copy**
- Buttons name the action; the main action has one wording everywhere.
- No em dashes and no colon inside a sentence anywhere in page copy; no lofty phrasing or explanatory filler (`copy.md`, "Plain speech").
- Tells and devices within budget (`copy.md`, § 7–8); each fact printed once and the same way.
- All slots and assumptions listed for the report.

**Motion**
- The page feels alive on open: hero entrance, animated illustrations, hover / focus / pressed on everything interactive.
- One lead motion per screen, not the same float-in on every section; reading text stays still; durations and curves from `motion.md`.

## Fresh eyes

From screenshots, not code (if there's nothing to look with, say so in one line and go through the code):
- Does the headline say what only this product can say? Which heading would pass unchanged for a competitor?
- Anything templated: a centered column, a pill above the heading, a blob, an empty box instead of a photo, two filled buttons side by side, three identical cards with icons?
- Does the style match one of the "exhausted" ones in `visual.md`? Could it be guessed from the niche alone?
- What must not be lost while fixing the rest?

If the user allowed extra agents, the finished page can go to a reviewer without the conversation history: only screenshots, the page text and the brief, with the questions above. Its findings are input for edits, not commands.

Found a problem: fix it and recheck only the affected items. Never write "all checked" if no check happened.
