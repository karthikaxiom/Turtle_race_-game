# Maintainer Decision and Scope Control Guide

## Purpose
This guide provides a repeatable method for deciding whether a proposed maintenance change belongs in this repository, how to keep its scope proportionate, and how to leave an auditable record. It is a process aid, not a claim that a particular test or approval has occurred.

## Source authority
Treat the current `main.py` as the authority for implemented behavior. Documentation can explain the implementation but must not silently redefine it. Re-read the relevant source before changing behavioral statements, and distinguish observed behavior from intended future behavior.

## Core decision sequence
1. State the problem in one sentence.
2. Identify the exact source or documentation surface involved.
3. Describe the smallest change that addresses the problem.
4. List expected behavior that must remain unchanged.
5. Identify evidence needed to review the change.
6. Decide whether the change is documentation-only, code-affecting, or operational.
7. Record the decision and any unresolved limitation.

## Scope categories
- **Documentation-only:** wording, navigation, examples, or maintenance guidance that does not alter runtime behavior.
- **Behavior-affecting:** edits to executable statements, control flow, input handling, movement, output, or shutdown.
- **Operational:** environment, dependency, release, or support procedure changes.
- **Mixed:** work spanning more than one category; split it when practical so each review has a clear purpose.

## Change boundary
Do not modify `main.py` as part of a documentation-only task. If a documentation issue reveals a source defect, record it separately rather than quietly expanding the current change. Avoid unrelated formatting, renaming, dependency changes, and broad cleanup.

## Review record minimum
Record the request, affected paths, source facts consulted, intended outcome, non-goals, validation performed, validation not performed, and final disposition. Link evidence where it exists; never imply that an unrun check passed.

## Decision outcomes
A proposal may be accepted as scoped, split into separate work, deferred pending evidence, rejected as out of scope, or escalated because the risk cannot be assessed. State the reason and the next owner or action where known.

## Safe use
Apply this guide alongside the repository contribution guidance and the focused behavior pages. If a checklist conflicts with current source, current source wins and the discrepancy should be corrected in documentation.

## Problem statement quality
A useful problem statement names the observable difficulty, the affected audience or workflow, and the condition under which it occurs. Avoid prescribing a solution before confirming the problem. Separate a reproducible symptom from an assumption about its cause. If the report is vague, record what is known and what evidence would make it actionable.

## Evidence hierarchy
Prefer direct inspection of the current source for implementation facts, repeatable local observation for runtime behavior, and repository history for change context. A prior guide is not proof that behavior remains unchanged. Label user reports, inferred explanations, and verified observations distinctly so reviewers can judge confidence.

## Non-goal declaration
List nearby work that is deliberately excluded, such as visual redesign, refactoring, dependency upgrades, or unrelated documentation cleanup. Non-goals protect the review from gradual expansion and help future maintainers understand why adjacent issues were left untouched. Revisit them only through an explicit scope decision.

## Path impact inventory
Before editing, enumerate the paths expected to change and explain why each is necessary. After editing, compare the actual path list with the planned list. Investigate unexpected files rather than assuming they are harmless. A concise inventory is especially valuable when a change spans overview pages and focused references.

## Behavior preservation statement
For a narrow maintenance change, state which user-visible and internal behaviors should remain the same. For this race program, relevant surfaces may include startup input, turtle setup, lane order, movement loop, finish detection, result text, and window shutdown. Verify only claims supported by source or an actual run.

## Documentation accuracy review
Check every changed statement against the current implementation. Preserve exact distinctions such as strict versus inclusive comparisons, evaluation order, case conversion, and whether a value is normalized or validated. Avoid turning an implementation description into a promise about all possible environments.

## Terminology consistency
Use the same names for source variables, runtime stages, and documented concepts across related pages. Preserve exact identifiers in code formatting. If a plain-language synonym is useful, introduce it once and avoid switching terms in a way that suggests two different mechanisms.

## Navigation integrity
For every new or changed documentation link, verify the target path, spelling, capitalization, and relative location. Check that the index describes the destination accurately. Avoid duplicate entries and avoid placing a focused page in a section whose heading implies a different topic.

## Change decomposition
Split independent concerns into separate changes when they can be reviewed and reverted independently. Keep tightly coupled edits together when separating them would leave documentation inconsistent. Explain the dependency between pieces rather than creating a sequence of opaque edits.

## Risk estimation
Assess likelihood and consequence separately. A tiny wording change may have low runtime risk but still create a misleading specification; a source change may affect startup or termination. Use qualitative labels only when accompanied by a short rationale and known uncertainty.

## Input boundary review
When a proposal touches input, trace the complete path from prompt to stored value to later comparison. Distinguish cancellation, empty input, whitespace, case, unsupported text, and valid values. Do not claim validation exists merely because a prompt suggests a restricted set.

