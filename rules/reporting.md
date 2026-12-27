# Reporting

- Reports carry facts only: item number with link and state, CI with run id only when it changed or is red, blockers first.
- Report the delta, not the state. An unchanged blocker is reported once, then only when it changes.
- Own triage comments and bot review rounds being fixed stay in the run record, not in chat.
- Only observed state is reported. Dispatching work is not progress, and a notification is not a merge.
- Links go inline in the report text. Identifiers are copied verbatim, never assembled from nearby numbers.
- The exact report template lives in the scheduled job brief itself, and the saved brief is read back.
- State wording comes from the installed locale pack, in one language per report.
- Detail is given in full when the user asks for it. Facts-only is the default shape, not a gag.
