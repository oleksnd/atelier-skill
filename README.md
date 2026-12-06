# atelier-skill

**Atelier** is a skill for Claude (and other AI assistants) that turns a brief and a few references into an interface that looks designer-made (a landing page, website, web app, admin panel, dashboard or mobile screen) on the first try. No Figma needed: a written design spec takes the place of the mockup, and the code is production-ready from the start.

## Contents

```
.claude-plugin/
  marketplace.json         marketplace listing, so Claude Code can install the plugin from this repo
  plugin.json              plugin manifest
atelier/
  SKILL.md                 the process: rules, steps, edit modes, report
  references/
    taste.md               the author's taste, always on: the design code and its ranges
    layout.md              page anatomy, grid and sizes, hero layouts, section compositions
    visual.md              type, color, surfaces, imagery, product UI in HTML, art direction
    copy.md                copy that doesn't read as AI-written, notes for Russian-language pages
    motion.md              animation: when to move, curves and durations, choreography, recipes
    build.md               tokens, honest placeholders and forms, no layout shift, states, UI kit
    ux.md                  orders by step: frame the task, plan and cut, make it obvious, status and honesty, the usability walk
    checklist.md           the hard floor and the pre-ship check
    init.md                the init interview and the project rules it writes
```

`SKILL.md` stays short and drives the process; Claude reads the references only when a step needs them, so the skill stays light on context.

## Start a project: `/atelier init`

AI agents forget what you want: they skim a skill, then build what they would build anyway. Init fixes that once per project. Atelier itself runs nothing; it teaches the agent to interview you and to write rules it then follows.

1. **Start it.** It starts by itself: ask for a page or screen in a project without rules, and the interview comes first, instead of separate questions along the way. To redo it later, in Claude Code type `/atelier init`. In claude.ai or another agent write "atelier init" (or "set up the project for Atelier"). Works on a new project or midway; on an existing one the agent first reads the code and any `DESIGN.md` and asks only what it can't see.
2. **Answer up to ten questions in one go**, numbered from 1, nothing you already said asked again, each on its own line with its options listed A, B, C below it (or as buttons where the app has them) and, where it makes sense, a recommended pick you can accept with "ok": what you're building and its main job (for example, a selling page where clarity beats effect), the reader, available material; direction, fonts, colors, how much motion, each with finer levers for a designer (density, heading scale, how much color, the feel of motion) and a short example per option; how strict the agent should be, one reference site plus optional block sources and competitors, and what must never appear. When it starts by itself, every answer arrives prefilled and one "ok" starts the work. Claude Code shows them as clickable choices; elsewhere you answer like `1A 2C 3 own answer`.
3. **The agent writes the rules**: a **Project rules** block at the top of `DESIGN.md`, plus the full design spec.
4. **Every session reads them.** In Claude Code the agent adds `@DESIGN.md` to `CLAUDE.md`, which Claude Code loads into every session; an `AGENTS.md` gets a pointer for Codex, Cursor and others. In claude.ai without files you get the block as text to paste into your Project instructions.

From then on the agent reads the rules before any UI task and checks its work against them before saying "done". On each new page its decision card fills settled lines "from DESIGN.md" instead of asking again; with *strict* chosen, it waits for your yes before writing code. To change a rule, just say so: it goes into `DESIGN.md` first. Run init again to revise the answers.

## Built-in taste (always on)

Atelier carries its author's taste, distilled from measuring sites the author considers references (Vercel, ElevenLabs, Beside, Cursor, Kite, Voiceflow, Notion) and from counter-examples where the same moves turn into noise. The code in one line: a white sheet, black ink, the live product in the middle, one brave idea, and nothing else. In the line of Dieter Rams, Jony Ive, Teenage Engineering and Japanese minimalism: one light background, hierarchy by ink brightness, a calm neo-grotesque at light weights, emptiness as material, one meaningful accent, the product itself as the image, quiet motion, only a dark and a light button, an ending without a banner. Bold color is allowed with discipline (light planes, one hue per block, no clowning); a warm mode covers briefs that ask for coziness.

Taste is style; **art direction** is ideas, and both are always on. The brief is read for content, not design: its layout guesses rank below your reference site, and every section is pushed past the first form any model would draw (three concepts, the clearest interesting one wins). One reference site is followed closely, 2–3 block sources fill blocks it lacks, competitors are read for content only. Taste never overrides you: your words, your reference and `DESIGN.md` come first. The rules are ratios and ranges, not one site's numbers, in `atelier/references/taste.md`, with a taste test the agent runs before saying "done".

## Critical thinking (on by default)

Atelier makes the agent the UX expert in the room. Before building what you ask, it asks "why this?" against its UX rules: a select with three options instead of radios, three buttons for one goal, a table where people browse pictures, text nobody needs, a control far from what it controls, something that looks clickable and isn't, a request that serves the company against the visitor. This is checking, not doubting: a request that holds up is built without a word. Only when it breaks a UX principle or is clearly worse does the agent speak, in one line that names the principle and the alternative it recommends ("You asked X → Y: principle, because Z"), on its decision card, at most three such lines, never about taste and never a bare "I disagree". Then it follows your strictness: *strict* waits for your yes, *balanced* builds the better option and keeps yours one word away ("as asked"), *free* builds it and reports. Insist once and it builds what you asked and never raises it again.

`/atelier init` writes it into the project rules as on. Turn it off with `/atelier critical off` or «отключи критическое мышление»: the agent then builds as asked (the hard floor of honesty and accessibility still holds). `/atelier critical on` brings it back.

## Installation

### Claude Code plugin (recommended)

This repository is a Claude Code plugin marketplace. In Claude Code, run:

```
/plugin marketplace add oleksnd/atelier-skill
/plugin install atelier@atelier-skill
```

On Claude Code 2.1.275 or later, one line does both:

```
/plugin install atelier --marketplace oleksnd/atelier-skill
```

To get new versions later, run `/plugin marketplace update atelier-skill`. The plugin contains only the Markdown skill: no scripts, hooks, commands or MCP servers.

### Other ways

- **Claude Code without the plugin:** copy the `atelier` folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).
- **claude.ai / Claude app:** zip the `atelier` folder and upload it in Settings, under Skills.
- **Other AI assistants:** paste `SKILL.md` into the system instructions and attach the files you need from `references/`.

## Principles

- The skill is plain Markdown instructions only.
- Each rule lives in one file; the others link to it.

## Acknowledgements

Atelier was inspired by the work of other authors. See [CREDITS.md](CREDITS.md) for the list and licenses.
