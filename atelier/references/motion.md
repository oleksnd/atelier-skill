# Motion: when, how and how much

For step 4. Motion follows SKILL.md, rule 9 and the project's motion level; the page stays complete and readable with motion reduced or off. Decide yourself, say why in one line, write the code; no menu of options.

## 1. The living page and its limits

**The first version, by surface and motion level** (SKILL.md, rule 9):

1. **Every interactive element responds** (buttons, links, nav items, clickable cards, tabs, toggles, fields, sliders, accordions, store badges):
   - **hover**, mouse only (`@media (hover: hover) and (pointer: fine)`): a visible change of color, background, underline, border or a small lift, 150–250 ms;
   - **`:focus-visible`**: a 2 px accent outline, 2 px offset, instant, never removed;
   - **`:active`**: `scale(0.97)` (0.95–0.98) or a darker fill, 100–160 ms, so a press is felt on touch;
   - disabled, loading, error, success where they apply (`build.md`, § 5).
2. **Illustrations move** on selling surfaces at *Calm* and above; at *Still* and on working surfaces they stay still. A requested one gets motion from the object's physics (turning, rolling, rising) and the lead motion on its screen. The lead visual of a screen (a mockup, diagram or hero visual) gets one short loop showing one thing (a row arriving, a value rolling, a cursor pressing, a chart drawing); other graphics a reveal on entry, a hover reaction or nothing. The motion has a cause, never random wobble. Photos stay still. **Never add a visual just to animate it**: with no illustrations, states and the entrance are enough.
3. **The first screen has an entrance** on selling surfaces at *Calm* and above: headline, line and actions in a short uneven cascade (§ 7); the hero visual starts its loop.
4. **Sections answer the scroll** on selling surfaces at *Lively* and above: large visuals reveal once on entry. At any level, switchers, rails and pinned panels animate their state changes.

**Limits:**
- One lead motion per screen; the rest smaller or still. Not the same float-in on every block.
- Text being read never moves once arrived: no parallax on text, no custom cursors, no autoplaying carousels unless asked (then Auto-rotation, § 5).
- Loops take 2 s or more per cycle and pause off screen (`IntersectionObserver` → `animation-play-state: paused`).
- **Pause by scene, not by animation.** A large scene (hero, background, full screen, a demo or loop worth watching or stopping) running over 5 s gets one quiet pause control in its own corner: an icon button labeled "Pause animation" / "Play animation", 44 px target, its state visible. Small decorative loops get none: they stop by themselves after 2–3 cycles, on their rest pose. Several small loops close together are one scene: one shared control, or all stop by themselves; never a button each. Where the project requires strict WCAG 2.2.2 (anything moving past 5 s pausable), one page-level "Pause animations" toggle covers the decoration. Under reduced motion all of them stay still.
- **Ambient loops** (float, sway, breathing, a slow turn) are quiet and seamless:
  - small: float 4–8 px, sway 1–3°, scale up to 1.03; 3–8 s per cycle; decorative ones finite (`animation-iteration-count`), ending on the rest pose;
  - the last keyframe equals the first (`0%, 100%`) or the loop runs `alternate`; `ease-in-out` for anything that turns back, so it slows at the ends; `linear` only for constant rotation and marquees (content duplicated, shifted exactly `-50%`). No spring or bounce in a loop: nothing pushed it;
  - sway pivots at the physical hinge (`transform-origin: top center` for something hanging, `bottom center` for something growing);
  - several loopers never move in step: durations that aren't multiples (5.2 s, 6.8 s) and different delays; a finite loop takes a positive delay (it waits at rest), an endless one a negative delay, which starts it mid-cycle without a jump;
  - the loop starts after the entrance, from its final pose, on a separate wrapper so the two `transform`s don't overwrite each other.
- **Attention loops** (a hand that taps, an icon that nudges toward an action): first run after ~2.5 s, then every ~6 s, three runs at most; stop while the person interacts, resume only after the reset has finished.
- Everything stays clickable while animating.

**Frequency decides beyond the minimum:** hundreds of times a day (shortcuts, command palette) → no animation, keyboard actions never animate; tens (hover, list navigation) → 150–250 ms, one property; occasional (modal, drawer, toast) → the § 4 table; rare (hero, onboarding, success) → up to 800 ms, the only place for multi-step sequences. Name the purpose in one word (feedback, space, state, smoothness, explanation, delight); no purpose, no animation. Data people read or work with doesn't move for style.

## 2. Tool: the simplest that works

