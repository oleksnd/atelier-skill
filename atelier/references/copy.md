# Copy: so the page doesn't read as AI-written

Reference for step 1 and anywhere words are written. The examples below were written for clients that don't exist: learn the move, not the line.

## Why model copy is recognizable

The old clichés ("seamless", "elevate") are mostly gone. The new ones look like good copy, used the same way on every page:
- **One voice for everyone:** warm, wry, modest, a little literary. A CI service and a yoga studio sound alike.
- **The same devices in every section:** a strip of three invented figures, a heading in two fragments ("Short menu. Long list of regulars."), "X, not Y", "No X. No Y.", a dry joke closing each paragraph, a pun in the footer.
- **Sincerity stated instead of shown:** honest, calm, simply, genuinely, carefully.
- **Details invented to look specific:** a batch number, a minute of the morning, a percentage nobody measured.

Professional copy uses the same devices, but its details are **true** (often a little inconvenient), each device is used **once**, where it lands hardest, every brand has its **own voice**, it **takes risks** (names an enemy, admits a limit) and it is **uneven** (it leaves out what has nothing true to say). The cause of the template is missing input. **The fix is facts and decisions, never synonyms:** a word swapped for its synonym becomes the next cliché.

## Plain speech: the rules for every line

These apply to everything that ends up on the page or in the product: headings, body, buttons, labels, errors, alt text, meta description, in any language. They do not apply to your notes and spec.

**Punctuation**
- **No em dash (—).** Not as a pause, not as an aside, not to join two clauses. Use a comma, a full stop, "and", "so", "because", or split the sentence. Brackets are not the replacement. "Built for small kitchens — no extra hardware" becomes "Built for small kitchens. It runs on the tablet you already have."
- **No colon inside a sentence.** "One thing changed: the oven" becomes "One thing changed, the oven" or "We changed one thing. The oven." Often the honest fix is to drop the drama: "We got a new oven."
- **Few brackets.** At most one aside in brackets per section. If the aside matters, make it its own sentence; if not, cut it.
- **Quotes only for real quotes and names.** No scare quotes around ordinary words. On a Russian site the quotes are «ёлочки» (that is correct typesetting for a page, not a tell); just use them rarely.
- **A colon only introduces a list** (bullets, steps, a row of items). Times (14:00), ratios and label–value pairs in UI ("Hours", "Address" rows in a contacts block, data fields) are not sentences and stay as they are.
- **Ranges** use an en dash without spaces (10–12, Mon–Fri). That is not the long dash.
- **No exclamation marks** in body copy.

**Phrasing**
- **No lofty words.** Not "craft", "curate", "journey", "embark", "realm", "a testament to", "at the intersection of", "elevate your experience", "where X meets Y". In Russian not «воплощение», «истинное искусство», «философия бренда», «пространство, где…», «погрузитесь», «является», «осуществляем», «данный», «в рамках». Use the word a person would use at the counter.
- **No explanatory filler.** Cut every phrase that announces or summarizes instead of saying: "this means that", "from this we can conclude", "it's worth noting", "it's important to understand", "in other words", "simply put", "the key is", "here's the thing", "as a result", "that's why". In Russian «из этого можно сделать вывод», «стоит отметить», «важно понимать», «другими словами», «иными словами», «таким образом», «именно поэтому», «не секрет, что», «по сути», «стоит учитывать», «ключевой момент», «подводя итог», «в современном мире», and in English "to sum up", "the key point", "in today's world". Say the thing itself.
- **No corporate fog.** "Solutions", "approaches", "strategies", "processes", "opportunities" stand where an action should be. In Russian «решения», «подходы», «стратегии», «процессы», «возможности», «реализация», «оптимизация». Name what actually happens: "We fix the leak the same day", not "effective plumbing solutions".
- **No fake intimacy.** "Honestly", "I'll admit", "to be frank", "this surprised me", "let's be real". In Russian «признаюсь», «честно говоря», «если честно», «меня это удивило», «скажу прямо». A brand page has no confession to make; if a person really speaks, it's a quote from the brief with their name.
- **Every sentence adds something new.** If a sentence repeats the previous one in other words, cut it. No closing paragraph that retells the section, no "in summary".
- **No vague authorities.** "Many companies", "experts say", "studies show", «многие компании», «эксперты считают», «исследования показывают». Name the study, the source and the year from the brief, or drop the line.
- **Have a position.** A page that is polite and smooth everywhere and commits to nothing reads as generated. Say who it is not for, admit a limit, name the habit you replace (§ 1, "A limit", "An enemy").
- **Talk like a person.** Read the line aloud. If you wouldn't say it to a customer standing in front of you, rewrite it. Short common words, the verb up front, one idea per sentence.

