---
name: pre-action-gate
description: Stop before irreversible, deleting, public, or costly actions and answer why, what it touches, how to roll back, and whether a smaller step exists.
---

# Pre-action gate

Autonomy needs a brake that fires on the right actions, not on everything. This gate adapts the fact-forcing idea from ECC GateGuard and the destructive-operation guard from ECC safety-guard for agents without Claude Code hooks. There is no deterministic hook here, so the gate is a procedure the agent runs itself, written into standing rules and worker briefs, with the answers recorded where the user can audit them.

## When the gate fires

- Deleting, overwriting, or moving anything the user did not name in the current order.
- Irreversible or hard-to-reverse steps: force push, history rewrite, database drops, mass renames, account or permission changes.
- Public actions: posts, comments, releases, messages to other people, anything under the user name.
- Costly actions: purchases, paid registrations, anything that spends quota the user pays for.
- Sensitive targets at any scope: secrets and key files, auth and payment code, migrations, CI workflow files, the agent own standing rules and memory.
- Scope growth: the step is bigger than the order that authorized the task, or touches a repository, account, or person the order did not name.

Routine covered work does not fire the gate. A step inside a verbatim user order or a standing agreement proceeds without re-asking, and the brief carries that authorization. The gate exists for the uncovered and the expanded, not as a tax on approved work.

## The five questions

Answer in writing, briefly, before acting. Facts, not self-assessment: "are you sure" is worthless, the answers below are checkable.

1. Why: the goal this step serves, anchored to the user order quoted verbatim, or labeled as the agent own inference.
2. What exactly: the named files, records, accounts, or people touched, counted. A batch action states its count and names before it runs.
3. Rollback: how this is undone, in one line, tested where possible. Deletion goes to trash or a dated backup folder with a restore path, never straight to permanent removal, unless the user ordered permanent deletion by name.
4. If not done: what actually happens if this step is skipped or deferred. Often the honest answer is nothing breaks, and that answer should slow the hand.
5. Smaller step: the least destructive version that still serves the goal, for example archive instead of delete, draft instead of post, one repository instead of all.

If any answer is unknown, that is the finding: investigate first, act after. Prior investigation counts: a search, read, or dry run already done in this task satisfies the fact questions it covered, and the gate notes the credit instead of demanding it again.

## Class-specific facts

For a first edit to unfamiliar code or a public surface, add: who imports or calls this, what the public functions or settings are, what data shapes pass through, and the verbatim user instruction. For configuration files of linters, formatters, and type checkers, the gate answer is almost always no: fix the code, do not weaken the checker to make it pass, unless the user ordered the config change itself.

For git, three standing answers: never bypass hooks with `--no-verify` or equivalent, never force push a shared branch without the gate and a named rollback, and scan staged content for secrets before commit. Before delivery of edited code, format and typecheck what was edited, and report what was checked with exact run identifiers where CI exists.

For workers, the brief declares a write boundary, the directories and repositories the worker may touch. Crossing the boundary fires the gate even when the action itself is harmless.

## Budget and friction

A gate that fires on everything gets ignored. Full five-question gates are budgeted: the first three in a session are written in full, after that one line naming the action, the rollback, and the covering order. Sensitive targets never get the short form. Read-only actions never fire the gate.

When the gate stops an action, the report to the user names the exact step, why the existing order does not cover it, and what happens on no. Batch every uncovered step the task needs into one ask, keep working on covered parts while it waits, and record the answer in the brief so the next worker does not ask again.

## Record

Gate decisions that stop, shrink, or reroute an action are written to the task report with artifacts and what was tried. A stopped action is a result, not a failure to hide. Repeated gate stops on the same class of action are a learning signal: capture them as an instinct under continuous-learning, because either the rule is missing or the gate is miscalibrated.
