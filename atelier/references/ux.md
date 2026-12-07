# UX: what to do so people get through, step by step

They apply by default at their step, without waiting for the user to ask. When two entries pull apart, the one that gets the visitor through their task wins.

| § | When |
| --- | --- |
| 1. Frame the task | step 1, the brief card; any request that names a thing to build |
| 2. Plan and cut | step 3, the section plan; "simplify", "too much", "too empty"; any form |
| 3. Make it obvious | step 3–4: nav, controls, labels, any "clean" or minimal styling |
| 4. Status, control, honesty | step 4 and any interface work |
| 5. Check | step 5, critique, the report, asking the client |

## 1. Frame the task

**When:** before the brief card is final, and whenever a request names a component ("add a carousel", "make a dashboard", "we need a calculator").

- **Rewrite the request as a change for a person.** A request is usually a solution already, and the first solution is rarely the best. Do: write one line, "[visitor] can [verb: see, choose, book, compare, trust] so that [their goal]", with no interface noun in it ("a cold visitor from an ad books a trial class without calling", not "a landing page with a form"). A component the user named becomes one option for the verb; keep it if they insist. **Check:** the brief card's job line has a verb and no component.
- **Name the job, not the features.** The visitor compares you with every other way to get the job done, including doing nothing. Do: name the job in the visitor's words and order the page by it; a feature earns space only as proof the job gets done.
- **Set the frequency.** Rare use (a landing page, a one-time form) → *learnability*: everything visible, labeled, conventional. Daily tool → *efficiency*: density, shortcuts, bulk actions, remembered filters. Use after long gaps → *memorability*: things stay where they were. Do: write the one that leads into the brief card; it decides which § 4 entries apply.
- **Set the setting.** The same screen is easy at a desk and hard on a phone in a queue, or for a 60-year-old. Do: read the setting from the brief (device, place, age, first visit) and check against it, never against yourself. Density follows the audience and the site's job too: air serves image, craft, hospitality and portfolios; on a shop, reference, news or public-service site, and for audiences used to dense pages, a sparse page reads as thin and unreliable, so show more per screen with the working-surface gaps (`layout.md`, § 2).
- **Design the after.** Before: where they came from. During: the steps to done. After: what happens once they press, by when, who acts. Do: design the confirmation, the email and the first contact as carefully as the hero; show the hidden steps that remove doubt (the request arrived, the order status, the delivery date, a named person who replies).
- **Answer the worry at the action.** At the button people stall on one concrete fear, a feeling plus its cause ("wary: will they call me all week?"). Do: take it from the brief, reviews or customer questions (otherwise mark it a guess) and answer it in one line beside the button or in the confirmation: what happens next and when, the cost, how to cancel. This line counts toward the main action, not the word budget. **Check:** the line exists next to every main button of a form or purchase.

## 2. Plan and cut

**When:** building the section plan (step 3), designing any form or flow, and on "simplify", "too much", "too empty". Simple means simple to use, not simple-looking: subtract the obvious, add the meaningful.

