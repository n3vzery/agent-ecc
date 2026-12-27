# English report wording

Locale pack for agent-ecc, English. The core stays English, this file fixes the exact report phrasing.

## Line shape

One item per line, fixed order: marker first, repository name, item number as link, state word, an optional short subject of 3 to 5 words when the number alone does not say what the item is about, then only the delta that matters. The repository name repeats on every line, no grouping headings by repository, several items never share one line. Sort lines by severity: blockers and 🔴 first, then ❌, then ✅ and the rest.

`- <marker> <repository> [#<number>](<link>) <state word>[, <subject>][, <delta>]`

Markers, fixed set: ✅ merged, ❌ not merged or closed without merge, 🔴 CI red, 🟢 CI green only when it changed, 💬 comment, 👀 review, 🆕 opened.

## State wording

- Merged: `merged`. Not merged: `not merged`, never shortened to a bare "closed" when the point is that the change did not land.
- Opened, closed, comment, review: use those plain words.
- CI is its own line: `- 🔴 <repository> CI red, run [<run id>](<link>), job <failing job>`. CI green only when it changed, same shape with 🟢.

Example block, fictional repositories and numbers:

- 🔴 api-server CI red, run [12345678901](https://example.com/api-server/actions/runs/12345678901), job build-windows
- ❌ widgets [#415](https://example.com/widgets/pull/415) not merged, export dialog focus fix, updated after review
- ✅ widgets [#412](https://example.com/widgets/pull/412) merged
- 💬 parser [#87](https://example.com/parser/pull/87) comment

## Shape rules

- Delta only. Unchanged blockers are omitted after the first report of the day.
- No fix explanation, candidate reasoning, or local-check detail until the user asks for more.
- A blocker needing the user goes first in the message, above the item lines.
