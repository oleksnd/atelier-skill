# Build: tokens, honest content, no layout shift

For step 4, before markup. In an existing project, translate this into its language (Tailwind `@theme`, a theme file, CSS modules); never a second system beside it.

## 1. Tokens

Every color and font goes through a token; after this block, no color literals and no `font-family`.

```css
:root {
  /* color roles, OKLCH */
  --bg: #ffffff;     /* white unless the user asked otherwise */
  --surface: ;       /* inner panels, light neutral */
  --text: ;
  --text-muted: ;    /* ≥ 4.5:1 on white */
  --accent: ;        /* main actions and focus */
  --accent-text: ;
  --border: ;
  --font-display: ; --font-body: ;
  --fs-small: 0.875rem; --fs-body: 1rem; --fs-h3: clamp(1.25rem, 1.1rem + 0.6vw, 1.5625rem);
  --fs-h2: clamp(2.25rem, 1.2rem + 2.6vw, 3.25rem);
  --fs-h1: clamp(2.75rem, 1rem + 5.2vw, 5.25rem);
  --s-1: 2px; --s-2: 4px; --s-3: 8px; --s-4: 12px; --s-5: 16px;
  --s-6: 24px; --s-7: 40px; --s-8: 64px; --s-9: 96px; --s-10: 144px;
  --section: clamp(4.5rem, 2.9rem + 6.8vw, 9rem); /* 72 at 375 → 144 at 1440 */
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
- Page colors reach the details: `::selection`, `caret-color`, `accent-color`, the focus ring, `text-underline-offset`.
- `<title>`, description, favicon and `apple-touch-icon`, `lang` on `<html>`, `theme-color` matching the header; `color-scheme: dark` on `<html>` for a requested dark theme. Sections reached by anchor get `scroll-margin-top` equal to the sticky nav height.
- **Social card**: `og:title`, `og:description`, `og:image` (absolute, 1200 × 630), `og:url` = `canonical`, `twitter:card` = `summary_large_image`; all say the same thing. JSON-LD only about what's on the page, never invented ratings, reviews, prices or company details.
- Fixed elements respect `env(safe-area-inset-*)`; it is `0` without `viewport-fit=cover` in the viewport meta, and with it the gutter becomes `max(var(--gutter), env(safe-area-inset-left))`. `z-index` only from the token scale.

## 3. Honest content

- **Missing fact**: a text slot, two or three per page at most, each in the report. A line that would hold only the missing fact is removed.

```html
<p>Starts at <span class="fill" data-fill="time">time to be confirmed</span>.</p>
```
```css
.fill { padding: 0 .25em; border: 1px dashed color-mix(in oklch, var(--text-muted) 70%, transparent);
  border-radius: 3px; color: var(--text-muted); box-decoration-break: clone; -webkit-box-decoration-break: clone; }
```

- **A link without an address** points to the nearest section (`#menu`), the report names the address needed; never `href="#"`.
- **A section without content**: heading, one line on what will be there, one slot. Or merge it.
- **A form without an endpoint never fakes success**: `<form data-endpoint="" novalidate>`, every field with a `<label>`, the right `type` and `autocomplete`, a reserved error line with `aria-live="polite"`. On submit: `preventDefault`, `checkValidity()`; on error, `aria-invalid`, a message naming the field and what to enter, focus on it. Empty endpoint: "Nothing was sent: the form isn't connected yet". Otherwise `fetch` POST and an honest success or error ("Couldn't send. Please try again in a minute"). No "Thank you!" without a request.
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

- **One filled primary button** per section; a second is outlined or text and goes elsewhere. Height 44–52 px, fields match the neighboring button. Button and main-link labels never wrap at 320–1920.
- **Eight states**: default, hover, `:focus-visible`, `:active`, disabled, loading, error, success; hover and press values in `motion.md`, § 1. Disabled via `opacity: 0.55`, `cursor: not-allowed` and the attribute.
- **Focus**: `outline` on `:focus-visible`, 3:1 contrast, instant.
- **Interaction raises contrast**: hover, active and focus are always stronger than rest, never paler; each state moves one step down the same neutral or accent scale (fill: rest → hover +1 → active +2; borders likewise). Solid neutrals by default; alpha only for overlays and shadows.
- **Inputs**: font ≥ 16 px (else iOS zooms; never disable zoom with `maximum-scale`), height 48–56 px. `spellcheck="false"` and `autocapitalize="none"` on email, codes and usernames; `inputmode` for numbers and phones; a placeholder is an example value, never the label. Submit stays enabled until sending starts; errors sit by their field, focus goes to the first. A checkbox or radio and its label are one hit target.
- **Touch**: `touch-action: manipulation` on controls; `-webkit-tap-highlight-color: transparent` only when `:active` gives its own feedback; `user-select: none` on buttons, tabs and chips, never on text. A scrolling menu or modal gets `overscroll-behavior: contain`, so the page behind stays put. A horizontal gallery is native `scroll-snap` (`x mandatory`, slides `start`), not a JS swipe; a JS swipe gets `touch-action: pan-y`.
- **Loading**: a spinner appears after ~200 ms and stays at least ~400 ms, so fast answers don't flicker.

