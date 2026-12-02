# Motion: when, how and how much

Reference for step 4. A site must feel alive from the first version: interaction states and animated illustrations are part of the build, not a finishing touch. At the same time the page must stay complete and readable with motion reduced or off. Make the call yourself, explain it in one line and write the code; don't offer a menu of options.

## 1. Should it animate at all

Two failures, and the first is worse: animating what shouldn't move, and animating the right thing with the wrong ingredients.

| How often the person sees it | Decision |
| --- | --- |
| Hundreds of times a day (keyboard shortcuts, command palette) | No animation. Ever |
| Tens of times (hover, list navigation) | Quick and subtle; hover / focus / pressed states are always present |
| Occasionally (modal, drawer, toast) | Standard animation |
| Rarely, first time (landing hero, onboarding, success) | This is where delight lives |

Keyboard actions don't animate. Name the purpose in one word: **feedback** (the interface heard the press), **space** (where it came from and went), **state** (the change is visible), **smoothness** (content doesn't teleport), **explanation** (show how the product works), **delight** (only for rare moments). Can't name it: don't build it. Data the person reads or works with doesn't move for style.

### The living page: required in every site

These are not optional and not a later pass. They ship in the first version.

1. **Every interactive element responds.** Buttons, links, nav items, cards that open something, tabs, toggles, form fields, sliders, accordions, store badges: each has
   - **hover** (mouse only, behind `@media (hover: hover) and (pointer: fine)`): a visible change of color, background, underline, border or a small lift, 150–250 ms;
   - **`:focus-visible`**: a clear ring in the accent hue, instant, never removed;
   - **pressed (`:active`)**: `scale(0.97)` (0.95–0.98) or a darker fill, 100–160 ms, so a press is felt on touch too;
   - plus disabled, loading, error and success where they apply (`build.md`, § 5).
   A clickable thing with no hover, focus or pressed state is a defect.
2. **Every illustration moves.** An illustration the user asked for ("draw a car on the home page") is a signal that it matters: it is always animated, with motion that fits the object (wheels turn, the car rolls in, smoke drifts), and it gets the page's lead motion on its screen. Product mockups, diagrams, hero visuals, bento tiles, icons-as-illustration and decorative graphics ship animated: a short loop that shows the product doing one thing (a row arriving, a value rolling, a cursor pressing, a chart drawing), a gentle reveal when it enters the view, or a reaction to hover. The motion has a cause and tells a small story; it is never random wobble. Photos stay still, unless the brief gives video. This applies only to illustrations the page actually has: never add an illustration, decoration or effect just to have something to animate. If a page has no illustrations, interaction states and the entrance are enough.
3. **The first screen has an entrance.** The headline, line and actions arrive with a short uneven cascade (§ 8), and the hero visual starts its loop.
4. **Sections answer the scroll.** Large visuals reveal once as they enter the view (§ 8); interactive pieces (switchers, rails, pinned panels) animate their state changes.

**Limits, so alive does not become noisy:**
- One lead motion per screen; everything else is smaller or still. Not the same "float in" on every block.
- Text the person is reading never moves once it has arrived. No parallax on text, no custom cursors, no autoplaying carousels.
- Loops are slow and calm, pause when off screen, and anything running longer than 5 seconds has a pause control or stops after a few cycles.
- Everything is clickable while it animates, and the page is fully usable with `prefers-reduced-motion` (§ 7): loops stop on a meaningful frame, reveals become instant.

## 2. Tool: the simplest one that works

| Need | Tool |
| --- | --- |
| Hover, press, color, class toggle | CSS transition |
| Entrance on mount without JS state | CSS `@starting-style` |
| Predetermined motion that must stay smooth while the page loads | CSS animation on `transform`/`opacity` (runs on the compositor) |
| Programmatic control without a library | Web Animations API (`element.animate()`) |
| Springs, layout animations, exit animations, gestures | Motion, if the project already has it or the user agreed to add it |

Don't add a library for a fade. If you need a component rather than an effect (drawer, dropdown, toast), use a ready accessible component from the project's stack, not a `<div>` without focus management.

