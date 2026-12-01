---
name: lazy-commit-normalize-scope
description: Alias for `/lazy-commit --normalize-scope` — list the scopes that `.agents/rules/git/commit-config.md` and recent commits name inconsistently, with the normalized scope for each, then offer to fix the config's Scopes section and retire the old names. Never stages, commits or rewrites past commits. Use only when the user runs /lazy-commit-normalize-scope.
disable-model-invocation: true
metadata:
  version: "1.5.0"
---

Call the Skill tool with the skill `lazy-commit` and the args `--normalize-scope $ARGUMENTS`, and follow the skill it loads exactly, as if the user had typed `/lazy-commit --normalize-scope $ARGUMENTS`. Never stage or commit while running this alias, and change no file except the config's **Scopes** section after the user answers `Yes`.

Output nothing of your own before, between or after its steps; the user sees only what that skill tells you to output.

If the Skill tool can't find `lazy-commit`, stop and say it must be installed in `~/.claude/skills/lazy-commit/`; never run the normalization some other way, since its rules live in that skill.