These rules are absolute. They are not a device with a budget (§ 7): zero em dashes and zero in-sentence colons on every page.

## No copy yet, or raw copy

**No copy yet (building UI and there's nothing to put in it).** Write a real draft, never lorem ipsum and never "Heading goes here".
- Build the fact sheet (§ 1) from whatever the brief gives, pick the voice (§ 2), then write every line as if it were final: the real words for this product, at the real length. Layout is tuned to text length, so a too-short draft breaks the page when the real copy arrives.
- The draft is yours, the facts are not. Prices, numbers, dates, addresses, names, quotes, client logos and awards come from the brief or become slots (`build.md`, § 3). The wording around them is yours to write.
- Demo data inside a product UI (tasks in a mock dashboard, invoices in a table, chat messages in an app screen) should be plausible and ordinary for this domain: believable names, realistic amounts and dates, uneven lists. No "John Doe", "Acme", "Item 1", "Lorem". It shows how the product looks in use and is never presented as a claim about the client (not a testimonial, not a statistic).
- In the report, say the copy is a draft and list what the client must confirm or supply.

**Raw copy (the client has text, but it's weak).** Improve it, don't replace the client.
- Keep every fact, number, name, promise and limit. Add no new claims. If a line promises something the brief can't back ("the best in the city"), turn it into the fact behind it or flag it in the report; don't silently keep or drop it.
- Keep the client's good phrases word for word, especially customer words and odd true details. Those are the parts no model can write.
- Then fix: cut filler and lofty words, apply the plain-speech rules above, put facts where adjectives were (§ 4), fit each section to its word budget, give the main action one wording.
- Show the main changes as a Before / After / Why table (SKILL.md, "Edit modes").

## 1. Fact sheet

Before the first sentence, write down from the brief, the client's files or the old site, word for word where you can:

| Field | What it holds | Where it goes |
| --- | --- | --- |
| What it is | one plain sentence, no adjectives | `h1` and the line under it |
| For whom, and not for whom | the best-fit buyer; who should look elsewhere | `h1` or sub-line, one FAQ line |
| What they use today | a spreadsheet, the big rival, the bakery across the street, nothing | the pain line, the comparison |
| The real difference | what is true here and not elsewhere, with proof | the claims worth a heading |
| Customer words | phrases from reviews, emails, quotes in the brief | the pain line, headings |
| Numbers | each with its source | sentences, a facts strip |
| People | names and roles from the brief | about, a quote |
| Odd true details | history, an object, a ritual, a house word | the texture you would otherwise invent |
| A limit | what it doesn't do, who it's wrong for, when it's closed | one admission per page |
| An enemy | a habit or a category ("re-typing invoices"), never the reader | the pain line, one section |
| The offer | price, trial, booking terms, the one action | buttons, the close |

- **Nothing is invented.** An empty field stays empty: its section shrinks or goes, or gets a marked slot (`build.md`). The report lists what the client must supply.
- **A thin brief is no reason to stop:** write the best page the facts allow. Only when the user asks for copy (not a build), you may ask up to six questions in one message: who switched to you and from what, and why; the one number you'd bet on; the objection you hear most; what you're bad at or not for; an odd true detail of how you work; three real customer messages.

## 2. Voice

The default voice (warm and wry) is out unless the client asks for it. Pick one register from § 6 by the buyer, the price and the client's real character. If the brief doesn't decide, take the one least like the previous page in this session. Keep the voice card in your plan, not on the page:

```
Voice: technical, dry (register 2)
Pairs: exact but not cold; sure but not loud
Person: "you" for what the buyer gets, "we" for the work; the product is the subject in feature lines
Sentences: mostly 8–16 words; one long one per section, where it explains
Humor: none in the hero, prices or FAQ
House words: the brief's own nouns (shifts, rota, cover), one word for one thing
Never: virtue words about ourselves, a pun on the name, a strip of claims
```

- **The client's voice first.** A writing sample, an old site or the brief's own wording beats the register menu.
- **The nine-trades test:** picture this voice on nine businesses from nine other trades. If it suits any of them, push it further toward this client.
- **Voice holds, tone moves.** The hero and the story carry the most voice. Prices, FAQ, booking and forms are plainer: the reader is anxious there. Errors and confirmations are short and kind.

## 3. Shape from the reader's questions

The reader asks roughly in this order: what is this, is it for me, why believe you, how does it work, what does it cost, what if it doesn't fit, what do I do now. Where to start depends on what they already know:
- they don't know they have the problem: open the sub-line on a moment they'll recognize;
- they know the problem: name it in the customer's words, then the product;
- they are comparing: lead with the mechanism, what works differently here;
- they know the client: the product, the offer, the price, the action.

**A section exists only if the brief has true material for it.** Five full sections beat eight padded ones. Counts follow the content: four real features are four cards, one quote is one quote, zero testimonials is a normal page.

## 4. How to write

- **Facts where an adjective wants to go.** "Fast" is followed in the same sentence by the figure or the mechanism. Only physical or measurable adjectives stay (wood-fired, 58 mm, ground-floor).
- **Proper nouns over categories:** tools by name, the street, the river, the bus line.
- **The mechanism in verb-led steps:** "Forward the invoice. The app reads the total and the due date. It pays on the day you choose." How it works persuades more than how good it is.
- **The outcome first, the feature as its proof:** "Nobody misses a shift", then how the reminder works.
- **A moment, not a use case:** "Your drummer cancels at six; the stand-in gets the set list at 6:01."
- **One admission per page**, plainly, from the brief: "Android comes next year; today it's iPhone only."
- **Someone answers for the page.** The company's real name, an address or legal details where the brief has them, a way to reach a person, and the source next to every figure ("by our 2025 orders", "Rosstat, 2024"). A page nobody stands behind reads as generated.
- **Proof next to the claim**, from named people in the brief. No proof: a strip of plain facts from the brief, or nothing.
- **Numbers in sentences, with units**, uneven where they are real (212, 38 %, "4.5 hours a week").
- **Repeat the product's name** instead of cycling "the platform, the tool, the solution".
- **Sentence length follows meaning:** a short one lands a point, a long one explains. Not every line punchy.
- **Few words per screen:** 35–50 on a product, service or place page; 60–80 on a software page, not counting UI mocks and code. Cut in this order: the second sentence under a heading, card bodies down to one sentence of 12–18 words, the fourth card, a list the picture already shows.

## 5. The move for each part of the page

**Hero.** The `h1` is short (2–9 words), one clause, never two stacked adjectives, and **names the category**:

| Form | Example | When |
| --- | --- | --- |
| Category and buyer | "Payroll app for restaurant teams" | software, a service nobody knows yet |
| Category and place | "Bakery on Mill Street" | every local place |
| Category and a true, unexpected promise | "Tax return app that asks eleven questions" | the category is known and the twist is in the brief |
| Category and scope | "Card payments for market stalls" | infrastructure, B2B |
| Category, place and year | "Guesthouse on the lake shore since 1962" | the brief gives the year |
| A narrow superlative | "The only ferry to the island in winter" | the brief proves it, the next line says how |

The reader's state of mind, an enemy, product news never take the `h1`, but may take the sub-line, a section's first line or the close, with a fact beside them. **The sub-line** for software and services: how it works and the main benefit, 15–30 words, one fact or one mechanism; for a place: the fact with today's hours ("Rye bread and cardamom buns from 7:30, Tuesday to Sunday").

**Section headings.** 1–6 words, at most two lines, always with a noun that names a thing. A name with a claim under it ("Rooms and prices", under it "Six rooms, all facing the lake"); a verb and the thing where the reader does something ("Send invoices from the van"); a plain claim with its noun; a number from the brief. Never a question (except FAQ items), a colon heading, a line that only makes sense after reading the page, or a bare category ("Benefits", "About us", "Why us"). Rewrite a vague line: the category noun first, then a count, a place or a price.

**Cards.** Title: a verb and an object ("Warns about double shifts"), one line. Body: 1–2 sentences, up to 25 words, one concrete detail. Card length varies with the material.

**About and story.** Start in a moment from the brief, not a thesis: the day the oven arrived, the first market stall. Stories, a timeline, questions, never "our values: quality, community, passion". Founders as people and only with the brief's names. Values as behaviors with numbers ("we pay growers twice the market price"). End in a modest present tense, not a vision. How to reach them.

**Proof.** Only from the brief: quotes word for word with name and role or town, figures with their source, logos that may be shown. Let others say the superlatives. A rule instead of a claim: "Every frame is brazed by the person who measured you". No testimonials is fine.

**Prices, FAQ, booking: the plain zone.** The tone drops to facts. Perks priced and literal: "Late checkout until 14:00 for 15 euros". Limits admitted in the FAQ. The real objection and a flat answer: "Can I take my data out? Yes, every table exports as CSV, any time."

**Buttons and the close.** A verb plus what the visitor gets, 1–5 words: "Book a trial class", "Order a cake", "Get a quote", "Start free". Never "Submit", "Learn more", "Read more", "Click here". Literal even when the voice plays. The main action has one wording in the nav, the hero, the close and the mobile bar. A second button leads somewhere specific and says where ("See the rooms first"). The close restates the hero's promise with one new fact, and the main action word for word.

**Microcopy: where the voice is most welcome.** A stock form error under a hand-tuned hero gives everything away.
- A field label says what goes in ("Arrival date"), not a question, and is not replaced by a placeholder.
- An error names the field and what to enter: "We're closed on Mondays. Choose a day from Tuesday to Sunday."
- Sent: what exactly, in the button's words: "Your table request is in. We reply before noon the next day" (the time from the brief).
- Empty state, 404, subscription confirmation: short, to the point, with a fact.

**Footer.** Facts only: the brand, the current year, legal links, contacts, hours for a place. No sign-off lines, no puns on the name.

## 6. Registers: voices to choose from

One per client; you may borrow one move from a second.

1. **Facts only.** "Kessler Partners advises family firms on succession. Founded 1994, nine partners, offices in Basel and Freiburg." Professional services, B2B, consulting. Fails when the facts are weak.
2. **Technical and dry, with proof.** "Every pull request gets its own database, seeded from last night's backup. Branch in 4 seconds; delete it on merge." Developer tools, APIs. Fails as a bare spec with no pain named.
3. **The founder's letter.** First person, a habit as the enemy, the pain in the reader's words. Products with a stance. Fails when the stance is put on.
4. **Self-aware and playful.** A straight face about a small product, the joke with a fact right under it. Drinks, snacks, playful apps. Fails on a serious purchase and with jokes at the customer.
5. **Literary and formal.** Exact, slightly raised vocabulary, materials by name, the price plain. Skincare, fragrance, design objects. Fails when ornate without being exact.
6. **Proper nouns and restraint.** Places, history, buildings do the work; the word "luxury" never appears. Luxury hotels, architecture, galleries.
7. **Sensory facts, second person, present tense.** "You order at the counter beside the roaster. The cardamom buns come out at 8:00 and again at 11:00." Cafes, food, fitness, yoga. Prices and booking stay plain.
8. **Historical scene.** Opens on a dated moment, streets and people named. Restaurants, family firms with a real history.
9. **Plain-spoken activist.** A mission in one measurable sentence, admitting its own harm. Mission-led brands, non-profits.
10. **Refusal and narrowness.** "We repair bicycles. Not e-bikes, not scooters." Makers, narrow specialists.
11. **The product as the hero.** Almost no "we", the product is the subject, a turn of phrase followed at once by a spec. Hardware, apps with one strong feature.
12. **Hurried and conversational.** Talks to one busy person, asides in brackets. Small studios, freelancers, portfolios. Fails when chummy.

| Trade | Try first | Avoid |
| --- | --- | --- |
| Cafe, roastery, bakery | 7, 8, 4 | the default voice |
| Developer tool | 2, 3 | 4 in the hero |
| Small-business software, AI product | 2, 3, 11 | "magic", "superpowers", "power" |
| Agency, studio, portfolio | 1, 12 | stacked nouns |
| Hotel | 6, 7, 12 | "boutique", "luxury", "unique experience" |
| Fitness, yoga, courses | 7, 10, 3 | "the best version of yourself", "transform your life" |
| Beauty, skincare | 5, 10 | "clean", "glow" with no ingredient |
| Finance | 1, 3 | jokes about money, unsourced savings |
| Repair, trades | 10, 1 | "passion", "quality you can trust" |

## 7. Device budget per page

None is banned; each works once.

| Device | Budget |
| --- | --- |
| Two-fragment heading "X. Y." | 1 |
| Number-pair heading "Four X, one Y" | 0–1 |
| Negation run "No X. No Y." | 1, only if each item can be checked |
| Contrast "X, not Y", "instead of", "without the" | 2 for all forms together |
| «Не X, а Y», «не просто X, а Y», «не только… но и…», «с одной стороны… с другой стороны» | 0 in the hero and headings; in body they count toward the contrast budget above |
| Dry closing line on a paragraph | 2, never in a row |
| Pun on the name | 1, never in the `h1` |
| Sign-off line in the footer | 0 |
| Strip of figures | facts from the brief only |
| Virtue words about ourselves | 0 |
| Lists of three | when there are three things, not in consecutive sentences |
| Eyebrow above a heading | 0 |
| Response-time promise, "since [year]" | 1 each, from the brief, same words everywhere |

## 8. Tells and how to fix them

One tell proves little; the signal is clusters and repetition. Slop is the sum: little meaning, a lot of template, no specifics and nobody accountable. The strongest signs are content, not form: no names, dates or figures the reader could check; paragraphs that say the same thing twice; numbers nobody counted; nobody behind the page. Fix those first, punctuation second. The giveaway combination: em dashes, "not X but Y", lists of three, no specifics and an even rhythm all on one page.

**Words** (each stands in for a fact): delve, tapestry, elevate, unlock, unleash, empower, seamless, effortless, cutting-edge, revolutionary, transformative, holistic, next-level, world-class, game-changing, robust, powerful, leverage, reimagine, innovative, unique, one-stop shop, turnkey solutions, team of professionals, years of experience (without the number), affordable prices, your reliable partner.

**Stock lines:** "In today's fast-paced world", "The future of X is here", "Say goodbye to", "in just a few clicks", "It's not just X, it's Y", "Imagine a world where", "Ready to transform your X?", "Look no further", "In this article we'll look at", "More on that below", "Let's break it down". In Russian «В этой статье мы рассмотрим», «Подробнее ниже», «Давайте разберёмся», «Это не просто X, а Y», «Не X, а Y» as a hero or heading move.

**Shapes:** an -ing rider tacked onto a fact (", ensuring a smooth start"); a question answered at once ("The result? Three hours back."); the colon reveal ("One thing changed: X") and any other colon or em dash inside a sentence (see "Plain speech"); "serves as", "stands as" where "is" would do; the page talking about itself ("This section shows", "Below you'll find"); residue like "[Company Name]", `{{tokens}}`, markdown asterisks on the page; exclamation marks in body copy; emoji as bullets; an arrow after every link; dead metaphors (ecosystem, journey, "the world of X", "in the heart of"); a stale year in the copyright.

**Second generation:** one voice for everyone; invented specifics; a strip of three figures under the hero; virtue words (honest, calm, careful, genuinely, simply); the default cast of example names and companies; the same skeleton in every section; three polished testimonials with a number and a punchline; "Most popular" on the middle plan by habit; perfect evenness (every card the same length, every sentence the same rhythm, every paragraph the same length and the same pattern); three adjectives in a row; every section a bulleted list or split into sub-headings when two plain sentences would do; the template arc of intro, list, then a summary that restates the list.

**Over-correction** (what the rules themselves breed): no dashes or colons → a drumbeat of short sentences (vary the length, join with "and", "so", "because", a comma); no "not X but Y" → "instead of", "without the" (count them together); no hype words → calm virtue words (put a fact instead); "be specific" → invented numbers (the fact sheet, or a plainer line); "short and punchy" → a drumbeat of fragments; "add personality" → a joke in every section.

**Not tells, leave them alone:** perfect grammar; plain "is" and "has"; a lone transition word; one "no card needed" when it's true; a narrow superlative the brief proves; a deliberate refrain; a list of three when there are three things; copy the client wrote; selling on a sales page, as long as it stands on facts.

## 9. Russian-language pages

- **No em dash in Russian either**, even where grammar would put one («Москва — столица»). Rebuild the sentence with a verb, a comma or a full stop: «Пекарня — с 7:30» becomes «Пекарня открывается в 7:30», «Наш адрес — Мельничная, 4» becomes «Мы на Мельничной, 4», «Доставка — бесплатно» becomes «Доставка бесплатная». Ranges keep the short dash: «10–12», «пн–пт».
- **Russian clichés** (each stands in for a fact): инновационный, уникальный, революционный, комплексный подход, индивидуальный подход к каждому клиенту, решения под ключ, высокое качество, команда профессионалов, многолетний опыт (without the number), широкий ассортимент, доступные / выгодные цены, ваш надёжный партнёр, мы предлагаем, качественно и в срок, с любовью к своему делу, погрузитесь в мир…, откройте для себя…, идеальное решение для…
- **Buttons:** an infinitive or imperative with its object («Записаться на пробный урок», «Заказать торт», «Рассчитать стоимость»), never «Отправить», «Подробнее», «Узнать больше».
- **Prices and units** as Russian readers expect them: «от 1 490 ₽», «14:00», «45 минут», with a non-breaking space between number and unit. Quotes «ёлочки», with „лапки“ inside.
- **Legal requirements override style:** company details, an offer document and personal-data consent next to a form, where required, are written plainly and in full.

## 10. Checking the copy

1. Search the copy for "—" and for ":" inside sentences; remove every one ("Plain speech"). Then strike lofty words and explanatory filler.
2. Count tells and devices (§ 7, § 8), fix what is over budget, or keep it on purpose and say why.
3. **The competitor's name:** put it into the `h1`, the sub-line and every heading. A line that is still true says nothing about this client: rewrite it from the fact sheet.
4. **Sameness across pages:** if this session wrote other pages, lay their first headings side by side. A shared cadence or joke is a tic.
5. **Read it aloud as the client.** Cut every sentence they wouldn't say about themselves.
6. **Over-correction:** after the fixes, look for the habit that replaced the one you removed.
7. Read only the headings and the first screen: if the story is clear, the length is right.
