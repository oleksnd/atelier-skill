# Floor and pre-ship check

Read the floor right before code, the whole file before saying "done". Details live in the file in brackets.

## Floor: never break

1. Interface colors and fonts only through tokens; artwork keeps its own colors (`build.md`, § 1).
2. No `transition: all`; no animating `width`, `height`, `top`, `left`, `margin` (`motion.md`).
3. A headline is one weight, style and color: no lone italic, colored or gradient word. Emphasis by a line break, a second line of another size, or the two-tone phrase (the continuation in the muted gray, `taste.md`, § 5).
4. `overflow-x: clip` on `html` and `body`, never `100vw`; no horizontal scroll at 320–1920.
5. Every interactive element has hover (mouse), visible `:focus-visible` and `:active`; illustration motion and the entrance follow the surface and motion level (SKILL.md, rule 9), none added to animate.
6. Every animation has a reduced-motion variant; content visible with JS off.
7. No invented numbers, testimonials, logos, names, awards or prices; forms never fake success; no pressure or tricks: fake countdowns or scarcity, pre-ticked consent, shaming declines, exits harder than entries, fees shown late (`ux.md`, § 4).
8. In our own blocks: no eyebrows, decorative badges or chips, `01 / 02` without a real sequence, fake "LIVE" or "SCROLL" cues.
9. No `A · B · C` taglines, `Learn more →` arrows, decorative colored dots before captions.
10. No purple-blue gradients, gradients through three hues or as section transitions, neon on dark, card in a card, emoji for icons, drawn browser or OS chrome, decorative glass or glow on interface elements.
11. `h1`, its line and the main button fully visible at 1280 × 800; no strip of numbers at the bottom of the first screen unless the reference has one.
12. Bounded container: at 1920 the margins grow, not the lines.
13. Page and sections in one light tone (white or a light neutral) in one neutral row; dark or colored only when the user, brief or reference has it.
14. No lorem ipsum, "[Name]", TODO, `href="#"` or markdown asterisks on the page.
15. No em dash and no colon inside a sentence anywhere in page copy (`copy.md`).
16. A kit page exists (`build.md`, § 9) and every component on the pages comes from it with all its states; a new component went into the kit first; a reply that adds or changes a component carries the match table (`build.md`, § 9), all ✓.

## Pre-ship check

**Mockup** (with one, `handoff.md`, § 6): each drawn width beside its frame within the tolerance; *Fixed*, *Filled in* and derived rules listed; the style items (floor 8–13, sizes, compositions, color posture, reference, taste) are the mockup's.

**Reference** (with one, `SKILL.md`, step 2): screenshots side by side, block by block; every block on the map matches its counterpart in structure, scale, density and surface; the hero has the reference's structure.

**Without a reference** (`SKILL.md`, Art direction): the character picked in init holds on every screen; the signature is the strongest real thing from the brief (`layout.md`, § 3); the main tool or demo is a product moment, not a boxed form; no block is a template form (icon circles, three icon cards, a bordered form).

**First screen**: clear in 5 seconds what, for whom, what to do; on a selling surface the `h1` names the category, passes the competitor test and has one hard fact near it (number, place, price, date); the signature is there (`layout.md`, § 3).

**Hierarchy and rhythm**
- Squint test: blurred and in grayscale, you still see first, second and the groups, and no screen tips to one side.
- `h2` ≥ 28 px at 1440, headings 300–600 unless the card names a reason; scrolling 1440 × 900 screen by screen, each screen has an `h2`-size line or a visual from 360 px.
- Spacing from the scale, tighter inside groups; section gaps vary.
- 3–6 compositions, none twice in a row, dense alternating with quiet. One radius, one shadow token and one lift token; nested radii concentric (inner = outer − gap); lines centered on each other share parity (`build.md`, § 2).

**Typography**: at most two families, every weight covers the script; body ≥ 16 px, 1.5–1.65, ≤ 65ch; tracking in `em` by the `visual.md` values, caps opened; `balance` / `pretty`, no orphan words in headings; `tabular-nums` in prices and tables.

