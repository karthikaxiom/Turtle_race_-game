# Quality Gate and Review Sign-off Guide

## Purpose

This guide describes a practical, evidence-based quality gate for reviewing changes to the Turtle Race repository. It helps maintainers decide whether a proposed change is sufficiently understood, reviewed, and verified for its intended scope. It does not claim that the repository has an automated CI pipeline, release service, or production approval system.

## Source of truth

The current `main.py` defines implemented behavior. Documentation provides explanation and review aids, but must not override the source. A quality gate should identify the exact revision under review and distinguish source facts, manual observations, and assumptions.

## Quality gate principles

1. Review the change that actually exists, not only the intention described in a proposal.
2. Keep acceptance criteria specific, observable, and proportionate to the change.
3. Require evidence for claims of successful verification.
4. Review risk and scope before selecting tests.
5. Record limitations and unverified areas explicitly.
6. Keep approval separate from implementation and verification ownership where practical.
7. Do not treat a clean diff or successful commit as proof of runtime correctness.
8. Make the final disposition traceable to the evidence considered.

## Gate record

A concise gate record should identify the change, base and candidate revisions, scope, affected behavior or documentation, acceptance criteria, reviewer, verification evidence, unresolved risks, exceptions, decision, and decision date. Mark unavailable information as unknown rather than inferring it.


## 01. Change classification

Classify the proposal as a behavior change, defect correction, documentation update, dependency or environment adjustment, or repository maintenance task. A proposal may span categories; list each affected area rather than forcing a mixed change into one label.

## 02. Scope statement

Describe what is changing and what is intentionally not changing. Name the relevant files and workflows. A narrow scope statement helps reviewers detect unrelated edits and prevents an incidental cleanup from expanding the acceptance boundary.

## 03. Revision identity

Record the base revision and candidate commit SHA. If the working tree contains uncommitted changes, state that the candidate is not fully represented by the commit. Ensure the reviewer is examining the same revision used for verification.

## 04. Acceptance criteria

Write criteria as observable outcomes. Avoid vague phrases such as 'works correctly' or 'improves quality'. State the scenario, expected result, and any relevant boundary condition so a reviewer can determine whether each criterion has evidence.

## 05. Requirement traceability

Connect each acceptance criterion to the request, issue, or documented need that motivated it. If no formal issue exists, retain a short rationale. Traceability should clarify intent, not create a claim that a requirement has been formally approved.

## 06. Risk assessment

Consider the likelihood and consequence of an unintended effect, the number of affected paths, reversibility, and the quality of available evidence. Record the reasoning behind a high, medium, or low risk label instead of assigning a label without explanation.

## 07. Change impact map

Trace the proposed edit to the behavior, documentation, inputs, outputs, and neighboring workflows it may affect. For code changes, inspect relevant control flow in source. For documentation changes, inspect navigation, terminology, and references to implementation.

## 08. Dependency review

Identify dependencies introduced, removed, upgraded, or newly relied upon. Check whether the change alters installation or runtime prerequisites. If no dependency changes are involved, record that the dependency surface was reviewed and unchanged.

## 09. Dependency review

Identify dependencies introduced, removed, upgraded, or newly relied upon. Check whether the change alters installation or runtime prerequisites. If no dependency changes are involved, record that the dependency surface was reviewed and unchanged.

## 10. Compatibility considerations

Consider the Python and graphical runtime context documented by the repository. Do not claim compatibility across operating systems or versions without evidence. Record the specific environments actually reviewed and any untested combinations.

## 11. Documentation alignment

Check whether the change makes existing documentation inaccurate or incomplete. Update canonical pages where needed, avoid duplicating an existing explanation, and ensure dated maintenance notes are not presented as current behavior specifications.

## 12. Review preparation

Provide reviewers with the change summary, scope, relevant source locations, acceptance criteria, known limitations, and verification performed. A reviewer should not need to infer the intended outcome from commit messages alone.

## 13. Diff inspection

Inspect the complete diff for accidental edits, unrelated formatting changes, generated artifacts, secrets, and unexpected file additions or removals. Confirm that the diff corresponds to the stated scope and that no protected file was changed unintentionally.

## 14. Source-led review

For behavior changes, compare the candidate implementation with the current source behavior. Trace the affected statements and their surrounding conditions. Avoid approving a description or proposed design without checking the actual implementation.

## 15. Documentation-led review

For documentation-only changes, check factual accuracy against source, page purpose, headings, link targets, terminology, readability, and index placement. Documentation should explain the implementation without silently redefining it.

## 16. Reviewer independence

Where practical, have someone other than the author review the change. If independent review is unavailable, state who performed the self-review and avoid implying that a separate approval occurred.

