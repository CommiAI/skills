# Skills

Skills I use, packaged as Claude Code plugins.

## Install

In Claude Code:

```
/plugin marketplace add CommiAI/skills
/plugin install cstack@commiai
```

## Plugins

| Plugin | Install | Source |
| --- | --- | --- |
| [cstack](plugins/cstack) | `/plugin install cstack@commiai` | Copied from [factory-dexhorthy/dstack](https://github.com/factory-dexhorthy/dstack) at `ff6f0e1`, then edited: Droid content and `dexmode` removed, `merge-risk` added from [warpdotdev/common-skills](https://github.com/warpdotdev/common-skills). Not linked to upstream. |

After changing a plugin, bump `version` in its `.claude-plugin/plugin.json`, push, then run `/plugin marketplace update commiai` in Claude Code.
