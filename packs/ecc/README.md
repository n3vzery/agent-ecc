# Optional pack: ECC

This is an external pack, not part of the agent-ecc core. Nothing from ECC is copied into this repository. This folder holds a manifest and install instructions, and the skills themselves are installed from upstream at a pinned version.

- Upstream: [affaan-m/ecc](https://github.com/affaan-m/ecc)
- Author: Affaan Mustafa
- License: MIT
- Pinned version: 2.2.3
- Pinned commit: `88e768f5966094ce7ee163d205ce61c0a566ae31`, 2026-12-23
- Manifest: [manifest.json](manifest.json), with a `recommended` set of 69 skills and a `full` set of all 329 skills at the pin.

## Why a manifest instead of a vendored copy

- Upstream moves. A vendored copy freezes one snapshot and then silently rots, while a pin names the exact version that was reviewed and can be bumped deliberately.
- ECC itself warns that third-party re-uploads of its content may be tampered with and tells users to install only from official channels. Republishing its skills here would make this repository exactly such a re-upload.
- One manifest, one install: the agent clones upstream once, checks the pin, and copies the chosen set. Updates are a pin bump in [manifest.json](manifest.json), reviewed like any other change.

## The two sets

- `recommended` (69 skills): the subset that fits a personal agent with a coordinator and workers, picked by category below. Start here.
- `full` (329 skills): every skill folder under `skills/` at the pin, listed explicitly in the manifest. Take it only if you want the whole catalog, including the many language and framework packs.

## Recommended set by category

| Category | Why it is in | Skills |
| --- | --- | --- |
| Agent operation and orchestration | Running a coordinator with workers: harness shape, loops, context and cost budgets, approval gates. | `agent-harness-construction`, `agent-introspection-debugging`, `agentic-engineering`, `autonomous-agent-harness`, `autonomous-loops`, `config-health`, `context-budget`, `continuous-agent-loop`, `cost-tracking`, `council`, `dmux-workflows`, `dynamic-workflow-mode`, `operator-approval-loop`, `parallel-execution-optimizer`, `plan-orchestrate`, `strategic-compact`, `team-agent-orchestration`, `token-budget-advisor` |
| Memory and learning | State that survives sessions: project memory, decisions, retrieval, and distilled rules. | `ck`, `context-and-decisions`, `continuous-learning-v2`, `iterative-retrieval`, `knowledge-ops`, `rules-distill`, `unified-memory` |
| Code and review | Reading and changing code with evidence: impact, onboarding, standards, commits, GitHub work. | `change-impact`, `code-tour`, `codebase-onboarding`, `coding-standards`, `conventional-commit-review`, `error-handling`, `git-workflow`, `github-ops`, `issue-review`, `search-first` |
| Testing and verification | Proving the result: regression tests, evals, benchmarks, canary checks, delivery gates. | `ai-regression-testing`, `benchmark`, `canary-watch`, `delivery-gate`, `e2e-testing`, `eval-harness`, `tdd-workflow`, `test-collaboration`, `verification-loop` |
| Security | Keeping an autonomous agent safe: hardening, destructive-operation guards, dependency and repo scans. | `agent-security-hardening`, `gateguard`, `mcp-dependency-review`, `repo-scan`, `safety-guard`, `security-review`, `security-scan`, `workspace-surface-audit` |
| Browser and web | Live pages and research: browser QA, accessibility, scraping, deep research, search. | `accessibility`, `browser-qa`, `click-path-audit`, `data-scraper-agent`, `deep-research`, `exa-search`, `frontend-patterns` |
| Documents and writing | Text the user ships: articles, documentation lookup and governance, localization sync. | `article-writing`, `documentation-lookup`, `docs-governance`, `i18n-sync` |
| Skill management | The pack itself: configuring ECC, finding, checking, and stocktaking skills. | `configure-ecc`, `ecc-guide`, `skill-comply`, `skill-host-compat`, `skill-scout`, `skill-stocktake` |

## Install, step by step for the agent

Tell your agent: "Install the agent-ecc core plus the recommended ECC pack from its manifest." The agent then:

1. Clones [affaan-m/ecc](https://github.com/affaan-m/ecc) and checks out the pinned commit `88e768f5966094ce7ee163d205ce61c0a566ae31`. If the checkout does not match the pin, it stops and reports the mismatch instead of installing a different version.
2. Surfaces the execution risk to the user in plain words and gets an explicit yes before copying anything: this repository contains scripts, hooks, and installers, and processing its content may run code. The yes names this repository and this install form.
3. Copies the chosen set of skill folders from the clone `skills/` directory into the agent skills directory, whole folders, without overwriting existing skills. Name collisions are decided one by one and reported by name: the same skill already installed is skipped, a different skill with the same name gets a prefix.
4. Does not run the upstream installer, does not enable hooks, and does not register MCP servers, unless the user explicitly orders that form. The ECC agents, commands, hooks, rules, scripts, and mcp-configs are not installed; they stay in the clone as reference material, because they target coding harnesses rather than a personal agent.
5. Where an installed skill references paths that do not resolve in this environment, adds a short environment note at the top of its SKILL.md instead of rewriting the skill.
6. Verifies discoverability after the install through the agent skill search with several different queries, and reports counts: installed, skipped by name, and the new total.

See [skill-install-safety](../../skills/skill-install-safety/SKILL.md) in the core for the general rules behind these steps.
