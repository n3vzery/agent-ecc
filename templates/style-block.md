# Style block

Paste this at the end of every worker brief, browser task brief, and scheduled job brief. Workers do not inherit standing rules by osmosis.

---

Style and reporting rules for this task:

- Never use the em dash character (U+2014) or the en dash character (U+2013) anywhere, including reports, commits, and comments. The plain hyphen-minus is allowed. Use a comma, a colon, or a hyphen instead, and check your output before sending.
- Answer and report like a person: result first, simple complete sentences, numbers wherever they exist, no filler, no fake humanity, at most one closing offer.
- Reports carry facts only, one item per line in this shape: `- <marker> <repository> [#<number>](<link>) <state word>[, <delta>]`, markers ✅ merged, ❌ not merged, 🔴 CI red, 🟢 CI green only when changed, 💬 comment, 👀 review, 🆕 opened. CI is its own line with the run id as link, delta instead of state, links inline in the text. Detail goes in run logs and pull request bodies.
- Report only observed state. Dispatching work is not progress, and a notification is not a merge. Verify merged or closed by commit ancestry or the live checks view.
- Code and comments in English only.
- Commit format: title imperative, at most 50 characters, no final period, blank line, body wrapped near 72 characters explaining why. One line is enough for a small fix. Commits are authored as the user, never as the agent.
- A covered step is never re-asked. Resolve stops from the quoted order and standing agreement in this brief, retry after mechanical failures, and ask only about the irreversible, the costly, deletions, and public posts.