**Color**: posture declared and held, accent only in the roles the posture names; contrast 4.5:1 text, 3:1 large text and controls; no gray text on color; text never `#000`; no framework default palette.

**Diagrams**: no line through a box or label, one connector language, arrowheads level and evenly spaced, labels ≥ 12 px on phones (`visual.md`, § 4).

**Responsive** (390, 768, 1280, 1440, 1920; 320 for overflow): nothing overflows or is cut, mobile order as in `layout.md`, § 4, targets ≥ 44 px, input font ≥ 16 px, the worst real content holds: the longest heading and name, a label a third longer (translation), a missing photo or role, 1 and 7+ items in a repeated block, a long email; also at 200 % zoom. Rails snap, keep the gutter and swipe without moving the page; an active item in a rail is centered (`build.md`, § 5).

**States and shifts**: buttons and links have hover, active, focus, disabled; forms have error, sending, success; images have size or `aspect-ratio` and `alt`; fonts have a tuned fallback; `scrollbar-gutter: stable`; bars are `fixed` (`build.md`, § 4–5).

**Forms**: fields, radios and buttons look like the product's own, not a new style; each control fits its answer (stacked radios for a short choice, segments for views); every field labeled, 24 px between fields, a follow-up field under its option; empty fields flagged only on submit, errors cleared as soon as fixed; a modal has a fixed header and footer, a text Cancel, scrolls in the body, traps and returns focus, closes on Esc, keeps submit enabled (`build.md`, § 6).

**Usability** (`ux.md`):
- the walk done on the main task at 390 and 1440, every blocker fixed and the changed steps walked again; the job line has a verb and no component;
- nothing the brief didn't ask for, nothing opens on arrival; no cut left the visitor with new work;
- with minimal styling every control still reads as one (outlines, underlines, labels, field borders, scrollbars) and sits beside what it controls; nothing that isn't clickable looks clickable;
- next to the main button, what happens after and the answer to the worry;
- you-are-here shown (current nav item, step N of M); every step has an exit and the browser's Back works;
- unhappy paths designed (empty, no results, failure with input kept); irreversible actions confirmed by name, reversible ones undoable;
- key facts are real text.

**Consistency** (SKILL.md, rule 11): the kit page exists (linked from the header during development); every component on the pages is in it with all states, and matches it; every button, field, card, chip and dialog matches its twin elsewhere in shape, radius, height, fill and type size; no new size between the existing ones; no role wearing another role's shape (a field shaped like a button).

**Copy**: buttons name the action, one wording for the main action everywhere; no lofty words or filler; devices and tells within budget (`copy.md`, § 7–8); each fact printed once and the same way; slots and assumptions listed for the report.

**Motion**: states everywhere; entrance and illustration motion as the surface and motion level allow (rule 9); one lead motion per screen, not one float-in everywhere; reading text still; durations and curves from `motion.md`. Interface: hover gated to mouse, a felt press (`motion.md`, § 1), nothing from `scale(0)` or with `ease-in`, popovers from their trigger (modals centered), keyboard actions not animated, UI motion under 300 ms except modal, drawer, toast, exit faster than entry; one pause control per large scene over 5 s, small loops stop by themselves, auto-rotation pauses and stops by `motion.md`, § 5; interrupted halfway (close while opening, five clicks in a second) it turns back from where it is and ends in the last click's state.

## Fresh eyes

From screenshots, not code (nothing to look with: say so and go through the code):
- Does the headline say what only this product can? Which heading would pass for a competitor?
- Anything templated (a centered column of text with nothing to anchor it, pill above the heading, blob, empty photo box, two filled buttons side by side, three identical icon cards), an exhausted style (`visual.md`, § 6), or a look guessed from the niche?
- What must not be lost while fixing the rest?

If the user allowed extra agents, a reviewer without the chat history may get only screenshots, page text and the brief with these questions; its findings are input, not commands.

Fix, recheck only the affected items. Then, without a reference, run the taste test (`taste.md`) and close the decision card (SKILL.md): each line ticked with its proof.
