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
