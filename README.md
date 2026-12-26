# Dev Skills Steroid

![Dev Skills Steroid](assets/hero.svg)

**Ship cleaner code with ten specialist skills that review, debug, test and document like a senior teammate.**

Ten original, ready-to-install skills. Each one is a focused procedure with inputs, steps, an output format and guardrails — not a vague persona prompt. Works in Claude Code as `/skill-name`, and each `skills/<name>/` folder can be uploaded to Claude.ai where custom skills are supported.

## Try it in 30 seconds

```bash
git clone https://github.com/M1000coder/dev-skills-steroid.git
cd dev-skills-steroid
./install.sh          # copies the 10 skills to ~/.claude/skills
```

Then in Claude Code type e.g. `/api-contract-diff-checker` — or just describe the task and let the skill description trigger it.

Project-only install instead: copy `skills/*` into your project's `.claude/skills/`.

## The 10 skills

| Command | Skill | What it does |
|---|---|---|
| `/api-contract-diff-checker` | API Contract Diff Checker | Compares two OpenAPI or GraphQL schema versions and flags breaking changes. Use before releasing an API or merging a schema pull request. |
| `/flaky-test-bisector` | Flaky Test Bisector | Isolates why a test passes and fails intermittently by hunting order, timing, and shared-state causes. Use when CI is red without a code change. |
| `/db-migration-safety-review` | Database Migration Safety Review | Reviews a SQL migration for locks, downtime, and rollback risk on large tables. Use before applying schema changes to production. |
| `/dependency-upgrade-planner` | Dependency Upgrade Planner | Plans a major-version dependency upgrade from changelogs and actual code usage. Use when a framework or library release forces a migration. |
| `/incident-triage-runner` | Incident Triage Runner | Structures the first 30 minutes of a production incident: impact, timeline, and mitigation. Use when an alert fires and nobody owns the response yet. |
| `/feature-flag-cleanup` | Feature Flag Cleanup | Finds stale feature flags and removes them safely branch by branch. Use when flags pile up after launches and nobody remembers which are live. |
| `/monorepo-boundary-audit` | Monorepo Boundary Audit | Maps illegal cross-package imports and circular dependencies in a monorepo. Use when builds slow down or packages tangle together. |
| `/performance-regression-profiler` | Performance Regression Profiler | Compares before-and-after profiles to pinpoint a slowdown to a function or query. Use when latency or CPU rose after a release. |
| `/code-review-risk-ranker` | Code Review Risk Ranker | Reads a large pull request and orders files by review risk so humans start where bugs hide. Use when a diff is too big to review linearly. |
| `/legacy-module-strangler` | Legacy Module Strangler | Plans incremental replacement of a legacy module behind an adapter instead of a rewrite. Use when a feared module blocks every feature. |

## Also inside

- `.claude/agents/dev-specialist.md` — a subagent that routes work to these 10 skills.
- `.claude/commands/dev.md` — a `/dev` command that picks the right skill for your task.
- `.claude-plugin/plugin.json` — plugin manifest for Claude Code plugin installs.
- `index.html` — offline catalog page listing every skill with copy-ready install commands.
- `tests/test.js` — validation suite (frontmatter rules, uniqueness, structure). Run `node tests/test.js`.

## Honest limits

Skills are instructions, not new model abilities or tools. They cannot browse, run code or access accounts unless your Claude setup already can. Quality still depends on the inputs you give; each skill says what it needs and refuses to invent the rest.

Free to use, modify and share. No account, no tracking, no uploads.
