---
name: lazy-commit-audit-scopes
description: Alias for `/lazy-commit --audit-scopes` — list the folders and files that `.agents/rules/git/commit-config.md` gives no commit scope, as a table with a recommended scope for each, then offer to add them to the config. Never stages or commits. Use only when the user runs /lazy-commit-audit-scopes.
disable-model-invocation: true
metadata:
  version: "1.4.2"
---

Call the Skill tool with the skill `lazy-commit` and the args `--audit-scopes $ARGUMENTS`, and follow the skill it loads exactly, as if the user had typed `/lazy-commit --audit-scopes $ARGUMENTS`. Never stage or commit while running this alias, and change no file except the config's **Scopes** section after the user answers `Yes`.

Output nothing of your own before, between or after its steps; the user sees only what that skill tells you to output.

If the Skill tool can't find `lazy-commit`, stop and say it must be installed in `~/.claude/skills/lazy-commit/`; never run the audit some other way, since its rules live in that skill.
