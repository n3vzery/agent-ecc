---
name: watch-ci-lanes
description: Track each CI lane separately, act on a red lane at once, and report with exact run ids before being asked.
---


# Watch CI lanes

A push is not a build, and one green lane does not cover a red one. Track each lane separately until every lane has a final conclusion or a named blocker.

## Stay inside the task scope

- Fix and push only where the task authorizes changes to that build or repository. Where it does not, track and diagnose, and report what you found without pushing a fix.
- Follow an explicit report-only, report-when-green, or reporting cadence instruction instead of reporting a red lane at once.

## Track each lane separately

- List every build lane the push or release depends on before you start waiting, with its workflow name and the commit it must build.
- Record the exact run id and head commit for each lane as soon as the run exists. Take a run id only from the run page itself or the commit check list, never from notification text, and open the run link before reporting it.
- Treat each lane as independent work with its own state, never as one combined build that is simply still running.
- Check lanes on a cadence matched to their expected length, and check a short lane sooner than a long one.

## Act on a red lane at once

- Start diagnosing a failed lane as soon as its conclusion is red, even while other lanes are still running. Never wait for a long lane to finish before fixing a lane that has already failed, where the task authorizes the fix.
- Read the failed job log far enough to name the failing step and the first real error, not only the final exit line.
- Compare against a clean base run when the failure might predate your change, and keep both run ids as the proof.
- Push the fix for the red lane on its own when it does not depend on the running lanes, then record the new run id it triggers.
- A refactor that orphans a function deletes it or gates it to tests in the same commit. Dead code fails strict lints and turns the lane red for no user benefit.

## Watch a pull request with zero checks

- Treat zero checks as neither green nor started. Distinguish a maintainer approval gate for a fork run from workflow runs completed with no jobs and from a labeler or policy failure that runs no tests.
- Keep one watch open until checks appear and conclude, or name the approval gate owner and the exact recheck time in the report.
- Never delegate a red lane fix to the next daily run as a substitute for watching the checks the push triggered.

## Make a promised watch real

- Create the watch mechanism before promising to watch: a scheduled check, a hook, or a delegated watcher with a named interval and stop condition. Saying you will watch creates no polling by itself.
- If no mechanism can run while the chat is idle, say that plainly and give the exact time you will check.
- Treat a notification or screenshot as a lead about a past run, not current state. Compare its run id and head commit with the current head before acting.

## Report and verify the finish

- Tell the user a lane went red as soon as you know it, with the run id, the failing step, and the fix you have started, unless the task set a different cadence.
- Report each lane by name with its own state, so a running lane never hides a failed one in a summary.
- Call a build green only from the conclusion of the exact run ids you recorded for the exact commit. A matching hash on the remote proves the push, never the build.
- Fetch the release asset links themselves before calling a release verified.
