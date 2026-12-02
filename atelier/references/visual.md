# Visual language: type, color, surfaces, imagery, direction

Reference for step 3. Everything chosen here becomes tokens right away (template in `build.md`).

## 1. Type

- **At most two families** with clear roles (headings and text); a third only for one role: the mark, a large number, code. Prices, timers and counters don't need a monospace font: `font-variant-numeric: tabular-nums` on the body font is enough.
- **At most three contrasting weights** (for example 400 and 700, or 300 and 800). In-between 500 and 600 next to 400 read as indecision.
- **Choose by the product's character, not by the first association with the niche.** Not every "creative" brief is a serif with a neutral sans: a geometric, neo-grotesque or expressive sans is often stronger.
- **Large headings:** tracking −0.02…−0.04em (narrow and bold 0…−0.015em), line height 1.0–1.15, a poster `h1` 0.9–1.0. Width in `ch` on the element itself: `h1` ~20ch, `h2` ~30ch.
- **Body:** from 16 px, line height 1.5–1.65, line length 45–75ch (`max-width: 65ch`), `text-wrap: balance` on headings, `pretty` on paragraphs, `font-synthesis: none`.
- **Captions and labels** in sentence case, no tracked-out caps.
- **The mark in the nav and footer** may use another font: a mark in the body font at 600 reads as "no brand".

**Banned as a default choice** (they are picked first, so they read as unchosen): Inter, Roboto, Open Sans, Lato, Poppins, Source Sans, Nunito, Montserrat, Raleway, Work Sans, DM Sans, Plus Jakarta Sans, the system font, Arial, Helvetica as the voice of headings; Merriweather, Lora, Georgia for body text. Allowed if the user asks, they are already in the project, or for the body text of a working surface that needs a neutral sans.

**Saturated** (good, but the first answer, needs a reason): Playfair Display, Cormorant Garamond, DM Serif Display, Fraunces, Instrument Serif, Space Grotesk, Bebas Neue, Unbounded for headings; Geist, Instrument Sans, Mona Sans for text.

**Cyrillic and other scripts.** For a non-Latin site, first check that the font covers the script in every weight you need. Many fashionable Latin families (including most Fontshare fonts) lack Cyrillic, and the browser silently substitutes a fallback.

## 2. Color (OKLCH)

**The background is pure white by default.** The page and every section sit on clean `#ffffff`. No cream, beige, tinted off-white, gradients, dark themes or colored section fills unless the user or the brief asks for a different background or style; then follow that request exactly where it applies. Inventing a background is the most common way a generated page goes wrong, so don't.

When the user does ask for a non-white or dark theme, choose it from the scene, not the niche: "IT means dark", "books mean cream with a serif", "kids mean pastel" are reflexes.

**Color posture** is declared before code. On the default white page:
- *Restrained*: the accent under 5 % of any screen (main button, active item, focus).
- *Palette*: 3–4 colors, each with its own role, living in buttons, imagery, illustrations of the product, type and small fills inside components, never in the page or section backgrounds.

Only when the user asks for colored backgrounds or a bold style:
- *Confident*: one saturated color on 30–60 % of the area in large fields, as section backgrounds.
- *Flood*: the whole surface in the brand color.

On white, strength comes from scale, type contrast, a confident accent and real imagery, not from background color. Color sprawling without a declared posture is a mistake.

**Numbers:**
- Background: pure white `#ffffff` by default. Text L 16–24 (near-black, may carry a slight tint of the accent hue), never pure `#000`. Neutrals for lines, muted text and inner panels are neutral or very lightly tinted. Only on request: a non-white light background L 92–98, or a dark one L 12–18 with text L 88–96.
- One accent with chroma 0.12–0.22 and a paired text color on it. Focus in the accent hue. Status colors (error, success) only for real states.
- Secondary text is a darker neutral that keeps 4.5:1 on white; on a colored background (only on request) it takes that background's hue, not gray. A dark panel changes the text color in the same rule; gray text on a colored background is forbidden.
- A framework's default palette (indigo-500, slate-900 and the like) gives the template away: mix the color for the page.

**Wider than beige.** Models reach for cream with terracotta on their own (as soon as "craft", "food", "warm", "vintage" appears in the brief) or for dark graphite with neon purple. The default answer is a white page; for the accent and imagery, and for a background only when the user asks for one, look wider: bold color blocking; deep roast, forest, ink or marine darks; cool architectural stone and silver; sunlit pastels; crisp gallery light.

## 3. Surfaces and depth

- **The separation ladder:** air → thin line → light neutral panel without a border (inside a section, not as a section background) → card (border or shadow, not both, and only for something independently interactive). Different seams use different steps.
- **Forbidden:** card inside a card; white cards on a tinted background; a colored stripe along one edge of a rounded card; frosted glass and background blur as decoration; glowing colored halos instead of shadows; hard unblurred shadows (`4px 4px 0`) unless the style is neo-brutalist.
- **Shadow:** one soft shadow per page, offset downward and tinted with the background, not black: `0 1px 2px oklch(20% 0.01 <hue> / 0.05)`; one elevated element (modal, main card) may get a soft multi-layer lift in the same tint. On a dark theme, depth comes from surface lightness steps, not shadows.
- **Corner radius:** one for the whole page (plus at most one for buttons). Nested radii are concentric: inner = outer − padding.
- Two `position: sticky; top: 0` at once are forbidden.

