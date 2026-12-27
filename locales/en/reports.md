# English report wording

Locale pack for agent-ecc, English. The core stays English, this file fixes the exact report phrasing.

## State wording

- Merged: `merged`, with a check mark where markers are used: `#1688 merged` or the same line with the marker before the word.
- Not merged: `not merged`. Never shorten it to a bare "closed" when the point is that the change did not land.
- Open, closed, comment, review: use those plain words.
- CI: `CI green, run <id>` and `CI red, run <id>`, only when CI changed or is red, with the run link inline.

## Shape

- One line per item: number with link, state, CI only when it changed or is red.
- Delta only. Unchanged blockers are omitted after the first report of the day.
- No fix explanation, candidate reasoning, or local-check detail until the user asks for more.
- A blocker needing the user goes first in the message.
