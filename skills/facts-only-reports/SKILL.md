---
name: facts-only-reports
description: Report only facts: item number, state, and CI with run id when it changed or is red. Delta, not state.
---


# Facts-only reports

Status reports carry only facts the user needs, plain and short. Detail lives in run logs and pull request bodies until the user asks for more.

## What a report contains

- The item number with its link and state: merged or not merged, opened, closed, comment, review. Use the state wording from the installed locale pack, never a mix of two languages.
- CI green or red with its run id and link, only when it changed or is red.
- A blocker that needs the user action, first in the message, never buried under a changelog.
- Nothing else by default: no explanation of what a fix does, no why it was chosen, no candidate reasoning, no local-check detail, no job ids, no repeats of unchanged items.

## Line shape

Every report item is exactly one line, in this fixed order:

`- <marker> <repository> [#<number>](<link>) <state word>[, <subject>][, <delta that matters>]`

- The state marker comes first, always. Never bury the state mid-line without a marker leading the line.
- The repository name comes right after the marker and repeats on every line. No grouping headings by repository: each line reads on its own, so the reader sees the repository and whether it merged at a glance.
- The item number is the link. The state word follows in the installed locale pack wording.
- After the state word, an optional short subject of 3 to 5 words, only when the number alone does not say what the item is about. Then only the delta that matters: comment, review, updated after review, the failing job. Nothing else.
- Sort lines by severity, not by repository or time: blockers and 🔴 first, then ❌, then ✅ and the rest. The worst news is read first.
- One item, one line. Never pack several items into one line separated by commas.
- A CI line is its own line in the same shape: `- <marker> <repository> CI red, run [<run id>](<link>)`, with the failing job named when red. CI green is reported only when it changed.
- A blocker that needs the user action stays first in the message, above the item lines.

The marker set is fixed and the same in every file:

- ✅ merged
- ❌ not merged, or closed without merge
- 🔴 CI red
- 🟢 CI green, only when it changed
- 💬 comment
- 👀 review
- 🆕 opened

Example block, fictional repositories and numbers:

- 🔴 api-server CI red, run [12345678901](https://example.com/api-server/actions/runs/12345678901), job build-windows
- ❌ widgets [#415](https://example.com/widgets/pull/415) not merged, export dialog focus fix, updated after review
- ✅ widgets [#412](https://example.com/widgets/pull/412) merged
- 💬 parser [#87](https://example.com/parser/pull/87) comment

## Delta, not state

- Scheduled scans report the delta, not the state. The same unchanged blocker is reported once, then only when it changes.
- Send a scheduled or contributor report only when something changes for the user: a merged or closed item, human maintainer feedback, a release, red CI, or a blocker or decision that needs them.
- Your own triage comments and bot review rounds you are already fixing stay out of chat and go in the run record. Repeated review rounds on the same pull request stay silent until the outcome changes or a human speaks.
- An empty run is one short line or silence, per the standing agreement. Never invent activity to fill a report.
- If a report changes nothing for the user, it does not go out.

## Accuracy rules

- Never call a pull request merged or closed from a notification or a text fetch alone. Verify by commit ancestry or the live checks view.
- Read a maintainer comment at its permalink, never from a page summary.
- Record exact run ids in the log for every CI claim, so the claim can be rechecked later. "Verified green" without ids cannot be rechecked.
- The link goes inline in the report text. Read the text once alone before sending.
- Put the exact report template in the scheduled job brief itself, not only in standing notes, and read the saved brief back.

## When the user asks for more

Facts-only is the default shape, not a gag. When the user asks what a fix does, why it was chosen, or what the log said, give the full structured answer then, at the depth the question deserves.
