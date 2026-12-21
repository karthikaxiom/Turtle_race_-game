# Change Impact Mapping and Dependency Review Guide

## Purpose and scope

This guide provides a practical method for understanding what a proposed repository change may affect before editing files. It focuses on dependency discovery, behavioral boundaries, documentation relationships, review scope, and follow-up verification. It does not authorize changes to runtime behavior by itself. The current implementation in `main.py` remains the authority for claims about the program, and every impact statement should be tied to evidence from the revision under review.

## 1. Define the proposed change

Begin with a concise description of the intended outcome, the reason for the change, and the files or behaviors believed to be involved. Separate the problem from the proposed solution: a report that a user cannot start the program does not automatically justify changing the race loop. A clear change statement gives reviewers a stable reference for evaluating scope and prevents implementation details from replacing the original need.

## 2. Establish the baseline revision

Record the exact commit from which the proposed work begins. Review the relevant files at that revision rather than relying on an old local copy or remembered structure. The baseline lets maintainers distinguish pre-existing behavior from effects introduced by the change. If the working branch already contains unrelated edits, identify them before estimating impact so they are not accidentally attributed to the proposal.

## 3. Identify the primary change surface

List the files, functions, configuration values, and documentation pages directly involved. This is the primary change surface, not the complete impact area. Keep direct edits separate from files that may only need review or verification. A precise list makes the proposal easier to inspect and helps prevent broad, speculative edits.

## 4. Trace callers and consumers

For each changed function, value, or documented interface, identify where it is called, read, or relied upon. Follow references in both directions when practical: upstream callers can constrain inputs, while downstream consumers can depend on outputs or side effects. Do not assume a symbol is isolated simply because its definition appears in one file.

## 5. Map control-flow dependencies

When a change touches execution order, identify the surrounding conditions, loops, early exits, and subsequent statements. In the turtle race, for example, finish detection occurs during traversal and movement follows the check for the current turtle. A change to that ordering can affect more than the line being edited. Describe the actual sequence from source rather than relying on a generalized explanation.

## 6. Map data dependencies

Track values from their origin through normalization, storage, use, and output. Note which values are fixed, user-provided, generated, or derived. For every changed value, ask whether another stage expects its current type, format, range, or meaning. Data dependencies can cross file boundaries and may not be obvious from names alone.

## 7. Identify side effects

List externally visible effects associated with the proposed change, such as terminal output, GUI creation, input dialogs, file writes, or shutdown behavior. A function that appears to calculate a value may also alter state or trigger an interaction. Side-effect mapping helps reviewers identify tests and documentation that would otherwise be overlooked.

## 8. Separate direct and indirect impact

Direct impact is the behavior or artifact changed by the edit itself. Indirect impact includes downstream behavior, user expectations, tests, examples, and documentation that rely on it. Mark these categories separately and explain the dependency path. This avoids both underestimating consequences and treating every nearby file as automatically affected.

## 9. Identify invariants to preserve

Write down the properties that should remain true after the change. Examples may include the six configured turtle colors, their lane ordering, the source-defined finish comparison, or the final click-to-close interaction. Confirm each invariant against the baseline source. An invariant is useful only when it is specific enough to verify.

## 10. Inspect configuration dependencies

Review constants, lists, thresholds, dimensions, and environment-dependent settings that influence the changed behavior. Determine whether the proposal changes a configured value or the logic that consumes it. Avoid duplicating a value in documentation or examples when the source already defines the canonical setting. If a configuration is intentionally fixed, state that boundary clearly.

## 11. Check input and validation boundaries

Trace how user input enters the program and what validation or normalization occurs before it is used. Consider empty input, whitespace, casing, unsupported values, and cancellation only where the current source or proposal makes them relevant. Do not assume a validation layer exists when the code simply consumes a value. Record the actual boundary and its limitations.

## 12. Review output dependencies

Identify all outputs that a user or external process can observe, including printed messages, window title, visual state, and interaction prompts. Determine whether the proposal changes wording, timing, ordering, or the conditions under which output appears. A small change to a branch can alter which message is shown or whether a user sees it at all.

## 13. Consider lifecycle effects

Map the change against startup, initialization, active execution, termination, and shutdown. A modification that is safe during the race may still affect initialization or the final screen interaction. Use the actual program lifecycle to identify relevant checkpoints and avoid treating the application as a single undifferentiated operation.

## 14. Review dependency declarations

If a change adds, removes, or alters an import or external package, inspect how that dependency is installed and used. Distinguish standard-library modules from third-party requirements and GUI/runtime prerequisites. Do not add a dependency merely because a development tool uses it, and do not remove one without checking every use in the current source.

## 15. Check platform assumptions

Determine whether the change depends on a particular operating system, desktop environment, display server, or input device. The turtle graphics interface requires a usable graphical environment; a headless failure may be environmental rather than a regression in program logic. Record assumptions and avoid making broad compatibility claims from one machine.

## 16. Assess compatibility of documented commands

When changing setup or usage instructions, verify commands against the repository layout and actual prerequisites. Check paths, filenames, shell assumptions, and whether the command is intended for a project root or a subdirectory. A correct command in the wrong working directory is still misleading.

## 17. Find documentation dependents

Search the documentation index and relevant pages for references to the changed behavior, file, or interface. Identify canonical explanations, supplementary notes, maintenance records, and examples. Update only pages whose claims are affected; do not mechanically edit every page that mentions a nearby concept.

## 18. Review tests and verification assets

