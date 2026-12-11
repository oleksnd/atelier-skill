# Handoff: building from a mockup

Read when a design already exists: a Figma file, exported frames, screenshots of a design, a prototype, a `DESIGN.md` with drawn screens. The mockup is the user's design decision (rule 12): our job is to reproduce it exactly, find where it is wrong or missing, and extend it in its own language.

## 1. Three modes

Decide the mode before anything else and write it into the Project rules (`**Mockup:** [link], full / partial`).

| Mode | What exists | What we do |
| --- | --- | --- |
| **Full** | every screen and state the task needs, at the widths it needs | reproduce exactly; fix and flag its errors (§ 4) |
| **Partial** (the usual case) | some screens, often one width (desktop, 1440 or 1920), a few states, one example of an adaptation or animation | reproduce what is drawn; derive the rest from it, in its language, never ours (§ 3, § 5) |
| **None** | a brief and maybe a reference | the normal process (`SKILL.md`, Workflow) |

**With a mockup (full or partial), these go quiet**: the init interview (questions 1–4 are answered "from the mockup"; motion and assembly stay, prefilled), the art direction, Reference mode, the built-in taste (`taste.md`) and its test, the style items of the floor (8–13) and of the pre-ship check (sizes, compositions, color posture), the style lines of the decision card, the 1–5 critique scores. A style choice in the mockup that breaks contrast, honesty or access is still flagged (§ 4). The taste speaks only where the mockup gives no clue at all, and then picks the most neutral option that fits it, listed under "Filled in".

