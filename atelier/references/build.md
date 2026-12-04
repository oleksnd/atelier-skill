# Build: tokens, honest content, no layout shift

Reference for step 4. Read it before writing markup. In an existing project, translate everything below into its language (Tailwind `@theme`, a theme file, CSS modules); don't start a second system next to it.

## 1. Tokens

Every color and every font goes through a token. After the token block there are no color literals and no `font-family`.

```css
:root {
  /* color: roles, not color names (OKLCH) */
  --bg: #ffffff;     /* page background: pure white unless the user asked otherwise */
  --surface: ;       /* inner panels and raised blocks, light neutral */
  --text: ;          /* main text */
  --text-muted: ;    /* secondary, contrast ≥ 4.5:1 on white */
  --accent: ;        /* main actions and focus */
  --accent-text: ;   /* text on the accent */
  --border: ;
  /* fonts */
  --font-display: ;
  --font-body: ;
  /* sizes */
  --fs-small: 0.875rem; --fs-body: 1rem; --fs-h3: 1.5625rem;
  --fs-h2: clamp(2.25rem, 1.2rem + 2.6vw, 3.25rem);
  --fs-h1: clamp(2.75rem, 1rem + 5.2vw, 5.25rem);
  /* spacing */
  --s-1: 2px; --s-2: 4px; --s-3: 8px; --s-4: 12px; --s-5: 16px;
  --s-6: 24px; --s-7: 40px; --s-8: 64px; --s-9: 96px; --s-10: 144px;
  /* shape and motion */
  --radius: ;
  --shadow: 0 1px 2px oklch(20% 0.01 <hue> / 0.05);
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  --container: 1440px; --gutter: clamp(16px, 4.4vw, 64px);
}
```

## 2. Frame

```css
html { scrollbar-gutter: stable; overflow-x: clip; }
body { overflow-x: clip; background: var(--bg); color: var(--text); font-family: var(--font-body); }
.container { max-width: var(--container); margin-inline: auto; padding-inline: var(--gutter); }
```

- Widths `100%`, never `100vw`. For horizontal clipping use `overflow-x: clip`, not `hidden` (it breaks `sticky`).
- Grid tracks with images `minmax(0, 1fr)`. Large headings with `overflow-wrap: break-word; min-width: 0`.
- Section heights in `svh` (why: `layout.md`, § 3).
- The page's colors reach the details: `::selection`, `caret-color`, `accent-color` on checkboxes, the focus ring, `text-underline-offset` on links.
- Set `<title>`, description, favicon (and `apple-touch-icon`), `lang` on `<html>`, `theme-color` matching the header.
- **Social card:** `og:title`, `og:description`, `og:image` (absolute URL, 1200 × 630), `og:url` equal to `canonical`, `twitter:card` = `summary_large_image`. Title, description, `canonical` and `og:url` say the same thing. Structured data (JSON-LD) only about what is really on the page: don't invent ratings, reviews, prices or company details.
- **Fixed elements** (sticky header, bottom button bar) respect `env(safe-area-inset-*)`. `z-index` only from a short scale in the tokens (for example header 10, overlay 50, modal 100), no random numbers.

## 3. Honest content

- **Missing fact** (price, date, place): a text slot, not an invention. Two or three per page at most, each listed in the report. A line that would hold only the missing fact is removed.

```html
<p>Starts at <span class="fill" data-fill="time">time to be confirmed</span>.</p>
```
```css
.fill { padding: 0 .25em; border: 1px dashed color-mix(in oklch, var(--text-muted) 70%, transparent);
  border-radius: 3px; color: var(--text-muted); box-decoration-break: clone; -webkit-box-decoration-break: clone; }
```

- **A link without an address** points to the closest section on this page (`#menu`), and the report names the address needed. No `href="#"`.
- **A section without content:** a heading, one line about what will be there, and one slot. Or merge it with a neighbor.
- **A form without an endpoint** never fakes success:
  - `<form data-endpoint="" novalidate>`, every field with a `<label>`, the right `type` and `autocomplete`, and a line reserved under the field for an error with `aria-live="polite"`.
  - On submit: `preventDefault`, `checkValidity()`; on error, `aria-invalid`, a clear message ("The address is incomplete. It should look like name@example.com") and focus on the field.
  - Empty `data-endpoint`: "Nothing was sent: the form isn't connected yet". Otherwise a `fetch` POST and an honest success or error message ("Couldn't send. Please try again in a minute"). No "Thank you!" without a request.
- **Reveal on scroll** hides elements only under a `.js` class set by a script in `<head>` (`document.documentElement.classList.add('js')`), shows them once via `IntersectionObserver`, and under `prefers-reduced-motion` puts them straight into the final state. Without JS everything is visible.
- **Demo data in product mockups** is invented only (`visual.md`, § 5).

## 4. No layout shift

Everything that arrives later gets its space in advance. A shift is never masked: the page isn't hidden until load, and a jumping block doesn't fade in.