- **Group the facts into sections: sort, name, merge, rank.** Do: sort the fact sheet into natural groups; name each by the visitor's question it answers, in their words; merge groups that answer the same question ("Benefits", "Why us" and "Our values" are one section or none); put the highest-value set first. **Check:** no two rows of the section plan answer the same question.
- **Ask three questions of every section and element.** Do: keep it only if the visitor needs it for this decision, it moves the target action, and the brief has the material for it. Fails one: cut it, or make it a slot if the visitor needs it and the fact is missing.
- **Cut until the next cut would break something.** Too few elements fail as surely as too many: what can't be found does not exist. Do: for each element ask what the visitor loses without it (a fact, a step, a cue for what to do); nothing lost, it goes. Never cut the price, what's included, the total with every fee, the terms, a way to reach a person, the next step, or the cues of § 3.
- **Ask where the work went.** Every task has a core of work that can't be removed; a cut either removes it, moves it to the code, or quietly moves it to the visitor (call to ask, add it up, guess). Do, in this order: first try to make the task unnecessary (free slots to tap instead of a time form, a price table instead of a calculator when options are few, three typical answers and "other" instead of "describe your task"); otherwise let the code carry it (accept any phone format, compute the total, prefill what is known, show a date instead of "3–5 working days"). **Check:** no cut left the visitor with work they didn't have before.
- **Measure effort, not length.** A form can be shorter and harder. Do: two easy questions beat one hard one; a follow-up asked only of those it applies to adds length and removes work. Count the visitor's thinking and typing, not fields or screens.
- **Fewer elements, more in each.** A cut-down page that is also cheap reads as unfinished: the usual AI page, lots of air and nothing in it. Do: put the attention you freed into what stays: a real, large photo, exact type, measured spacing, a living state.
- **Add nothing the brief didn't ask for.** Each extra is one more thing to see, understand and get wrong, for everyone, to serve a few. Do: no theme switch, chat bubble, newsletter form, back-to-top button, social icons, language switch for one language, filters on a dozen items, calculator or counter unless the brief or the target action needs it; nothing opens on arrival (modal, preloader, splash, a chat that pops up) unless the law requires it. Worth suggesting: one line in the report, not on the page.
- **Fewer choices, clearly different.** Decision time grows with the options, and a tie stops people. Do: one primary action per screen; group long lists by the visitor's own categories; a sensible default; a recommendation only when the brief backs it.
- **Need to know now, nice to know later.** Do: show what most people need to decide; put the rest one obvious step away (details, the full spec, advanced settings) behind a label that says what is behind it. Never hide anything needed to decide.
- **Offload memory and reading.** Working memory holds a handful of things. Do: wherever the visitor must read, remember or decide, try a picture, a value they already gave or a safe default first; options visible instead of typed from memory; labels stay when a field is filled; a summary before a long form is sent; never ask for the same thing twice.
- **Chunk long strings and lists.** Do: phone, card, code and IBAN in groups of 3–4; long forms in titled sections; long lists in labeled groups. A visible, grouped list may be long; seven is not a cap.
- **Write for scanning.** People read headings and first words, in an F down the left edge, and skip what looks like an ad. Do: the meaning in the first two or three words of headings, items, links and buttons; one idea per paragraph; key facts never only in a side column, mid-paragraph, or in a bright boxed strip.
- **Big and close for the main target.** Do: the primary target is large and sits right after the content that convinces; on phones within thumb reach at the bottom (a sticky bar on long pages); destructive actions smaller and apart from frequent ones; related controls together.
- **Every step must visibly pay.** People take the path with the best payoff and leave when the cost looks higher than the gain. Do: on the main path count reads, taps, waits and things to remember; remove the dearest first; no click that doesn't bring the goal closer, no choosing the same thing twice.

## 3. Make it obvious

**When:** placing nav, controls and labels (steps 3–4), and every time the style goes "clean", minimal or strict.

- **Follow conventions.** Do: the mark top-left and linked home; nav at the top and a menu button on phones, the open menu holding every nav item and the main action; search behind a magnifier; account and cart top-right; links in text underlined; a form's main button after its fields. Break one only for a clear gain and name the trade-off in the report.
- **What acts looks like it acts; nothing else does.** Do: buttons look pressable, links are underlined or unmistakably link-colored, opening cards have hover and are whole targets; icons carry a text label unless universal (search, close, menu, play, share). Colored or underlined text that isn't a link, hover on a card that goes nowhere, a heading styled as a button: defects.
- **Cut decoration, never cues.** Minimal styling most often breaks exactly these. Do: keep button fills or outlines, link underlines, icon labels, field borders with the label above (never a bare bottom line with a placeholder as the label), carousel arrows or a peek of the next slide, visible scrollbars on scrolling areas, `:visited` on long lists of articles or docs. **Check:** with the decoration gone, every control still reads as a control.
- **Needs an instruction? Redesign it.** Do: treat "Click the card", "Swipe", "Scroll down" or an arrow hint as a symptom, and make the form say it instead.
- **Same look, same behavior.** Do: things that look alike act alike (if one card opens, all such cards open); a thing that acts differently looks different. Rule 11 holds the look; this holds the behavior.
- **No hidden gestures.** Do: whatever works by swipe, long press, drag or hover also has a visible control; nothing needed lives only behind hover, which phones don't have.
- **Put the control beside what it controls.** Do: a filter above the list it filters, the quantity next to its item, sorting on its column's header, "Edit" by its field, switches in the order of the things they switch. **Check:** no control sits away from its object.
- **Labels with scent.** People follow words that smell of their goal. Do: every link, button and nav label predicts what's behind it in the visitor's words, and the destination's heading starts with the same word ("Prices" lands on "Prices and terms"); no clever or internal names.
- **Structure by the visitor's model.** Do: content lives where visitors look for it, not under the department that owns it; nav labels distinct from each other ("Who we are", "What we do", "How we work" compete); one topic, one home, linked from elsewhere; a price, fee or term visible before any process starts.
- **The visitor's words, in their order.** Do: their vocabulary, not the company's; steps in the order they think (where, then when, then who; date before time). Copy details live in `copy.md`.

