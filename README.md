# lazy-commit

Claude Code skills that commit every change on the current branch as [Conventional Commits](https://www.conventionalcommits.org/), grouped by scope. You see the proposed commits and approve them before anything is committed. Pass `--force` (or `-f`) to skip the approval step.

## Skills

| Skill | What it does |
|---|---|
| `/lazy-commit` | The main skill. It groups the changes into commits, writes the messages, asks for approval, then commits. |
| `/lazy-commit-force` | Alias for `/lazy-commit --force` (`-f`) |
| `/lazy-commit-no-graphify` | Alias for `/lazy-commit --force --skip-graphify` (`-fg`) |
| `/lazy-commit-guidelines` | Alias for `/lazy-commit --force --qa-guideline --deploy-guideline --skip-graphify` (`-fqdg`) |
| `/lazy-commit-single` | Alias for `/lazy-commit --force --single-commit` (`-fs`) |
| `/lazy-commit-audit-scopes` | Alias for `/lazy-commit --audit-scopes` (`-u`) |
| `/lazy-commit-normalize-scope` | Alias for `/lazy-commit --normalize-scope` (`-ns`) |

The six alias skills run only when you type them. Claude never picks them on its own.

## Installation

Clone this repository, then copy the skill folders from its root into your personal Claude Code skills directory:

```bash
git clone https://github.com/wachirawitc/lazy-commit.git
cd lazy-commit
```

```bash
# macOS / Linux / Git Bash
cp -r lazy-commit lazy-commit-force lazy-commit-no-graphify lazy-commit-guidelines lazy-commit-single lazy-commit-audit-scopes lazy-commit-normalize-scope ~/.claude/skills/
```

```powershell
# PowerShell
Copy-Item -Recurse lazy-commit, lazy-commit-force, lazy-commit-no-graphify, lazy-commit-guidelines, lazy-commit-single, lazy-commit-audit-scopes, lazy-commit-normalize-scope "$env:USERPROFILE\.claude\skills\"
```

The alias skills call `lazy-commit` and need it installed at `~/.claude/skills/lazy-commit/`. The skill needs git 2.25 or later and bash (on Windows, the Git Bash that Claude Code uses).

## First-time use

In a Claude Code session started inside your repository, on a branch other than `main` or `master` (or pass `--allow-default-branch`):

```text
/lazy-commit --auto-setup
/lazy-commit
```

Run the first command once to create the config from your repository, then review the file it writes. Run the second whenever you want to commit, check the proposed commits and answer **Yes**. The steps in detail:

1. **Load the skills.** Start a new Claude Code session after copying the folders, then type `/lazy` and check that `/lazy-commit` and its aliases are listed.
2. **Open a repository on a working branch.** Run Claude Code from inside the repository. The skill refuses to commit on `main` or `master` unless you pass `--allow-default-branch`, so check out a feature or development branch first.
3. **Run `/lazy-commit --auto-setup` (recommended).** It surveys your folders, recent commits, commitlint, release and CI configs, and generated folders, then writes `.agents/rules/git/commit-config.md` with only the sections it found evidence for: scopes, release rules, deployable projects and so on. It lists what it set and why, and it never stages or commits. Read the file and fix anything it got wrong. If a config already exists, it stops without changing it; run `/lazy-commit-audit-scopes` to fill in missing scopes instead. Without a config the skill still works, but it falls back to the defaults in [Project config](#project-config), which may not match your repository's scope names or release rules. Use `/lazy-commit --init` only if you want to fill in a blank template yourself.
4. **Make your first commits.** The skill stages every change in the working tree, untracked files included, so set aside anything you don't want committed first. Run `/lazy-commit`. Check each proposed header and file list, answer **Yes** to commit, or **No** with a reason to get a revised proposal. If you created the config in step 3, it is committed along with your other changes.
5. **Later on.** Once the proposals look right, use `/lazy-commit-force` to skip the approval step. When you add new folders or apps, run `/lazy-commit-audit-scopes` to give them scopes.

## Usage

```
/lazy-commit [--init|-i [path]] [--auto-setup|-a] [--audit-scopes|-u] [--normalize-scope|-ns] [--force|-f] [--single-commit|-s] [--split-by-type|-t] [--skip-graphify|-g] [--body|-b] [--qa-guideline|-q] [--deploy-guideline|-d] [--allow-default-branch|-m] [additional instructions]
```

| Option | Effect |
|---|---|
| `--init`, `-i` | Creates `.agents/rules/git/commit-config.md` from the template and exits without committing. The optional path must be that same path, since it's the only place the skill reads the config |
| `--auto-setup`, `-a` | Creates `.agents/rules/git/commit-config.md` filled in for the current repository (scopes from its history, commitlint and release configs, generated folders, deployable projects) and exits without committing. Never changes an existing config |
| `--audit-scopes`, `-u` | Lists the folders and files that the config's **Scopes** table gives no scope (no row, only a catch-all row, or a forbidden scope) as a table with a recommended scope for each, plus the rows to add to the config. Then asks whether to update the config: on **Yes**, adds the rows to its **Scopes** table right away. Never stages or commits |
| `--normalize-scope`, `-ns` | Lists the scopes the config's **Scopes** table and recent commits name inconsistently (not kebab-case, two names for one area, duplicate, redundant or stale rows, mismatched Release values) with the normalized scope for each. Then asks whether to update the config: on **Yes**, fixes its **Scopes** section and adds retired names to the forbidden scopes, so later commits stop reusing them. Never stages, commits or rewrites past commits |
| `--force`, `-f` | Commits right away without asking. Passing it counts as your approval |
| `--single-commit`, `-s` | Puts all changes into one commit, except paths under **Fixed headers** in the config and `graphify-out/`, which keep their own commits |
| `--split-by-type`, `-t` | Splits each scope's changes into one commit per type, e.g. `feat(api)` for the code and `test(api)` for its tests. Atomic paths stay in one commit. Ignored with `--single-commit` |
| `--skip-graphify`, `-g` | Leaves changes under `graphify-out/` uncommitted |
| `--body`, `-b` | Adds a short body to each commit saying what changed and why, except `chore(graphify)` and commits with a full fixed header |
| `--qa-guideline`, `-q` | Adds a `QA:` list of test checks to the body of each releasing commit |
| `--deploy-guideline`, `-d` | Adds a `Deploy:` list of projects and database scripts to the body of each releasing commit |
| `--allow-default-branch`, `-m` | Allows committing on `main` or `master`, which the skill otherwise refuses |

Short options can be combined, e.g. `/lazy-commit -fs` is `--force --single-commit`. A dash token with any other letter, such as `-fx`, is read as part of the instructions, not as options. `-ns` is the exception: it works only on its own, never combined. Anything else you type is passed to the skill as extra instructions, for example `/lazy-commit put the docs changes in one commit`.

### How it works

1. **Propose.** Stages all changes and stops if any staged path looks like a secret. Groups the changes into commits by scope and writes each header from the paths and line counts, reading a capped content diff only when they aren't enough. Before you see the proposal, the helper script checks that every file is in exactly one commit and that every header fits the length limit.
2. **Ask.** Shows every commit message and file list and asks "Use these commits?". If you answer **No**, give a reason and the skill revises the proposal.
3. **Commit.** Stages and commits each group in order, using the exact message you approved. If the changes differ from what you approved, nothing is committed and you get a new proposal.

The git steps run through `lazy-commit/scripts/lazy-commit.sh` (`stage`, `plan`, `commit`, `init`, `survey`), so the whole commit step is a single tool call.

### Grouping rules

- Changes under an *atomic path*, set in the config, always go into one commit.
- All other changes are grouped by scope. Groups that form one logical change are merged. With `--split-by-type`, each group is then split into one commit per type.
- `graphify-out/` always gets its own last commit, `chore(graphify): refresh knowledge graph`.
- Commit order: atomic commits first, then the rest sorted alphabetically by header, then `graphify-out/`.

### Safety

- Refuses to commit on `main` or `master` (unless `--allow-default-branch`), on a detached HEAD, or while a merge, rebase, cherry-pick or revert is unfinished or a file has unresolved conflicts.
- Blocks secret-looking paths: `.env`, `.env.*` (except `.env.example`), `*.pfx`, `*.p12`, `*.key`, `*.pem`, plus any patterns in the config.
- Never uses `--no-verify`, `--amend`, `push`, `reset --hard`, `checkout -- .` or `clean`.
- Never adds trailers such as `Co-Authored-By` or `Signed-off-by`, and never mentions AI in commit messages. A commit with the config's **AI files** scope may only name the agent or skill files it changes.
- If a hook such as commitlint rejects a commit, the skill doesn't retry silently. It shows the hook output and proposes a fixed message, and asks for approval even when you passed `--force`.

## Project config

Run `/lazy-commit --init` to create `.agents/rules/git/commit-config.md` from [`lazy-commit/templates/commit-config.md`](lazy-commit/templates/commit-config.md). Every section is optional. A section you leave as its HTML comment keeps the default.

Run `/lazy-commit --auto-setup` instead to get the same file already filled in for your repository. The skill surveys the tracked layout, the types and scopes of recent commits, commitlint and release configs, CI files and generated folders, then fills only the sections it has evidence for and lists what it set and why. Review the result before your next commit.

Run `/lazy-commit --audit-scopes` later to find folders and files the **Scopes** table doesn't cover yet, such as a new app. The skill recommends a scope for each one from the scopes recent commits used for that folder, or the default naming, prints the table rows to add, and asks whether to add them to the config for you. Run `/lazy-commit --normalize-scope` to clean up the scopes the table already has, such as `frontend` and `web` both used for `apps/web/`.

| Section | Sets | Default |
|---|---|---|
| Message rules | Rules file: types, which types release, subject rules, header length | `@commitlint/config-conventional` with a 100-character limit; `feat`, `fix`, `perf` and `revert` release |
| Grouping | Atomic paths, and the outside paths that join their commit | None |
| Scopes | Path-to-scope table, release scopes, forbidden scopes | Kebab-case name per area (the top-level folder, or the package or project folder inside it); no scope for root-level files |
| Fixed headers | Paths that always get a fixed header | None |
| Diff exclusions | Generated paths whose content diff is never read | Lockfiles, minified files, `graphify-out` |
| Secrets | Extra secret patterns; whether secrets inside file contents may be committed | Built-in patterns only |
| AI files | Scope whose commits may name agent or skill files | Commits that change only `AGENTS.md`, `CLAUDE.md`, `.claude/**` or `.agents/**` |
| QA | Guidance and an example item for `QA:` bodies | None |
| Deploy | How to find deployable projects, and the item format | Apps containing the changed paths, plus apps that depend on changed shared libraries, with database migration scripts listed first |
| Collapse | Directory unit for collapsing file lists longer than 20 files | Top-level directory; under an atomic path, the project folder directly inside it |

The config can add rules but can't loosen the safety rules or the approval step.

For a filled-in example covering every section, see [`commit-config.sample.md`](commit-config.sample.md). It is written for a monorepo with apps under `apps/`, shared libraries under `libs/` and migrations under `db/migrations/`.

## Example

### Config

A short `.agents/rules/git/commit-config.md` for a repository with two apps and a shared UI library. Sections it leaves out keep their defaults.

```markdown
# Commit Config

## Scopes

| Path | Scope | Release |
|---|---|---|
| `apps/web/**` | `web` | yes |
| `apps/api/**` | `api` | yes |
| `libs/**` | `shared` | no |
| `docs/**` | `docs` | no |
| any other root-level file | none | no |
| any other area | a short lowercase kebab-case name for that area; later commits to the area reuse it | no |

Forbidden scopes:
- `frontend`: too broad. Use `web`.

## Fixed headers

| When all of a commit's paths are under | Header |
|---|---|
| `docs/**` | `docs(docs): <subject>`, with only the subject derived from the diff |

## Deploy

- A path under `apps/<app>/` → that app.
- A path under `libs/<lib>/` → every app that depends on that library.
```

### Changes

The working tree on branch `feature/order-filter`:

```
M  apps/api/src/orders.ts
M  apps/web/src/OrdersPage.tsx
A  apps/web/src/StatusFilter.tsx
M  libs/ui/src/Button.tsx
M  docs/orders.md
M  graphify-out/graph.json
```

### Results by option

The commit messages below are examples: the skill writes the subjects from your paths and diffs.

#### `/lazy-commit`

Groups the changes by scope, merges the `api` and `web` changes because they are one feature, gives `docs/` its fixed header and puts `graphify-out/` last. It asks **Use these commits?** with this proposal in the preview:

```
Proposed commits (4):

1. docs(docs): document the order status filter
   Files (1):
   M  docs/orders.md

2. feat(api,web): add order status filter
   Files (3):
   M  apps/api/src/orders.ts
   M  apps/web/src/OrdersPage.tsx
   A  apps/web/src/StatusFilter.tsx

3. fix(shared): keep the button focus ring visible
   Files (1):
   M  libs/ui/src/Button.tsx

4. chore(graphify): refresh knowledge graph
   Files (1):
   M  graphify-out/graph.json
```

On **Yes**, it prints a `Committing <i>/<n>: <header>` line per commit, then the new commits:

```
e5f6a7b chore(graphify): refresh knowledge graph
d4e5f6a fix(shared): keep the button focus ring visible
c3d4e5f feat(api,web): add order status filter
b2c3d4e docs(docs): document the order status filter
```

On **No**, give a reason (e.g. `split api and web`) and it proposes again.

#### `--force` (`-f`, `/lazy-commit-force`)

The same four commits, made without asking and without the `Committing` lines. The output is only the `git log` above.

#### `--single-commit` (`-s`; `/lazy-commit-single` adds `--force`)

Everything goes into one commit, except the **Fixed headers** paths and `graphify-out/`:

```
Proposed commits (3):

1. feat(api,shared,web): add order status filter
   Files (4):
   M  apps/api/src/orders.ts
   M  apps/web/src/OrdersPage.tsx
   A  apps/web/src/StatusFilter.tsx
   M  libs/ui/src/Button.tsx

2. docs(docs): document the order status filter
   Files (1):
   M  docs/orders.md

3. chore(graphify): refresh knowledge graph
   Files (1):
   M  graphify-out/graph.json
```

#### `--split-by-type` (`-t`)

If the change also touched `apps/api/src/orders.test.ts`, the default proposal puts the test in commit 2 with the code. With `-t`, it gets its own `test` commit:

```
2. feat(api,web): add order status filter
   Files (3):
   M  apps/api/src/orders.ts
   M  apps/web/src/OrdersPage.tsx
   A  apps/web/src/StatusFilter.tsx

3. test(api): cover the order status filter
   Files (1):
   M  apps/api/src/orders.test.ts
```

#### `--body` (`-b`)

Every commit except `chore(graphify)` gets a short body saying what changed and why. With `-q` or `-d`, the `QA:` and `Deploy:` lists follow it.

```
fix(shared): keep the button focus ring visible

The focus ring was hidden by an outline reset in the button styles,
so keyboard users could not see which button had focus.
```

#### `--skip-graphify` (`-g`; `/lazy-commit-no-graphify` adds `--force`)

Commits 1–3 of the default proposal, with this note above it. `graphify-out/graph.json` stays modified and unstaged:

```
graphify-out/ changes are left uncommitted (--skip-graphify).
```

#### `--qa-guideline --deploy-guideline` (`-qd`; `/lazy-commit-guidelines` adds `--force --skip-graphify`)

Commits whose type releases (`feat`, `fix`, `perf`, `revert` by default) get `QA:` and `Deploy:` bodies. `docs(docs)` and `chore(graphify)` get neither list. With `-q` or `-d` alone, only that list is added.

```
feat(api,web): add order status filter

QA:
1) web, Orders page: filter by "Status" and check that only orders with that status are listed
2) api, GET /orders?status=shipped: check that only shipped orders are returned

Deploy:
1) api ("apps/api")
2) web ("apps/web")
```

```
fix(shared): keep the button focus ring visible

QA:
1) web, Orders page: move to the "Apply" button with Tab and check that its focus ring is visible

Deploy:
1) web ("apps/web") — via shared "ui"
```

#### `--init` (`-i`)

Writes the blank template and commits nothing:

```
Created .agents/rules/git/commit-config.md. Fill in the sections you need; a section left as its comment keeps the default.
```

If the config already exists: `.agents/rules/git/commit-config.md already exists; it was left unchanged.`

#### `--auto-setup` (`-a`)

Writes a config like the one above, filling only the sections the repository's history and tooling give evidence for. It commits nothing and lists that evidence:

```
Created .agents/rules/git/commit-config.md for this repository.
Scopes: web, api, shared and docs rows; web and api release (from recent commit scopes and .github/workflows/deploy.yml)
Fixed headers: docs/** uses docs(docs) (from the last 12 commits under docs/)
Deploy: apps/web and apps/api, plus the apps that use libs/** (from .github/workflows/deploy.yml and package.json workspaces)
Left at the default: Message rules, Grouping, Diff exclusions, Secrets, AI files, QA, Collapse.
Review it before the next commit.
```

#### `--audit-scopes` (`-u`, `/lazy-commit-audit-scopes`)

Say the repository also has `infra/` and `tools/scripts/`, which only the `any other area` row covers. The report:

````
| Relative path | Commit scope |
|---|---|
| `infra/**` | `infra` |
| `tools/**` | `tools` |

```markdown
| `infra/**` | `infra` | no |
| `tools/**` | `tools` | no |
```
````

It then asks **Update .agents/rules/git/commit-config.md with these scopes?** On **Yes**, it adds the rows above the `any other ...` rows:

```
Updated .agents/rules/git/commit-config.md: 2 rows added, 0 rows changed.
```

On **No**: `Config left unchanged.`

#### `--normalize-scope` (`-ns`, `/lazy-commit-normalize-scope`)

Say recent commits used `ui` for `libs/ui/`, which the table maps to `shared`. The report:

```
| Relative path | Current scope | Normalized scope | Reason |
|---|---|---|---|
| `libs/ui/**` | `ui` | `shared` | synonym `ui` |
```

Below it comes the resulting **Scopes** table, whose forbidden scopes now include ``- `ui`: renamed to `shared`.`` It then asks **Update .agents/rules/git/commit-config.md with these normalized scopes?** On **Yes**:

```
Updated .agents/rules/git/commit-config.md: 0 scopes renamed, 0 rows removed, 0 Release values changed, 1 scopes forbidden.
```

Past commits keep `ui`; later commits use `shared`.

## Layout

```
lazy-commit/
├── lazy-commit/
│   ├── SKILL.md                  # main workflow
│   ├── scripts/
│   │   └── lazy-commit.sh        # git helper: stage, plan, commit, init, survey
│   ├── references/
│   │   ├── audit-scopes.md       # --audit-scopes steps, read only with that option
│   │   ├── auto-setup.md         # --auto-setup steps, read only with that option
│   │   ├── guidelines.md         # QA and Deploy body rules, read only with those options
│   │   └── normalize-scope.md    # --normalize-scope steps, read only with that option
│   └── templates/
│       └── commit-config.md      # template written by --init and --auto-setup
├── lazy-commit-audit-scopes/
│   └── SKILL.md                  # alias: --audit-scopes
├── lazy-commit-force/
│   └── SKILL.md                  # alias: --force
├── lazy-commit-guidelines/
│   └── SKILL.md                  # alias: --force --qa-guideline --deploy-guideline --skip-graphify
├── lazy-commit-no-graphify/
│   └── SKILL.md                  # alias: --force --skip-graphify
├── lazy-commit-normalize-scope/
│   └── SKILL.md                  # alias: --normalize-scope
├── lazy-commit-single/
│   └── SKILL.md                  # alias: --force --single-commit
└── commit-config.sample.md       # filled-in example config for a monorepo
```
