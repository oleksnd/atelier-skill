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
    layout.md              page anatomy, grid and sizes, hero layouts, section compositions
    visual.md              type, color, surfaces, imagery, product UI in HTML, art direction
    copy.md                copy that doesn't read as AI-written, notes for Russian-language pages
    motion.md              animation: when to move, curves and durations, choreography, recipes
    build.md               tokens, honest placeholders and forms, no layout shift, states, UI kit
    checklist.md           the hard floor and the pre-ship check
```

`SKILL.md` stays short and drives the process; Claude reads the references only when a step needs them, so the skill stays light on context.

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
