# Skills

Here are some skills I use.

## Install

```sh
npx skills add CommiAI/skills --skill <skill-name>
```

## cstack (Claude Code plugin)

`cstack/` is my copy of [factory-dexhorthy/dstack](https://github.com/factory-dexhorthy/dstack), set up as a Claude Code plugin instead of a Droid plugin. The inner `plugins/dstack` folder keeps upstream's name so updates merge cleanly.

Install in Claude Code:

```
/plugin marketplace add CommiAI/skills
/plugin install cstack@commiai
```

### Pull upstream updates

```sh
git subtree pull --prefix=cstack https://github.com/factory-dexhorthy/dstack.git main --squash
```

My own edits under `cstack/` are kept. Git asks me to resolve a conflict only where upstream changed the same lines.

After changing anything under `cstack/`, bump `version` in `cstack/plugins/dstack/.claude-plugin/plugin.json`, push, then run `/plugin marketplace update commiai` in Claude Code.
