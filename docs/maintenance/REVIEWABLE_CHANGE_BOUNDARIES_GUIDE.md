# Reviewable Change Boundaries Guide

This guide defines how to keep a proposed repository change small enough to understand, verify, and review. It complements the source-led behavior pages: it does not authorize a code change, replace inspection of `main.py`, or claim that a check was run.

The central principle is to make the change boundary explicit before editing. A reviewer should be able to identify the requested outcome, the files that may change, the behavior that must remain stable, the evidence that supports the result, and the conditions that would require stopping or expanding the review.

Use this guide for maintenance proposals, documentation updates, defect investigations, and handoffs. Treat every statement about current program behavior as provisional until checked against the target revision.

## 1. State the requested outcome

Rewrite the request as one observable outcome. Separate the desired result from a proposed implementation so that review can consider alternatives without losing the original need. If the outcome cannot be stated clearly, pause and clarify before changing files.

## 2. Identify the target revision

Record the branch and commit SHA being reviewed. A branch name can move; the SHA identifies the exact source snapshot. Recheck the target if another contributor may have updated the branch during the work.

## 3. Establish the baseline

Inspect the relevant source, documentation, and repository guidance before editing. Record only facts needed to understand the proposal, and distinguish direct source facts from assumptions or prior observations.

## 4. Define the in-scope files

List the files that are allowed to change and explain each file's role. A file should not be included merely because it is nearby or convenient. Keep generated, unrelated, and user-specific files outside the boundary.

## 5. Name explicit exclusions

Record what must not change: unrelated modules, public interfaces, runtime behavior, configuration, or protected files. Explicit exclusions make accidental scope expansion visible during review.

## 6. Separate outcome from implementation

Describe what a user or maintainer should observe independently of the code or wording chosen to achieve it. This prevents a preferred implementation from being mistaken for the requirement itself.

## 7. Map the behavior surface

Trace the relevant inputs, state, control flow, outputs, and shutdown effects. Use the maintained lifecycle and focused behavior pages as navigation, then verify the actual statements in the target source.

## 8. Identify invariants

List the properties that should remain true throughout the change. Examples include participant ordering, input interpretation, finish-condition semantics, and the documented boundary between setup and execution. Confirm each invariant from source.

## 9. Mark uncertain assumptions

Label anything not established by the target revision as an assumption. Assign a way to resolve it or exclude it from the claim. Do not turn an untested expectation into a documented fact.

## 10. Bound the risk

Consider the size of the affected behavior surface, reversibility, user visibility, and difficulty of detecting regressions. Use the smallest change that satisfies the outcome; a small diff is useful only when it is also understandable.

## 11. Define acceptance criteria

Write criteria that can be answered with evidence: what action is taken, what result is expected, and what would count as failure. Avoid vague criteria such as 'works correctly' or 'looks good' without an observable condition.

## 12. Choose proportionate verification

Select checks that match the changed surface. Documentation-only work needs link, wording, and source-consistency review; runtime changes may need focused manual or automated checks. Never imply that an unrun check passed.

## 13. Record the environment

For runtime observations, capture relevant Python version, operating system, graphical session, and dependency context. Include only details that affect reproducibility; omit personal paths, credentials, and unrelated machine data.

## 14. Keep evidence attached to claims

For each important conclusion, identify its supporting source location, command output, screenshot, or repeatable observation. Evidence should support the exact claim being made, not merely show that some activity occurred.

## 15. Distinguish expected and observed results

Write the expected result before recording the observation. Then state what actually happened, including differences. This prevents hindsight from silently changing the acceptance criterion.

## 16. Review boundary conditions

Check relevant empty, invalid, minimum, maximum, repeated, and near-threshold cases when the behavior exposes such boundaries. Choose cases from the source logic rather than inventing unsupported input paths.

## 17. Preserve ordering semantics

When a change touches loops, callbacks, or sequential operations, inspect what happens before and after the modified statement. A seemingly local edit can alter which later operations still execute in the same pass.

## 18. Protect randomness claims

If behavior uses randomness, distinguish fixed setup from variable outcomes. Do not promise a particular sequence unless the source or a controlled test establishes a deterministic condition.

## 19. Review user-facing wording

Check prompts, labels, messages, and documentation for clarity and consistency. Wording should describe actual behavior and should not imply unsupported capabilities, guarantees, or error recovery.

## 20. Check navigation impact

When adding or moving a documentation page, update its canonical index once and verify relative links. Avoid creating competing pages that describe the same behavior without a clear ownership distinction.

## 21. Avoid unrelated cleanup

Do not combine formatting, renaming, refactoring, or broad restructuring with a focused maintenance task unless each is necessary and independently justified. Separate unrelated work so reviewers can accept or reject it cleanly.

## 22. Make the diff explain itself

Use focused commit messages and changes that tell a coherent story. Remove temporary notes, duplicated paragraphs, accidental whitespace churn, and intermediate artifacts that do not belong in the repository.

## 23. Reassess scope when evidence disagrees

If investigation reveals that the requested boundary is insufficient, stop and explain the mismatch. Propose a revised scope and obtain agreement when the expansion changes risk, protected files, or expected behavior.

## 24. Handle defects as separate findings

Record each defect with a concise symptom, reproduction conditions, expected result, observed result, and evidence. Do not silently fold unrelated defects into the original change.

## 25. Document limitations honestly

State what could not be checked and why. A limitation is not a pass or a failure; it is context that helps the next reviewer understand the confidence and remaining work.

## 26. Verify documentation against source

Check that descriptions, examples, and links match the target revision. Where behavior is ambiguous, prefer a qualified statement or point to the authoritative source rather than guessing.

## 27. Review compatibility deliberately

Consider whether the change affects supported Python versions, operating systems, graphical environments, dependencies, or user workflows. Claim compatibility only for environments that have evidence.

## 28. Protect sensitive information

Do not commit tokens, credentials, personal data, private client details, or machine-specific secrets. Replace sensitive examples with neutral placeholders and inspect the complete diff before publishing.

## 29. Keep commits coherent

Each commit should represent a meaningful, reviewable step. Avoid empty commits, cosmetic churn, and repeated fragments whose only purpose is to inflate activity. A commit history is part of the evidence trail.

## 30. Use a stop condition

Stop when the request is satisfied, the agreed scope is complete, or a material uncertainty blocks safe verification. Do not continue expanding the task simply because additional edits are possible.

## 31. Conduct a final scope audit

Compare the final changed-file list with the approved boundary. Explain every addition or omission. Confirm protected files remain unchanged when that is part of the task constraint.

## 32. Conduct a final evidence audit

Re-run or re-check the selected verification steps after the last edit. Ensure the evidence refers to the final revision and that no later change invalidated an earlier observation.

## 33. Prepare the reviewer summary

Summarize the outcome, changed files, preserved invariants, verification performed, limitations, and any follow-up. Keep facts and recommendations separate so the reviewer can assess the result quickly.

## 34. Record the disposition

Use a clear disposition such as accepted, needs revision, blocked, or deferred, with a reason. A disposition records the current decision; it does not substitute for approval required by repository policy.

## 35. Close the maintenance loop

After acceptance, ensure the index and related guidance remain accurate, capture unresolved follow-up separately, and leave the repository in a state another maintainer can understand without relying on private conversation context.
