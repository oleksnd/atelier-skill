# Layout: anatomy, grid, first screen, sections

Reference for step 3. Content first, composition second: a section is one piece of real content shown at its best.

## 1. Anatomy: the page is built around the visitor's job

Name the one action the person came for. It decides where the button lives, which sections are "native" to the category and how the page ends. The template "image next to text, a row of numbers, three steps, an email strip" is what software pages look like, and almost nothing else.

Common to all: the nav carries the word of the action itself ("Book", "Tickets", "Buy", "Start free"), the first screen shows the thing itself (the room, the cover, the dates, the product screen), proof comes in a form native to the category, not as a strip of abstract numbers.

- **Subscribe** (newsletter, waitlist, podcast). The action is in the first screen, often it is the first screen: name, one line, email field. For a podcast, the latest episode with a player below. Sections: sample issue, who writes, archive as a dated list. The only job where ending the page with an email field is normal.
- **Book** (restaurant, classes, clinic, studio). Date, time and party size picker from the nav and first screen, or the nearest free slots as buttons. Sections: the room or the food as a large photo, the menu (a "lunch / dinner" switch or priced rows), schedule, how to get there, hours and address. End: hours, address and booking again.
- **Visit** (shop, gallery, venue). Today's hours and address in the nav or first screen. Sections: what's on now, what's coming (dated rows), the shop shelves, how to get there.
- **Event** (festival, race, conference). Tickets in the nav, the date and place are the headline. Sections: lineup or speakers as large names, schedule by day, ticket tiers, venue and travel, questions.
- **Purchase** (product, small shop). The product with price and variants is often the first screen. Sections: the range with prices, the product in use at scale, how it's made, delivery and warranty as plain facts. Email in the footer, not as the finale.
- **Try** (app, game). Store buttons under the headline, one per platform. Sections: the product's main screen, features as named moments on screens, before / after. End: download next to the last screen.
- **Sign up** (SaaS, API, developer tool). "Start free" in the nav and first screen with terms in one line. Sections: the product at work, what it does as named moments, code or integration sample, pricing with a billing-period switch, questions. Never a newsletter as the finale.
- **Hire** (studio, freelancer, architect). Simple contact ("Discuss a project", email, phone) in the nav and after the work. The work is the page: a list of projects (name, client, year) with images, one opened as a case study.
- **Join** (club, community). "First session" in the first screen. How a meeting goes, when and where, membership options with prices, what to bring the first time.
- **Listen / watch** (band, film, publication). The new release with platform buttons. Tracklist as a list, concert dates as rows with tickets, past work as a strip of covers.

**How real pages end**, by frequency: a short strip with the main action again; practical details (hours, address, contacts); more of the catalog (archive, work); a short trust tail (guarantee, press from the brief); a newsletter for things that recur. The newsletter is one ending of five, not the default.

**Reading and working surfaces** (news, blog, docs, dashboard, utility, resume) don't hide behind a full-screen hero: they open straight into content, with a large masthead headline and a grid of stories or the workspace.

## 2. Canvas and sizes (numbers at 1440 × 900)

- **Container** 1440 px with 64 px margins, content 1312 px. At 1920 only the margins grow; text width and column count stay.
- **12 columns** with a 32 px gutter: one column 80 px, four 416, six 640, eight 864. Left edges align from nav to footer.
- The section's outer element owns the background and vertical padding, the inner `.container` only the width and `padding-inline`.

| Role | Size at 1440 |
| --- | --- |
| First-screen headline `h1` | 84 px (long 60 px, short poster up to 128 px) |
| Section heading `h2` | 52 px, never under 40 px |
| Item heading `h3` | 25 px |
| Lead, one line under `h1` | 21 px |
| Body | 16–18 px |
| Caption, meta, table header | 14 px |

