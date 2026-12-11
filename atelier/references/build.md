# Build: tokens, honest content, no layout shift

For step 4, before markup. In an existing project, translate this into its language (Tailwind `@theme`, a theme file, CSS modules); never a second system beside it.

## 1. Tokens

Every color and font of the live interface goes through a token; after this block, no color literals and no `font-family`.

**Artwork is not interface.** Tokens bind the page background, text, buttons, fields, borders and states. A delivered illustration, SVG scene, faux UI picture, photo or animation asset keeps its own colors as they are, however many: no mapping to tokens, no palette check, no "fixing" hues, no question about it; place and animate it as finished artwork. One we draw ourselves takes the page's palette (`taste.md`, § 10), and its fills may stay literals inside the SVG. Only when the artwork must follow a theme or brand switch does its main accent become `currentColor` or a variable; the rest stays.

```css
:root {
  /* color roles, OKLCH */
  --bg: ;           /* white or a light neutral (taste.md, § 1); dark only if asked */
  --surface: ;       /* inner panels, light neutral */
  --text: ;
  --text-muted: ;    /* ≥ 4.5:1 on --bg */
  --accent: ;        /* focus, links, highlights; the main button is ink unless the brand or reference fills it with the accent */
  --accent-text: ;
  --border: ;
  --font-display: ; --font-body: ;
  --fs-small: 0.875rem; --fs-body: 1rem; --fs-h3: clamp(1.125rem, 1rem + 0.35vw, 1.375rem);
  --fs-h2: clamp(1.75rem, 1.3rem + 1.4vw, 2.5rem);   /* 28 → 40; restrained by default */
  --fs-h1: clamp(2.5rem, 1.6rem + 2.8vw, 3.5rem);    /* 40 → 56; loud 72–96 only by taste.md, § 5 */
  --s-1: 2px; --s-2: 4px; --s-3: 8px; --s-4: 12px; --s-5: 16px;
  --s-6: 24px; --s-7: 40px; --s-8: 64px; --s-9: 96px; --s-10: 144px;
  --section: clamp(5rem, 2.2rem + 12vw, 12.5rem); /* 80 at 375 → 200 at 1440 */
  --radius: ;
  --shadow: 0 1px 2px oklch(20% 0.01 <hue> / 0.05);
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  --z-header: 10; --z-overlay: 50; --z-modal: 100;
  --container: 1440px; --gutter: clamp(16px, 4.4vw, 64px);
}
```

## 2. Frame

```css
html { scrollbar-gutter: stable; overflow-x: clip; -webkit-text-size-adjust: 100%; }
body { overflow-x: clip; background: var(--bg); color: var(--text); font-family: var(--font-body); font-kerning: normal; }
.container { max-width: var(--container); margin-inline: auto; padding-inline: var(--gutter); }
```

- Widths `100%`, never `100vw`; clip with `overflow-x: clip`, not `hidden` (it breaks `sticky`).
- Image grid tracks `minmax(0, 1fr)`. Section heights in `svh` (`layout.md`, § 3).
- **Long content** (built against the worst real copy, not the kind demo): large headings `overflow-wrap: break-word; min-width: 0`; emails and URLs `overflow-wrap: anywhere`. In a flex row the text column gets `min-width: 0`, avatars, icons, badges and trailing buttons `flex-shrink: 0`; once text can wrap, the avatar top-aligns. No fixed height on a text box (200 % zoom clips it). A missing optional field (photo, role) drops its line, never shows `—`. Prices and numbers never truncate.
- Page colors reach the details: `::selection`, `caret-color`, `accent-color`, the focus ring, `text-decoration-color`.
- **Pixel precision**, what the eye catches first:
  - Lines centered on each other (a progress fill on its track, an active underline on a tab bar's rule, a slider thumb's rail) share parity: 1 and 3 px, or 2 and 4, never 1 and 2, or the thinner one sits half a pixel off and the ends don't meet. Or align them on one edge. A mockup that breaks parity is changed by 1 px and noted.
  - Thin lines and borders in whole pixels, on whole-pixel positions: a `translate(-50%)` of an odd-sized element lands on half a pixel and blurs text and hairlines; center with flex or grid, or make the size even. Scaled SVG icons keep their stroke with `vector-effect: non-scaling-stroke`.
  - Nested radius = outer radius − the gap between them (24 outer, 8 padding → 16 inner; 0 if negative).
  - Optical, not geometric, centering: a play triangle moves 1–2 px toward its point, a round icon sits 1 px larger than a square one beside it, an icon beside text centers on the capital height, not the line box.
  - Check at 200 % zoom or a 2× screenshot, looking at the edges and the ends of lines.
