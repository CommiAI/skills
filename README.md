# Skills

Skills I use, packaged as Claude Code plugins.

## Install

Plugins install per machine, not per account. On each machine, run once in Claude Code:

```
/plugin marketplace add CommiAI/skills
/plugin install cstack@commiai
```

Then turn on auto-update for the `commiai` marketplace in `/plugin`, or run `/plugin marketplace update commiai` to get the latest.

To set up a machine from a synced `~/.claude/settings.json` instead, add:

```json
{
  "extraKnownMarketplaces": {
    "commiai": { "source": { "source": "github", "repo": "CommiAI/skills" } }
  },
  "enabledPlugins": { "cstack@commiai": true }
}
```

## Plugins

| Plugin | Install | Source |
| --- | --- | --- |
| [cstack](plugins/cstack) | `/plugin install cstack@commiai` | Copied from [factory-dexhorthy/dstack](https://github.com/factory-dexhorthy/dstack) at `ff6f0e1`, then edited: Droid content and `dexmode` removed. Not linked to upstream. |

After changing a plugin, bump `version` in its `.claude-plugin/plugin.json`, push, then run `/plugin marketplace update commiai` in Claude Code.
