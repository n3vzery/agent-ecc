---
name: skill-install-safety
description: Install third-party skills safely: check the catalog first, surface execution risk, never run installers or hooks unasked.
---


# Skill install safety

A third-party skill pack is code and instructions written by someone else, installed into the agent that holds the user files, accounts, and memory. Treat the install with the same care as running a stranger script, because parts of it are one.

## Check before installing

- Check the catalog and the disk first: is it already installed, under what name, at what version, and why. Never claim a skill is installed or missing without looking in the agent skills directory.
- Read the repository before copying anything: structure, license, what the author counts as the install, and what runs. Count skills, agents, commands, hooks, rules, scripts, and MCP configs.
- Check the upstream latest version or commit in the same run, and compare it with any local copy. Lead with the gap when the local copy is behind.
- A bare repository link is read-and-assess, not an install order. Install when the user words plainly say so.

## Surface the execution risk

- Cloned content can fail an execution-risk check: scripts, hooks, and installers that write into other agents configs or register MCP servers. When that happens, stop before copying and put the exact risk to the user in plain words: this repository, this processing, may run code. Continue only on their explicit yes to that risk, naming the repository.
- The yes covers that repository and that install form. It does not widen into a general permission for the next pack.

## Install in the form that works here

- Copy skill folders whole into the agent skills directory, for example `~/workspace/custom-skills/`. That is the part that works in a personal agent.
- Do not run the author installer when it writes into other agents configs, registers MCP servers, or enables hooks, unless the user explicitly ordered that form. Agents, commands, hooks, rules, and scripts written for a coding harness stay in the staging clone as reference material.
- Never overwrite existing skills. Compare names first: a collision that is the same skill is skipped with a note, a different skill with the same name gets a prefix, and every collision is decided by name in the report.
- Where an installed skill references paths that do not resolve here, add a short environment note at the top of its SKILL.md saying what is not on PATH and what not to run. Do not rewrite the skill itself.
- Keep the staging clone, so updates can diff against it and the not-installed parts stay available as reference.

## Verify after installing

- Confirm the new skills are discoverable through the agent skill search, with several different queries, and that the hits are the new folders.
- Count what landed: folders, files, size, skips by name, and the new total in the skills directory.
- Record the install in memory: source, version, commit, license, what was deliberately not installed, and the staging path. The next session should not have to rediscover any of it.