Locate tests, manual checklists, expected-output examples, and reproduction notes that cover the affected behavior. Determine whether existing checks remain valid or need adjustment. A test file is not automatically comprehensive: compare its assertions and scenarios with the specific impact path. Record gaps instead of implying that the presence of tests proves coverage.

## 19. Evaluate public-facing interfaces

Consider whether the change affects names, prompts, commands, file paths, outputs, or other details that users or downstream tools may rely on. Even an internal refactor can have interface impact if observable behavior changes. State whether compatibility is preserved, intentionally changed, or not assessed.

## 20. Identify timing and ordering sensitivity

For changes involving loops, callbacks, GUI events, or asynchronous work, determine whether order and timing are part of the behavior. A check before a movement, for example, is not equivalent to a check after it. Document the relevant ordering and choose verification that can observe the difference.

## 21. Assess randomness and repeatability

If a change touches random behavior, distinguish the random input from deterministic setup and output handling. Decide whether a test should assert an exact sequence, a range, or a broader property. Do not claim reproducibility when random outcomes are uncontrolled, and do not add a fixed seed to production behavior unless that is explicitly intended.

## 22. Check error and exceptional paths

Review how the affected code behaves when an operation fails, input is absent, or a dependency is unavailable. Determine whether errors are surfaced, swallowed, or converted into a different outcome. Avoid assuming robust error handling from a successful normal path. Document unhandled cases when they materially constrain the change.

## 23. Evaluate resource and cleanup effects

Consider whether the change alters creation or release of windows, files, connections, or other resources. Check that shutdown and cleanup remain reachable under the relevant execution paths. For GUI behavior, verify that a failure during startup does not lead documentation to promise a window or interaction that never became available.

## 24. Review security and privacy implications

Check whether the proposal introduces new input surfaces, file access, external communication, credentials, or personal data into logs and artifacts. Minimize collection and exposure. For a documentation-only change, ensure examples do not accidentally publish secrets or encourage unsafe handling. State when no new security-sensitive surface is introduced only after reviewing the actual diff.

## 25. Estimate the blast radius

Summarize the plausible affected areas and rank them by likelihood and consequence. Keep the estimate grounded in identified dependency paths rather than the number of files nearby. A small change to a shared condition can have a wide effect, while a large isolated guide may have a narrow runtime impact. Explain the basis for the estimate.

## 26. Define verification for each impact path

For every material impact path, name a check that can provide evidence about it. Source inspection may be sufficient for a documentation claim, while changed runtime behavior may require a controlled execution. Avoid a generic “tested” label that hides which paths were exercised. Link each check to the expected result and the revision being reviewed.

## 27. Prioritize high-risk dependencies

Review first the dependencies that could cause broad or difficult-to-detect regressions: shared state, loop termination, input interpretation, external interfaces, and startup or shutdown paths. Prioritization should reflect the consequence of failure and how difficult it would be to detect, not merely the apparent complexity of the code.

## 28. Record assumptions and unknowns

List assumptions that influence the impact assessment, such as an expected runtime environment or a caller that is believed not to exist. Mark assumptions as unverified until evidence supports them. Unknowns should remain visible in the review rather than being converted into confident statements for the sake of completeness.

## 29. Handle scope expansion explicitly

If impact analysis reveals a dependency outside the original proposal, pause and decide whether to expand scope, split the work, or document the additional risk. Record who agreed to the change in scope and why. Do not silently add unrelated fixes simply because they are discovered during review.

## 30. Keep changes minimal and traceable

Make the smallest set of edits that satisfies the agreed outcome while preserving identified invariants. Each changed file should have a clear relationship to the proposal. If a file is touched only for formatting or cleanup, explain why it belongs in the same change or move it to a separate review.

## 31. Update the dependency map after implementation

Once the implementation is complete, compare the actual diff with the initial impact map. Add newly discovered dependencies and remove paths that evidence shows were not affected. This comparison reveals whether the original assessment missed anything and improves future estimates for similar changes.

## 32. Review the final diff as a whole

Inspect the complete diff, not just individual commits or edited sections. Check for accidental file changes, duplicated documentation, broken relative links, stale statements, and unintentional changes to runtime source. Confirm that every edit is explainable by the agreed scope and that no unrelated repository has been modified.

## 33. Communicate impact to reviewers

Provide reviewers with a concise summary of the intended change, affected areas, preserved invariants, verification performed, and remaining uncertainty. Link to detailed evidence rather than copying large logs into the summary. A useful handoff helps reviewers focus on the highest-risk paths without hiding the limitations of the assessment.

## 34. Close the assessment with a disposition

Conclude with whether the impact is understood well enough to proceed, whether additional evidence is needed, or whether the proposal should be revised. Record unresolved risks and their owners. A disposition is not a substitute for approval or testing; it is a clear statement of what the impact analysis established.

## 35. Maintain the guide as a method, not a checklist substitute

Revisit this guide when repository structure or review practice changes. Keep examples aligned with the current source and remove instructions that no longer apply. Use the sections as prompts for reasoning, not as boxes to tick mechanically: a high-quality assessment explains the relevant dependencies and evidence for the particular change.


## 36. Use a concise impact summary

A completed assessment can be summarized with five fields: proposed outcome, direct change surface, highest-risk dependency paths, verification evidence, and unresolved limitations. Keep the summary brief enough to scan while linking to the detailed reasoning. This format makes impact reviews comparable across changes without forcing every proposal into an identical level of analysis.