| Need | Tool |
| --- | --- |
| Hover, press, color, class toggle | CSS transition |
| Entrance on mount, no JS state | CSS `@starting-style` |
| Predetermined motion smooth during load | CSS animation on `transform` / `opacity` |
| Programmatic control | Web Animations API (`element.animate()`) |
| Springs, layout and exit animations, gestures | Motion, only if the project has it or the user agreed |

Animate only `transform` and `opacity`. If a library's shorthand (`x`, `y`, `scale`) drops frames under load, animate a full `transform` string instead and check in the browser's performance panel.

No library for a fade. A drawer, dropdown or toast is an accessible component from the project's stack, not a bare `<div>`.

## 3. Properties

- **Only `transform`, `opacity`**, plus `clip-path` and a light `filter`. Never animate `width`, `height`, `margin`, `padding`, `top`, `left` (`height` only for an accordion). **Never `transition: all`.**
- **Never from `scale(0)`**: start at `scale(0.95)` (0.9–0.97) with `opacity: 0`.
- **Popovers and menus grow from their trigger** (`transform-origin`); a modal stays centered.
- `translate()` percentages are relative to the element itself.
- **SVG parts**: animate a `<g>` wrapper with `transform-box: fill-box; transform-origin: center`, or rotation and scale pivot off the canvas corner (Safari worst).
- Set `transform` on the element; don't drive children through a parent CSS variable every frame.
- **Scroll-linked**: `animation-timeline: view()` / `scroll()` inside `@supports`, final state without support. Never move things from a `scroll` handler.
- `will-change` only during the animation. Blur at most 8 px, once, on a small element; never animate `blur` or `backdrop-filter` on large surfaces or loops.

## 4. Curve and duration

