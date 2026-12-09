# Incident Communication and Escalation Guide

## Purpose

This guide provides a consistent, evidence-led way to communicate unexpected behavior, interruptions, suspected defects, and maintenance incidents involving the Turtle Race application. It is a process reference, not a claim that the repository has a production incident-management service, telemetry pipeline, or automated alerting system.

## Scope and authority

Use the current `main.py` as the authority for implemented behavior. Use the maintained documentation to understand expected behavior and review boundaries, while checking source before treating a description as current. This guide does not authorize code changes, changes to runtime behavior, or claims that an incident has been reproduced when it has only been reported.

## Operating principles

1. Preserve the exact report before interpreting it.
2. Separate observed facts from assumptions and possible causes.
3. Record the revision and environment associated with each observation.
4. Prefer the smallest safe reproduction over speculative experimentation.
5. Protect personal information and avoid publishing secrets or private machine details.
6. Escalate based on user impact, uncertainty, and risk—not on dramatic wording.
7. Keep status messages accurate, dated, and understandable to their audience.
8. Close the communication loop with a verified outcome or an explicit unresolved status.

## Incident record minimum

Every tracked incident should have a short identifier, report date, reporter or source (where appropriate), concise symptom, affected workflow, revision identifier, environment summary, reproduction status, impact assessment, current owner, next action, and latest update time. Mark unavailable details as unknown rather than filling gaps by guesswork.


## 01. Intake and acknowledgement

Acknowledge receipt without promising a fix or timeframe that has not been established. Restate the symptom in neutral language, confirm what information will be reviewed, and give the reporter a clear next update point when one can be responsibly estimated. The acknowledgement is not a diagnosis.

## 02. Severity and priority

Describe severity through concrete consequences: whether the application can start, whether the reported workflow is blocked, whether the effect is repeatable, and whether a safe workaround exists. Keep severity separate from scheduling priority; a high-impact report may still need investigation before a change is selected.

## 03. Impact statement

Record who or what is affected, which operation is affected, the observed scope, and any known workaround. Avoid broad statements such as 'the application is broken' when the evidence only establishes a single failed launch or one input scenario.

## 04. Evidence preservation

Preserve the original wording, relevant terminal output, screenshots, and reproduction notes before changing the environment. Keep evidence tied to a revision and observation time. Do not edit screenshots or logs in ways that alter the underlying meaning.

## 05. Revision identification

Capture the branch and commit SHA used during the observation. If the report concerns a locally modified checkout, record that fact and distinguish committed source from uncommitted changes. A report without revision identity should remain explicitly revision-unknown.

## 06. Environment summary

Record only environment details relevant to the symptom, such as operating system, Python version, graphical session availability, and dependency state when known. Avoid collecting unrelated device identifiers or personal account details.

## 07. Reproduction status

Use explicit states: not attempted, attempted but inconclusive, reproduced, not reproduced, or blocked by missing prerequisites. Include the exact steps and observed result. A failure to reproduce does not prove that the original report is invalid.

## 08. Minimal reproduction

Reduce a reproduction to the smallest sequence that still demonstrates the reported behavior. Change one variable at a time and preserve the original case separately. Do not silently replace the reporter's steps with a different scenario and call it the same reproduction.

## 09. Expected versus observed behavior

State the expected result using current source or maintained behavior documentation, then state what actually happened. If the expected behavior is uncertain or documentation conflicts with source, flag that uncertainty before classifying the report as a defect.

## 10. Diagnostic boundaries

Use diagnostics that are proportionate to the report and do not imply capabilities the project does not provide. Distinguish direct source inspection, a manual runtime observation, and a hypothesis. Do not describe an unrun test as passed.

## 11. Startup and prerequisite reports

For startup reports, capture the command used, working directory, interpreter selection, dependency availability, and any visible error text. Check the documented Python and graphical runtime prerequisites before attributing the symptom to application logic.

## 12. Input and prompt reports

For prompt or input reports, preserve the entered value category without exposing sensitive content. Record whitespace, casing, empty input, cancellation, or unsupported values only when relevant to the reproduction. Compare the observation with the current input handling in source.

## 13. Movement and timing reports

