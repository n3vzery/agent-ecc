# Contributing

English is the canonical language of this repository. Skills, rules, and templates are written in English, and issues and pull requests are discussed in English. Language-specific text belongs in a locale pack under `locales/`, written in that language.

## Proposing a skill

A skill here is a playbook distilled from real work, not a list of good intentions. Before proposing one, be able to answer:

- What mistake or friction does it prevent, and how often did that actually happen?
- Which concrete checks or steps does it add that a capable agent would not do by default?
- Where was it used, and what changed after it was adopted?

Keep a skill focused on one job. Write it as direct instructions an agent can follow, with the reason beside the rule where the reason is not obvious. One folder per skill under `skills/`, with a `SKILL.md` whose frontmatter `name` matches the folder and whose `description` says in one or two sentences when to use it. Add the skill to the table in [README.md](README.md).

## Proposing a locale pack

Copy the shape of an existing pack, for example [locales/en](locales/en/README.md): a `README.md` for answering a person in that language and a `reports.md` for report templates and state wording. Do not translate the skills. A locale pack covers only what genuinely depends on language: answer style, punctuation, forms of address, and report phrasing. Start the pack with a short English header saying it is a locale pack and the core stays English.

## Hard rules

- No em dash character (U+2014) anywhere in the repository, and no en dash character (U+2013) either. Use a hyphen, a comma, or a colon. Refer to the characters by codepoint when you must mention them. See [rules/punctuation.md](rules/punctuation.md).
- No personal data: no email addresses, wallet addresses, chat or account identifiers, private project names, or facts about a specific user. Generalize the mechanism, keep the example invented.
- No installers, hooks, or scripts that run on install. This repository installs by copying folders.
- Code and comments are in English. Non-English text lives only inside its locale pack.
- Commit titles: imperative and capitalized, 50 characters is the target and 72 is the hard ceiling, no final period. Conventional Commits only where a repository uses it or generates its changelog automatically. The body explains why, wrapped near 72 characters, as a paragraph plus bullets only for parallel changes, with a Fixes #N trailer as the last paragraph when there is an issue.