- `<title>`, description, favicon and `apple-touch-icon`, `lang` on `<html>`, `theme-color` matching the header; `color-scheme: dark` on `<html>` for a requested dark theme. Sections reached by anchor get `scroll-margin-top` equal to the sticky nav height.
- **Social card**: `og:title`, `og:description`, `og:image` (absolute, 1200 × 630), `og:url` = `canonical`, `twitter:card` = `summary_large_image`; all say the same thing. JSON-LD only about what's on the page, never invented ratings, reviews, prices or company details.
- Fixed elements respect `env(safe-area-inset-*)`; it is `0` without `viewport-fit=cover` in the viewport meta, and with it the gutter becomes `max(var(--gutter), env(safe-area-inset-left))`. `z-index` only from the token scale.

## 3. Honest content

- **Missing fact**: a text slot, two or three per page at most, each in the report. A line that would hold only the missing fact is removed; more gaps than that → cut or merge the sections that need them.

```html
<p>Starts at <span class="fill" data-fill="time">time to be confirmed</span>.</p>
```
```css
.fill { padding: 0 .25em; border: 1px dashed color-mix(in oklch, var(--text-muted) 70%, transparent);
  border-radius: 3px; color: var(--text-muted); box-decoration-break: clone; -webkit-box-decoration-break: clone; }
```

- **A link without an address** points to the nearest section (`#menu`), the report names the address needed; never `href="#"`.
- **A section without content**: heading, one line on what will be there, one slot. Or merge it.
- **A form without an endpoint never fakes success**: `<form data-endpoint="" novalidate>`, every field with a `<label>`, the right `type` and `autocomplete`, a reserved error line with `aria-live="polite"`. On submit: `preventDefault`, `checkValidity()`; on error, `aria-invalid`, a message naming the field and what to enter, focus on it. Empty endpoint: "Nothing was sent. The form isn't connected yet.". Otherwise `fetch` POST and an honest success or error ("Couldn't send. Please try again in a minute"). No "Thank you!" without a request.
- **Reveal on scroll** hides elements only under a `.js` class set in `<head>` (`document.documentElement.classList.add('js')`), shows them once via `IntersectionObserver`, and under reduced motion puts them in the final state. Without JS everything is visible.

## 4. No layout shift

Everything that arrives later has its space reserved. Never mask a shift by hiding the page until load or fading in a jumping block.

- **Fonts**: `font-display: swap` plus a fallback `@font-face` with `size-adjust` and `ascent-` / `descent-` / `line-gap-override` taken from the font's real metrics (`next/font` computes them), not by eye. Preload one or two first-screen fonts.
- **Media**: every `<img>` and inline SVG has `width` and `height`; video, iframe, maps and embeds sit in an `aspect-ratio` or `min-height` wrapper. The first-screen image: no lazy, `fetchpriority="high"`; the rest `loading="lazy" decoding="async"`.
- **A button whose label changes** ("Send" → "Sending…") is as wide as its longest label: all labels in one `inline-grid` cell (`grid-area: 1 / 1`), inactive ones `visibility: hidden`; a spinner overlays, never replaces.
- **States don't change size**: a transparent border in every state, or `box-shadow` / `outline`; bold on hover only with width reserved.
- Skeletons follow the real geometry. Changing numbers use `tabular-nums` and a `min-width` in `ch`.
- Cookie bars, toasts and banners are `position: fixed`; an announcement bar is in the HTML from first paint.
- **Verify** with a browser: Slow 4G, cache off, 390 and 1440, Performance → Layout Shifts; submit the form with errors, press every label-changing button. Movement the visitor asked for (an accordion) isn't a shift. Without a browser, say the check was from code.

## 5. States and controls

