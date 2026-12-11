# Layout: anatomy, grid, first screen, sections

For step 3. Content first, composition second: pick the section's real content, then the composition that shows it largest.

## 1. Anatomy by the visitor's job

Name the one action the person came for: it decides where the button lives, which sections are native and how the page ends. "Image next to text, a row of numbers, three steps, an email strip" is a software template and fits almost nothing else.

For every job: the nav carries the action word ("Book", "Tickets", "Start free"), the first screen shows the thing itself, proof comes in the category's native form.

- **Subscribe** (newsletter, waitlist, podcast): name, one line, email field, often the whole first screen; podcast adds the latest episode with a player. Sample issue, who writes, dated archive. The only job where ending on an email field is normal.
- **Book** (restaurant, classes, clinic): date, time and party picker or nearest free slots from the nav and first screen. The place and what it offers in large photos, menu (lunch / dinner switch or priced rows), schedule, directions, hours. End: hours, address, booking again.
- **Visit** (shop, gallery, venue): today's hours and address up top. What's on now, what's coming (dated rows), shelves, directions.
- **Event**: tickets in the nav, date and place are the headline. Lineup as large names, schedule by day, ticket tiers, venue and travel, questions.
- **Purchase** (product, small shop): product with price and variants, often the first screen. Range with prices, product in use at scale, how it's made, delivery and warranty as facts. Email only in the footer.
- **Try** (app, game): store buttons under the headline. Main screen, features as named moments on screens, before / after. End: download beside the last screen.
- **Sign up** (SaaS, API, dev tool): "Start free" in nav and hero with terms in one line. Product at work, named moments, code sample, pricing with a billing switch, questions. Never a newsletter finale.
- **Hire** (studio, freelancer): contact in the nav and after the work. The work is the page: projects (name, client, year) with images, one opened as a case.
- **Join** (club, community): "First session" up top; how a meeting goes, when and where, membership prices, what to bring.
- **Listen / watch**: the new release with platform buttons, tracklist, dates as rows with tickets, past work as covers.

**Endings**, by frequency: the main action again in a short strip; practical details; more of the catalog; a short trust tail; a newsletter only for recurring things.

**Reading and working surfaces** (news, blog, docs, dashboard, utility, resume) open straight into content with a large masthead, no full-screen hero.

## 2. Canvas and sizes (at 1440 × 900)

- **Container** 1440 px, 64 px margins, content 1312. At 1920 only margins grow.
- **12 columns**, 32 px gutter: 1 col 80, 4 cols 416, 6 cols 640, 8 cols 864. Left edges align from nav to footer; each screen's elements start on 3–4 shared vertical lines at most (a break in them reads as a new section), items in a row share a top edge or baseline. Optical fixes of 1–2 px where the eye beats geometry (a play triangle, a round icon, an opening quote hung into the margin; `build.md`, § 2, Pixel precision).
- The section's outer element owns background and vertical padding; the inner `.container` owns width and `padding-inline`.

| Role | Size at 1440 |
| --- | --- |
| `h1` | 56 px (44–64, restrained); loud 72–96 for the page's strongest statement (`taste.md`, § 5) |
| `h2` | 40 px (28–44), never under 28 |
| `h3` | 20 px (18–24) |
| Lead under `h1` | 18–20 px |
| Body | 16–18 px |
| Caption, meta, table header | 14 px |

