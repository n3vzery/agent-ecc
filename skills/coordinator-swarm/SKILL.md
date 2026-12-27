---
name: coordinator-swarm
description: Run a swarm: the coordinator coordinates, one worker per file or question, verifiers separate, stuck workers replaced.
---


# Coordinator swarm

The coordinator does not do the work. Technical work goes to workers: code, research, builds, tests, syncs, review fixes. Reading what came back, judging it, and deciding next is the coordinator job. A coordinator buried in a long task stops watching the workers, and an unwatched swarm quietly stalls.

## Split by ownership

- Swarm size follows independent pieces, not appetite: one worker per file, goal, or question, with ownership declared before start. Two workers in one file is a failure mode designed away, never refereed.
- Eight files with no shared interface split eight ways. A refactor behind one function does not split at all.
- Authors get separate workspaces, readers share. Whoever edits and builds alongside others works in their own copy and commits their own change. Before closing a worker, its change lands by merge or cherry-pick, or the workspace is deleted with the work.
- Do not be the bottleneck: if workers sit idle while the coordinator divides the work, delegate the dividing too.

## Verifiers are a separate role

- One verifier per two to four workers. Their only job is checking others work: read the diff, run the tests, try it as a user, write what is wrong to the author by name.
- The verifier reports, the author fixes. A verifier who fixes puts two workers in one file.

## Briefs and naming

- The brief is public and the brief is everything. It states what the worker owns, what it must not touch, what it cannot find alone, and what done looks like. A brief that assumes context produces a worker that invents it. See brief-workers-with-authorization for the authorization half of the brief.
- Name workers by their job, never agent-1: parser, verifier, docs. A two-to-five-word role title distinguishes siblings in logs.
- Point at a worker report, never retell it to another worker. Copying or summarizing another result into a brief loses detail and breeds stale copies.
- Naming a worker is a doorbell, not a copy: every mention wakes that agent and costs it a turn. In author, verifier, sender chains, name only the next actor.
- A result addressed to nobody is lost. Every result names its recipient.

## Keep it moving

- If every worker is waiting and the work is not done, nobody is coming. A waiting worker moves only when named, and swarm silence is the coordinator owing the next step, addressed by name.
- A looped or stuck worker is replaced fresh, not repaired: stop it and give the work to a new worker with a new brief.
- Continuation goes to the same worker, not a new one. If a task continues an existing worker work, message that worker and keep the warm context.
- A worker helpers belong to the worker. It may spawn helpers for its piece and stays responsible for integration and reporting up.
- Research workers are read-only by construction. Delegate research when it needs many search and read steps that would clutter context, and keep quick targeted lookups with the coordinator.
- Serialize heavy builds across parallel workers on a small machine through one shared slot, and let waiting workers do audit, edit, and review work that needs no build.
- Model choice is never switched silently. Name the reason when a worker runs on a different model than the coordinator.

## Plan and status

- Keep the swarm plan as one file: goal, pieces, groups by deliverable, never by agent, each worker in one group. Status and blockers live in reports, not in the plan.
- At large swarm size, channels by area: each area its own channel, the main channel only for crossings, decisions, and final results.
- A stall monitor is a role, not a hope: a separate worker on a timer checks whether the whole swarm has stopped, posts once to whoever can move it with quotes and times, and never repeats the same alert.
