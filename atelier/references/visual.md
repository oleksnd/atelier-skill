# Visual language: type, color, surfaces, imagery, direction

For step 3, after `taste.md`, which sets the defaults this file works within. Every choice becomes a token at once (`build.md`, § 1).

## 1. Type

- **At most two families** with roles (headings, text), close in x-height and letter shape so mixed lines don't jump (never a round geometric beside a narrow square grotesque); a third only for one role (the mark, a big number, code); mono beside text set ~0.9em, since it reads larger. Prices and timers need `tabular-nums`, not a monospace font.
- **At most three weights.** Headings 300–600 by default, usually 400–500, 700+ only with a reason (`taste.md`, § 5); hierarchy comes from size, brightness and space, not from bold. 500 beside 400 is fine for small headings, labels and buttons; two weights that close are never used for the same role.
- **Choose by the product's character** in two words from the brief ("exact, dry"), not the niche's first association: "creative" is not automatically serif plus sans.
- **Line height falls as size grows**, always unitless (`%` and px inherit as a fixed height): poster `h1` 0.9–1.0, large headings 1.0–1.15, `h3` 1.2–1.3, body 1.5–1.65, small text 1.4–1.5, one-line controls (buttons, nav, tags) 1–1.2. Large x-height or longer lines take the upper end. Headings get width in `ch` on the element (`h1` ~20ch, `h2` ~30ch).
- **Tracking** in `em`, never px: large headings −0.02…−0.06em, tighter as they grow (0 for a face drawn tight, narrow bold 0…−0.015em), body 0, text under 14 px, light weights (300 and below) under 24 px and light text on dark +0.01…0.02em, all caps +0.05…0.1em (caps only where justified, such as the mark or an abbreviation).
- **Body** from 16 px, 45–65ch per line (`max-width: 65ch`); `text-wrap: balance` on headings, `pretty` on paragraphs; `font-synthesis: none`. Captions and labels in sentence case, no tracked caps.
- **Underlines** clear the letters, never the browser default: `text-underline-offset: 0.2em; text-decoration-thickness: max(1px, 0.06em)`, in `em` so the line scales with the text.
- **The mark** in nav and footer may use another font: a mark in the body font at 600 reads as "no brand".

**Banned as a default** (picked first, so they read as unchosen): Roboto, Open Sans, Lato, Poppins, Source Sans, Nunito, Montserrat, Raleway, Work Sans, DM Sans, Plus Jakarta Sans, Inter and Inter Tight, system font, Helvetica and Arial for headings; Merriweather, Lora, Georgia for body; rounded grotesques. Allowed if the user asks, the brand or the project has them, or as body text of a working surface.

**Source: Google Fonts only.** Propose and use only families from Google Fonts (linked or self-hosted from there), no other libraries or foundries, unless the user names or supplies their own fonts. **Quality bar**, every family checked before you name it: Latin and Cyrillic, a real italic, at least the weights the page uses (400, 500, 600; 300 for light headings), ideally variable. Missing one of them, it is not proposed; the user may still ask for it.

**Shortlist for interfaces** (all pass the bar, checked December 2026); recommend one per project by its character, with a one-line why, and offer the rest. No family is the default for every project: the same face on every page is the next tell.
- *Fira Sans*: humanist and compact, long lists and tables.
- *Geist*: neutral, strict and technical, a product look.
- *IBM Plex Sans*: engineering character, dense data, dashboards.
- *Libre Franklin*: classic American gothic with character for headings.
- *Wix Madefor Text*: modern grotesque, very readable; no 300.
- *Ysabeau Office*: warm humanist, text-heavy and friendly products.
- Serif headings: *Source Serif 4*, *Literata*, *Spectral*. Mono for code and data only: *Geist Mono*, *JetBrains Mono*, *IBM Plex Mono*.
- Popular but without italic (Onest, Manrope, Golos Text, Geologica): only on request.