**These stay on**: the kit first (rule 11; the twin in the match table is the mockup's component), all eight states and the unhappy paths (`build.md`, § 5), motion rules (`motion.md`), accessibility, done means checked (rule 6), and critical thinking aimed at errors and UX breaks in the mockup, never at its taste. Copy drawn in the mockup is the user's: our copy rules (`copy.md`) bind the text we write; in the mockup's text we fix only typos and the punctuation of rule 10, listed under *Fixed*.

**The card** shrinks to: mode; drawn vs derived (screens, widths, states); kit source and new components; gaps and errors found (§ 4); check widths.

## 2. Read it as a system

Before markup, turn the mockup into tokens and a kit, from the file's values, not by eye: dev mode, a design connector, exported specs. From screenshots alone, measure at a known scale and say so.

- **Tokens** under the mockup's own names: colors, text styles (family, size, weight, line height, tracking), spacing, radii, shadows, breakpoints. A value used once that sits 1–2 px off a scale value (17 among 16s) is a slip, not a token: snap it and note it.
- **Components** with their variants and states go to the kit page (`build.md`, § 9) before any page uses them.
- **Figma → CSS**: auto layout is flex or grid with `gap`; *hug* is `auto` / `fit-content`, *fill* is `flex: 1 1 0; min-width: 0` or `1fr`, *fixed* is a width; letter spacing in % is `em` / 100 (−2 % → `-0.02em`); line height in px becomes unitless (24 / 16 = 1.5) so it scales; constraints *left & right* stretch, *center* centers; a layout grid sets container, columns and gutter. Text set to fixed height in the mockup becomes auto height in code.
- **Assets** (illustrations, SVG scenes, faux UI pictures, photos) are exported as they are and keep their own colors (`build.md`, § 1).

## 3. One example → a rule

A single example (one screen at phone width, one animated element, one hovered card, one filled state) is a rule the designer didn't write down. Never copy it to one place only and guess the rest.

1. **Pair it**: the example and the thing it varies (the desktop card and its phone version; the animated item and its still siblings).
2. **Diff in numbers**: every property that changed and every one that stayed (size, gap, columns, order, visibility, type size; for motion: trigger, distance, duration, curve, delay, stagger).
3. **Name the law** for each changed property: *scales* (a ratio, or `clamp()` between the two drawn values), *steps* at a width (find the width where the old form breaks, not a device name), *reflows* (columns to stack or rail, new order), *swaps* (one component for another, hover-only to visible), *hides*. When one example fits two laws, take the one that also explains the other drawn frames; otherwise the simpler one, and name it.
4. **Write it down** under "Derived rules" in `DESIGN.md`, with its source: "Cards: 3 columns → rail under 900 px, card 85 % wide, gap 24 → 16, title 24 → 20 (from: Pricing / mobile)". "Entrance: 12 px rise, 500 ms, `--ease-out`, 80 ms step, lead first (from: hero animation)".
5. **Apply it everywhere** it fits, including blocks drawn only at one width or never animated.
6. **Verify**: list every place the rule applies and check each one. Where a drawn frame disagrees with the rule, the frame wins there; flag it if it looks unintended.

## 4. Gaps and errors

**Before building**, walk the mockup once and list:

- **Missing**: widths (which are drawn, which derived); states (hover, focus, pressed, disabled, loading, error, success, empty, open menu, open modal); screens (form success, error page, phone menu); the worst real content (longest name, 1 and 7+ items).
- **Broken**: text running past its frame or clipped; a fixed-height text box; a state identical to another (pressed with the hover fill); text swapped between twin cards; typos and leftover placeholder copy.
- **Inconsistent**: one role in two looks; twin cards with different padding; near-miss values (17 vs 18 px, two close grays); two frames contradicting each other.
- **Hacks**: a detached instance, a manual override, an element nudged off the grid, a rectangle standing in for a border, a group where auto layout should be.

**Then act by size:**

- **An error** (clearly unintended): fix it by the mockup's own logic (text overflow: the box grows or the line wraps, never the overflow copied; a hack: build the clean component with the look the hack was after, and add the missing variant to the kit if the hack shows one is needed).
- **A gap**: derive it from the nearest drawn example (§ 3).
- **A decision** (changes a flow, adds a screen, two readings equally valid, touches copy or brand): one question with your pick, keep building on the pick.

Never copy an error silently and never redesign silently. Everything goes into `DESIGN.md` under "Mockup notes" and into the report in three lists: *Fixed*, *Filled in*, *Questions*, phrased so the designer can update the file.

**Tolerance**: fixed geometry (button and field heights, icons, borders, radii, padding, gaps) matches exactly. Text-driven heights may differ by up to 1 px per line and 2 px per block, from font rendering. More than that is a bug to find: wrong line height, a fallback font, missing tracking, `box-sizing`, a border adding to height.

## 5. Desktop → phone

The most common gap: the mockup has one desktop width (often 1920) and the product needs 320 to 1920.

1. **Hold the desktop range first.** A 1920 frame must also work at 1280–1536, where most laptops are: take the container from the mockup and let the margins grow beyond it (`layout.md`, § 2); never scale the whole layout by viewport width.
2. **Give every block a phone form by its type**, unless an example (§ 3) says otherwise:

| Desktop | Phone |
| --- | --- |
| text beside a visual | stack, text first |
| 2–3 key cards in a row | stack |
| 4+ cards, or items to browse | rail with snap, the next one peeking (`build.md`, § 5) |
| small items (logos, stats, icons) | 2 columns |
| table to compare | table scrolling sideways, first column sticky |
| table read row by row | one card per row |
| nav links | menu button; the action word stays visible |
| content revealed on hover | visible, or on tap |
| pinned or side panel | unpinned, in reading order |
| modal | bottom sheet (`build.md`, § 6) |
| footer columns | 2 columns or an accordion |
| large decorative visual | cropped to its subject or simplified; text inside it becomes real text |

3. **Numbers at 375** when no phone frame exists: gutter 16–20 px; headings at 60–70 % of desktop (`h1` not under 32 px, `h2` not under 24); body, captions, icons, button heights and gaps of 16 px and under stay; section gaps about half; touch targets 44 px. Between the drawn value and the phone value everything glides by `clamp()` (`layout.md`, § 2, "Fluid, not jumps").
4. **Breakpoints by content**: drag the width from the drawn frame down to 320 and add a breakpoint only where something breaks (a line over ~75 characters or under ~25, a card under ~260 px, a heading over three lines, a row that no longer fits). Look hardest at 768–1024, where desktop layouts squash and phone layouts stretch.
5. **Write the adaptation down** as derived rules (§ 3), so every block shrinks by the same law.
6. **Check** at the drawn width and at 375, 768, 1024, 1440 (320 for overflow) from screenshots; on touch, every rail swipes and nothing needs hover.

## 6. Done

Screenshots at each drawn width beside their frames, or overlaid at 50 % opacity; numbers from `getComputedStyle` against the frame's values within the tolerance (§ 4). Then the derived widths (§ 5) and the floor and pre-ship check (`checklist.md`) without its style items (§ 1). The report: what was reproduced, *Fixed*, *Filled in*, the derived rules written, *Questions*, the widths checked.
