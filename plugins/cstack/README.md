# cstack

Claude Code skills for researching, designing, and shipping changes. Adapted from [factory-dexhorthy/dstack](https://github.com/factory-dexhorthy/dstack) (MIT).

| Skill | What it does |
| --- | --- |
| `/rpi` | Research a change, work through its design (PRD, TDD, or design discussion), and ship it in slices. Forked from the `rpi` skill in [humanlayer/skills](https://github.com/humanlayer/skills) (MIT). |
| `/prose` | Writing rules for short, plain prose with precise names, following Orwell's six rules. |
| `/showme` | Explain the current topic visually: diagrams, code-shape sketches, Mermaid, and HTML mockups. |
| `/merge-risk` | Rate the risk of merging a PR (low / medium / high) across alignment, impact, verification, rollback cost, and error detection. Copied from [warpdotdev/common-skills](https://github.com/warpdotdev/common-skills/blob/main/.agents/skills/merge-risk/SKILL.md) at `9b5c638` (MIT, license in the skill folder). `/rpi` uses it for its risk check. |
| `/eval-showme` | Tell the story of an eval run visually. |

```
/plugin marketplace add CommiAI/skills
/plugin install cstack@commiai
```
