# Scheduled job template

Job: <name>
Cadence: <interval or time, and who chose it>
Owner chat: <where reports go>

User order, verbatim (<date and time>): "<exact words>"

Authorization scope, seeded before the first run: <clone, build, test, commit, push, pull request, site actions, and the machine and account they run on. Covered steps run without a fresh yes.>

Work selection: <evidence gate: linked issue or reproduced defect with file and line, maintainer agreement or unambiguous defect, verification stated. An empty run is a normal result and is preferred over plan-filling work.>

State and watermark: <file path, what counts as new, what was already processed>

Report template, exact: <item number with link and state in the locale pack wording, CI green or red with run id only when changed or red, no fix explanation, silence for own triage comments and bot review rounds. Delta only: unchanged blockers are omitted after the first report of the day.>

Failure handling: <what a red run triggers at once, who fixes it, what is reported before the user asks>

<insert templates/style-block.md here>
