# User Feedback and Issue Reporting Guide

## Purpose

This guide defines a practical, evidence-led way to collect feedback and report issues for the Turtle Race project. It helps users describe what they expected, what they observed, and how maintainers can reproduce the difference without assuming that every surprising outcome is a defect.

## Scope and source of truth

The current implementation in `main.py` is authoritative for program behavior. This guide covers feedback intake, issue description, reproduction, evidence, triage, communication, and closure. It does not change runtime behavior or establish a support promise for untested environments.

## 1. Separate feedback from defects

A suggestion, usability concern, question, and reproducible defect are different report types. Label the report according to the user's intent and available evidence. A feature request can be valuable without indicating that the current program is malfunctioning.


## 2. Start with the user's goal

Ask what the user was trying to accomplish when the observation occurred. The same visible result may be expected behavior in one workflow and a usability problem in another. Preserve the user's description before translating it into technical terminology.


## 3. Capture expected behavior

Record the expected result in concrete terms, including the action that should lead to it. Avoid vague statements such as “it should work”; describe the screen, dialog, movement, message, or shutdown outcome the reporter anticipated.


## 4. Capture observed behavior

Write down what actually happened, in sequence. Include visible messages, whether a window appeared, whether input was accepted, and whether the process remained open. Keep observations separate from explanations or suspected causes.


## 5. Record the source revision

Include the exact commit SHA or release identifier used during the report. Behavior can change between revisions, so a branch name alone may not identify the code that produced the observation.


## 6. Record the launch method

State whether the script was launched from a terminal, IDE, file manager, virtual environment, or remote session. The launch method can affect interpreter selection, working directory, and graphical-session access.


## 7. Record environment details

Capture operating system and release, Python version, interpreter path, and relevant desktop or remote-session context. Include only details needed to reproduce the report and redact personal paths or account names when sharing publicly.


## 8. Provide minimal reproduction steps

List the smallest sequence of actions that consistently produces the observation. Number steps in the order performed, avoid combining multiple actions in one step, and note any prerequisite state.


## 9. Include input values

For input-related reports, record the exact value entered, including capitalization, leading or trailing spaces, and whether the dialog was cancelled or left empty. These details matter because the current program compares the lowercased input without trimming whitespace.


## 10. Describe race conditions observed

For movement or winner reports, note the observed turtle color, whether multiple result messages appeared, and whether the outcome repeated across runs. Random movement means different winners across separate runs are not, by themselves, evidence of a defect.


## 11. Distinguish expected random variation

The movement amount is randomly selected on each turn. A single run cannot establish a deterministic winner or fixed duration. Report a suspected movement defect with repeated observations and a clear description of what appears inconsistent with the source.


## 12. Capture error output

Copy the complete traceback or terminal output when available. Preserve the first exception line and the stack context; paraphrasing an error can remove details needed to identify whether failure occurred during import, screen creation, input, or execution.


## 13. Capture screenshots carefully

A screenshot can clarify a visual issue, but it should show only the relevant application state. Avoid including private notifications, unrelated windows, personal information, or credentials. Add a short caption explaining what the image demonstrates.


## 14. Record frequency and impact

State whether the issue happens every time, intermittently, or only once, and describe its practical impact. Distinguish a cosmetic concern from a blocker that prevents the user from starting or completing the race.


## 15. Identify workarounds

Record any workaround the reporter used and whether it consistently helped. A workaround is useful diagnostic evidence, but it does not prove the underlying cause or replace a proper resolution.


## 16. Avoid premature root-cause claims

Use neutral language such as “observed symptom” until evidence supports a cause. A missing window may relate to the display environment; it should not immediately be attributed to race logic or a particular dependency.


## 17. Check existing documentation

Before filing a new report, review the relevant lifecycle, input, movement, output, and environment documentation. If the behavior is already documented, link the specific explanation and report any remaining confusion or mismatch.


## 18. Search for duplicate reports

Look for reports describing the same symptom, revision, and reproduction steps. If a likely duplicate exists, add new evidence to the existing discussion rather than fragmenting investigation across multiple reports.


## 19. Use a focused title

Write a concise title that names the symptom and, where useful, the affected environment or stage. Avoid conclusions in the title unless the cause has been established.


## 20. Keep one issue per report

When unrelated symptoms occur together, create separate reports or clearly separated sections with independent reproduction steps. This allows each issue to be triaged, assigned, verified, and closed on its own evidence.


## 21. Triage severity consistently

Assess severity by user impact and reproducibility, not by emotional wording. A launch blocker affecting the intended workflow deserves different priority from a minor wording or layout suggestion.


## 22. Define report status

Use clear states such as received, needs information, reproducible, under investigation, planned, resolved, or closed. Explain what each status means in the project's chosen tracker and avoid implying that a status guarantees a delivery date.


## 23. Ask for missing information

When details are insufficient, ask focused questions tied to the reproduction gap. Request only necessary environment or input information, and explain why it is needed rather than asking the reporter to share broad system dumps.


## 24. Protect private information

Do not request passwords, access tokens, private keys, or unrelated personal records. Review logs and screenshots for secrets before sharing them. If sensitive material is posted, follow the repository's established process for removing or rotating it.


## 25. Communicate investigation findings

Summarize the evidence checked, the source revision reviewed, and what remains uncertain. Distinguish a source-level explanation from a behavior reproduced in a live environment.


## 26. Verify a proposed resolution

Re-run the original reproduction steps against the candidate revision and record the result. Add a regression check when practical, and verify that the change did not alter unrelated documented behavior.


## 27. Close with a traceable outcome

A closure note should state whether the report was fixed, explained as expected behavior, declined, or could not be reproduced. Link the relevant change or documentation and preserve any remaining limitation.


## 28. Maintain feedback quality over time

Periodically review open reports for stale requests, missing owners, duplicate discussions, and outdated reproduction details. Update links and status notes so future contributors can understand the history without reconstructing it from scattered comments.


## 29. Reusable report template

A concise report can use this structure: **Summary:** one-sentence symptom. **Revision:** exact commit. **Environment:** operating system and Python version. **Steps:** numbered reproduction. **Expected:** intended result. **Observed:** actual result. **Frequency and impact:** how often and how seriously it occurs. **Evidence:** sanitized traceback or screenshot. **Workaround:** any temporary path. Leave unknown fields explicitly marked as unknown rather than guessing.
