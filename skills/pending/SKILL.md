---
name: pending
description: Run a task through my workflow across three upstream stacks (slopfiles, mattpocock/skills, pstack), with RPI as the backbone. Points to the stacks instead of copying them.
disable-model-invocation: true
---

This skill holds the **workflow** only: which stacks to use and how they fit together. Each stack is a whole collection of skills, agents and principles kept by its author, and upstream is the single source of truth. Read it fresh every run, so their updates reach you with no edit here.

## The stacks

| Stack | What it is | Upstream README |
|-------|------------|-----------------|
| slopfiles (Dex Horthy) | The `rpi` workflow plugin (research, design, outline, implement) and its subagents, plus the `slopfiles` plugin | https://raw.githubusercontent.com/factory-dexhorthy/slopfiles/main/README.md |
| mattpocock/skills | Engineering and productivity skills: grilling, specs, tickets, TDD, domain modeling, and more | https://raw.githubusercontent.com/mattpocock/skills/main/README.md |
| pstack (poteto) | Skills, principles, playbooks and subagents for rigorous engineering, routed by `poteto-mode` | https://raw.githubusercontent.com/cursor/plugins/main/pstack/README.md |

## Reaching a stack

1. Read each stack's upstream README to learn what it offers today.
2. To use a skill from a stack, invoke it by name if the harness has it installed. Some harnesses prefix the plugin name, such as `/pstack:reframe`. Otherwise fetch its `SKILL.md` from the stack's repo, follow it as if it were invoked, and fetch the files it points to when it points to them.

Done when your choice of skills comes from the upstream text you just read, not your memory of it.

## Workflow

**RPI is the backbone.** `rpi` from slopfiles owns the phase order, the documents and where they are saved. The other two stacks plug into its phases.

At each phase, pick the skills from any stack whose upstream description fits the work in front of you. Say in one line which skill you are using and why, so the user can redirect. Some pairings the user already relies on:

- `reframe` (pstack) before research, when the user can't yet name what they are building. Its terms carry into every later `rpi` document.
- `grill-me` (mattpocock) at each `rpi` decision point: the design discussion, the PRD or TDD, and the outline. It asks in numbered rounds in plain chat, which fits `rpi`'s rule against question dialogs. Write the settled answers into that phase's `rpi` document.

The stacks have their own routers: `poteto-mode` in pstack and `ask-matt` in mattpocock. Use them to pick skills within the current `rpi` phase, and keep `rpi`'s phase order.

## Setup lives elsewhere

This skill carries no setup: no models, issue trackers, harness config, or team or repo conventions. Follow whatever setup the repo (`AGENTS.md`, `CLAUDE.md`) and the user's own config already provide. Each stack's setup skill, such as `setup-pstack` or `setup-matt-pocock-skills`, runs only when the user asks for it. When an upstream step needs setup that isn't there, tell the user in one line what is missing, and carry on with the rest.