## 6. Forms and modal forms

**Inherit before drawing.** In an existing product find its own input, select, checkbox, radio, button and dialog (in code, or on the screen around the form) and copy their radius, border, height, type, label style and button pair; the form adds nothing the product doesn't already have. A field takes its radius from the product's fields, else from its cards and panels, never from pill buttons, chips, filters or tags: a pill marks an action, not a place to type, and a field must look unlike any button. One field style per form, never filled and outlined side by side. The submit is a copy of the product's main button (often the one that opened the form): same shape, fill, and a height from the product's own button sizes (the large one of the page, or the row-action one), never a new in-between size; both footer buttons share it; a swap, with fields in the button's shape and buttons in a new one, is the classic miss. Read fill versus stroke too: a product that separates things by gray fills, not borders, gets filled fields without a border, one fill step off the surface they sit on (light gray on white; on a gray card, white or the next step), so they stay visible. The product's values beat the numbers in § 5, except the floors: input font 16 px, targets 44 px, borders 3:1. The report names what was inherited and from where.

**The look of a good form** (SpaceX, Vercel, Ashby):
- Quiet fields: a plain box in the product's field treatment (a thin border, or a light fill), the same for every field; only focus changes it. The one filled, colored thing is the submit.
- The answer is the brightest text: labels small, regular weight, muted; typed values in the text color; placeholders paler still.
- Air instead of lines: questions separated by space, not a card or box per field; at most one divider, between the form's header and its fields.
- One left edge, widths on the grid (full or half), never ragged.
- No decoration: no icons in fields unless they act or inform (show password, a phone flag, upload), no colored chips, no gradient or glowing buttons.

**Control by the answer:**

| The answer | Control |
| --- | --- |
| one of a few options | radio group: labels of 1–3 words flow in rows (24 px between options, 16 px between rows), sentence-long options stack one per row; on a phone all stack |
| more than ~3 rows of options, or a known list (country, timezone) | `<select>` whose empty state reads "Choose…", never a blank box; a searchable combobox past ~15 |
| several of a few | checkboxes |
| yes or no, or a statement to confirm, applied on submit | one checkbox, never a lone radio (it can't be unticked); a switch only for a setting that applies at once |
| free text with a format | input with `type`, `inputmode`, `autocomplete` |

- A segmented control switches what is shown right now (a view, a period, a filter). For a form value it is the exception: 2–5 one-word parallel options (15 % · 20 % · 30 %), never yes or no, and only when the product's kit already has one.
- A question the person must answer has no preselected radio (a default gets submitted unread); a setting with a safe common value does. Offer "None" or "Not sure" when it is a real answer: a radio can't be unset.
- A document that can fill the form (a résumé, an invoice) is offered first, above the fields, as "Autofill from résumé".
- Prefill only what is known for sure (the country from the locale, a signed-in email), always editable; consent to marketing is its own checkbox and starts unticked.
- A fixed part of the value sits in the field as a prefix or suffix (`linkedin.com/in/`, the phone country code, `$`, `kg`, `@company.com`), so the person types only their part. An answer of two sentences or more gets a `<textarea>` tall enough to invite it, never a one-line input. A file field states format and size limit before the upload.
- A follow-up question ("Region" after "Remote") appears under the option that needs it, aligned with its label: one simple field, never a block of them, never anything but a question.

**Anatomy and rhythm:**
- Every control has its own visible label; a group gets `<fieldset>` with `<legend>`, which is the question as a full sentence ("Will you need visa sponsorship?"), never a question in a loose `<p>` that a screen reader won't tie to the options. No label-less field tucked under another control.
- One rhythm for every field, radio groups included: label → control 8 px, control → help or error 4–8 px, field → next field 24–32 px, question → its options 16 px, a radio question → the next 40–48 px, group → group 40 px or a divider. A control under 16 px from the next field is a bug.
- Mark the minority: "(optional)" in the label when most fields are required, "(required)" when most are optional; one style per form, never in the placeholder or help.
- A label names the thing ("Email"), no verb ("Enter your email"). Help (format, expected length: "Two sentences") sits in one place for the whole form, best between the label and the field, read before typing; an error takes its line, never pushes the field below, and carries an icon besides the color. A placeholder is a real example or nothing: "Type here…" is noise, and it never carries what the person must know.
- Buttons: on a page, left-aligned under the fields, primary first, Cancel a text link; in a dialog, right-aligned (below); a sign-in, centered. The primary repeats the heading's verb ("Create schema" → "Create"). No reset button, no third action.
- One column by default; two fields share a row only when both are short and belong together (first and last name, city and postcode), never more than two on a phone. Field width hints at answer length. No length limit on names and addresses. `autofocus` only where the form is the screen's whole job (a dialog, a sign-in, an app's create screen), never on a page where the form sits below content: it skips the context and jumps the page on a phone.
- Radios and checkboxes are native inputs (`accent-color`, or styled on the input itself), the control to the left, top-aligned with the first line of a wrapping label; the whole row with its label is one 44 px target. Choosing never navigates. Every `<button>` in a form that doesn't send it has `type="button"`.

