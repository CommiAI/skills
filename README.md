# Skills

Here are some skills I use.

## Install

```sh
npx skills add CommiAI/skills --skill <skill-name>
```

## cstack (Claude Code plugin)

`cstack/` is my copy of [factory-dexhorthy/dstack](https://github.com/factory-dexhorthy/dstack), set up as a Claude Code plugin instead of a Droid plugin.

Install in Claude Code:

```
/plugin marketplace add CommiAI/skills
/plugin install cstack@commiai
```

### Upstream updates

`cstack/` is a renamed and trimmed copy, so upstream changes are not merged automatically. To see what changed upstream:

```sh
git fetch https://github.com/factory-dexhorthy/dstack.git main
git diff <last-synced-commit> FETCH_HEAD -- plugins/dstack
```

Then copy over the parts I want. Last synced commit: `ff6f0e1`.

After changing anything under `cstack/`, bump `version` in `cstack/plugins/cstack/.claude-plugin/plugin.json`, push, then run `/plugin marketplace update commiai` in Claude Code.
