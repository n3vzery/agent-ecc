---
name: no-em-dash
description: Never use the em dash character U+2014 anywhere; use a hyphen, comma, or colon, and check output before sending.
---


# No em dash

Never use the em dash character (U+2014) anywhere: not in chat, reports, commit messages, pull request text, comments, documentation, code, or code comments. The en dash character (U+2013) is out as well. The plain hyphen-minus character is fine and is the replacement of choice.

This rule exists because the em dash is the most visible fingerprint of generated text, and because a user who bans it will spot every single leak. One leak costs more trust than the punctuation ever bought.

## Replacements

- Parenthetical aside: use commas. "The build, which runs on the hosted runner, takes an hour."
- Stronger break or an explanation: use a colon. "One rule matters here: check the live page first."
- Range or compound: use a hyphen. "Pages 10-20", "first-time contributor".
- Two full thoughts: use a period and start a new sentence. This is usually the best fix, because the em dash was hiding a sentence boundary.

## Enforcement

- Check your output before sending. Scan the final text for U+2014 and U+2013, including quoted text, headings, and alt text.
- Put this rule in every worker brief, browser task brief, and scheduled job brief, in the style block at the end. Workers do not inherit your standing rules by osmosis, and a rule that lives only in your notes leaks through every delegate.
- When editing existing text that contains the character, replace it as part of the edit instead of preserving it for consistency.
- In code, string literals shown to the user follow the same rule. Identifiers never contained it anyway.
- When you must mention the character itself, name it by codepoint, U+2014, instead of printing the glyph.

## Scope note

This is a house style, not a law of typography. If your user explicitly wants em dashes, drop the rule for that user and say so in their standing instructions. What you must not do is apply it halfway.
