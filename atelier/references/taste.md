# Taste: the basics

The built-in taste is the house default: what Atelier does where the user, the brief, the reference and `DESIGN.md` say nothing. **A reference wins wherever it speaks** (`SKILL.md`, Art direction): whatever it does, quiet or loud, is this project's style. Without one, the taste fills the gaps inside the character picked in init: of two correct options, take the one closer to it. Values are ranges; pick one and hold it on the whole page. A "by default" is a starting point, broken for a reason (the reference, the user, the page's idea) named on the card, except the light theme, which only the user, the brief or the reference turns dark or colored (`SKILL.md`, rule 8); a "never" is a tell of generated design and holds unless the reference does it.

## 1. Paper

- Page white or a light neutral (L 0.95–1, chroma ≤ 0.015): pure white, a soft gray, a cool or warm off-white, in one neutral row: cold (pure gray) or warm (a drop of brown); every gray stays in it. The tone follows the character or the brand, never the niche (books are not cream).
- Surfaces (panels, fields, the light button) sit 2–5 % lightness off the page. No colored section backgrounds unless asked.
- Dark only as a function (a night mode) or on request.
- **Warm** (when the brief or init asks for warmth): the warm row of paper; ink with a natural hue (hue 40–80, chroma ≤ 0.02); pastels (L 0.90–0.95, chroma 0.03–0.06) only on small surfaces, never a page or section background; one earth tone (L 0.45–0.60, chroma 0.06–0.12, hue 40–70); softer radii (16–20 px). Emptiness, type and the single main button stay.

## 2. Ink and hierarchy

- Hierarchy by brightness, not by color: one ink in 3–4 solid levels, never opacity: text L 0.16–0.24; secondary and muted text at 4.5:1 on the actual page (L ≤ 0.55 on white, ≤ 0.50 on a gray page); lighter only for lines and disabled states. Secondary text never takes a hue of its own.
- Never colored headings at rest, colored icons without meaning, gradient text.

## 3. Color

- **Default: monochrome plus one accent**, clean and never acidic, in 1–3 places per screen, each use meaning something (the main action, a status, one detail); or one role for the whole site (only links, only the main button).
- **Color lives in the content** (photos, the product, charts); the chrome (nav, buttons, fields, background) stays ink.
- **More color**, when the user or the reference wants it: large areas only as pale tints or pastels with ink text; saturated color only on small areas; one hue per block; several hues only when each codes something. Clown test: remove the color in your head; did the block lose meaning? No: cut it.
- **Gradients only with a function** (one hue fading into the background, a soft glow behind the product). Never through three hues or as a transition between sections.
- Client logos and service icons in one tone.

## 4. Buttons and navigation

- The main action is the darkest fill on the page (ink, unless the brand or the reference fills it with the accent); the second is light (a tone 3–5 % off the page, or a hairline ring). One of each per screen (`build.md`, § 5).
- One shape per product: pill, rounded rectangle or square.
- Height: compact interfaces and the nav 32–36 px (hit area 44 on touch), landing pages 48 px, the same as fields.
- Quiet nav: links 13–15 px, a text sign-in and one small dark button.

## 5. Type

- A calm neo-grotesque from the Google Fonts shortlist (`visual.md`, § 1); one family, or a strict display + text pair.
- **Headings 300–600 by default, usually 400–500**: hierarchy by size, brightness and space, not by bold. 700+ and all caps are tools that need a reason (a short display word, a poster character, the reference); rounded grotesques only on request.
- **Restrained scale by default**: `h1` about 3–3.5× body (44–64 px at 1440), `h2` 2–2.6× (28–44 px). **Loud** (72–96 px) sits on the page's strongest statement: a 2–4 word line, the hero, the ending or one climax between them. At most two per page; a calm page may have none.
- Heading `line-height` 1.0–1.15, tracking 0 to −0.06em (larger is tighter), `text-wrap: balance`. Change one property per level: size, or weight, or brightness. More space above a heading than below.
- **Two-tone phrase**: the core of a statement in the text color, the continuation in muted gray. One way to emphasize without bold or color, beside a line break or a smaller second line; never on every heading.
- Labels and captions in sentence case, muted. Mono only with a function (code, numbers, status).

