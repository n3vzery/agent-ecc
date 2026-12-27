---
name: learning-gc
description: Audit accumulated instincts, rules, memory, and learned skills monthly, and retire stale or duplicate entries one confirmation at a time with rollback.
---

# Learning garbage collection

Continuous learning only adds. Rules accumulate, instincts contradict each other, memory grows past what fits in context, and learned skills overlap. Without a periodic audit, last quarter context governs the agent forever and nobody notices. This skill adapts the ECC config-gc and skill-stocktake pattern: signals first, candidates capped, every removal confirmed separately, soft delete with a rollback path.

## Cadence and scope

Run monthly, autotime, and after any large import of third-party skills. One run audits four stores: the instinct ledger, standing rules, long-term memory, and learned skills. Cap the run at about 20 candidates. A longer list means the audit itself becomes the burden and gets skipped next month.

Age is a signal, not a verdict. Nothing is removed for being old; old plus unconfirmed, contradicted, duplicated, or orphaned is a candidate.

## Signals

- Instincts: pending past 30 days without a repeat, confidence decayed under 0.3, contradicted by newer evidence, promoted but the rule it became was later corrected.
- Rules: no evidence of firing or being cited in 30 days, duplicates of a skill body, contradictions between two rules, rules about projects or topics the user closed. Unmeasured is not zero: a rule with no usage data is marked unmeasured and kept, unless another signal applies.
- Memory: duplicate facts, contradictions, dates that passed without the commitment closing, entries about settled matters, a main memory file growing past roughly 100 lines where detail should move to topic files.
- Skills: overlap with another skill or with standing rules, stale technical references, a skill whose trigger never matched in 30 days, two skills that answer the same task differently.

Check wiring, not just content: every rule and skill the agent claims to follow must be reachable from where work actually starts, a rules file that is loaded, a catalog description that matches real tasks, a brief template that references it. An orphan playbook that nothing references is a candidate either for wiring in or for retirement, and the audit says which.

## Decisions

Each candidate gets one verdict, presented to the user in one batch, decided one by one. No blanket yes.

- Keep: still true, still reachable.
- Merge: fold into the named survivor, leave a pointer, delete the duplicate.
- Update: the fact changed, correct in place with the new date and source.
- Retire: soft delete. Rename to a disabled suffix or move to a dated trash folder, log the original path and the restore instruction in an audit log. Permanent deletion only on the user explicit word, after the soft-deleted copy has survived one audit cycle.
- Wire in: the content is good but unreachable; add the reference where work starts instead of deleting the lesson.

The audit report is facts-only and sorted by severity: contradictions first, then orphans, then duplicates, then stale. Counts and names, one candidate per line, with the proposed verdict. Silence is not an option for contradictions; they get reported even when the user defers the decision.

## Cache and cost

Record file modification times and sizes in the audit log. The next run re-audits only what changed since, plus a rotating slice of the unchanged, so a full audit stays cheap and an interrupted run resumes instead of restarting.

## Boundaries

The audit never edits user orders, standing agreements, or secrets handling. It proposes; the user disposes. A rule the user ordered verbatim is retired only by the user word, however stale it looks. Findings about the audit itself, for example the same duplicate returning every month, go to continuous-learning as instincts.