- `h1` ≈ 1.3–1.6× `h2`, `h2` ≈ 2× `h3`. Below the first screen at most four sizes (`h2`, `h3`, body, caption); separate subheads, buttons and labels by weight and color. Nothing under 13 px in the first screen.
- **Different clearly or identical**: neighboring levels differ by size ×1.2 or more, a weight step (400 → 500 at small sizes) or a text-color step (main vs muted), or they are made the same. A near-miss (17 vs 18 px, gaps of 24 and 32 side by side, two close grays) reads as a mistake. The same role looks identical everywhere (cards, buttons, captions, links; links in running text underlined).
- **Chrome recedes**: what orients (nav links, footer links, breadcrumbs, meta, icons) sits a step quieter than the content, in muted color and smaller size; only the mark and the action word stay strong.
- **Focal point by exception**: in a group of like items the one to see first breaks exactly one property (size, fill, color, position). One exception per group, otherwise nothing leads.
- Heading to its line 16–24 px; heading block to content 48–64; card padding 32–40.
- **Spacing scale** 2, 4, 8, 12, 16, 24, 40, 64, 96, 144 as tokens, at most three optical exceptions. The gap between groups is at least 2× the gap inside them; a label or caption sits closer to its own thing than to the next (8 px to its field, 24+ to the next). Spacing outweighs color and shape, so fix grouping with gaps first; more above a heading than below.
- **Between sections**: the `--section` token, outside the scale: on selling pages 160–256 px at 1440, on working and reading surfaces 64–120; at least 3–4× the gaps inside a block; the key block gets the largest (`taste.md`, § 6). 64 where a requested colored background changes. Cure a sparse page with mass, not smaller gaps.
- **Fluid, not jumps**: sizes and large gaps glide by `clamp()` between their 375 and 1440 values. Large things shrink most, small ones not at all: at 375 section gaps are about half (64–96) and heading-to-content gaps about two thirds, while gaps of 16 px and under, body and captions stay the same; headings shrink so the size ratio between levels drops from ~1.33 to ~1.2.
- **6–9 sections** with hero and footer; a thin brief gets fewer, never padded ones (`copy.md`, § 3).

**Section rules**
- **Heading block**: `h2` up to six words, at most one lead line, on columns 1–6/1–7, or split (heading 1–5, line 7–12, baselines aligned). Centered only over a symmetric body, and less often than left.
- **The body takes the width**: the widest row reaches 10 of 12 columns. A narrow text column with an empty right half marks a sparse page.
- **Balance each screen**: weight is area × darkness, not item count. Symmetric about the center for calm (reading, booking), or asymmetric with a counterweight (a big image against a large type block, a dark mass against wider air); never all weight on one side and nothing opposite. Empty space is a shape: gather it into one or two large calm areas, never spread evenly as crumbs around every element.
- **The body has mass**: a visual from 360 px, or 3–4 items across, or a list / table of 3+ rows across 10 columns, or a working control on the brief's facts, or a statement at `h2` size+. A heading with a paragraph is not a section.
- At most two neighbors with the same "heading, then block" skeleton. Height follows content, usually 520–900 px; under 360 only for a strip, at most twice.

## 3. First screen

Choose by the visitor's job and vary between projects. Text left / image right / numbers below is the most generated hero: use it only when the image is truly the strongest thing, never trap the `h1` in half the width by habit.

| Layout | Height | Structure | For |
| --- | --- | --- | --- |
| **Even** | full | text 6 cols, visual 6, centered vertically | text and visual equally strong |
| **Stage** | full | text 5 cols, visual 7 at 60–75 % height, may bleed off the edge | software, the product window leads |
| **Monument** | full | huge centered `h1` across 70–92 % width, a wide stage below, above the fold | a short, strong statement |
| **Banner** | 50–60 % | the first section shows above the fold; directories, docs, utilities | content right away |
| **Ledge** | full | a tall image or color field on top, headline on the bottom edge | a striking photo or scene |
| **Corridor** | full | one central column up to 44ch, larger headline | a manifesto, one idea, no visual |
| **Poster** | 92–100svh | full-width photo or canvas from the top under a transparent nav; text on its area with least detail | place, food, event: the photo sells |
| **Depth** | full | giant letters behind a cut-out object, headline and button at the bottom | a real object photo with a clean cut-out |
| **Counter** | full | the action is the visual: subscribe field with the latest issue, slots, purchase block | the action itself is the offer |
| **Contents** | full | the content is the visual: lineup, menu, episodes, small headline on top | the program or catalog is the reason to come |

- **Heights in `svh`**, never `vh` or `dvh`: `dvh` recalculates as the phone toolbar hides and the section jumps. `dvh` only for full-screen overlays.
- Even, Stage, Banner, Corridor: space below content 1–1.5× the space above, content bottom within 160 px of the fold. Extra height goes to the visual or type, never text.
- **The visual is large**: 6–7 cols and from 60 % height (520 px at 900), or a vertical object at 75 % across 4–5 cols. Text and visual centers within 60 px, 48–120 px apart. No visual: the loud scale across 8–12 cols, or Banner with the first section before 640 px.
- **Headline length**: up to 20 characters at full size, line height 0.9–1.0; 21–50 normal large; 51–90 smaller or broken by meaning (check at 375); over 90 rewrite. Under it one line of 12–25 words, one main button, an optional quiet second.
- No strip of numbers or badges at the bottom of the first screen, no rule under it, unless the reference has one.
- **Signature**: one memorable thing, the strongest real thing from the brief, the largest element on the first screen (the place, the product at work, the price huge because it is the offer, a control you can touch), on the first screen.
- **Nav over hero**: the hero background runs under a borderless nav to the top; a sticky nav gains a backing once scrolling starts, and text never shows through the links.