Entering or leaving: ease-out. Moving or morphing on screen: ease-in-out. Hover and color: ease. Constant motion: linear. **Never `ease-in` in UI.** Use strong curves (or the project's own tokens):

```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);      /* entrances, feedback */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);  /* movement on screen */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);   /* iOS-like drawer */
```

| Element | Duration |
| --- | --- |
| Press feedback | 100–160 ms |
| Tooltip, small popover | 125–200 ms |
| Dropdown, select | 150–250 ms |
| Modal, drawer | 200–500 ms |
| Hero entrance, explanatory animation | 400–800 ms |

Other UI stays under 300 ms. Exit is 60–75 % of entry. Slow where the person decides (hold to confirm), fast where the system answers. A spring only for momentum drags, interruptible gestures and cursor-following (`{ type: "spring", duration: 0.5, bounce: 0.2 }`, bounce 0.1–0.3 or none): it keeps its velocity when interrupted, where keyframes restart from zero.

## 5. Feedback and details

- One hover signal per element, on the container; images don't zoom.
- **Popovers, menus, tooltips** enter from `scale(0.95–0.97)` plus `opacity: 0`, with `transform-origin` from the kit (Base UI `var(--transform-origin)`, Radix `var(--radix-popover-content-transform-origin)`) or the trigger's side. Tooltips wait 500–800 ms on hover, 0 on focus; once one is open, neighbors open instantly without animation.
- **Mount without JS state**: `@starting-style { opacity: 0; transform: translateY(8px); }` inside the rule replaces the `useEffect` → `mounted` flag.
- **Toasts** enter and leave from the same edge (`translateY(100%)`); their timers pause on hover and while the tab is hidden (`visibilitychange`); a pseudo-element fills the gaps in a stack so hover isn't lost between toasts.
- **clip-path patterns**: tabs whose active color slides (a duplicate list styled active, clipped to the active tab, the clip animated); hold to confirm (an overlay from `inset(0 100% 0 0)` to `inset(0)` over 2 s linear on `:active`, back in 200 ms ease-out); a before/after slider (the top image clipped at the drag position).
- **Drag**: the element follows the pointer 1:1 with no transition, captures the pointer (`setPointerCapture`) and ignores extra touches once started; release dismisses on distance or on speed (over ~0.11 px/ms, a flick is enough) and animates on from the current position; past an edge it slows with friction instead of hitting a wall.
- **Interruptible**: anything that can turn back (open and close, toggles, tabs, toasts) changes direction from where it is now. Use a CSS transition between two states, entering through `@starting-style` or the kit's own hooks (Base UI `data-starting-style` / `data-ending-style`), or Motion's `animate`, which continues from the current value; `@keyframes` restart from their first frame, so they're only for what never reverses (spinners, marquees, a one-time entrance). State changes on the click, never when the animation ends: no `isAnimating` guard, disabled trigger or queued click, and the last click wins. A closing overlay takes `pointer-events: none` at once; every change cancels pending timers and `animationend` handlers, and unmounting checks the current state. Never remount to replay (a changing `key`); new content doesn't wait for the old to leave (`AnimatePresence` not in `mode="wait"`).
- **Auto-rotation** (tabs or slides that switch by themselves, only when asked): each panel stays long enough to read (5–7 s, longer for more text), and the active tab shows a progress line filling linearly (`scaleX`), so a switch never surprises. Hover pauses it and leaving resumes from where it stopped; it also pauses while the page is hidden (`visibilitychange`) or the block is off screen. Keyboard focus entering it stops it until the play button; picking a tab or swiping stops it for good, the person took control. One pause / play button beside the tabs, first in their tab order. A switch never moves focus; the panel region is `aria-live="off"` while rotating, `polite` when stopped. Under reduced motion it starts paused.
- Exit the way you entered. A crossfade that won't settle gets `filter: blur(2px)` during the swap.
- Animation is never the only signal of a state: text and color change too.

## 6. Group choreography

Mostly: cut extra motion, run the rest in parallel, sequence only where order means something.

1. **Roles**: the *lead* starts first and moves most; *support* follows shorter and smaller; *decoration* only fades; *static* stays. Two leads mean a hierarchy problem.
2. **One entrance per container**: a sliding panel brings its content; never parent plus cascading children.
3. **Uneven cascade**, gaps shrinking (0, 120, 200 ms). Product UI 30–80 ms steps, ~300 ms total; a landing hero 100–150 ms steps on 0.5–0.6 s entrances. Headline and first paragraph start together; in long lists only the first few cascade.
4. **No cascade** on frequent UI (menus, tabs, list rows).
5. A leaving element frees its space at once; swapping views is a crossfade. Exits are simultaneous, shorter, no reverse cascade. Re-triggering interrupts instead of stacking.
6. **Direction follows the action**: Next / forward enters from the right and leaves left, Back the reverse; a leaving view keeps the direction it was sent with.

Write the timeline before code:

| Element | Role | Start | Duration | Motion |
| --- | --- | --- | --- | --- |
| Headline | Lead | 0 ms | 600 ms | fade + 12 px rise |
| Sub-line | Support | 0 ms | 500 ms | fade + 8 px rise |
| Buttons | Support | 140 ms | 500 ms | fade + 6 px rise |

## 7. Recipes and reduced motion

Every animation has a `prefers-reduced-motion: reduce` variant meaning "fewer and gentler": no movement, scale or delays, a short fade kept where it explains the change; loops stop on a meaningful frame; a group appears together. Content is visible with JS off (`build.md`, § 3).

**Hero cascade:**

```html
<div class="enter">
  <h1 style="--delay: 0ms">…</h1>
  <p style="--delay: 0ms">…</p>
  <div class="actions" style="--delay: 140ms">…</div>
</div>
```

```css
.enter > * { animation: enter 600ms var(--ease-out) both; animation-delay: var(--delay, 0ms); }
@keyframes enter { from { opacity: 0; transform: translateY(10px); } }
@media (prefers-reduced-motion: reduce) {
  .enter > * { animation-name: fade; animation-duration: 200ms; animation-delay: 0ms; }
  @keyframes fade { from { opacity: 0; } }
}
```

`both` is required, or delayed items flash their final state. The headline must never stay at `opacity: 0` if the animation doesn't run.

**Image reveal on scroll** (marketing surfaces), triggered once by `IntersectionObserver` (set `data-visible`, stop observing):

```css
.js .reveal { clip-path: inset(0 0 100% 0); transition: clip-path 600ms var(--ease-in-out); }
.js .reveal[data-visible] { clip-path: inset(0 0 0 0); }
@media (prefers-reduced-motion: reduce) { .js .reveal { clip-path: none; transition: none; } }
```

**Ambient float and sway:**

```css
.float { animation: float var(--dur, 6s) ease-in-out var(--delay, 0s) var(--loops, 3); }
@keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-6px); } }
.sway { transform-origin: top center; animation: sway 5s ease-in-out -2.5s 3.5 alternate; }
@keyframes sway { from { transform: rotate(-2deg); } to { transform: rotate(2deg); } }
@media (prefers-reduced-motion: reduce) { .float, .sway { animation: none; } }
```

Give each looper its own `--dur` and `--delay`. Sway starts half a cycle in (`-2.5s`) and runs 3.5 cycles, so it begins and ends at the center, its rest pose; set `--loops: infinite` only on a scene with a pause control.

**Button:**

```css
.button { transition: transform 160ms var(--ease-out), background-color 200ms ease; }
.button:active { transform: scale(0.97); }
@media (hover: hover) and (pointer: fine) { .button:hover { background-color: var(--accent-hover); } }
```

What code can't show (does the cascade read as one wave, does a crossfade merge), name in the report: play it 2–5× slower in DevTools, step frames, look on a phone.