**The taste's reference class** (`taste.md`, § 5) is a set of qualities, not a name: a neutral neo-grotesque with an even texture, a display/text pair close in x-height, Cyrillic and a real italic, optical sizes where the family has them, tracking tuned by the values above. Helvetica Now, Neue Haas Grotesk, Söhne, Saans, Waldenburg are paid: the sample to measure against, used only when the user supplies them.

**Saturated** (fine, but need a reason): Playfair Display, Cormorant Garamond, DM Serif Display, Fraunces, Instrument Serif, Space Grotesk, Bebas Neue, Unbounded for headings; Instrument Sans, Mona Sans for text.

**Non-Latin scripts**: check the family covers the script in every weight and style used. Many fashionable Latin fonts lack Cyrillic or an italic and the browser silently substitutes or fakes them.

## 2. Color (OKLCH)

**Background** by `SKILL.md`, rule 8 (values in `taste.md`, § 1); another one follows the request exactly where it applies. When a dark or colored theme is asked for, choose it from the client's photos, materials and brand, not niche reflexes ("IT means dark", "books mean cream", "kids mean pastel").

**Declare the color posture before code.** On a light page:
- *Restrained* (the taste's default): monochrome interface plus one accent in 1–3 places per screen, or one role for the whole site (`taste.md`, § 3).
- *Bold*: when an idea, the brief or the user asks for more color, by the taste's discipline: color in the content layer only, large areas as pale tints or pastels with ink text, one hue per block in steps, several hues in one place per page and each tied to a concept, never in page or section backgrounds. Run the clown test.

Only when colored backgrounds or a bold style are asked: *Confident* (one saturated color on 30–60 % of the area as section fields) or *Flood* (the whole surface). On a light page, strength comes from scale, type contrast, the accent and real imagery.

- Text L 0.16–0.24 (near-black, may carry a hint of the accent hue), never `#000`. Lines, muted text and inner panels neutral or barely tinted (chroma ≤ 0.015; warmer reads muddy sooner than cooler). On request only: dark background L 0.12–0.18 with text L 0.88–0.96.
- One accent, chroma 0.12–0.22, never acidic, with a paired text color; focus in the accent hue; status colors only for real states.
- Secondary text is a darker neutral keeping 4.5:1. On a colored background it takes that hue, never gray.
- No framework default palette (indigo-500, slate-900): mix the page's own colors.
- Accents and requested backgrounds go wider than cream-with-terracotta or graphite-with-neon: take the hue from the client's own photos, materials and brand, not from the niche.

## 3. Surfaces and depth

- **Separation ladder**: air → thin line → light neutral panel without border (inside a section) → card (border or shadow, not both, only for something independently interactive). Different seams use different steps. A line only where air can't do the job, dividers soft (about L 0.90 on white; control borders still 3:1). Each border is drawn once: adjacent cells share one line, never a doubled seam or overlapping translucent edges. A box means a group: never one container around unrelated things, never one group split across two.
- **Forbidden**: card inside a card; white cards on a colored page background (white cards and fields on a light gray panel with the taste's micro-shadow are the allowed form, `taste.md`, § 6); a colored stripe on one edge of a rounded card; glass and backdrop blur as decoration; colored glow instead of shadow on interface elements (a soft single-hue glow behind a product mockup is atmosphere, `taste.md`, § 3); hard offset shadows (`4px 4px 0`) outside neo-brutalism; two `position: sticky; top: 0` at once.
- **One shadow token and one lift token per page.** The shadow is soft, downward and tinted, not black (the default token in `build.md`, § 1); white surfaces on a gray panel share it. The lift, a soft multi-layer version in the same tint, goes on one elevated element (modal, main card, the product window). Dark themes use lightness steps, not shadows.
- **One radius** for the page (plus at most one for buttons); nested radii concentric (inner = outer − padding, at least 4 px).

## 4. Imagery

**Source order**: the user's photos and footage → the user's product screenshots → the product built in HTML (§ 5) → a generated image, if the environment can and the user doesn't mind, saved into the project → a freely licensed photo, if the project allows external images, credited → full-height typography. An empty gray "photo here" box is worse than an honest type section. Never guess image URLs.

- **What leads**: a place, food, object, craft, event, people at work → photos, the largest thing on the first screen. Software → the interface; at most one or two photos, each passing the deletion test (remove it and the page loses a fact; a night city or a laptop on a desk fails). Words (docs, manifesto) → type and code.
- **Big or nothing**: from 6 of 12 cols and 440 px, or full width; one subject, tight crop, the subject near a third line via `object-position`, never cut by text; varied ratios (4:5 by text, 16:9–21:9 across, 1:1 in pairs). Generated images match their container's ratio and share light and palette.
- Below the first screen photos take at most a third of the page; never two photo sections in a row.
- **Text on a photo** sits on its area with least detail; if needed a 35–65 % gradient on the text side, never a muddy full veil; contrast 4.5:1.
- **A requested illustration** is drawn in SVG or CSS in the page's palette and stroke width, large, with a role (hero visual or signature), moving by SKILL.md, rule 9. With no imagery at all, draw it in the page's manner rather than use stock (`taste.md`, § 10).
- **Diagrams** (how it works, a flow, an architecture) take the page's fonts, palette, stroke and radius, never the default diagram look (slate grays with blue, amber, green and purple pastels). The usual failures are geometric:
  - *Cut first*: draw only what a sentence or a table can't say; two boxes that always travel together are one; drop an arrow the layout already shows; at most 9 boxes, else an overview and a detail; the accent on the 1–2 boxes the story is about; every fact visible without hover.
  - *Nothing crosses*: a line never cuts a box or a label; labels sit ≥ 10 px off a straight line and ≥ 15 px off a curve, on the outer side of the bend; detours pass ≥ 20 px outside what they go around. Equal gaps between siblings (24–32 px with an arrow), widths in a row within 60 px, a column shares one center line.
  - *One connector language*: straight when the ends are aligned, otherwise only smooth curves or only rounded elbows. Arrowhead markers get `markerUnits="userSpaceOnUse"` (else they grow with the stroke) and an equal ≈ 5 px gap at both ends; on a curve the last control point shares `y` with the end to arrive horizontally, `x` to arrive vertically, or the head lands crooked.
  - *Text*: SVG `y` is the baseline; center in a box with `dominant-baseline="central"` or `y = box center + 0.35 × font-size`. Size boxes from the text (≈ 0.6 × font-size per Latin character, 1 × per CJK one, plus padding), one line ≈ 3 × font-size high. Write `&amp;` `&lt;` `&gt;` in SVG text.
  - *Order and frame*: paint group frames, then connectors, then boxes and text, then any line looping back across boxes; group frames share one dash, radius and padding. The `viewBox` hugs the content with even margins; on phones draw a vertical version rather than shrink labels below 12 px.
- **SVG to edit in Figma** (a faux UI for a bento card, an illustration someone will open, resize or adapt for a phone in Figma): the file is a layer tree, not a picture. Figma turns native shapes into editable layers but reads no layout, so every layer lands pinned left and top; what stays live is each shape's own properties.
  - *Native shapes, never flattened*: a card, button, field or pill is a `<rect>` with `rx` (a rectangle whose radius survives a resize); a dot or avatar a `<circle>`; a divider a `<line>`; every label a `<text>` with a real `font-family`, `font-size` and `font-weight`, never outlined. `<path>` only for icons and free shapes.
  - *Nothing that cuts or bends*: no `clipPath` or `mask` to round corners or crop (the shape rounds itself, content that would overflow a card is shortened or ended inside it, the scene's crop is the `viewBox`); no `transform`, coordinates written absolute; no `filter` (shadow and blur are added in Figma as effects).
  - *Plain file*: an integer `viewBox` with matching `width` and `height`; fill and stroke as attributes on each shape, no `<style>`, classes, CSS variables, `<use>`, `<symbol>`, `<image>` or `<foreignObject>`; borders stay 1 px strokes, which keep their width on a resize, as UI borders should. Animation lives in the page's CSS, targeting ids from outside the file; Figma gets the still frame.
  - *Layers by component*: one `<g id="…">` per card, button or row, 2–3 levels deep, named in the user's words; draw order is layer order.
  - *A phone is a second drawing*: a narrow slot gets its own composition at 358–390 wide, never the desktop one squeezed. Where it needs real auto layout, build it in HTML (§ 5) and bring it into Figma with Figma's own code-to-design capture, if the user has it.
  - Before handing over, search the file: zero hits for `mask`, `clipPath`, `transform`, `filter`, `<use`, `<style`.
- **Never, unless asked**: a drawn object, plant, person or landscape bigger than an icon; a gradient block instead of an image; a row of identical icons for a quantity (write the number); illustration packs, mascots, 3D blobs, isometric scenes of filled volumes (a thin-line isometric drawing is allowed); stock faces as proof; text baked into an image; drawn browser or OS chrome (title bar, traffic lights, address bar); the product window itself is drawn without it (§ 5).
- **Icons**: only where they speed recognition, at text size, stroke matched to the text weight beside them; one library, one stroke, `currentColor`, no colored circles, no emoji; a hue only when it codes something. **Logos**: only the user's own and clients who may be shown. **Video**: `autoplay muted loop playsinline` with a `poster`.

## 5. Product built in HTML

With no screenshots, show the software built in markup, reading as a real product, simplified to what the viewer needs.

- **Five failures**: too much (real text everywhere reads as generated); wireframe (two gray bars and a button); boxed (the window shrunk into a card with even margins); flat (everything the same weight); bland (stock grays, none of the page's accent and fonts).
- **The fix**: a full, structured screen in quiet grays; real words only where the story is (3–7 strings), placeholder bars at the edges; a crop that puts the eye on the story; the window takes two thirds of the stage and runs off an edge.
- **Invented data only**: `example.com`, made-up names and amounts, test card numbers. Never real user or client data, internal figures or keys. Forms send nothing. No copies of anyone's sign-in or payment pages. No sparkles, purple, or letter-in-a-square logos.
- If a dedicated skill for product mockups is installed, follow it for complex product illustrations and animated demos.

## 6. Your own direction

For "unique", "not a template", or a brief with room:

1. **Study the subject**: what only this client has (the name and its meaning, the place, the verb of their work, real numbers, hours, rituals, what their world makes, customers' words).
2. **Set aside the page you'd make anyway** and its obvious twist: text-left split, three numbered steps, label / value rows, a final form strip, a dark footer under a huge mark, small gray captions. Two of these in a plan make it the template. The light page with ink and one accent is not on this list: it is the taste (`taste.md`); uniqueness comes from the idea, the signature and the live graphics, not from changing the palette.
3. **Go wide, then choose**: three maximally different directions in two lines each (idea, structure, look). Build the one that uses the most step 1 facts and stops working with a competitor's name on it (test 5).
4. **The idea runs the whole page**, in type, color, structure, motion or what the visitor does, down to the footer. An idea that ends at the first screen is a template with a good hero.
5. **Competitor test**: put the nearest competitor's name on it. Still works → too generic.

Direction is one line of material (ink, fonts, controls, accent, one texture; a light background unless asked), inside the taste. It sets palette and surfaces, never the section order.

**Exhausted right now** (the tells of current generated design; review the list as fashions move), refused on sight unless the brand or the reference has it: cream + high-contrast serif + terracotta; near-black + one neon + glow; purple-blue or purple-pink gradients; teal on dark; "space" unrelated to the product; the "newspaper" look (hairlines, italic serif, mono captions); flat brights with thick black borders and offset shadows; gradient text; mono "for a technical feel" with no code on the page; color by niche (blue software, green health); texture or props of the product's trade as decoration (SKILL.md, "Carry the system, not the motif").

**Over-correction**: removed decoration is not replaced by the next trend (glow → glass, cards → bento). A clean but faceless screen is not done: the idea and the signature finish it, not a new effect.
