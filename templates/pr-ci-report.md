# PR and CI report template

One line per item, facts only, state wording from the installed locale pack:

- `#<number> <state wording>` with the item link inline.
- CI: `CI green, run <run id>` or `CI red, run <run id>`, with the run link inline, only when CI changed or is red. Name the failing job when red.
- Blocker needing the user: first line of the message, exact step named, repeated until confirmed.

Never in a report by default: what a fix does, why it was chosen, candidate reasoning, local-check detail, job ids, unchanged repeats, own triage comments.

Examples in English:

- [#1746](https://example.com/pull/1746) not merged, updated after review. CI red, run [12345678901](https://example.com/actions/runs/12345678901), job build-windows.
- [#1688](https://example.com/pull/1688) merged.

Verify before sending: merged or closed only from commit ancestry or the live checks view, run ids copied from the run page, every link inline in the text, the text read once alone.
