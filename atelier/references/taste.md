# Taste: the author's code

The author's taste is built into Atelier and cannot be switched off. It ranks below the user's words, the brief and `DESIGN.md`, and it decides everything they leave open: of two correct options, take the one closer to this code. It is written as ratios and ranges measured across many sites, not as one site's numbers. Pick one variant inside a range and hold it on the whole page.

The code in one line: **a white sheet, black ink, the live product in the middle, one brave idea that makes it memorable, and nothing else.** The page is a well-made instrument in the line of Dieter Rams, Jony Ive, Teenage Engineering and Japanese minimalism (ma, kanso, shibui): quiet, exact, nothing extra, but alive and inventive. Quiet means the palette and the noise, not the ideas: the restraint below frames one bold move per screen, it never replaces it (`SKILL.md`, Art direction). It holds for any niche and surface. A café or a fashion brand changes the content (photos of the thing take the product's place), never the code. The main audience is SaaS and B2B: product sites, admin panels, CMS, dashboards.

The eight lines of the code (paper, ink, ma, the product's voice, one flash, breath, two buttons and a quiet ending, art direction) are in `SKILL.md`, "Taste"; the sections below are their ranges.

## 1. Paper

- Page `#ffffff` or near-white (L ≥ 0.97, chroma ≤ 0.005). The neutral row is either cold (pure gray) or warm (a drop of brown, R > G > B: paper, stone); choose one and keep every gray in it.
- Surfaces (panels, fields, the light button) sit 2–5 % lightness off the page. Never colored section backgrounds.
- Dark only as a function (a night mode) or when the brief asks for the style. One dark zone at the very end of an otherwise light page (a footer one to two screens tall) is a bold move for the brief or the user to choose, never a default.
- **Warm mode** when the brief asks for warmth or coziness: warm paper (hue 60–90, chroma 0.003–0.01); ink with a natural hue (deep forest or brown, L 0.2–0.3, chroma 0.02–0.05); a fire-and-forest pair (a warm accent on the action, a deep green as the calm dark counterweight); sunlit pastels (butter, peach, sky) plus one earth tone; softer radii (16–20 px); painted illustrations with warm light instead of photos. Emptiness, type and the single main button stay.
- Check: is the page dark without a request? Are sections different colors? Rework.

## 2. Ink and hierarchy

- Hierarchy by brightness, not by color: one ink in 3–4 levels, e.g. 95 / 90 / 55–60 / 45 % opacity of the text color, or the same as solid lightness steps. Secondary text never takes a hue of its own.
- Ink may carry the brand hue: a near-black with chroma 0.02–0.05 gives character without a single bright spot.
- Never colored headings at rest, colored icons without meaning, gradient text.

## 3. Color

- **Default: monochrome plus one accent.** One clean, saturated, never acidic color for the whole product, in 1–3 places per screen and under ~2 % of the area, each use meaning something (status, the main signal, one detail of an illustration); or one role for the whole site (only text links, only the send button).
- **Color lives in the content.** Buttons, text, cards and icons stay ink; color comes through photos, the product, charts, code. A soft blurred single-hue glow or grainy wash behind a product mockup is atmosphere and allowed; a gradient on interface elements is not.
- **Several hues** only in small things and at equal lightness and similar chroma (e.g. oklch L ≈ 0.55, C 0.12–0.18), each on a pale tint of its own hue, and only when the hue codes something (category, status, a link to the product). A rainbow of icons that codes nothing is a 2010s look; no.
- **Color in time**: a color may appear for an instant and leave. A heading reveals letter by letter through a short color wave and settles into ink, once, on first view, with `prefers-reduced-motion` respected:
  ```css
  @keyframes title-sweep { 0% { color: oklch(0.2 0 0 / 0.12) } 20% { color: #498fff } 50% { color: #ff7a7a } 80% { color: #ffbc74 } 100% { color: var(--text) } }
  .char[data-on] { animation: title-sweep 0.6s ease-out forwards } /* 25 ms delay per letter */
  ```
- Client logos and service icons are recolored to one tone (the text color, or a light gray when they are background).
- **Bold color without clowning.** Monochrome is the default, not a ban: with an idea, a brief or a user's request, add color with discipline:
  - Color stays in the content layer (words, illustrations, case cards, media); the chrome (nav, buttons, fields, background) stays ink.
  - Large areas only light: a pale tint (L ≥ 0.95, C ≤ 0.03) or a pastel (L 0.90–0.97, C 0.05–0.10) with plain ink text on it. Saturated color only on small areas: a word, a shape, an icon.
  - One hue per block, in steps of that hue: pale background, saturated detail, dark text of the same hue. Never two hues in one card.
  - Several hues at once in one place per page only, each tied to a concept (key nouns colored in one manifesto paragraph), close in chroma, spread around the wheel, weight and size unchanged.
  - Character: warm and kind (pastels, muted and warm hues), never neon or cold "digital" acid.
  - Clown test: remove the color in your head; did the block lose meaning? Does the color repeat the meaning or fight it? More than one colorful place on a screen? Cut.
- **Gradients only with a function**: one hue, or a hue fading into the background (a screenshot dissolving, a soft glow behind the product, a mask). Never through three or more hues, through black to a saturated color, or as a transition between sections (sunsets, auroras).
- Check: count the places with color. Without an idea, more than three, or color without meaning: remove.

## 4. Buttons and navigation

- The main action is the darkest fill on the page (near-black, white text). The second is light: either a tone 3–5 % darker than the page with no border, or the page color with a hairline ring (0.5–1 px, 8–12 % black). Nothing else on one screen.
- A pair (dark + light) or one dark button in the hero; one button inside a section.
- **One shape per product**: pill, rounded rectangle, or square (0–2 px). Square does not bite when lines are thin (0.5–1 px) and warm rather than black, the page is warm paper, colors are pastel and type stays at 400–500.
- Height by density: compact interfaces and the nav 32–36 px (hit area 44 on touch), landing pages 44–48 px.
- **The action can be a field**: a working input (a site address, an email, a query) with a small arrow button inside, instead of a button.
- Quiet nav: links 13–15 px at regular or 500 weight, a text sign-in on the right and one small dark button. No big or colored buttons in the header.
- Check: more than two kinds of buttons on a screen? A colored button without a reason?

## 5. Type is the icon

The page must hold with every image removed.

- **The class is constant, the weight flexible.** The reference is the neutral neo-grotesque of the Helvetica and Inter line: Inter Display or Inter Tight, Geist, Helvetica Now or Neue Haas Grotesk Display, Söhne, Saans, Waldenburg and their kin (the paid ones only when the user supplies them; proposals come from Google Fonts, `visual.md`, § 1). Another face is fine if it is just as even and calm; check it against this sample. One family for everything, or a strict display + text pair; chosen deliberately, with Cyrillic and a real italic.
- **Heading weight 300–600, by default 400–500.** Thin or dense is the project's call; never 700+, never caps headings, never rounded grotesques.
- **Restrained scale by default**: h1 about 3–3.5× body (44–64 px at 1440), h2 2–2.6× (28–44 px), h3 1.1–1.5×. Emptiness, light weight and brightness carry the hierarchy. **Loud scale** (4–5×, 72–96 px) in two forms: once, for a 2–4 word manifesto (often the final line), or as bookends, the hero and the ending at the same loud size with a calm middle. On a selling page the bookends are the default, not the exception. Never loud in the middle of the page.
- Heading `line-height` 1.0–1.15, tracking 0 to −0.06em (larger is tighter; 0 for a face drawn tight), `text-wrap: balance`, width at most ~2/3 of the container. A font with optical sizes gets the display size on large type (`font-variation-settings: "opsz" …`).
- Change one property per level of hierarchy: size, or weight, or brightness. More space above a heading than below.
- **Two-tone phrase**: a short statement where the core (who, how much) is in the text color and the continuation in the muted gray, in one paragraph or heading. Use it for a client fact, a subheading, a feature description, a section heading, instead of a quote card or a number tile.
- Labels and captions in sentence case, muted gray. Mono only with a function: status, code, numbers, ticks on a scale.
- A word can be the picture: a large word instead of an image.
- Details: tabular figures in tables, real quotes, «ёлочки» and non-breaking spaces in Russian, no synthesized styles.

## 6. Emptiness and structure

- Pauses between major blocks 160–256 px at 1440 (about half on mobile), at least 3–4× the gaps inside a block. The key block (an ending, a live demo) gets the largest.
- Groups hold on emptiness and alignment to one grid, not on frames. Everything sits straight on the grid: no tilted cards, labels, photos or text.
- **A surface is separated by tone or by a line, never tone + border + shadow.** By tone: 3–5 % darker than the page, no border or shadow. By line: page color, 1 px at 6–10 % black.
- **Gray + white**: white cards and fields on a light gray panel (L 0.93–0.97) look clean and expensive. Here a multi-layer micro-shadow at 1–8 % is allowed; it barely lifts white off gray and creates no "depth":
  ```css
  box-shadow: 0 1px 3px 1px rgb(16 18 21 / .01), 0 4px 8px -6px rgb(16 18 21 / .08), 0 1px 5px -4px rgb(16 18 21 / .08);
  ```
- Structure comes either from rails and lines or from wide empty side margins and one left alignment line (label, heading, content).
- **Rails** for dense pages: the body clamped by two vertical 1 px lines (5–9 % black) along the container edges for the full height, horizontal lines between sections, column 720–1240 px (narrower is stricter). No plus marks or crosses.
- **Puzzle grid** inside rails: each block a cell separated by 1 px lines (pricing in three cells, features 2 × 2, FAQ in its own cell), shared background, no fills, shadows or radii. Where a block starts and ends is visible without reading. A band of fine hatching can mark a change of topic.
- A card may be 60–70 % empty: text pinned to one edge, the visual to a corner and cropped by it.
- Check: any frames, plates or shadows that only group? Remove them and add air.

## 7. One focus, real proof

- The first screen holds on the heading and one main object, with emptiness around it. In a second the visitor sees what is sold. The best objects, in order:
  - **The product in motion**: the app window assembling and working by itself (video or a scripted animation), not abstract art.
  - **A working tool** when the product can be tried in five seconds (calculator, converter, search, text check). Fields are "invisible": a small muted label, the value in large figures with no border or fill, the unit or currency as a chip beside it, the result in rows below.
  - **A desk**: the product's main artifact as a thing in the hand (an invoice, a calculator, a report, laid straight), with 3–4 real objects seen from above at the corners (a paper clip, a keyboard, a laptop corner), cropped by the screen edge, with soft shadows. Objects only at the edges; the center with the heading stays empty.
  - **Pure type**: an empty full-height first screen with only the mark, one phrase and the buttons, for a strong message (launch, rebrand).
- One point of attraction per screen; everything else balances it with emptiness (calm asymmetry). The same in interfaces: one main task per screen, the rest quieter.
- **Proof by reality**: the real interface or product, muted, almost monochrome, dissolving into the background (`linear-gradient(to top, var(--bg), transparent)` over the bottom 120–200 px) instead of a frame and shadow. A live fragment beats a screenshot: a demo player, code, a chart, a scenario in a phone mockup. Mockups may carry designer's margin notes (a thin drawn arrow, a mono "NOTE", 2–3 muted lines).
- Testimonials and cases as product too: customers' real work screens with their logo, instead of portraits and quote cards. Compare with competitors by a live calculation: bars whose length is the visitor's result, ours longest and the only one in color, theirs gray with their cost as a number, a note on where the data comes from.
- Say it plainly: each image carries one statement. Reach (countries, currencies, integrations) is a full list in text, not an infographic.
- A centered hero is not a template when a live instrument or the product anchors it (heading over a moving dial, the product right below); it is one when it only holds text and buttons.
- Never collages, jumping illustrations, wow-motion, stock people (smiles with a phone, handshakes, a team at a laptop), abstract 3D.

## 8. Rhythm and text as specification

- Repeated sections follow one scheme so they read as a system: mirrored (heading left, then shifted by a third, the fact column switching sides), a split header (label and heading on the left half, the description on the right at the top line, the grid full width below), or the heading left with one dark button right on the same line.
- Listing features, models, plans: try plain text first. **3–4 items**: columns of "heading at body size, weight 500 + two muted lines", no icons at all. **6–12**: a 2–3 column grid of "outline icon ~20 px + name + one muted line", one icon set, no color, no cards. **15–40**: a menu + preview catalog, one card with all items in groups (group name in ink, items muted, the selected one on a gray pill) beside a preview card of the selected item (heading, one line, a live example). Specs and tiers: rows divided by 1 px lines, name in ink and 1–2 muted lines.
- Check: remove the icons and cards; did the list only get cleaner? Then remove them.

## 9. Alive but quiet

- A static site is dead; the life is calm and means something.
- **Live line graphics are a must**: a minimal line illustration (a dotted arc, ticks, a scale, a drawing) slowly showing what the product does; a "comet" runs along a scale, and each step changes the label and the scenario in the mockup.
- Interaction instead of pictures: tabs, a live demo, a player, switching scenarios, a typing chat, a popping customer-story card, a soft sheen on a status line, arrows drifting in the main button.
- **The product's language as graphics**: illustrate with the product's own elements (a selection frame with its size around the logo, named cursors in the margins, a scale with a comet). More honest and alive than abstraction.
- Scripted animations (a hero assembling, demo steps) take 200–800 ms per step, one after another. A loop over 5 s gets a pause control or stops after a few cycles (`motion.md`, § 1).
- Interface micro-motion: color, background, opacity, a small shift; 100–250 ms, soft ease-out. Entrances once; `prefers-reduced-motion` always.
- Never jumps, springs for their own sake, parallax, endless blinking, every block flying in on scroll.

## 10. Illustration as a technical drawing

- Without the user's photos or screenshots (`visual.md`, § 4), draw it yourself in SVG or canvas rather than use stock or a placeholder. Line graphics in code are quick and look better than borrowed pictures.
- Thin 1 px ink lines (0.5–1 px for isometric work), simple geometry, dotted construction lines, as in a technical drawing; no fills or color on a light surface, or one pastel fill on a few parts.
- **Isometric exploded view**: the product as a stack of layer plates in a thin isometric outline, a grid of data dots on each plate, each layer its own pastel hue, a ruler beside it with mono labels (time, levels). In motion the layers part and the whole slowly turns.
- **Connection diagram**: source cards, dotted lines with dots travelling along them, converging on one mark and leading into the result.
- A faint square grid of lines, or a grid of dots with a few colored particles crawling over it, behind the hero, fading to the edges: it dilutes the emptiness without noise. No crosses or labels.
- Infographics in the same language: a ruler of ticks (timeline, progress, choice), an isometric scheme of light lines, text labels. Feature icons: outline, one set, no color, in a small light tile with a hairline ring.
- **Lines, not masses**: fills only in small details (dots, diamonds, one plane). The illustration stands beside the text in emptiness; text cards laid over an illustration are noise.
- Check: is the graphic louder than the heading? More than two hues? Decoration without a function (patterns, frames, textures around the page)? Simplify.
- Never 3D renders, filled volumes across the screen, blobs, little people, gradient abstractions, decorative patterns framing the page.

## 11. A quiet ending

- The final call is text on the same background as the whole page: a short phrase (the one place allowed to be loud, 4–5× body, or the bookend size of the hero), one dark button, or the dark + light pair, a large pause around it.
- Check: is the ending set off by a background, gradient, photo or colored plate? Remove it; keep the words and the button.
- Never gradient or colored CTA banners, photos behind the call, a full-width rounded "banner card".

## 12. The same taste in interfaces

Admin panels, CMS, dashboards: the same code, denser. There is little emptiness, so order does its work.
- **Paper**: one app background; the sidebar a tone 2–4 % darker, content on white. No colored sidebars or headers.
- **Ink**: the same 3–4 brightness levels; one large element per screen, the page title; everything else in 1–2 sizes near body.
- **Ma becomes order**: one grid on a 4/8 step, equal row heights, groups separated by spacing. Tables without vertical lines, rows by a hairline or a tonal stripe.
- **The product's voice**: the user's content is the main thing on screen. The chrome recedes: gray icons, secondary actions on hover or in a "…" menu.
- **One flash**: color only for state (error, selection, link, status); status labels muted and of equal lightness.
- **Two buttons and focus**: one dark main button and one main task per screen; the rest light or text.
- **Breath**: micro-motion of 100–200 ms only, no decorative animation.

## Where the same moves turn into noise

- **Calm type does not save loud graphics.** Isometry made of filled 3D volumes across the screen, a patchwork floor of many hues plus an acid green, text cards over the art, a dotted pattern framing the page, logos in colored plates, mono caps everywhere: the same tools as the thin-line version, the opposite result.
- **Gradients without a job**: sunset bands between sections, a 2000 px aurora glow, dark cards fading black to cyan, light and black sections alternating, a yellow button among multicolored particles. The type was fine; the page still shouts.
- **Color that codes nothing**: six feature icons in six colors. **A soft class of type**: rounded grotesques, however well tuned.

## Taste test before "done"

1. What can be removed? Remove it. (Noise only: the signature and the brave moves are not noise.)
2. Is the background light and single? Do surfaces differ only slightly?
3. How many places have color: three or fewer, each with a meaning, or bold color that passes the clown test?
4. Only two kinds of buttons, dark and light, in one shape?
5. Any frame, shadow or gradient without a function? Remove it.
6. Does the page hold on type alone, headings at 300–600 and restrained in the middle?
7. One focus per screen, clear in five seconds, and is it the product?
8. Is something alive (line graphics, a live demo), and is all motion quiet?
9. Does the page end with words and a button on its own background?
10. Name three things a designer would steal from this page. Fewer than three, or plain Claude would have made them too: the page is neat, not designed. Go back to the reference and Art direction (`SKILL.md`).