- An `h2` under 40 px at 1440 is the most common reason a page looks "unfinished". `h1` is about 1.5× `h2`, `h2` about 2× `h3`.
- **Size discipline:** below the first screen, no more than four steps (`h2`, `h3`, body, caption). Distinguish subheads, buttons and labels by weight and color, not new in-between sizes. All paragraphs and lists one size. Nothing under 13 px in the first screen.
- Heading to the line under it 16–24 px. Heading block to section content 48–64 px. Padding inside a card or panel 32–40 px.
- **Spacing scale:** 2, 4, 8, 12, 16, 24, 40, 64, 96, 144 px as tokens. No raw lengths, at most three optical tweaks off the scale. Less space inside a group, more between groups, more above a heading than below it.
- **Between sections** 120, 144 and 176 px mixed. Where the background changes (only when the user asked for colored backgrounds), 64 px is fine. The same gap everywhere reads as a template. Emptiness is cured with mass (a bigger heading or visual), not a smaller gap.
- **6–9 sections** including the first screen and footer, 5 on a thin brief, no fewer. About 80 words per screen.

### Section rules

- **Heading block:** `h2` up to six words, at most one lead line, on columns 1–6 or 1–7, or split (heading on 1–5, line on 7–12, baselines aligned). Centered only over a symmetric body, and fewer centered headings than left-aligned ones.
- **The body takes the width:** the widest row reaches 10 of 12 columns. A narrow column of text with an empty right half is the signature of a sparse page.
- **The body has mass:** a visual from 360 px tall, or a set of 3–4 items across the full width, or a list / table of three or more rows across 10 columns, or a working control on the brief's facts, or a statement at `h2` size or larger. A heading with a paragraph is not yet a section.
- At most two neighbors with the same "heading, then block" skeleton.
- Height follows content, usually 520–900 px. Under 360 px only for a strip (call to action, statement), at most twice per page.

## 3. First screen: layouts

Choose the layout from the visitor's job and vary it between projects. The split "text on the left half, image on the right, a row of numbers below" is the most common generated first screen: use it only when the image really is the strongest thing you have, and never trap the `h1` in half the width out of habit.

| Layout | Height | Structure |
| --- | --- | --- |
| **Even** | full screen under the nav | text on 6 columns, visual on 6, everything centered on the screen |
| **Stage** | full screen | text on 5 columns, visual on 7 at 60–75 % of the screen height, may bleed off the edge |
| **Monument** | full screen | a huge centered `h1` across 70–92 % of the width, below it a wide stage: product, working control, photo, visible above the fold |
| **Banner** | 50–60 % of the screen | the first section shows above the fold; for directories, docs, utilities |
| **Ledge** | full screen | a tall field on top, the headline lying at the bottom edge |
| **Corridor** | full screen | one central column up to 44ch, headline larger than usual |
| **Poster** | 92–100svh | a full-width photo or canvas from the very top, under a transparent nav; text in the calmest spot of the frame |
| **Depth** | full screen | giant full-width letters behind a cut-out object or product, headline and button at the bottom edge |
| **Counter** | full screen | the action is the visual: subscribe field with the latest issue, booking slots, purchase block |
| **Contents** | full screen | the content is the visual: lineup, menu, list of episodes, with a small headline on top |

- Section heights in `svh`, not `vh` and not `dvh`: `dvh` recalculates when the phone browser's toolbar hides, and the section jumps while scrolling. `dvh` only for full-screen overlays.
- For Even, Stage, Banner and Corridor, the space below the content is 1–1.5× the space above it, and the bottom of the content is no more than 160 px from the fold. Spend extra height on the visual or the type, never on text.
- The visual is large: 6–7 columns and from 60 % of the screen height (520 px at 1440 × 900), or a vertical object (cover, phone, bottle) at 75 % height across 4–5 columns. Text and visual centers align within 60 px, with 48–120 px between them.
- Without a visual, the headline grows to 84 px+ across 8–12 columns, or use the Banner layout and start the first section before 640 px.
- **Headline length:** up to 20 characters at full size, line height 0.9–1.0; 21–50 normal large; 51–90 reduced or broken by meaning (check at 375); over 90 rewrite. Under the headline one line of 12–25 words, one main button and, if needed, a quiet second one.
- **No strip of numbers or "badges" at the bottom of the first screen**, and no horizontal rule under it.
- **The page's signature:** one thing people will remember, the strongest real thing from the brief at its best: a photo of the place, the product at work, the price in huge type because it is the offer, a control you can touch. It sits on the first screen.
- **Nav and first screen:** on hero pages the first screen's background or photo runs under the nav to the very top; the nav has no border. If the nav is sticky, it gets a backing once scrolling starts, and page text never shows through the links.

## 4. Section compositions

Use 3–6 different ones per page, never the same twice in a row. A dense section (grid, table, bento, list) alternates with a quiet one (statement, showcase).