For movement or timing reports, distinguish expected randomness from a repeatable defect. Record the scenario, observed ordering, and whether the same result recurs across attempts. Do not infer a deterministic failure from one random run.

## 14. Output and shutdown reports

For output or shutdown reports, identify the surface where the symptom appears: terminal text, graphical window, result branch, or close interaction. Record whether the application remains responsive and what action preceded the observation.

## 15. Workaround assessment

A workaround must be tested or clearly labelled as unverified. Document its prerequisites, limitations, and any side effects. Do not recommend deleting files, changing global settings, or altering source as a routine workaround without an explicit safety review.

## 16. Privacy and safe sharing

Remove passwords, access tokens, private paths containing personal names, and unrelated personal data from shared reports. Keep the minimum technical context needed to investigate. If sensitive evidence was shared publicly, restrict further circulation and follow the repository owner's available remediation process.

## Maintaining this guide

Review this guide when repository workflows, ownership expectations, or communication channels materially change. Keep the process guidance separate from behavioral specifications, update the documentation index when the canonical page moves, and remove obsolete advice rather than accumulating conflicting instructions. Each future revision should be checked for duplication, unsupported operational claims, and consistency with the current source and contribution guidance.

## 17. Escalation triggers

Escalate when impact is unclear but potentially significant, the issue affects multiple documented workflows, evidence suggests data loss or unsafe behavior, a workaround is unavailable, or investigation requires permissions beyond the reporter's role. Explain the trigger rather than merely forwarding the report.

## 18. Escalation package

Send the receiving maintainer a concise summary, impact, revision, environment, reproduction steps, evidence references, work already attempted, unresolved questions, and the decision needed. A complete handoff should allow the next person to continue without reconstructing the entire conversation.

## 19. Ownership and handoff

Assign one current owner for coordination, even when several people contribute. At handoff, state what is known, what remains unknown, the next concrete action, and who will communicate with the reporter. Avoid ambiguous ownership such as 'the team is looking at it'.

## 20. Status vocabulary

Use consistent status terms such as received, triaging, investigating, reproduced, fix proposed, verification pending, resolved, closed, or unable to reproduce. Define any project-specific status locally and avoid moving a report to resolved merely because a code change was committed.

## 21. Update cadence

Provide updates when the status materially changes, when a promised checkpoint arrives, or when an investigation is blocked. If there is no new finding, say so briefly and identify the next review point rather than implying progress that has not occurred.

## 22. Audience-aware communication

Keep reporter updates focused on impact, current status, workaround, and next step. Keep maintainer notes technically detailed enough for reproduction and review. Public release notes should contain only confirmed, relevant outcomes and should not expose private reporter details.

## 23. Change authorization

An incident report is not automatic approval to modify source. Before changing behavior, define the intended correction, identify affected control-flow paths, review the change boundary, and follow the repository's contribution and review expectations. Documentation-only work must remain clearly separated from a behavior fix.

## 24. Verification after a change

Verify the reported scenario against the candidate revision and check nearby behavior that could regress. Record the exact command or manual steps, environment, outcome, and limitations. If verification cannot be performed, state that clearly and do not label the issue fully resolved.

## 25. Regression watch

After a proposed resolution, review related startup, input, movement, output, and shutdown behavior where relevant. The breadth of the check should match the impact and code path touched; avoid claiming exhaustive coverage from a narrow manual check.

## 26. Closure criteria

Close only when the disposition is documented, the reporter-facing summary is accurate, relevant evidence is retained safely, and any follow-up work has an owner. If the issue is deferred or cannot be reproduced, close the current investigation with that explicit disposition rather than calling it fixed.

## 27. Reopening and recurrence

Reopen or create a linked follow-up when new evidence changes the understanding, the symptom recurs on a different revision, or the stated resolution does not hold. Preserve the earlier record and explain what new observation justifies renewed investigation.

## 28. Trend review and final checklist

Periodically group reports by affected workflow, environment, and recurring symptom. Use trends to identify documentation gaps or areas needing stronger manual checks, but do not infer a root cause from frequency alone. Before finalizing a record, confirm that the symptom is factual, impact is bounded, revision and environment are identified or marked unknown, reproduction status is explicit, evidence is safe to share, ownership is clear, escalation rationale is recorded, and the final disposition matches the verification performed.
