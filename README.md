# Skills

Here are some skills I use.

## Install

```sh
npx skills add CommiAI/skills --skill <skill-name>
```

## dstack (Claude Code plugin)

`dstack/` is a copy of [factory-dexhorthy/dstack](https://github.com/factory-dexhorthy/dstack), set up as a Claude Code plugin instead of a Droid plugin.

Install in Claude Code:

```
/plugin marketplace add CommiAI/skills
/plugin install dstack@commiai
```

### Pull upstream updates

```sh
git subtree pull --prefix=dstack https://github.com/factory-dexhorthy/dstack.git main --squash
```

My own edits under `dstack/` are kept. Git asks me to resolve a conflict only where upstream changed the same lines.

After changing anything under `dstack/`, bump `version` in `dstack/plugins/dstack/.claude-plugin/plugin.json`, push, then run `/plugin marketplace update commiai` in Claude Code.