1. **Split.** Text next to a visual, the visual on columns 6–12 or 7–12, from 440 px, 4:3–4:5. Switch sides at most once per page, two splits get different proportions (5/7, 4/8, 6/6). Zigzag is forbidden.
2. **Showcase.** A heading, then one visual across all 12 columns, 16:9–21:9, from 560 px. Below it at most two smaller ones 8+4 or 7+5, never three equal.
3. **Grid.** 3–4 items in a row (or 2 × 2), each with a photo, a large number or a prominent heading and one line. Equal height, from 240 px. No empty frames, stock faces or icons in circles above headings.
4. **Bento.** 4–6 tiles of different sizes (8+4 over 4+4+4, 7+5 over 5+7), rows 280–360 px, at least two tiles with a visual, one clearly the main one.
5. **Rows.** 3–5 full-width rows divided by thin lines, 72–120 px each: heading on 1–5, line or number on 6–12. For FAQ, pricing, timelines.
6. **Table.** Full width, 4–5 rows of 56–72 px, `tabular-nums`, the name column one weight bolder. Horizontal lines only, no frame or card.
7. **Numbers.** 3–4 real numbers large, captions under them, separated by vertical lines. Only numbers from the brief, with the unit and what they count.
8. **Steps.** 3–4 stages as a real `<ol>`, only if the process is actually gone through. No "01" above the heading.
9. **Statement.** One sentence across 8–10 columns in two or three lines, from 52 to 84 px. Once per page.
10. **Strip.** A full-width band set off on the white page by thin rules or extra air (an edge-to-edge color fill only when the user asked for colored backgrounds), inside it what the job needs: nearest slots, purchase block, store buttons, date and address. Not email by default.
11. **Form.** Fields on 6–7 columns next to a heading and 2–4 facts, fields 48–56 px, one main button.
12. **Rail.** A horizontal row past the container edge (dates, episodes, products), five items or more, the next one cut by the edge, scrollable by finger and keyboard, with snap.
13. **Pinned.** The visual sticks on 6–7 columns while 3–4 short panels pass beside it, each changing what the visual shows. No sticking on mobile.
14. **Switcher.** One area with 2–5 states behind a segmented control: lunch / dinner, month / year, festival day. All states are real, the first visible without JS. Choosing a mode, size or filter is done with a segment, tabs or radios, not a scatter of separate buttons.
15. **Index.** A dense list of your own items with facts in columns (episodes with dates, projects with year and client), 6–20 rows, the first one larger.
16. **Schedule.** Time against place or day, the nearest slot marked. Only for times the visitor chooses.
17. **Offer.** A product with everything needed at the moment of purchase: photo, variants, price, button, one line about delivery.

**Mobile (under 60rem):** everything in reading order, heading before body, a split's visual after the text, grid in 2 columns (1 under 40rem), the main bento tile first, a rail stays a rail, pinned is unpinned.

**Nav** in one line, 56–80 px: the mark or name noticeably stronger than the links (bigger or bolder, may be another font), as many links as there are real sections, the main action's word in the nav. Variants: split to the edges, floating pill, masthead (a large centered mark over a line), slab. **Footer** 200–400 px: the mark, one large line above the links, a paragraph with address and contacts, legal, year. Four columns of links only for a real hub.

## 5. Opening a section without an "eyebrow"

An "eyebrow" is small all-caps text above a heading that announces it ("OUR ADVANTAGES", "01 / SERVICES", a pill above the `h1`). By default there is none. Ask: what does the reader not know yet? If nothing, put nothing. Ways:

1. Nothing: air above, heading right there. 2. The heading announces its subject in its first two words (usually the best move). 3. Bolder opening words inside a paragraph. 4. A drop cap, one per page. 5. A rule that does something (different weight and position from seam to seam). 6. A large number, only when the number is real and the point (issue number, year, price). 7. A real `<ol>` for a real sequence. 8. A caption under the content instead of a label above it. 9. Margin notes. 10. A background change (only when the user asked for colored backgrounds). 11. A running header at the page edge. 12. The heading sticks while the content scrolls under it.

Legitimate labels name what is there: `<figcaption>`, `<th>`, `<label>`, a tab, author and date, a unit after a number, a live status. Set in the body font one step smaller, sentence case, no letter-spacing.
