# atelier-skill

**Atelier** is a skill for Claude (and other AI assistants) that turns a brief and a few references into an interface that looks designer-made (a landing page, website, web app, admin panel, dashboard or mobile screen) on the first try. No Figma needed: a written design spec takes the place of the mockup, and the code is production-ready from the start. Have a Figma mockup? Atelier builds from it too, including the screens and widths it doesn't show.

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
    visual.md              type, color, surfaces, imagery, SVG to edit in Figma, product UI in HTML, art direction
    copy.md                copy that doesn't read as AI-written, notes for Russian-language pages
    motion.md              animation: when to move, curves and durations, choreography, recipes
    build.md               tokens, honest placeholders and forms, no layout shift, states, UI kit
    ux.md                  orders by step: frame the task, plan and cut, make it obvious, status and honesty, the usability walk
    checklist.md           the hard floor and the pre-ship check
    init.md                the init interview and the project rules it writes
    handoff.md             building from a mockup: three modes, one example → a rule, gaps and errors, desktop → phone
```

`SKILL.md` drives the process; Claude reads each reference only when its step comes, so the whole skill is never in context at once.

## Start a project: `/atelier init`

AI agents forget what you want: they skim a skill, then build what they would build anyway. Init fixes that once per project. Atelier itself runs nothing; it teaches the agent to interview you and to write rules it then follows.

1. **Start it.** It starts by itself: ask for a page or screen in a project without rules, and the interview comes first, instead of separate questions along the way. To redo it later, in Claude Code type `/atelier init`. In claude.ai or another agent write "atelier init" (or "set up the project for Atelier"). Works on a new project or midway; on an existing one the agent first reads the code and any `DESIGN.md` and asks only what it can't see.
2. **Answer up to six questions**, as buttons where the app has them, otherwise numbered from 1 with options A, B, C listed below each: the reference site (the main one), the character when there is no reference, fonts (Google Fonts with Cyrillic and italic), colors, how much motion, and whether the page is built all at once or by parts (beta), one part at a time that you name, with each new component added to the UI kit. What you build, for whom and the main action come from your brief. When init starts by itself, every answer arrives prefilled and one "ok" starts the work.
3. **The agent writes the rules**: a **Project rules** block at the top of `DESIGN.md`, plus the full design spec.
4. **Every session reads them.** In Claude Code the agent adds `@DESIGN.md` to `CLAUDE.md`, which Claude Code loads into every session; an `AGENTS.md` gets a pointer for Codex, Cursor and others. In claude.ai without files you get the block as text to paste into your Project instructions.

From then on the agent reads the rules before any UI task and checks its work against them before saying "done". On each new page its decision card fills settled lines "from DESIGN.md" instead of asking again; with *strict* chosen, it waits for your yes before writing code. To change a rule, just say so: it goes into `DESIGN.md` first. Run init again to revise the answers.

## Working from a mockup

Give a Figma file, frames or screenshots of a design and Atelier switches roles: it stops proposing a style and reproduces yours exactly. It first decides how much is drawn. A **full** mockup is rebuilt to the pixel; a **partial** one (the usual case: one desktop width, a few states, one example of an adaptation or animation) is extended in its own language. Every single example becomes a written rule in `DESIGN.md` ("cards: 3 columns → a rail under 900 px, gap 24 → 16") that is then applied everywhere and checked. Before building it lists what the mockup lacks or gets wrong (missing states and screens, text running out of its frame, detached instances, near-miss values), fixes the small things by the mockup's own logic, asks one question about the big ones, and reports *Fixed*, *Filled in* and *Questions*. A desktop-only design gets a phone version by a set procedure, checked at 375, 768 and 1440. Init asks nothing the mockup already answers.

## Your reference is the style

Give one reference site and the result follows it at about 85 %: the layout of each screen, scale, density, surfaces, illustration and motion, with your content, logo and data. The agent screenshots it, maps every block of your page to a block of the reference, copies its hero structure, and compares screenshots side by side before saying "done". By default your brief sets content, not layout; init asks once whether the brief's layout should stay, with the reference giving only the style. 2–3 block sources fill blocks the reference lacks; competitors are read for content only.

## Built-in taste (the basics)

Without a reference, a short built-in taste fills the gaps: a light sheet, dark ink, calm type on a strict grid, the product itself as the picture, one meaningful accent, quiet motion. It is the default for whatever nobody set: a reference wins wherever it speaks, and a default bends when the page's idea needs it. Details in `atelier/references/taste.md`.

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

## Versions

Stable points are tagged and published on the [Releases](https://github.com/oleksnd/atelier-skill/releases) page, each with ready `atelier.zip` / `atelier.skill` archives for claude.ai. Each version is named after an artist's pigment, in alphabetical order: **1.0 Alizarin** (`v1.0.0`) is the first, the version whose first-run pages already stand on a solid visual base; the next ones take B, C, D. `main` may be ahead of the latest release.

## Principles

- The skill is plain Markdown instructions only.
- Each rule has one home file; others repeat it in one line at most and link there.

## Acknowledgements

Atelier was inspired by the work of other authors. See [CREDITS.md](CREDITS.md) for the list and licenses.