## 4. Imagery

**Source order:** the user's photos and footage → screenshots of the real product from the user → the product built in HTML (§ 5), if there are none yet → a generated image, if the environment has an image-generation tool and the user doesn't mind, saved into the project → a freely licensed photo, only if the project allows external images, with credit → full-height typography, if the page is about words. An empty gray box "photo goes here" is worse than an honest typographic section. Don't guess image URLs.

- **What leads:** a place, food, an object, a craft, an event, people at work → photos lead, the photo is the largest thing in the first screen. Software → the product's interface leads, at most one or two photos, and each passes the deletion test: remove it and the page loses a fact. A city at night, a laptop on a desk and an office building fail the test. Words (docs, manifesto) → type and code.
- **Big or not at all:** a photo on 6 of 12 columns and from 440 px, or full width. One subject per frame, tight crop. Varied proportions (4:5 next to text, 16:9 or 21:9 across, 1:1 in pairs). Generated images match the container's ratio, share light and palette across the set, one image per item.
- **Balance:** below the first screen, photos take no more than a third of the page. Two photo sections in a row are forbidden.
- **Text over a photo** sits in a calm spot of the frame; if needed, a 35–65 % gradient on the text side, but a frame with clean empty space beats a muddy dark full-screen veil. Contrast 4.5:1.
- **User-requested illustrations are the exception to the list below.** When the user asks for an illustration ("draw a car on the home page", "an illustration with animation"), draw it: clean SVG or CSS, in the page's palette and line weight, large enough to carry its section, and always animated (`motion.md`, § 1). A requested illustration is a key element of the page, so give it a role (hero visual or the signature) and a motion that fits the object: wheels turn and the car rolls in, a door opens, steam rises.
- **Never (unless the user asked for it):** a drawn SVG or CSS illustration of an object, plant, person or landscape bigger than an icon; a gradient block in place of an image; a row of identical icons depicting a quantity (just write the number); illustration packs and mascots, 3D blobs, isometric scenes; stock faces as proof; text baked into an image; a drawn browser or OS window with "traffic lights" and an address bar.
- **Icons** from one library, one stroke weight, one size, `currentColor`, not in a colored circle. No emoji instead of icons. **Logos** only the user's own or those of clients who may be shown.
- **Video** `autoplay muted loop playsinline` with a `poster`.

## 5. Product built in HTML

If software has no screenshots yet, the first screen and feature sections show the product built in markup. It must read as a real product, simplified to what the viewer needs.

- **Five failures:** *too much* (real text in every row, numbers everywhere: the more detail, the more "generated"); *wireframe* (two gray bars and a button); *boxed* (the whole window shrunk into a card with even margins, like a pasted screenshot); *flat* (every object the same weight in the same frames, nowhere for the eye to land); *bland* (a gray window with no brand character).
- **The fix:** a full, structured screen in quiet grays; real words only where the story is (usually 3–7 strings), placeholder bars for the rest, at the edges; a crop that puts the eye where the story is; the window takes at least two thirds of the stage and runs off an edge. An empty corner or a window floating with air on all sides looks unfinished.
- **Invented data only:** `example.com`, made-up names and amounts, test card numbers. No real data from the user, clients, internal figures or keys. Forms work locally only and send nothing. No copies of someone else's sign-in or payment pages.
- **No clichés:** no sparkles, no purple, no "letter in a colored square" as a logo.
- If the user has the `stageshow-lite` skill installed, follow it for complex product illustrations and animated demos (windows, phones, bento, cursor).

## 6. Your own direction

When the user asks for "unique", "not a template", "something of our own", or the brief leaves room:

1. **Study the subject.** What only this client has: the name and what it means, the place and what it looks like, what they do in one verb, their real numbers, hours and rituals, what their world makes, prints or wears, their customers' words.
2. **Set aside the page you would have made anyway**, and its obvious "twist". Usually: a split with text on the left and image on the right, three numbered steps, "label / value" rows between lines, a final strip with a form, a dark footer under a huge mark, small gray captions, a light background with one neat accent. Two of these in one plan mean the plan is the template.
3. **Go wide, then choose.** Three maximally different directions of two lines each: the idea, how the page is structured, how it looks. Build the one a design director would fight for, not the safest one.
4. **The idea runs the whole page.** One thought true only for this client lives in the type, color, structure, motion or in what the visitor does. An idea that ends at the first screen is a template with a good first screen. The first screen's boldness holds down to the footer.
5. **Competitor test:** put the nearest competitor's name on the page. If it still works, the decision is too generic.

**Direction as material.** The theme is described in one line of material (ink, fonts, controls, accent, one texture; the background stays white unless asked) and sets the palette and surfaces, but never the order of sections.

**Exhausted, refused on sight** (unless the brand explicitly asks):
- cream background + high-contrast serif + terracotta accent;
- near-black background + one neon accent + glow; purple-blue and purple-pink gradients; teal on dark; "space" with no link to the product;
- the "newspaper" style with hairline rules, italic serif and small mono captions;
- flat bright colors with thick black borders and offset shadows;
- gradient text; a monospace font "for a technical feel" with no code or data on the page;
- color by niche (blue for software, green for health); paper, grain, stamps or rulers as decoration; a drawn thing instead of a real one (unless the user asked for an illustration).

Check: if the style can be guessed from the product's niche alone, the decision is too predictable.