## 17. Review comments

Make comments actionable by identifying the relevant location, concern, and expected resolution. Distinguish blocking correctness or safety concerns from optional style suggestions. Record how material comments were resolved.

## 18. Blocking findings

A blocking finding is an issue that prevents the change from meeting an acceptance criterion or introduces an unacceptable risk. Describe the evidence and the condition that must be satisfied before the gate can pass.

## 19. Non-blocking findings

Record minor improvements separately from release-blocking issues. A non-blocking item should still have a clear disposition: accepted as-is, deferred with rationale, or tracked for later work. Do not hide unresolved concerns in informal discussion.

## 20. Verification plan

Select checks based on the changed paths and risks. Specify the command, manual sequence, or inspection method before execution when practical. The plan is a proposal until results are recorded; do not report planned checks as completed.

## 21. Static inspection

Use source and diff inspection to identify syntax, control-flow, naming, and consistency concerns. Static inspection can support review but does not establish that a graphical application starts or behaves correctly at runtime.

## 22. Runtime verification

When the change affects runtime behavior, execute the relevant application scenario in an available supported environment. Record the environment, steps, expected result, observed result, and any inability to execute due to missing graphical or system prerequisites.

## 23. Manual scenario coverage

Choose representative normal, boundary, and failure scenarios related to the changed behavior. Explain why the selected scenarios provide useful coverage. Do not call a small sample exhaustive unless the complete scenario space has actually been evaluated.

## 24. Regression selection

Identify adjacent behavior that could be affected by the change and select focused regression checks. For example, changes near input handling may warrant checking cancellation and unsupported values as well as the primary valid input path.

## 25. Evidence quality

Evidence should be relevant, attributable to a revision, and sufficient to support the claim. Preserve useful command output or observations. Avoid screenshots or logs that omit the context needed to interpret them.

## 26. Verification result labels

Use precise labels such as passed, failed, blocked, not run, or inconclusive. Include the reason for blocked or inconclusive checks. A test that could not be run must never be reported as passed.

## 27. Known limitations

List material untested environments, incomplete scenarios, flaky observations, and assumptions. Explain whether each limitation affects the gate decision. Do not bury a known limitation in a general statement that testing was successful.

## 28. Defect handling

If verification reveals a defect, record the reproduction and impact, then decide whether to revise the candidate or defer the defect with an explicit rationale. Re-run affected checks after a correction rather than relying on evidence from the earlier candidate.

## 29. Security and privacy review

Check changed content for credentials, private user data, unnecessary personal information, and unsafe instructions. Share only the minimum diagnostic details needed. If the change touches sensitive handling, identify what was reviewed and what remains outside scope.

## 30. Accessibility and usability

Where user-facing prompts or graphical behavior change, consider clarity, readable output, keyboard interaction, and understandable error or completion states. Record the checks performed and do not claim assistive-technology compatibility without direct evidence.

## 31. Approval criteria

A gate may pass when scope is understood, acceptance criteria have supporting evidence, material findings are resolved or explicitly accepted, and remaining risks are documented. The criteria should be applied consistently rather than adjusted after results are known.

## 32. Conditional approval

If approval depends on a follow-up action, state the condition, owner, and point at which it must be verified. A conditional decision is not equivalent to an unconditional pass and should not be described as such in release communication.

## 33. Rejection and rework

When a change does not pass, explain which criteria remain unmet and what evidence or revision is needed. Keep the decision focused on the change rather than the author. Rework should return through the relevant review and verification steps.

## 34. Exception handling

If a normal check cannot be completed or a review requirement is waived, record who accepted the exception, why it was necessary, the risk introduced, and any compensating check. Do not invent an authority or approval process that the project does not define.

## 35. Sign-off record

Record the decision, reviewer identity or role, candidate revision, date, criteria considered, evidence references, unresolved items, and any conditions. Keep the record concise enough to maintain but detailed enough to reconstruct the reasoning.

## 36. Handoff after approval

After approval, communicate the accepted scope, revision identity, verification summary, known limitations, and follow-up owners. Ensure the person receiving the change understands what was and was not validated.

## 37. Post-change observation and re-review

If follow-up observation is appropriate, state what symptom or outcome should be watched and how a report should be captured. Reopen the gate when the candidate changes materially, new evidence invalidates an earlier result, a blocking issue appears, or the intended scope expands. Do not imply that monitoring or telemetry exists unless it is actually configured.

## 38. Gate closure checklist

Before closure, confirm revision identity, scope, acceptance criteria, impact review, diff inspection, review findings, verification outcomes, limitations, exception rationale, and sign-off are recorded. Ensure the documentation index points to the canonical guide and contains no duplicate entry.
