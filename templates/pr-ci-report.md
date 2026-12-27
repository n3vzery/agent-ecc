# PR and CI report template

One item per line, facts only, state wording from the installed locale pack. Fixed line shape, marker first, repository name on every line, no grouping headings by repository:

- `- <marker> <repository> [#<number>](<link>) <state word>[, <subject>][, <delta that matters>]`, where the subject is an optional 3 to 5 words after the state word, only when the number alone does not say what the item is about.
- Sort lines by severity: blockers and 🔴 first, then ❌, then ✅ and the rest.
- CI is its own line: `- <marker> <repository> CI red, run [<run id>](<link>), job <failing job>`. CI green only when it changed.
- Blocker needing the user: first line of the message, above the item lines, exact step named, repeated until confirmed.

Markers, fixed set: ✅ merged, ❌ not merged or closed without merge, 🔴 CI red, 🟢 CI green only when it changed, 💬 comment, 👀 review, 🆕 opened.

Never in a report by default: several items packed into one line, state buried mid-line without a leading marker, what a fix does, why it was chosen, candidate reasoning, local-check detail, job ids, unchanged repeats, own triage comments.

Example block in English, fictional repositories and numbers:

- 🔴 api-server CI red, run [12345678901](https://example.com/api-server/actions/runs/12345678901), job build-windows
- ❌ widgets [#415](https://example.com/widgets/pull/415) not merged, export dialog focus fix, updated after review
- ✅ widgets [#412](https://example.com/widgets/pull/412) merged
- 💬 parser [#87](https://example.com/parser/pull/87) comment

Verify before sending: merged or closed only from commit ancestry or the live checks view, run ids copied from the run page, every link inline in the text, the text read once alone.
