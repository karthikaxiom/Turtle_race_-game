# Change Scope and Regression Risk Review Guide

## Purpose

This guide provides a practical method for defining change boundaries and reviewing regression risk before and after repository maintenance. It helps contributors identify affected behavior, choose proportionate verification, and communicate what remains uncertain. It is a review aid, not evidence that any particular test has been executed.

## Scope and working method

Use the current source and repository state as the baseline. Start with the requested outcome, inspect the relevant implementation and documentation, then trace nearby dependencies and observable behavior. Keep proposed work within the authorized scope. Record the revision, evidence, and limitations so conclusions remain reproducible.

## 1. Translate the request into an outcome

Describe the result the change is intended to achieve in observable terms. Avoid treating a suggested implementation as the outcome unless the user explicitly requires that implementation. A clear outcome gives reviewers a stable basis for evaluating scope and deciding whether the change is complete.


## 2. Separate required behavior from implementation preference

Identify what must be true after the change and what is merely one possible way to achieve it. This distinction prevents unnecessary redesign and makes it easier to compare a minimal correction with broader alternatives. Record explicit constraints separately from inferred preferences.

## 3. Establish the baseline revision

Capture the branch and commit identifier before editing. Inspect the committed source and note any local modifications that could affect conclusions. A baseline makes it possible to compare the final state and reproduce the review.

## 4. Identify the files directly in scope

List the files that must change to achieve the outcome. Explain each file's role and why it is included. If the proposed change touches unrelated files, reconsider whether the scope has expanded without a clear need.

## 5. Identify adjacent files and workflows

Trace references, imports, documentation links, configuration, and contributor workflows connected to the target files. Adjacent files may not require edits, but they should be considered when assessing impact. Record why they are unaffected when that conclusion matters.

## 6. Define explicit exclusions

State what the change will not modify, such as runtime behavior, public interfaces, dependencies, or unrelated documentation. Exclusions protect against accidental scope creep and help reviewers detect unexpected side effects.

## 7. Build a dependency map

Follow the relevant data, control, configuration, and documentation relationships from the changed area. Use actual source references rather than assumed architecture. Keep the map focused on dependencies that could influence the requested outcome or its regression risk.

## 8. Trace user-visible behavior

Identify what a user or contributor can observe before and after the change. Consider startup, input, normal operation, boundary conditions, output, and shutdown where relevant. Do not assume an internal edit is behavior-neutral without checking its observable path.

## 9. Identify invariants that must remain true

List important behaviors that the change must preserve. Examples include existing input interpretation, ordering, defaults, output wording, or documented prerequisites. Tie each invariant to source or established project requirements rather than personal expectation.

## 10. Classify the change by risk

Consider the number of affected paths, uncertainty, reversibility, user impact, and verification difficulty. Use a simple qualitative scale consistently. Do not assign precise numerical scores unless the project defines a scoring method and evidence supports it.

## 11. Consider failure modes

Ask how the change could fail, including missing inputs, invalid values, unavailable dependencies, unexpected environment state, and interruption during execution. Focus on plausible failure modes connected to the actual implementation, not generic lists detached from the code.

## 12. Identify regression-sensitive boundaries

Pay special attention to conditionals, loop boundaries, state updates, initialization order, exception paths, and cleanup. Small edits near these boundaries can affect behavior beyond the edited lines. Explain which boundaries were inspected.

## 13. Review compatibility implications

Check whether the change affects interpreter versions, operating systems, graphical environments, dependencies, file formats, or documented setup steps. State only compatibility conclusions supported by evidence; do not generalize from one tested environment.

## 14. Decide whether a refactor is necessary

A refactor should support the requested outcome or remove a demonstrated maintenance obstacle. Avoid bundling speculative cleanup with a focused fix. If a refactor is necessary, separate mechanical movement from behavioral change where practical.

## 15. Keep documentation changes aligned

Update documentation when the change alters a documented fact, workflow, or supported expectation. Avoid rewriting unrelated pages. Verify links, names, and instructions against the final source rather than relying on the pre-change state.

## 16. Choose verification for each risk

Match each risk to a check capable of detecting it. Static inspection may verify a link or a source-level invariant, while execution may be required for runtime behavior. A check that cannot observe a suspected failure mode should not be presented as evidence against that risk.

## 17. Define expected results before running checks

Write down what a successful check should demonstrate before execution. Clear expected results reduce confirmation bias and make it easier to distinguish a genuine pass from an ambiguous observation.

## 18. Preserve a regression checklist

List the existing behaviors most likely to be affected and the checks that protect them. Keep the checklist specific to the change and avoid copying a generic test inventory that no reviewer can realistically complete.

## 19. Distinguish automated and manual evidence

Record whether evidence came from automated checks, source inspection, manual interaction, or documentation review. A successful static review does not prove runtime behavior, and a manual smoke test does not establish broad coverage. Describe each method accurately.

## 20. Review the complete diff

Inspect the final diff, not only the intended edits. Look for accidental deletions, whitespace damage, duplicated content, unrelated changes, and stale references. Confirm that every changed line contributes to the stated outcome or is required to keep the result coherent.

## 21. Check for hidden scope expansion

Compare the final file list with the original scope. Investigate unexpected generated files, dependency changes, formatting churn, and unrelated documentation edits. Revert unnecessary expansion before review so the meaningful change remains easy to understand.

## 22. Evaluate reversibility

Consider whether the change can be safely reverted and whether it introduces persistent state or irreversible effects. Document any migration, cleanup, or coordination needed before rollback. Reversibility should be assessed from actual behavior rather than assumed from a small diff.

## 23. Communicate residual risk

State which risks remain after verification and why they were not eliminated. Distinguish low confidence from known defects and identify any environment or coverage limitation that affects the conclusion. Do not use a generic “no known issues” statement to hide untested areas.

## 24. Decide whether broader review is needed

Escalate review when a change crosses module boundaries, alters public behavior, affects compatibility, or has consequences that a single contributor cannot reasonably assess. Seek review from people with relevant context when available; do not invent mandatory approvers.

## 25. Record findings with actionable detail

For each finding, identify the location, observed condition, expected condition, impact, and evidence. Separate blocking defects from suggestions. A finding should give the author enough information to reproduce or evaluate it without guessing.

## 26. Confirm acceptance against the original outcome

Review the completed change against the outcome defined at the start. Confirm that required behavior is addressed and exclusions remain intact. If the outcome changed during implementation, record the reason and obtain appropriate agreement rather than silently redefining success.

## 27. Update the change record

Capture the revision, files changed, rationale, verification performed, findings, and residual limitations. Keep the record concise and link to durable evidence where available. Do not claim checks or approvals that did not occur.

## 28. Handle deferred fixes deliberately

If a regression risk cannot be resolved within scope, describe the remaining concern and a concrete trigger for follow-up. Avoid leaving vague TODOs or implying that a known issue is harmless without evidence.

## 29. Reassess risk after implementation

Implementation can reveal new dependencies or failure modes that were not visible during planning. Revisit the risk assessment after inspecting the final diff and verification results. Adjust conclusions when evidence changes rather than preserving the initial estimate.

## 30. Close the review with a clear disposition

Summarize whether the change meets its stated outcome, what evidence supports that conclusion, and what remains unverified. Use a clear disposition such as accepted, needs revision, or deferred, and explain the reason. A disposition is a review conclusion, not a substitute for the underlying evidence.
