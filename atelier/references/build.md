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
- **Inputs**: font ≥ 16 px (else iOS zooms; never disable zoom with `maximum-scale`), height 48–56 px. `spellcheck="false"` and `autocapitalize="none"` on email, codes and usernames; `inputmode` for numbers and phones; a placeholder is an example value, never the label. Labels, errors and submit: § 6.
- **Touch**: `touch-action: manipulation` on controls; `-webkit-tap-highlight-color: transparent` only when `:active` gives its own feedback; `user-select: none` on buttons, tabs and chips, never on text. A scrolling menu or modal gets `overscroll-behavior: contain`, so the page behind stays put. A horizontal gallery is native `scroll-snap` (`x mandatory`, slides `start`), not a JS swipe; a JS swipe gets `touch-action: pan-y`.
- **Loading**: a spinner appears after ~200 ms and stays at least ~400 ms, so fast answers don't flicker.

## 6. Forms and modal forms

**Inherit first** (`SKILL.md`, rule 11; the kit page, § 9). Copy the product's own input, select, checkbox, radio, button and dialog: radius, border or fill, height, type, label style. A field never takes the shape of a pill button, chip or filter (a pill marks an action) and must look unlike any button: no field of the product → take it from its cards and rows. One field style per form. Fill versus stroke: a product that separates things by fills gets filled, borderless fields one fill step off their surface (light gray on white; white or the next step on a gray card). The submit copies the product's main button, often the one that opened the form, at one of the product's button heights; Cancel is its quiet button or a text link at the same height. The classic miss is the swap: fields in the button's shape, buttons in a new one. Product values beat § 5, except the floors: input font 16 px, targets 44 px, borders 3:1. The report says what was inherited from where.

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

## 8. UI kit: shadcn/ui by default

A kit the project already uses, or one the user named, comes first. Otherwise default to **shadcn/ui** (MIT): its CLI copies component source into the project (`components/ui/`), on accessible primitives (Radix, or Base UI) with semantic CSS variables; docs index for agents at `ui.shadcn.com/llms.txt`.

- **Fits** React with Tailwind (Next.js, Vite, Astro with React). For plain HTML don't pull React in: hand-write the controls following shadcn's anatomy and token roles.
- **Connecting is the user's call** (rule 1): ask once, saying what it adds; on yes, give them the commands to run (`npx shadcn@latest init`, then `npx shadcn@latest add button input dialog …` for only what the plan needs), checking flags against `ui.shadcn.com/docs` first. The official MCP server is optional and also needs consent.
- **Controls only** (button, input, select, checkbox, dialog, sheet, dropdown, tabs, accordion, tooltip, toast, form); sections come from `layout.md`, not ready blocks.
- **It must not look like shadcn**: the stock gray theme, default radius and small type are tells. Map the spec onto its variables (`--background` = `--bg`, `--foreground`, `--primary` / `--primary-foreground` = the accent pair, `--muted-foreground`, `--border`, `--ring`, `--radius`, our fonts), size controls by § 5, add the hover, press and motion the stock components lack.

**Alternatives: offer, never install.** Mention one in a line with its official link only when the user asks about kits or the project clearly fits; setting it up is the user's decision, done outside this skill. Never suggest piping a downloaded script into a shell (`curl … | sh`); point to the official release page or package. Give only these addresses: lookalike repositories with the same names exist.
- **Astryx** (Meta, MIT, beta): a full React 19 design system with themes, templates, CLI and MCP server, for a React 19 project that wants a whole system and accepts beta. `github.com/meta/astryx`, `astryx.atmeta.com`.
- **Open Design** (Apache-2.0): not a kit, a local design workspace over a coding agent (canvas, prototypes, team feedback), for seeing and discussing the design before code. `github.com/nexu-io/open-design`, `open-design.ai`.

## 9. Kit page

The project's source of truth for components (rule 11): one plain page, not a design system with a catalog.

- **Where**: `/ui-kit` (a route, or `ui-kit.html` beside `index.html`), built on the project's tokens and real components, `noindex`. While the project is in development the footer links to it with a small "UI kit" next to the copyright; before launch, ask whether the link stays.
- **What**: a bento of cells, one per component in use: buttons (each kind and size), links, fields (empty, filled, help, error, disabled, read-only), select, radio, checkbox, switch, segmented control, chips, cards and rows, dialog shown open in place, toast, plus the type scale, color roles and spacing. Each cell shows every state side by side, forced with classes (`.is-hover`, `.is-focus`, `.is-active`), and its accessibility notes: target size, focus ring, contrast.
- **Order**: a component the project didn't have goes into the kit first, with all its states, then onto the page. Pages use the kit's component (one class or one shared component), never a copy of a neighbor.
- **An outside kit** (shadcn/ui, Base UI, a company system) is a supplier: its component is moved into the project's kit, mapped to our tokens, and used from there.
- **The user edits the kit**, and pages follow. A page that differs from the kit is wrong, not the kit.