- **One filled primary button** per screen, the darkest fill on the page (ink, or the accent when the brand or reference does so); a second is a light tone (3–5 % off the background), outlined or text and goes elsewhere (`taste.md`, § 4). Height 48 px on landing pages, 32–36 px in compact interfaces with a 44 px hit area on touch; fields take the height of the button beside them. Button and main-link labels never wrap at 320–1920.
- **Eight states**: default, hover, `:focus-visible`, `:active`, disabled, loading, error, success; hover and press values in `motion.md`, § 1. Disabled via `opacity: 0.55`, `cursor: not-allowed` and the attribute.
- **Focus**: `outline` on `:focus-visible`, 3:1 contrast, instant.
- **Interaction raises contrast**: hover, active and focus are always stronger than rest, never paler; each state moves one step down the same neutral or accent scale (fill: rest → hover +1 → active +2; borders likewise). Solid neutrals by default; alpha only for overlays and shadows.
- **Inputs**: font ≥ 16 px (else iOS zooms; never disable zoom with `maximum-scale`), height as the button beside them (48 px on landing pages). `spellcheck="false"` and `autocapitalize="none"` on email, codes and usernames; `inputmode` for numbers and phones; a placeholder is an example value, never the label. Labels, errors and submit: § 6.
- **Touch**: `touch-action: manipulation` on controls; `-webkit-tap-highlight-color: transparent` only when `:active` gives its own feedback; `user-select: none` on buttons, tabs and chips, never on text. A bar fixed to the bottom adds `env(safe-area-inset-bottom)` to its padding. A scrolling menu or modal gets `overscroll-behavior: contain`, so the page behind stays put. A horizontal gallery is native `scroll-snap`, not a JS swipe.
- **Mobile patterns:**
  - *Snap rail*: `overflow-x: auto; scroll-snap-type: x mandatory; overscroll-behavior-x: contain`, the track padded to the page gutter (`scroll-padding-inline` the same), items `flex: 0 0 auto` at 80–88 % width so the next one peeks, `scroll-snap-align: start` (`center` for a centered carousel); the last item keeps its end gutter. Hide the scrollbar only with another cue (the peek, dots, arrows for the mouse); the track is reachable by keyboard.
  - *Active item centered* (a tab or chip rail, a stepper): on change, `track.scrollTo({ left: item.offsetLeft - (track.clientWidth - item.offsetWidth) / 2, behavior })`, `smooth` unless reduced motion. Not `scrollIntoView`: it also scrolls the page.
  - *Swipe on content* without fighting the page: native snap first, the browser settles the direction. A JS swipe sets `touch-action: pan-y`, picks the axis after ~10 px of movement (horizontal only if |dx| > |dy|), then captures the pointer; vertical belongs to the page. It commits past ~25 % of the width or on a flick (`motion.md`, § 5, Drag) and ignores touches starting within 20 px of the screen's left edge (the system back gesture).
  - Swiped content and its tabs share one state: a swipe changes the active tab and centers it, a tab tap scrolls the content.
- **Loading**: a spinner appears after ~200 ms and stays at least ~400 ms, so fast answers don't flicker.

## 6. Forms and modal forms

**Inherit first** (`SKILL.md`, rule 11; the kit page, § 9). Copy the product's own input, select, checkbox, radio, button and dialog: radius, border or fill, height, type, label style. A field never takes the shape of a pill button, chip or filter (a pill marks an action) and must look unlike any button: no field of the product → take it from its cards and rows. One field style per form. Fill versus stroke: a product that separates things by fills gets filled, borderless fields one fill step off their surface (light gray on white; white or the next step on a gray card). The submit copies the product's main button, often the one that opened the form, at one of the product's button heights; Cancel is its quiet button or a text link at the same height. Product values beat § 5, except the floors: input font 16 px, targets 44 px, borders 3:1. The report says what was inherited from where.

**The look**: quiet fields, all alike, changed only by focus; the submit is the one filled, colored thing. Typed answers are the brightest text, labels small and muted, placeholders paler. Questions separated by air, not a box per field; at most one divider, under the form's header. One left edge, widths full or half. No decoration: icons in a field only when they act or inform (show password, phone flag, upload).

**Control by the answer:**