## 6. Emptiness and structure

- Pauses between major blocks: the `--section` token (`layout.md`, § 2), at least 3–4× the gaps inside a block.
- Groups hold on emptiness and alignment to one grid, not on frames. Everything sits straight on the grid by default; a tilt is a deliberate move the reference or the character calls for, repeated, never one crooked card.
- A surface is separated by tone or by a line, never tone + border + shadow. White cards on a light gray panel may share one faint micro-shadow.
- Structure from wide margins and one left alignment line, or from thin 1 px lines along the container and between sections on dense pages.

## 7. One focus, real proof

- The first screen holds on the heading and one main object: the product working, or a tool the visitor can try in five seconds. One point of attraction per screen; the rest balances it with emptiness.
- Proof is the real product or interface, muted, fading into the background instead of a frame and shadow. A live fragment beats a screenshot.
- Never collages, stock people, abstract 3D.

## 8. Lists as text

- 3–4 items: columns of a short heading and two muted lines, no icons. 6–12: a 2–3 column grid with small outline icons, no cards. Longer: a menu plus a preview. Specs and tiers: rows divided by 1 px lines.
- Check: remove the icons and cards; did the list only get cleaner? Then remove them.

## 9. Alive but quiet

- Motion shows the product at work (a reaction, a demo, a switch of scenarios, a line drawing of the work); one that shows nothing is cut.
- Interface micro-motion: color, background, opacity, a small shift, 100–250 ms, soft ease-out. Entrances once; `prefers-reduced-motion` always. A large scene over 5 s gets one pause control, small loops stop by themselves (`motion.md`, § 1).
- Never jumps, springs for their own sake, parallax, endless blinking, every block flying in on scroll.

## 10. Illustration

- Without the user's photos or screenshots (`visual.md`, § 4), draw it in SVG or canvas rather than use stock or a placeholder.
- The manner comes from the reference or the character (line, flat shapes, hand-drawn, cut-out photos). With neither: thin lines and simple geometry in the page's stroke, at most one pastel fill on a few parts. It shares the page's stroke, type and palette.
- Draw with the product's own elements (its interface, its data, its controls), never with decorative props.
- Check: is the graphic louder than the heading? More than two hues? Decoration without a function? Simplify.

## 11. The ending

- The last screen rests and repeats the action plainly: a short phrase, one main button (or the main + light pair), a large pause around it. By default on the page's own background; a banner, photo or dark band needs a reason from the reference or the idea, never just to close the page.

## 12. Interfaces

Admin panels, CMS, dashboards: the same basics, denser. One app background, the sidebar a tone darker; one main figure or action per screen (equal stat cards in a row are fine); one grid on a 4/8 step; tables without vertical lines; color only for state; one dark main button per screen; micro-motion only.

Data: one main chart, clearly the largest thing on the screen, unless the screen exists to compare charts; the rest takes another form (a ranked list with thin bars, a short table). Chart by the data: trend → line, comparison → bars, share → one stacked bar, goal → progress bar. One accent per chart on the series that matters, the rest in neutral steps. A stat card is a label, a figure and its change against what ("+12% vs last month"); sparklines and mini bars only where a row's trend matters, never as filler.

## Taste test before "done"

Without a reference (with one, the side-by-side comparison in `SKILL.md`, step 2, replaces this):
1. What can go without the visitor losing anything (`ux.md`, § 2)? Remove it.
2. One light background, surfaces only slightly different?
3. Color in three places or fewer, each with a meaning?
4. Two kinds of buttons, one shape?
5. Any frame, shadow or gradient without a function?
6. Does the page hold on type alone?
7. One focus per screen, clear in five seconds?
8. Every control answers hover, focus and press; motion matches the project's level; nothing moves without a cause?
9. Does the last screen repeat the action plainly, with nothing louder than its button?