## 4. Section compositions

Use 3–6 per page, never the same twice in a row; dense (grid, table, bento, list) alternates with quiet (statement, showcase).

1. **Split**: text beside a visual on cols 6–12 or 7–12, from 440 px, 4:3–4:5. Switch sides at most once; two splits differ in proportion (5/7, 4/8, 6/6). No zigzag.
2. **Showcase**: a heading, one visual across 12 cols, 16:9–21:9, from 560 px; below at most two smaller (8+4, 7+5), never three equal.
3. **Grid**: 3–4 items (or 2 × 2), each with a photo, large number or prominent heading and one line; equal height from 240 px. No empty frames, stock faces or icons in circles.
4. **Bento**: 4–6 tiles of different sizes (8+4 over 4+4+4), rows 280–360 px, two or more with a visual, the 8-col tile is the main one.
5. **Rows**: 3–5 full-width rows on thin lines, 72–120 px; heading 1–5, line or number 6–12. FAQ, pricing, timelines.
6. **Table**: full width, 4–5 rows of 56–72 px, `tabular-nums`, name column one weight bolder, horizontal lines only.
7. **Numbers**: 3–4 real numbers from the brief, large, with unit and caption, vertical dividers.
8. **Steps**: 3–4 stages as a real `<ol>`, only for a real process; no "01" above headings.
9. **Statement**: one sentence across 8–10 cols, 2–3 lines, 40–56 px (loud 72–96 only for 2–4 words, `taste.md`, § 5). Once per page.
10. **Strip**: a full-width band set off by thin rules or air (a color fill only on request) holding what the job needs: slots, purchase, store buttons, date and address. Not email by default.
11. **Form**: fields on 6–7 cols beside a heading and 2–4 facts, or beside who the form is for and the other path for the rest ("Smaller team? Start in the console"); fields 48–56 px, one main button worded like the nav's. A long form (an application) sits on one surface: title, one line naming what it is for, a divider, then the fields; anatomy in `build.md`, § 6.
12. **Rail**: a horizontal row past the container edge, 5+ items, the next one cut, scrollable by finger and keyboard, with snap.
13. **Pinned**: a visual sticks on 6–7 cols while 3–4 short panels pass and change it. Unpinned on mobile.
14. **Switcher**: one area, 2–5 real states behind a segmented control; the first visible without JS. Modes and filters use segments, tabs or radios, not scattered buttons; a value sent with a form is a radio group (`build.md`, § 6).
15. **Index**: a dense list of own items with facts in columns, 6–20 rows, the first larger.
16. **Schedule**: time against place or day, nearest slot marked, only for times the visitor chooses.
17. **Offer**: photo, variants, price, button, one delivery line.

**Mobile (under 60rem)**: reading order, heading before body, a split's visual after its text, grid in 2 cols (1 under 40rem), main bento tile first, a rail stays a rail, pinned unpins.

**Nav**: one line, 56–80 px; the mark clearly stronger than links (bigger, bolder, may be another font); links only for real sections; the action word present. Variants: split to the edges, floating pill, masthead, slab. **Footer** 200–400 px: mark, one large line above the links, address and contacts, legal, year; four link columns only for a real hub.

## 5. Opening a section without an eyebrow

An eyebrow (small caps above a heading: "OUR ADVANTAGES", "01 / SERVICES", a pill above the `h1`) is off by default in our own blocks; a reference's labels stay where they name real structure (Reference mode). Ask what the reader doesn't know yet; if nothing, add nothing. Instead: air and a heading whose first two words name the subject (usually best); a large number only when real and the point (issue, year, price); a real `<ol>` when the order matters.

Legitimate labels name what is there (`<figcaption>`, `<th>`, `<label>`, a tab, author and date, a unit, a live status): body font one step smaller, sentence case, no letter-spacing.
