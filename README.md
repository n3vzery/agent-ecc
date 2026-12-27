# agent-ecc

Skills, rules, templates, and locale packs for personal agents that work like a coordinator with workers, not like a single chat window.

This is for agents that delegate to subagents or workers, run browser tasks, keep scheduled jobs, remember things about their user across sessions, and report back to a person who does not want to babysit them. It is a small, deliberate set: 16 skills that came out of daily use, each one written after the same mistake happened more than once.

## How this differs from ECC

[ECC](https://github.com/affaan-m/ecc) is a large harness catalog for coding agents such as Claude Code: hundreds of skills, agents, commands, hooks, and rules, mostly about writing code in a repository. agent-ecc is about the other half of the job: how a personal agent talks to its user, briefs its workers, decides what it may do without asking, watches builds, reports results, and keeps memory clean. The two sets complement each other and can be installed side by side.

## Optional packs

The core above is the whole of agent-ecc. One optional external pack is described by manifest, not vendored:

- [packs/ecc](packs/ecc/README.md): a recommended set of 69 skills from [ECC](https://github.com/affaan-m/ecc) by Affaan Mustafa (MIT), pinned at version 2.2.3, commit `88e768f5966094ce7ee163d205ce61c0a566ae31`, installed from upstream after the user confirms the execution risk. A `full` set with all 329 skills at the pin is in the same manifest.

Install everything with one instruction to your agent: "Install the skills from https://github.com/n3vzery/agent-ecc, the locale pack for my language, and the recommended ECC pack from its manifest."

## Install

Tell your agent: "Install the skills from https://github.com/n3vzery/agent-ecc".

By hand, the install is a copy, nothing runs:

1. Clone this repository.
2. Copy the folders under `skills/` into your agent skills directory, for example `~/workspace/custom-skills/`. Copy whole folders, each one holds a `SKILL.md`.
3. Do not overwrite skills you already have. If a name collides, compare the two and keep yours, or rename the incoming folder with a prefix.
4. Pick one locale pack from `locales/` that matches the language your user speaks, and give its `README.md` and `reports.md` to your agent as standing instructions.
5. Optionally paste the files under `rules/` into your agent standing instructions, and use `templates/` when writing worker briefs, browser task briefs, and scheduled jobs.

There is no installer, no hooks, and no MCP registration in this repository, by design. Nothing here executes on install. See [skill-install-safety](skills/skill-install-safety/SKILL.md) for why that matters with any third-party skill pack.

## Language model

The core is English only: skills, rules, and templates are canonical in English, which is also the contributor language. An agent reasons in English and answers its user in the user language, so translating every skill would only create copies that drift apart.

What does depend on language lives in locale packs: how to answer a person in that language, punctuation, report templates, and state wording for pull requests. Four packs ship today: [English](locales/en/README.md), [Russian](locales/ru/README.md), [Spanish](locales/es/README.md), and [Simplified Chinese](locales/zh-CN/README.md). Install the English core plus exactly one locale pack.

## Skills

| Skill | What it does |
| --- | --- |
| [human-answer-style](skills/human-answer-style/SKILL.md) | Answer like a person: answer first, plain complete sentences, length follows the question, numbers and sources, no filler or fake humanity. |
| [no-em-dash](skills/no-em-dash/SKILL.md) | Never use the em dash character U+2014 anywhere; use a hyphen, comma, or colon, and check output before sending. |
| [brief-workers-with-authorization](skills/brief-workers-with-authorization/SKILL.md) | Brief workers with the verbatim order, exact scope, and standing agreements so covered steps run without a fresh yes. |
| [report-interim-deltas](skills/report-interim-deltas/SKILL.md) | Report interim deltas on long work before the user has to ask, only observed state, with links and run ids inline. |
| [facts-only-reports](skills/facts-only-reports/SKILL.md) | Report only facts: item number, state, and CI with run id when it changed or is red. Delta, not state. |
| [verify-shipped-artifact](skills/verify-shipped-artifact/SKILL.md) | Verify the shipped artifact itself: version, commit, asset link, entry point, and the platform the user runs. |
| [watch-ci-lanes](skills/watch-ci-lanes/SKILL.md) | Track each CI lane separately, act on a red lane at once, and report with exact run ids before being asked. |
| [verify-page-mods-live](skills/verify-page-mods-live/SKILL.md) | Verify userscripts, filters, and injected CSS against the live DOM and the target tool syntax before delivering. |
| [draft-community-feedback](skills/draft-community-feedback/SKILL.md) | Draft short, human community messages: decide if a reply is needed, keep the user's exact question, no list slop. |
| [coordinator-swarm](skills/coordinator-swarm/SKILL.md) | Run a swarm: the coordinator coordinates, one worker per file or question, verifiers separate, stuck workers replaced. |
| [autonomy-boundaries](skills/autonomy-boundaries/SKILL.md) | Act autonomously by default, recover from failures without asking, and ask only about irreversible, costly, deleting, or public steps. |
| [memory-hygiene](skills/memory-hygiene/SKILL.md) | Keep long-term memory clean: dated facts with sources, corrections instead of duplicates, never secrets, never invented preferences. |
| [skill-install-safety](skills/skill-install-safety/SKILL.md) | Install third-party skills safely: check the catalog first, surface execution risk, never run installers or hooks unasked. |
| [continuous-learning](skills/continuous-learning/SKILL.md) | Turn repeated mistakes and corrections into instincts with confidence and evidence, then promote proven instincts into rules or skills on a schedule. |
| [pre-action-gate](skills/pre-action-gate/SKILL.md) | Stop before irreversible, deleting, public, or costly actions and answer why, what it touches, how to roll back, and whether a smaller step exists. |
| [learning-gc](skills/learning-gc/SKILL.md) | Audit accumulated instincts, rules, memory, and learned skills monthly, and retire stale or duplicate entries one confirmation at a time with rollback. |

## Rules and templates

- [rules/](rules/answer-style.md): short standing rules you can paste into system instructions whole: [answer style](rules/answer-style.md), [punctuation](rules/punctuation.md), [autonomy](rules/autonomy.md), [memory](rules/memory.md), [reporting](rules/reporting.md).
- [templates/](templates/worker-brief.md): fill-in briefs for [workers](templates/worker-brief.md), [browser tasks](templates/browser-task-brief.md), and [scheduled jobs](templates/scheduled-job.md), a [PR and CI report](templates/pr-ci-report.md) shape, and a short [style block](templates/style-block.md) that ends every brief.

## Principles

- Answer first, in plain complete sentences, at the length the question deserves.
- The coordinator coordinates. Technical work goes to workers with a brief that carries the authorization.
- A covered step is never re-asked. Ask only about the irreversible, the costly, deletions, and public posts.
- Report the delta, not the state, and only state you have actually observed.
- Verify the shipped artifact, the live page, and the exact CI run, not a summary of them.
- Memory holds dated facts with sources. A correction replaces the old fact instead of sitting beside it.
- Third-party skills are code. Check the catalog, surface the risk, and never run their installers unasked.

## What a report looks like

One item per line: state marker first, repository name, number as link, state word, and a short subject when the number alone is unclear. The repository repeats on every line, so merged or not is visible at a glance, and lines sort by severity with red first. See [facts-only-reports](skills/facts-only-reports/SKILL.md) and the [report template](templates/pr-ci-report.md).

- 🔴 api-server CI red, run [12345678901](https://example.com/api-server/actions/runs/12345678901), job build-windows
- ❌ widgets [#415](https://example.com/widgets/pull/415) not merged, export dialog focus fix, updated after review
- ✅ widgets [#412](https://example.com/widgets/pull/412) merged
- 💬 parser [#87](https://example.com/parser/pull/87) comment

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: English for the core, locale packs for language-specific text, no em dash character anywhere, no personal data, and a skill must have been proven in real work before it is proposed.

## License

MIT, see [LICENSE](LICENSE).

agent-ecc is not affiliated with ECC, Anthropic, or Muse. It was inspired by ECC and by the daily work of one personal agent and its user.