## 4. Status, control, honesty

**When:** building anything that responds, sends, loads, filters or fails (step 4, any interface work).

- **Show status within the limits.** Within 0.1 s it feels instant (press state, `motion.md`, § 1); within 1 s the flow holds (spinner after ~200 ms, `build.md`, § 5); past 10 s show what is happening and how long, and let them leave and come back. Do: mark *you are here*: the current nav item, "Step 2 of 4", breadcrumbs three levels deep or more; announce async results (`role="status"`).
- **Give every step an exit.** Do: a visible way out (Cancel, Esc, ×, Back); the browser's Back works, so filters, tabs, search and steps live in the URL; *Undo* after a reversible action instead of "Are you sure?"; confirm only what can't be undone, naming the object and the consequence, the destructive button away from the primary's place and color.
- **Prevent the two kinds of error.** *Slips* (right goal, wrong action) → constraints, defaults, any input format accepted, distance between destructive and frequent controls. *Mistakes* (wrong idea of how it works) → clearer labels, a preview of the result, a warning before the costly step or an unusual value (a sum far above the usual, a date in the past). Do: prevent the expensive errors first (payment, deletion, sending).
- **Make errors recoverable.** Do: plain words, no codes: what happened, what to do, a control to do it ("No connection. Your answers are saved. Try again"); input survives; never only in a vanishing toast; design network, timeout, server, offline and expired-session errors, not only field errors (`build.md`, § 6).
- **Design the unhappy paths of the main task.** Do: no results (why, and a way out: clear filters, nearest dates), nothing yet (what will be here and the first action), no availability (the next free option), failure halfway (where they are, what was kept).
- **Never pressure or trick.** Do not: a countdown or "only 2 left" unless the brief states it as fact; pre-ticked consent or subscription boxes; a shaming decline ("No, I don't like saving"); cancelling or unsubscribing harder than signing up; a fee first shown at the last step; a pale "decline" beside a loud "accept".
- **Filters and search on working surfaces.** Do: filters by each content type's real criteria, ranges and several values, the count, every active filter visible with a way to clear it; results titled by what is behind them; say when nothing matched and why.
- **Accelerators only on working surfaces.** Do: shortcuts for frequent actions shown in tooltips and menus, ⌘K at 10+ destinations, bulk actions in tables, remembered sorting. Never on a landing page.
- **Help in context.** Do: help sits beside the field or step where the question arises, short and task-worded; never a tour to memorize or a separate manual.
- **Facts as real text.** Search engines, screen readers and agents acting for people read markup, not pictures. Do: price, hours, address, terms and contacts in semantic HTML, never only in an image, canvas or after a script.

## 5. Check

**When:** step 5 on every page or screen, first thing in a critique, before the report.

- **Walk the main task.** Scope: one task (the brief's action), one visitor, one device; phone at 390 first, then 1440. Write it as a life scenario without the interface's words ("You want a trial class for your daughter this Saturday", not "Click Book a trial"). *Pass 1:* do it from the first screen as that visitor; before each step ask "is it clear what to do?", after it "is it clear what happened?"; count steps and taps; note every hesitation and every "where is…". A rarely used task over about five taps from the first screen means look for what to remove or fill in for them. *Pass 2:* walk the same path through the lenses: status, the visitor's language, exits, conventions and consistency, prevention, recognition, efficiency (frequent use only), nothing extra and nothing missing, recovery, help.
- **Write each finding the same way:** the step, what happens, the lens, how badly (blocks / slows / cosmetic), the fix. Fix blockers first. A deliberate trade-off (a phone menu hides the nav to save the screen) is named in the report, never hidden.
- **Fix, then walk again.** Do: fix the findings and walk the changed steps again before the report; at least one round. **Check:** the report can say what changed after the walk.
- **Be honest about what the walk is.** It is an expert review, not a test with people; simulated users are not evidence. Do: the project's first report (or when asked) ends with a **15-minute test** the user can run: five people from the audience, the 2–3 scenario tasks, think aloud, no help, note where they stop or go back; if possible one on a screen reader or keyboard only.
- **Behavior beats opinion.** Analytics, support questions and complaints in the brief outweigh opinions, the client's guess about their customers included.
- **Ask the client about one recent case** (check-ins, `copy.md`, § 1): "Tell me about the last customer who chose you. What decided it?", not "Why do customers choose you?"; a general answer gets one follow-up for an example; no leading questions.