## 3. Properties

- **Only `transform` and `opacity`**, plus `clip-path` and a light `filter`. `width`, `height`, `margin`, `padding`, `top`, `left` trigger layout. `height` is tolerated only for an accordion.
- **Never `transition: all`.** Name the properties.
- **Never `scale(0)`.** Start from `scale(0.95)` (0.9–0.97) together with `opacity: 0`: nothing in real life appears from nothing.
- **Popovers and menus grow from the button** that opened them (`transform-origin` at the trigger). A modal is the exception: it stays centered.
- **Percentages in `translate()`** are relative to the element itself: `translateY(100%)` moves it by its own height whatever the content.
- Don't drive children's transforms through a CSS variable on the parent every frame: that recalculates styles for the whole tree. Set `transform` on the element itself.
- **Scroll-linked motion** uses `animation-timeline: view()` or `scroll()` inside `@supports`; without support the element just sits in its final state. Never move elements from a `scroll` handler or by `scrollY`.
- **`will-change`** only for the duration of the animation, removed afterwards. Permanent `will-change` on many elements bloats memory.
- **Blur** up to 8 px, once and on a small element. Never animate `blur` or `backdrop-filter` on a large surface or in a loop.
- **Infinite loops** (marquee, pulse) pause when the block is off screen (`IntersectionObserver` → `animation-play-state: paused`).

## 4. Curve and duration

| Situation | Curve |
| --- | --- |
| Entering or leaving | ease-out |
| Moving or morphing on screen | ease-in-out |
| Hover, color change | ease |
| Constant motion (marquee, progress) | linear |

**Never `ease-in` in UI:** it hesitates at the very start, exactly when the person is watching. Built-in CSS curves are weak; use strong ones:

```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);      /* entrances and feedback */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);  /* movement on screen */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);   /* iOS-like drawer */
```

If the project already has its own curve and duration tokens, use them; don't start a parallel set.

| Element | Duration |
| --- | --- |
| Button press feedback | 100–160 ms |
| Tooltip, small popover | 125–200 ms |
| Dropdown, select | 150–250 ms |
| Modal, drawer | 200–500 ms |
| First-screen entrance, explanatory animation | 400–800 ms |

UI animation stays under 300 ms; the exceptions are in the table. Exit is faster than entry (60–75 % of it). Where the person decides (hold to confirm), slow; where the system responds (release), fast.

**A spring instead of a curve** for drag with momentum, interruptible gestures and decorative cursor-following. Bounce 0.1–0.3 and only where it fits; most interfaces get no bounce.

## 5. Feedback and details

- **Press:** `transform: scale(0.97)` on `:active` (0.95–0.98) with `transition: transform 160ms var(--ease-out)`.
- **Hover for mouse only:** wrap in `@media (hover: hover) and (pointer: fine)`, otherwise a tap triggers hover on phones. One hover signal per element, on the container, not the image; images don't zoom.
- **Tooltips** wait 800–1000 ms on hover and 0 on focus. Once one tooltip is open, neighbors open instantly and without animation.
- **The focus ring** appears instantly and doesn't animate.
- **Rapidly repeated things** (toasts, toggles) use transitions, not keyframes: a transition picks up from the current position, keyframes restart from zero.
- **Exit the way you entered:** a toast that came from the bottom leaves through the bottom.
- **A crossfade that won't settle** is rescued by a light `filter: blur(2px)` during the transition: the two states merge into one.
- Animation is never the only signal of a state: text and color change too.

## 6. Group choreography

When several elements move on one event, good choreography is mostly **cutting extra motion and running the rest in parallel**. Sequence only where order carries meaning.