**Validation timing:**
- An empty field is flagged only on submit; a format error when the person leaves a non-empty field; while they fix it, the error disappears the moment the value is right. Live while typing only for a password rule, a username check or a character count.
- On submit: focus the first field with an error; a form taller than one screen also gets a summary at its top ("There is a problem", each error a link to its field, worded as at the field), focused instead. Errors show inside the form, never in a new dialog or an alert; a server's errors land at their fields and clear when the field changes.
- While sending, fields and submit are locked and the button shows progress (§ 4); typed input survives a failed send and a reload (`sessionStorage`).
- A long form splits into steps of fields that belong together, with progress shown and saved, or reveals fields only when an answer needs them.

**Modal form** (`<dialog>` opened with `showModal()`, or the kit's dialog):
- A dialog holds one short step started by the person: up to ~6 fields. Multi-step, long, or needing the page behind for reference → a page or a side sheet. One dialog at a time, never one opened from another.
- Title in the words of the button that opened it ("Post a job"). Header (title, close button) / body / footer with actions; the body scrolls, header and footer stay: `max-height: calc(100dvh - 80px)`. One left edge for all three; padding and radius from the product's cards, 24–32 px padding if it has none.
- Width 480 px for one column, 640 for two. Under 600 px: docked to the bottom, 16 px from the screen edges, above the keyboard when it opens; safe areas respected.
- Footer: on wide screens primary last on the right, its label the title's verb ("Post job"), Cancel a quiet text button beside it; under 600 px full-width buttons stacked, primary above Cancel, never side by side. A form keeps a text Cancel even with the ×: an icon doesn't say the input will be lost. Primary stays enabled until sending starts (§ 5): an incomplete submit shows the errors, a gray button explains nothing.
- Focus on open goes to the first field, or to the title (`tabindex="-1"`) when the body is longer than the screen; Tab stays inside, the page behind is inert and doesn't scroll (`overflow: hidden` on `html`; `scrollbar-gutter: stable` prevents the shift); Esc, Cancel and × close; focus returns to the trigger. A backdrop click never throws away typed input.
- On success the dialog closes and the result is visible (the new item in the list, or a toast in the button's words); never a silent close.

## 7. Accessibility

- Contrast: text ≥ 4.5:1, large (24 px, or 19 px bold) ≥ 3:1, buttons, icons and field borders ≥ 3:1.
- A "Skip to content" link first in the tab order. One `h1`, headings in order, `<nav>`, `<main>`, `<footer>`, real lists and tables, `<button>` for actions, `<a>` for links.
- `alt` says what the image shows that the text doesn't (decorative `alt=""`), `aria-label` on icon buttons.
- Touch targets ≥ 44 × 44 px; everything works by keyboard, focus order matches visual order.

## 8. UI kit: shadcn/ui by default

A kit the project already uses, or one the user named, comes first. Otherwise default to **shadcn/ui** (MIT): its CLI copies component source into the project (`components/ui/`), on accessible primitives (Radix, or Base UI) with semantic CSS variables; docs index for agents at `ui.shadcn.com/llms.txt`.

- **Fits** React with Tailwind (Next.js, Vite, Astro with React). For plain HTML don't pull React in: hand-write the controls following shadcn's anatomy and token roles.
- **Connecting is the user's call** (rule 1): ask once, saying what it adds; on yes, give them the commands to run (`npx shadcn@latest init`, then `npx shadcn@latest add button input dialog …` for only what the plan needs), checking flags against `ui.shadcn.com/docs` first. The official MCP server is optional and also needs consent.
- **Controls only** (button, input, select, checkbox, dialog, sheet, dropdown, tabs, accordion, tooltip, toast, form); sections come from `layout.md`, not ready blocks.
- **It must not look like shadcn**: the stock gray theme, default radius and small type are tells. Map the spec onto its variables (`--background` = `--bg`, `--foreground`, `--primary` / `--primary-foreground` = the accent pair, `--muted-foreground`, `--border`, `--ring`, `--radius`, our fonts), size controls by § 5, add the hover, press and motion the stock components lack.

**Alternatives: offer, never install.** Mention one in a line with its official link only when the user asks about kits or the project clearly fits; setting it up is the user's decision, done outside this skill. Never suggest piping a downloaded script into a shell (`curl … | sh`); point to the official release page or package. Give only these addresses: lookalike repositories with the same names exist.
- **Astryx** (Meta, MIT, beta): a full React 19 design system with themes, templates, CLI and MCP server, for a React 19 project that wants a whole system and accepts beta. `github.com/meta/astryx`, `astryx.atmeta.com`.
- **Open Design** (Apache-2.0): not a kit, a local design workspace over a coding agent (canvas, prototypes, team feedback), for seeing and discussing the design before code. `github.com/nexu-io/open-design`, `open-design.ai`.
