# Reporting

- Reports carry facts only, one item per line, in this fixed shape: `- <marker> <repository> [#<number>](<link>) <state word>[, <subject>][, <delta that matters>]`. The marker leads the line, the repository name repeats on every line with no grouping headings, and several items never share one line. The subject is an optional 3 to 5 words after the state word, only when the number alone does not say what the item is about.
- Sort lines by severity: blockers and 🔴 first, then ❌, then ✅ and the rest.
- The marker set is fixed: ✅ merged, ❌ not merged or closed without merge, 🔴 CI red, 🟢 CI green only when it changed, 💬 comment, 👀 review, 🆕 opened. A CI line reads `- <marker> <repository> CI red, run [<run id>](<link>)`, failing job named when red.
- Blockers that need the user go first, above the item lines.
- Report the delta, not the state. An unchanged blocker is reported once, then only when it changes.
- Own triage comments and bot review rounds being fixed stay in the run record, not in chat.
- Only observed state is reported. Dispatching work is not progress, and a notification is not a merge.
- Links go inline in the report text. Identifiers are copied verbatim, never assembled from nearby numbers.
- The exact report template lives in the scheduled job brief itself, and the saved brief is read back.
- State wording comes from the installed locale pack, in one language per report.
- Detail is given in full when the user asks for it. Facts-only is the default shape, not a gag.
