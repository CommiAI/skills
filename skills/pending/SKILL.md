---
name: pending
description: Run a task through my workflow stack. RPI is the backbone, with reframe before research and grill-me at each decision. Points to the upstream skills instead of copying them.
disable-model-invocation: true
---

This skill holds the **workflow** only: which upstream skills to run, in what order, and where they meet. The principles live upstream, and upstream is the single source of truth. Read it fresh every run, so their updates reach you with no edit here.

## The stack

| Skill | Role in the workflow | Upstream |
|-------|----------------------|----------|
| `rpi` | Backbone: research, design, outline, implement | https://raw.githubusercontent.com/factory-dexhorthy/slopfiles/main/plugins/rpi/skills/rpi/SKILL.md |
| `reframe` | Names the problem before research starts | https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/reframe/SKILL.md |
| `grill-me` | Stress-tests each decision with the user | https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/grilling/SKILL.md |

`grill-me` is a one-line wrapper around `grilling`, so its upstream link points at `grilling`.

## Reaching a stack skill

1. If the harness has the skill installed, invoke it by name. Some harnesses prefix the plugin name, such as `/pstack:reframe`.
2. Otherwise fetch its upstream `SKILL.md` and follow it as if it were invoked. Fetch the files it points to from the same upstream folder, when it points to them.

Done when you are following the upstream text you just read, not your memory of it.

## Workflow

1. **Reframe** when the task description is fuzzy, and the user can't yet name what they are building. Done when the user accepts the rewritten description. When the description already names its problem precisely, go straight to step 2.
2. **Research** with `rpi`: research questions, then research, using the reframed description as the task. Done by `rpi`'s own criteria.
3. **Grill** at every `rpi` decision point: the design discussion, the PRD or TDD, and the outline. Done when the grilling frontier is empty and the user confirms shared understanding. Then write the settled answers into that phase's `rpi` document.
4. **Outline and implement** with `rpi`. Done by `rpi`'s own criteria.

When the upstream skills overlap, each one owns its own part:
- `rpi` owns the phase order, the documents and where they are saved.
- `grilling` owns how questions are asked. It asks in numbered rounds in plain chat, which fits `rpi`'s rule against question dialogs.
- `reframe` owns the vocabulary. Use its terms in every later `rpi` document.

## Setup lives elsewhere

This skill carries no setup: no models, issue trackers, harness config, or team or repo conventions. Follow whatever setup the repo (`AGENTS.md`, `CLAUDE.md`) and the user's own config already provide. When an upstream step needs setup that isn't there, tell the user in one line what is missing, and carry on with the rest.
