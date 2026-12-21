# Singular Skills

[![skills.sh](https://skills.sh/b/we-are-singular/skills)](https://skills.sh/we-are-singular/skills)

A collection of Agent skills from [Singular](https://wearesingular.com).

These skills capture engineering patterns we use for TypeScript application work. They are intended to be project-agnostic: each skill starts by reading the local repository conventions, then applies the defaults encoded here when the local codebase is ambiguous or needs architectural cleanup.

These skills are highly opinionated and reflect Singular's internal patterns and preferences. They are not a global best-practices guide. Anyone is welcome to use or follow them, but they intentionally encode our taste rather than universal rules.

## AGENTS

### Generic Code Agent

Install the generic `AGENTS.md` into your home agent config on Linux or macOS:

```bash
mkdir -p "$HOME/.agents" && curl -fsSL "https://raw.githubusercontent.com/we-are-singular/skills/main/AGENTS.md" -o "$HOME/.agents/AGENTS.md"
```

## Skills

### Singular Code Review

```bash
npx skills add we-are-singular/skills --skill singular-code-review
```

Use for reviewing code changes, pull requests, branches, or work-in-progress diffs. Covers intent discovery from conversation history, PR bodies, plans and issues; git-heavy diff scoping; surrounding-code pattern checks; backend/frontend architecture fit; correctness and test risk; naming; over-engineering; and maintainability refactor paths.

The skill emphasizes subagent-oriented review lanes, local `AGENTS.md` and documentation, evidence-backed findings, and a high bar for pattern drift, hidden scope, unclear intent, and code that makes the surrounding architecture worse.

### Backend Architecture

```bash
npx skills add we-are-singular/skills --skill backend-architecture
```

Use for writing, reviewing, or refactoring TypeScript/Node.js backend code. Covers APIs, middleware, services, repositories, database packages, SDKs, workers, integrations, config DSLs, tests, and backend architecture decisions.

The skill emphasizes clear backend boundaries: thin routes/controllers, composable guards, service-owned workflows, rich repositories, typed contracts, generated artifacts, app-owned adapters for external systems, and focused test coverage.

### Frontend Architecture

```bash
npx skills add we-are-singular/skills --skill frontend-architecture
```

Use for writing, reviewing, or refactoring TypeScript frontend code. Covers React components, Astro or Next.js apps, shared UI packages, client state, server-state fetching, forms, styling systems, routing, analytics, frontend tests, and frontend architecture decisions.

The skill emphasizes component ownership, shared UI primitives, controller/presentational splits, typed query and cache patterns, canonical schemas for forms, small intentional client stores, config-driven UI, accessibility, and behavior-focused tests.

### Git Commit PR

```bash
npx skills add we-are-singular/skills --skill git-commit-pr
```

Use for turning local changes into intentional commits and a draft pull request. Covers repo-specific commitlint rules, package/workspace scopes, careful staging, linear history with rebases, validation, PR templates, preview evidence, and safe push/PR creation.

The skill emphasizes per-package commits, exact-path staging, secret/artifact checks, conventional commit messages, real validation output, and an explicit confirmation step before pushing.

### Git Fix PR

```bash
npx skills add we-are-singular/skills --skill git-fix-pr
```

Use for bringing an existing pull request back to a mergeable or review-ready state. Covers PR state inspection, failing CI, unresolved review comments, TODOs in the PR body, per-blocker planning with the user, local fixes, short reviewer replies, PR body updates, and one final push after everything is ready.

The skill emphasizes full blocker triage before editing, explicit user choices for fix versus pushback versus deferral, reviewer replies or queued reply text before the final push, and avoiding repeated review triggers from incremental pushes.

### Git Finish

```bash
npx skills add we-are-singular/skills --skill git-finish
```

Use when work needs to reach ready to merge: finish the agreed task, review and fix it locally, commit and publish it, then follow CI and reviewer feedback until all blockers are resolved. Composes `singular-code-review`, `git-commit-pr`, and `git-fix-pr`; dependent PRs also use `gh-stack`.

An explicit invocation authorizes the scoped commit, push, and review-fix loop without repeated confirmations. Supports delegated workers and coordinators managing stacks, publishing all layers as drafts and advancing review one layer at a time. Merging requires explicit permission.

### Git Setup Repo

```bash
npx skills add we-are-singular/skills --skill git-setup-repo
```

Use for bootstrapping a new repository, converting or deduplicating a monorepo, or standardizing an existing one. Covers shared dependency ownership and peer contracts, CI, package-manager caching, Oxc linting and formatting, Vitest tests and coverage, Husky/lint-staged/commitlint hooks, local service provisioning, workspace metadata, README onboarding, and evidence-gated release/deploy setup.

The skill builds a read-only setup brief and resolves material user decisions before editing. It keeps dependency owners, local scripts, hooks, CI, and documentation aligned, and includes generic copy-and-adapt templates without product, provider, tracker, reviewer, environment, or credential details.

### Git Work Recap

```bash
npx skills add we-are-singular/skills --skill git-work-recap
```

Use for recapping the pull requests a person authored, from a single stand-up day to a sprint or month. Covers account-wide PR discovery, author and timezone resolution, natural-language dates and ranges, a 03:00 workday boundary so late-night work counts toward the right day, an optional tracker lane when a connector is available, and evidence-backed Markdown output with links.

The skill emphasizes authored work only, actor-level attribution over bare update timestamps so another person's merge is not reported as yours, verified timestamps over search summaries, lazy metadata hydration for candidate PRs, tracker items only where they add what PRs do not, theme grouping over day-by-day narration on long ranges, and read-only access.

### Git PR Artifact

```bash
npx skills add we-are-singular/skills --skill git-pr-artifact
```

Use for publishing a report, proof of work, screenshots or a self-contained HTML page to a pull request's Artifacts tab through the `gh pr-artifact` extension. Covers PR discovery, extension install, `./` image paths and `--attach` flags, republishing under the same name, and checking that every image link resolved to a GitHub upload.

The skill keeps the artifact on the PR and out of the repo, its branches and the PR body. It deletes artifacts only when asked.

## Plugins

Add the marketplace once in Claude Code:

```
/plugin marketplace add we-are-singular/skills
```

### Proof

```
/plugin install proof@singular
```

Has an agent back finished work with before and after evidence, gathered into one `PROOF.md`. The plugin adds a Stop hook that keeps the agent from ending its turn while a proof is open and not built. To install only the skill, without the hook, run `npx skills add we-are-singular/skills --skill proof`. See [plugins/proof](plugins/proof/README.md).

## License

MIT. See [LICENSE](LICENSE).
