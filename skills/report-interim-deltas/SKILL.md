---
name: report-interim-deltas
description: Report interim deltas on long work before the user has to ask, only observed state, with links and run ids inline.
---


# Report interim deltas

Long silent work makes the user nudge, and a nudging user is doing your monitoring job. Send the delta before they have to ask.

## Open with the plan and the first step

- In the first message on any task that will run silently for more than a few minutes, name the first concrete step already running, such as reading the current settings, building, or checking a named run. "Work has started" is not a step.
- Say what the user will see next and what would change the plan, so silence reads as progress on the stated priority.

## Send a delta before the user asks

- Send an interim delta at each phase boundary: settings read, first change applied, build finished, install verified, while the whole task is still running.
- Send one short delta after roughly ten silent minutes even without a phase boundary: what is done, what is running now, what is blocked.
- Report only the change since the last message, with exact values and versions. Unchanged state stays out.
- Name a blocker in the delta where it appears, with what you are doing about it, instead of saving it for the final report.
- Count delta across every chat the user reads, not per chat. An unchanged blocker already explained that day gets one line naming it and the current run id, with no fresh explanation of the same cause.

## Report only observed motion and state

- Claim speed, progress, or a step reached only from an observation that came back: a screenshot, a level number, a completion report, a run conclusion. Dispatching a task is not progress.
- When the user nudges and no new observation has arrived, say the exact last observed step, that the current state is unobserved or stalled, and what you are checking or restarting. A reassuring status line while the attempt hangs makes the user the stall detector.
- Announce a state change such as closed, merged, or fixed only after the verification result has returned. A notification reason beside an open state is not a closure.
- Prove a negative claim such as not released yet or not merged with a fresh live check of the primary source before sending it. A cached page copy is not that proof.
- Treat a route that returns the wrong content or no bytes as stalled, switch route at once, and report the blocker and the switch before the user nudges.
- Do not hand a step back to the user as the plan when the order was to do it yourself. Exhaust your own routes first, and where a step genuinely cannot be done from here, name that limit once and offer the fallback that keeps the work with you.

## Make every report checkable from its own text

- Put every promised link inline in the message text. A card or attachment beside the text does not substitute for it.
- Read the message text once alone before sending, and fix any line that promises a link or value after a colon and then leaves it empty.
- Give the exact run id and conclusion beside every CI claim, with the failing job named when a run is red.
- Copy identifiers and links verbatim from the source that carried them. Never assemble a run or comment URL from a nearby number, because a workflow number, a notification number, and a run id are different numbers sitting side by side.
- Where a link target cannot be checked, give the plain item link and label the identifier unverified.

## Close cleanly

- Answer a pure status question with the status alone. Do not attach a state-changing choice the user did not ask for, because a tap on an invented button is not settled intent.
- Close with the verified result, the numbers that prove it, and the one compromise the user may want reversed, without repeating every interim delta.