1. **Assign roles.** The *lead* (what must be noticed: the headline, the new view) starts first and moves the most. *Support* (sub-line, buttons) follows shorter and smaller. *Decoration* (lines, panels) only fades in place. *Static* doesn't move. If there are two leads, the design has a hierarchy problem that animation won't fix.
2. **One entrance per container.** If the panel slides in, its content is already inside. Don't animate both the parent and a cascade of children.
3. **The cascade is uneven.** Equal delays move like a metronome. Delays by importance, gaps shrinking toward the end (for example 0, 120, 200 ms). In product UI 30–80 ms between items and ~300 ms total; in a landing hero, steps of 100–150 ms on 0.5–0.6 s entrances are fine. A headline and first paragraph read together start together. In a long list, only the first few cascade.
4. **No cascade** on frequently used UI: menu items, tabs, list rows appear together or instantly.
5. **Choreography never blocks:** everything visible is clickable at once.
6. **A leaving element frees its space immediately**, so neighbors close the gap while it fades. Swapping views in one container is a crossfade, not a queue.
7. **Exits are simultaneous, shorter and simpler,** with no reverse cascade.
8. **Interruption:** re-triggering midway stops the running animations instead of stacking new ones.

Write the timeline before the code:

| Element | Role | Start | Duration | Motion |
| --- | --- | --- | --- | --- |
| Headline | Lead | 0 ms | 600 ms | fade + 12 px rise |
| Sub-line | Support | 80 ms | 500 ms | fade + 8 px rise |
| Buttons | Support | 140 ms | 500 ms | fade + 6 px rise |
| Background | Static | — | — | — |

## 7. Reduced motion

Every animation ships with a `prefers-reduced-motion: reduce` variant. That means "fewer and gentler", not zero: remove movement, scale and delays, keep a short fade that helps understand the change. A group appears together. Content is visible with JS off (`build.md`, reveal on scroll).

## 8. Recipes for landing pages

**First-screen cascade (CSS):**

```html
<div class="enter">
  <h1 style="--delay: 0ms">…</h1>
  <p style="--delay: 0ms">…</p>
  <div class="actions" style="--delay: 140ms">…</div>
</div>
```

```css
.enter > * {
  animation: enter 600ms var(--ease-out) both;
  animation-delay: var(--delay, 0ms);
}
@keyframes enter {
  from { opacity: 0; transform: translateY(10px); }
}
@media (prefers-reduced-motion: reduce) {
  .enter > * { animation-name: fade; animation-duration: 200ms; animation-delay: 0ms; }
  @keyframes fade { from { opacity: 0; } }
}
```

`both` is required: otherwise delayed items flash their final state before starting. The headline must be readable at rest: never leave it stuck at `opacity: 0` if the animation doesn't run.

**Image reveal on scroll (marketing surfaces only):**

```css
.js .reveal { clip-path: inset(0 0 100% 0); transition: clip-path 600ms var(--ease-in-out); }
.js .reveal[data-visible] { clip-path: inset(0 0 0 0); }
@media (prefers-reduced-motion: reduce) { .js .reveal { clip-path: none; transition: none; } }
```

Triggered once by `IntersectionObserver` (set `data-visible` and stop observing). Re-animating on every scroll past is an interface fighting its reader.

**Button:**

```css
.button { transition: transform 160ms var(--ease-out), background-color 200ms ease; }
.button:active { transform: scale(0.97); }
@media (hover: hover) and (pointer: fine) {
  .button:hover { background-color: var(--accent-hover); }
}
```

## 9. Never ship

| Never | Instead |
| --- | --- |
| `transition: all` | the exact properties |
| entrance from `scale(0)` | `scale(0.95)` + `opacity: 0` |
| `ease-in` in UI | ease-out or a strong curve |
| animation on a keyboard shortcut | no animation |
| UI animation over 300 ms without reason | 150–250 ms |
| popover growing from the center | `transform-origin` at the button (modal excepted) |
| keyframes on toasts and toggles | transitions |
| animating `width`/`height`/`top`/`left`/`margin` | `transform`/`opacity` |
| hover without `@media (hover: hover)` | wrap it |
| no `prefers-reduced-motion` | a gentle variant |
| uniform cascade, or parent + children cascade | roles, uneven delays, one entrance per container |

What can't be judged from code (does the cascade read as a wave, does the crossfade merge into one object), name in the report and suggest checking: play it 2–5× slower in DevTools (Animations panel), step frame by frame, look on a phone and again the next day.