- **Fonts:** `font-display: swap` plus a fallback `@font-face` from a system font with `size-adjust` and `ascent-override` / `descent-override` / `line-gap-override`. The values come from the font file's metrics (`next/font` computes them, or write them if you know them exactly), not by eye. Preload one or two first-screen fonts.
- **Images and SVG:** every `<img>` and inline SVG has `width` and `height`; video, iframe, map and embeds sit in a wrapper with `aspect-ratio` or `min-height`. The first-screen image has no `loading="lazy"` and gets `fetchpriority="high"`; the rest get `loading="lazy"` and `decoding="async"`.
- **A button whose label changes** ("Send" → "Sending…") is as wide as the longest label: all labels in one `inline-grid` cell (`grid-area: 1 / 1`), the inactive ones `visibility: hidden`. A spinner lies over the hidden label instead of replacing it.
- **Hover, focus and the active tab don't change size:** a transparent border in every state, or `box-shadow` / `outline`. Bold text on hover only with the width reserved in advance.
- **Skeletons** follow the content's real geometry (line height = `line-height`).
- **Changing numbers** (timer, counter, price on toggle) use `tabular-nums`, and a `min-width` in `ch` when the string can grow (9 → 10, "9m" → "10m").
- **Cookie bar, toast, banner** only `position: fixed`, never in the flow. An announcement bar at the top is in the HTML from the first paint, not inserted after load.
- Check, if a browser is available: DevTools, Slow 4G, cache disabled, 390 and 1440 px, Performance → Layout Shifts. Then submit the form with errors and press every button whose label changes: nothing around them moves. Movement the visitor asked for (an accordion opening) is not a shift. Without a browser, say the check was done from the code.

## 5. States and controls

- **One filled primary button** per section; the second is outlined or text and leads somewhere else. Height 44–52 px, a field matches the neighboring button's height. Button and main link labels don't wrap at widths 320–1920.
- **Eight states:** default, hover, `:focus-visible`, `:active`, disabled, loading, error, success. Disabled through three channels: `opacity: 0.55`, `cursor: not-allowed`, the attribute.
- **Focus** via `outline` on `:focus-visible`, ring contrast 3:1, appears instantly.
- **Inputs** use a font of at least 16 px (otherwise iOS zooms), height 48–56 px.

## 6. Accessibility and readability

- Contrast: normal text ≥ 4.5:1, large (24 px or 19 px bold and up) ≥ 3:1, buttons, icons and field borders ≥ 3:1.
- Semantics: one `h1`, headings in order, `<nav>`, `<main>`, `<footer>`, lists as lists, tables as tables, buttons as `<button>`, links as `<a>`.
- Meaningful `alt` on images (decorative ones `alt=""`), `aria-label` on icon buttons.
- Touch targets from 44 × 44 px. Everything works from the keyboard, focus order matches the visual order.
- Every animation has a `prefers-reduced-motion: reduce` variant.

## 7. UI kit: shadcn/ui by default

Don't invent buttons, fields and dialogs from scratch on every project. A kit the project already uses, or one the user named, comes first; when nobody chose one, the default is **shadcn/ui** (MIT). It is not a package hidden in `node_modules`: the CLI copies each component's source into the project (`components/ui/`), so you can read it and restyle it. Accessible primitives underneath (Radix by default, Base UI as an option), semantic CSS variables for theming, a docs index for agents at `ui.shadcn.com/llms.txt`.

- **Fits** React projects with Tailwind (Next.js, Vite, Astro with React). For a plain HTML page don't pull React in for it: write the controls by hand and follow shadcn's anatomy and the same token roles.
- **Connecting** is the user's call (rule 1). Ask once, naming what it adds; on "yes", give the commands for them to run: `npx shadcn@latest init`, then `npx shadcn@latest add button input dialog …` only for the components the plan needs. The CLI changes often: check flags against `ui.shadcn.com/docs` before suggesting them. The official MCP server for browsing components is optional and also needs the user's agreement.
- **Use it for controls**, not for the page: button, input, select, checkbox, dialog, sheet, dropdown, tabs, accordion, tooltip, toast, form. Sections and compositions come from `layout.md`, not from ready-made blocks.
- **It must not look like shadcn.** The stock theme (gray neutral palette, default radius, small type) is a template tell. Map the project spec's tokens onto its variables: `--background` is our `--bg` (white by default), `--foreground`, `--primary` and `--primary-foreground` are our accent pair, `--muted-foreground`, `--border`, `--ring`, `--radius`, plus our fonts. Then set button and field sizes to § 5 and add the hover, pressed and motion details the stock components lack (rule 9).

**Alternatives: only offer, never install.** When the user asks about kits or the project clearly fits one, mention it in a line with its official link and why it might suit. Whether to set it up is the user's decision, done by their own agent outside this skill. Never suggest an install that pipes a downloaded script into a shell (`curl … | sh`); point to the official release page or package instead. Give only these official addresses: lookalike repositories with the same names exist.
- **Astryx** by Meta, MIT, in beta: a full design system for React 19 with ready themes, templates, a CLI and an MCP server. For a React 19 project that wants a whole system rather than separate controls, and can accept a beta. `github.com/meta/astryx`, `astryx.atmeta.com`.
- **Open Design**, Apache-2.0: not a kit but a local design workspace app that runs on top of a coding agent, with a canvas, prototypes and team feedback. For a user who wants to see and discuss the design visually before code. `github.com/nexu-io/open-design`, `open-design.ai`.
