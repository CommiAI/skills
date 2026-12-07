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

### Pull upstream updates

```sh
git subtree pull --prefix=cstack https://github.com/factory-dexhorthy/dstack.git main --squash
```

Upstream edits land in the renamed files under `cstack/plugins/cstack/`, and my own edits are kept. Files that are new upstream land in `cstack/plugins/dstack/`: move them into `cstack/plugins/cstack/` (or delete them), then commit.

After changing anything under `cstack/`, bump `version` in `cstack/plugins/cstack/.claude-plugin/plugin.json`, push, then run `/plugin marketplace update commiai` in Claude Code.