## Randomness boundary review
When documenting random movement, separate fixed setup values from values selected during execution. Do not infer reproducibility or fairness from the presence of a random-number call alone. Record any seed or deterministic test arrangement only if it is actually implemented or used.

## Loop and termination review
Trace the loop condition, iteration order, finish comparison, state update, and remaining statements in the current pass. Explain whether later participants are still processed after a finish flag changes. Avoid simplifying this into an immediate break unless the source contains one.

## Output contract review
Record the exact output branch and distinguish terminal text from graphical output. Check punctuation and dynamic values when exact wording matters. Do not describe a printed message as a dialog or imply that the application persists results when it only displays them.

## Environment assumptions
List prerequisites only when they are supported by imports, APIs, or reproducible setup evidence. Separate Python package availability from operating-system GUI support. A successful import does not establish that a graphical window can open in a headless environment.

## Validation selection
Choose checks that address the actual risk. Link checks to changed claims or paths, not to a generic list of tests. A documentation link check, source inspection, syntax check, and interactive GUI run provide different evidence and should not be treated as interchangeable.

## Change decomposition
Separate independently reviewable concerns when doing so leaves each intermediate state coherent. Keep dependent edits together when splitting them would create broken navigation or contradictory guidance. Describe the relationship between related changes so reviewers can follow the sequence.

## Risk estimation
Consider probability and consequence as separate dimensions. A wording-only change can still create a misleading specification, while a source edit can affect startup or termination. Explain qualitative risk labels and state what remains uncertain.

## Input boundary review
For input-related work, trace the value from prompt through storage to later comparison. Distinguish cancellation, empty input, whitespace, case conversion, unsupported text, and accepted values. A prompt's wording does not prove that the program validates the response.

## Randomness boundary review
Separate fixed setup values from values selected during execution. Do not infer reproducibility or fairness from a random-number call alone. Describe seeding or deterministic test arrangements only when they are actually implemented or used.

## Loop and termination review
Trace the loop condition, participant order, finish comparison, state update, and remaining statements in the current pass. Verify whether later participants are processed after the finish flag changes. Do not describe an immediate exit unless the source performs one.

## Output contract review
Distinguish terminal messages from graphical output and record the exact branch that selects each result. Do not imply that the program stores results or opens a dialog when it only prints text.

## Environment assumptions
List prerequisites only when supported by imports, APIs, or reproducible setup evidence. Separate Python module availability from operating-system GUI support; successful imports do not establish that a graphical window can open.

## Validation selection
Choose checks that address the risk introduced by the change. A link check, source inspection, syntax check, and interactive GUI run provide different evidence. Do not treat one as a substitute for another.

## Manual test design
A manual check should state preconditions, action, expected observation, and cleanup. Include the boundary condition that makes the result meaningful. Avoid requiring a particular random outcome unless the test has a controlled way to produce it.

## Validation limitations
Record unavailable GUI access, missing dependencies, untested platforms, and other constraints plainly. A skipped check is neither a pass nor a failure. Explain whether the limitation blocks confidence or only narrows the conclusion.

## Review independence
A reviewer should be able to understand the purpose, inspect changed paths, and repeat stated checks without undocumented private context. Provide commands and expected observations where useful, but do not include secrets or machine-specific credentials.

## Commit message discipline
Use a concise subject that names the change type and purpose. Do not claim tests passed or behavior improved unless the change includes evidence for that claim. Keep the message consistent with the actual diff.

## Historical record handling
Dated maintenance notes describe work at a point in time and do not automatically remain current specifications. Link historical records as records; direct readers to canonical behavior pages and current source for present-day behavior.

## Duplicate content prevention
Before adding a checklist or explanation, search the index and nearby focused pages for an existing canonical treatment. Extend the best existing page when practical. If overlap remains, state which page owns the canonical explanation.

## Source discrepancy handling
When documentation pages disagree, inspect current source and identify the precise conflict. Correct the canonical page first, then dependent references. Do not resolve a discrepancy by selecting whichever wording sounds more plausible.

## Review comments triage
Classify feedback as correctness, scope, clarity, evidence, navigation, or preference. Address correctness and evidence concerns before stylistic preferences. If a material suggestion is not adopted, record a concise rationale.

## Approval boundary
Reviewer acknowledgement is not the same as a runtime test, release approval, or user acceptance. Record each decision separately when required. Do not infer approval from silence or from the existence of a commit.

## Reversal planning
For changes that may be difficult to unwind, identify a safe revert path before implementation. Keep documentation-only work isolated from source changes where possible. A revert should restore consistency and preserve valid navigation.

## Release note relevance
Include a maintenance change in release communication when it affects user-visible behavior, supported setup, or a meaningful maintainer workflow. Purely editorial refinements may belong only in repository history; do not inflate them into product features.

## Accessibility of guidance
Use direct language, descriptive headings, and text labels rather than relying on color or visual position alone. Preserve exact code identifiers while explaining concepts in language that does not assume deep familiarity with the implementation.