| The answer | Control |
| --- | --- |
| one of a few options | radio group: 1–3-word labels flow in rows (24 px between options, 16 px between rows), sentence-long ones stack; on a phone all stack |
| more than ~3 rows of options, or a known list (country) | `<select>` with "Choose…" when empty; a searchable combobox past ~15 |
| several of a few | checkboxes |
| yes or no, or a statement to confirm, applied on submit | one checkbox, never a lone radio (it can't be unticked); a switch only when it applies at once |
| free text with a format | input with `type`, `inputmode`, `autocomplete`; a fixed part as prefix or suffix (`linkedin.com/in/`, `+39`, `$`, `@company.com`) |
| two sentences or more | `<textarea>` tall enough to invite it |

- A segmented control switches a view, period or filter. As a form value only for 2–5 one-word parallel options (15 % · 20 % · 30 %), never yes or no, and only if the product's kit has one.
- No preselected answer to a question the person must answer (a default gets submitted unread); a setting with a safe value has one. "None" or "Not sure" when it is a real answer. Prefill only what is known for sure (country from the locale, a signed-in email); marketing consent is its own unticked checkbox.
- A document that can fill the form (a résumé) is offered first: "Autofill from résumé". A file field states format and size limit before the upload.
- A follow-up question ("Region" after "Remote") appears under the option that needs it, aligned with its label: one simple field with its own label.

**Anatomy and rhythm:**
- Every control has a visible label naming the thing ("Email", not "Enter your email"); a group is a `<fieldset>` whose `<legend>` is the question as a sentence, never a loose `<p>`.
- One rhythm: label → field 8 px, field → help or error 4–8 px, field → field 24–32 px, question → options 16 px, question → question 40–48 px, group → group 40 px or a divider. A control under 16 px from the next field is a bug.
- Mark the minority: "(optional)" when most fields are required, "(required)" when most are optional, never in placeholder or help.
- Help (format, length: "Two sentences") sits in one place for the whole form, best between label and field; an error takes its line without pushing the layout and carries an icon besides the color. A placeholder is a real example or nothing, never "Type here…".
- One column; two fields share a row only when short and related (first and last name, city and postcode), and never on a phone. Field width hints at answer length; no length limit on names and addresses.
- Radios and checkboxes are native inputs (`accent-color` or styled on the input), control left and top-aligned with a wrapping label, the whole row one 44 px target; choosing never navigates. A `<button>` that doesn't send the form has `type="button"`.
- Buttons: under a page form left-aligned, primary first; in a dialog right-aligned, primary last; a sign-in centered. The primary repeats the heading's verb ("Post a job" → "Post job"). No reset, no third action.
- `autofocus` only where the form is the screen's whole job (a dialog, a sign-in, a create screen), never on a page with content above it.

**Validation:**
- Empty fields are flagged only on submit; a format error when the person leaves a non-empty field; the error goes the moment the value is right. Live only for a password rule, a username check, a character count.
- Submit stays enabled: on submit focus the first error; a form taller than a screen also gets a summary at its top ("There is a problem", each error a link to its field, worded the same), focused instead. Errors stay in the form, never in a new dialog; server errors land at their fields and clear on change.
- While sending, fields and submit lock and the button shows progress (§ 4); input survives a failed send and a reload (`sessionStorage`). A long form splits into steps with saved progress, or reveals fields only when an answer needs them.

**Modal form** (`<dialog>` with `showModal()`, or the kit's dialog):
- One short step the person started, up to ~6 fields; multi-step, long, or needing the page behind → a page or side sheet. Never a dialog from a dialog.
- Title in the words of the button that opened it. Header (title, ×) / scrolling body / footer that stays: `max-height: calc(100dvh - 80px)`; one left edge; padding and radius of the product's cards (24–32 px padding if none).
- Width 480 px, 640 for two columns. Under 600 px: docked to the bottom, 16 px from the edges, above the keyboard; footer buttons full width, primary above Cancel. A text Cancel stays beside the ×: an icon doesn't say the input will be lost.
- Focus goes to the first field, or the title (`tabindex="-1"`) when the body is taller than the screen; Tab stays inside, the page behind is inert and still (`overflow: hidden` on `html`); Esc, Cancel and × close; focus returns to the trigger. A backdrop click never discards typed input.
- On success it closes and the result shows (the new item in the list, or a toast in the button's words).

## 7. Accessibility

- Contrast: text ≥ 4.5:1, large (24 px, or 19 px bold) ≥ 3:1, buttons, icons and field borders ≥ 3:1.
- A "Skip to content" link first in the tab order. One `h1`, headings in order, `<nav>`, `<main>`, `<footer>`, real lists and tables, `<button>` for actions, `<a>` for links.
- `alt` says what the image shows that the text doesn't (decorative `alt=""`), `aria-label` on icon buttons.
- Touch targets ≥ 44 × 44 px; everything works by keyboard, focus order matches visual order.
- `<html lang>` and a `<title>` naming the page; a focused element is never hidden under a sticky header (`scroll-padding-top` equal to its height); errors tied to their field (`aria-invalid`, `aria-describedby`); toasts and async results in a `role="status"` region; anything done by dragging also works by click or keys; paste is never blocked in password and code fields.
- Price, hours, address, terms and contacts are real text in the markup, never only in an image or behind a script (`ux.md`, § 4).

## 8. UI kit: our own look on a mature kit's skeleton

The project's kit, or one the user named, comes first. Otherwise we design our own kit on the kit page (§ 9). Its look comes from the reference the user gave (measured in step 2) and the direction, in that order; a stock kit never sets the look.

**A mature kit is the skeleton, not the style.** Use shadcn/ui (React), Radix or Base UI, or the platform's system components in a native app, as the source of anatomy, so nothing is forgotten or mixed up: which controls exist (button, input, select, checkbox, radio, switch, dialog, sheet, dropdown, tabs, accordion, tooltip, toast, form), their parts, states, keyboard behavior, ARIA and token roles (`--background`, `--foreground`, `--primary` / `--primary-foreground`, `--muted-foreground`, `--border`, `--ring`, `--radius`). shadcn docs index for agents: `ui.shadcn.com/llms.txt`. Variety comes from the reference and the direction, never from swapping kits.

- **A stock kit on a landing is a defect**: shadcn's gray theme, default radius, small type, thin outline buttons and card-in-border sections are tells. If the result could be recognized as a stock kit, the kit was not designed.
- **Code** (React with Tailwind, the user agreed, rule 1): its components may be installed and restyled to our tokens; give the user the commands (`npx shadcn@latest init`, then `npx shadcn@latest add` only what the plan needs), checking flags against `ui.shadcn.com/docs` first. Plain HTML, a single file or a chat artifact: hand-write the controls on its anatomy, don't pull React in.
- **Controls only**; sections come from `layout.md`, never ready blocks.

## 9. Kit page

The project's source of truth for components (rule 11): one plain page, not a design system with a catalog.

- **Where**: `/ui-kit` (a route, `ui-kit.html` beside `index.html`, or a `#ui-kit` view inside a single-file artifact), built on the project's tokens and real components, `noindex`. During development the header carries a small "UI kit" link to it; before launch, ask whether it goes. Name its path in the report.
- **What**: a bento of cells, one per component in use: buttons (each kind and size), links, fields (empty, filled, help, error, disabled, read-only), select, radio, checkbox, switch, segmented control, chips, cards and rows, dialog shown open in place, toast, plus the type scale, color roles and spacing. Each cell shows every state side by side, forced with classes (`.is-hover`, `.is-focus`, `.is-active`), and its accessibility notes: target size, focus ring, contrast.
- **Order**: a component the project didn't have goes into the kit first, with all its states, then onto the page. Pages use the kit's component (one class or one shared component), never a copy of a neighbor.
- **An outside kit** (shadcn/ui, Base UI, a company system) is a supplier: its component is moved into the project's kit, mapped to our tokens, and used from there.
- **When**: on a new project, on a draft or concept built in code, and on an existing product that lacks one (copied from its code or screenshots).
- **Its look**: on a new project, from the reference's measured system (SKILL.md, step 2) and the direction, never from a stock kit. Once the kit exists, a later reference lends structure and rhythm only; shape, radius, height, color and type come from the kit. A role the product lacks borrows from its nearest relative (a field from cards and rows, never from buttons).
- **The user edits the kit**, and pages follow. A page that differs from the kit is wrong, not the kit.
- **Match table**: a reply that adds or changes a component carries it, with numbers measured from the rendered page (`getComputedStyle`) or, without a browser, read from the code and said so. Any ✗ is fixed before the reply, never reported with an apology.

| New | Twin (kit entry or element, where) | Radius | Height | Fill / stroke | Text | ✓ |
| --- | --- | --- | --- | --- | --- | --- |

