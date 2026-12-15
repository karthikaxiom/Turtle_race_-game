# Documentation Accuracy and Claim Traceability Guide

Documentation is useful only when readers can distinguish verified behavior from interpretation, historical context, and unresolved questions. This guide defines a repeatable method for making repository documentation accurate, traceable, and maintainable.

The source at the reviewed revision remains authoritative for implementation behavior. Documentation explains that behavior; it does not replace source inspection, test execution, or direct observation. Every meaningful claim should have a clear basis, an appropriate level of certainty, and enough context for another maintainer to verify it.

Use this guide when creating, revising, reviewing, or handing off technical documentation. Keep the work scoped to the requested documentation outcome and do not modify runtime code unless separately authorized.

## 1. Define the documentation audience

Identify who will use the page: a new contributor, maintainer, reviewer, tester, or end user. Match terminology and detail to that audience without hiding assumptions that affect correctness.

## 2. State the page purpose

Give the page one primary job. Explain what question it answers and what it deliberately does not cover. A clear purpose helps prevent overlap with existing canonical pages.

## 3. Identify the authoritative revision

Record the branch and commit SHA used for source review. Recheck the SHA if the branch advances before publication; documentation tied to a moving branch can otherwise describe a different implementation.

## 4. Start from repository guidance

Read the repository's contribution and documentation rules before drafting. Follow established naming, navigation, linking, and scope conventions rather than introducing a competing structure.

## 5. Inventory existing documentation

Search the index and related pages for an existing canonical explanation. Extend or correct the appropriate page when possible instead of creating a second source of truth.

## 6. Classify each important claim

Distinguish source fact, test result, manual observation, design rationale, inference, and recommendation. Use wording that makes the claim's category apparent to readers.

## 7. Anchor implementation claims in source

For statements about what the program does, inspect the relevant code at the target revision. Describe actual branches, conditions, ordering, and side effects rather than relying on remembered behavior.

## 8. Quote source identifiers carefully

Use exact function, variable, and file names where they help navigation. Recheck spelling and case, and avoid presenting illustrative names as identifiers that exist in the repository.

## 9. Separate fact from interpretation

A direct source statement and an explanation of why it matters are different things. Present the fact first, then label the interpretation so readers can challenge or update it independently.

## 10. Use precise certainty language

Prefer 'the source calls', 'the condition checks', or 'the observed run showed' over broad claims such as 'always' or 'guarantees'. Reserve absolute wording for behavior proven across the stated scope.

## 11. Preserve condition semantics

When documenting a comparison or branch, retain the exact operator and boundary meaning. Do not paraphrase a strict threshold as inclusive, or imply a condition is checked at a different point in execution.

## 12. Explain execution order

Describe consequential ordering explicitly when it affects outcomes: what happens first, what may happen in the same pass, and what execution stops or continues afterward.

## 13. Describe randomness honestly

Separate randomized choices from fixed configuration. Do not describe a sample sequence as the only possible sequence or imply repeatability without a controlled seed or other verified mechanism.

## 14. Distinguish configuration from runtime state

Identify which values are established during setup and which can change during execution. Avoid describing an initial value as if it were necessarily the final state.

## 15. Document inputs at their real boundary

Explain where input originates, how it is normalized, and which values are accepted or rejected. Do not invent validation behavior that is absent from the source.

## 16. Document outputs by channel

Separate terminal text, graphical output, return values, and shutdown effects. State which channel produces the observation and under what conditions it appears.

## 17. Label test evidence

Name the test or procedure, target revision, relevant environment, and outcome. A test claim without these details may be impossible to reproduce or may be mistaken for broader coverage than it provides.

## 18. Label manual observations

Describe the action performed and what was directly observed. Do not generalize one manual run into a guarantee about all inputs, platforms, or execution paths.

## 19. Keep expected and observed results separate

Record the expected result independently from the observed result. If they differ, preserve the discrepancy rather than rewriting the expectation to match what happened.

## 20. State test coverage boundaries

Say which scenarios were exercised and which were not. Avoid 'fully tested' unless the scope and evidence make that statement meaningful and defensible.

## 21. Record environmental dependencies

Include platform, interpreter, graphical session, and dependency details only when they materially affect the documented behavior or reproducibility.

## 22. Treat screenshots as bounded evidence

A screenshot supports only what is visible in it. It rarely proves internal state, code path, timing, or behavior outside the captured moment; explain those limits.

## 23. Keep command examples safe

Use commands that are appropriate for the stated working directory and purpose. Mark placeholders clearly and never include real secrets, private paths, or destructive commands without explicit warnings.

## 24. Verify every link target

Check relative links from the page's actual location. Confirm the destination exists, uses the intended canonical page, and is not a stale filename or a similarly named duplicate.

## 25. Use examples that match the implementation

Before publishing an example, compare each value, identifier, output, and sequence with the source or a verified run. Mark hypothetical examples explicitly so they are not mistaken for actual output.

## 26. Avoid unsupported diagrams

A diagram should clarify a relationship that is established by source or evidence. Label simplified views, omit speculative branches, and keep the diagram synchronized with the prose.

## 27. Explain terminology consistently

Choose one term for each concept and use it consistently across related pages. Define specialized terms once where needed, and avoid using similar words as if they were interchangeable.

## 28. Preserve historical context

Mark dated notes as historical and identify the revision or period they describe. Do not let a past observation silently become a current behavioral specification.

## 29. Record changes to claims

When correcting a significant statement, make the revised wording clear and remove obsolete assertions. Preserve history through repository version control rather than leaving contradictory guidance in the current page.

## 30. Avoid duplicate canonical explanations

Link to the page that owns a topic instead of copying its full explanation. If a summary is necessary, keep it short and point readers to the authoritative detail.

## 31. Make limitations visible

State unavailable platforms, untested paths, missing dependencies, and uncertain behavior near the claim they qualify. Do not bury limitations where readers may miss their relevance.

## 32. Protect privacy and security

Use synthetic examples and redact credentials, personal information, local usernames, private endpoints, and sensitive operational details before committing documentation.

## 33. Review accessibility of the page

Use descriptive headings, meaningful link text, readable paragraphs, and text alternatives for informative images. Do not rely on color or visual position alone to communicate essential meaning.

## 34. Review freshness after source changes

When implementation changes, identify which claims and pages may have become stale. Update affected canonical documentation or explicitly record why the existing description remains accurate.

## 33. Review accessibility of the page

Use descriptive headings, meaningful link text, readable paragraphs, and text alternatives for informative images. Do not rely on color or visual position alone to communicate essential meaning.

## 34. Review freshness after source changes

When implementation changes, identify which claims and pages may have become stale. Update affected canonical documentation or explicitly record why the existing description remains accurate.

## 35. Use a claim-to-evidence review

For each material statement, ask what evidence supports it, whether that evidence is current, and whether the wording stays within the evidence's scope. Remove or qualify claims that fail this review.

## 36. Complete the publication check

Before committing, inspect the rendered structure, headings, spelling, links, index entry, and full diff. Confirm that the page adds distinct value and does not imply tests or runtime checks that were not performed.

## 37. Maintain a glossary where useful

A short glossary can clarify recurring technical terms, but it should not become a second tutorial. Define only terms whose meaning is not obvious from context and keep definitions aligned with usage.

## 38. Avoid false precision

Do not add exact timings, counts, performance figures, or platform guarantees unless measured or directly established. Precision without evidence makes documentation less trustworthy, not more useful.

## 39. Describe errors without inventing recovery

Document an error condition only when it is observed or established by source. Distinguish an error message from an automatic recovery path; do not imply retry or fallback behavior without evidence.

## 40. Make cross-page dependencies explicit

If a page relies on another page for setup, terminology, or behavior details, link to it and state the relationship. Avoid requiring readers to infer a hidden prerequisite.

## 41. Keep maintenance instructions reversible

Prefer steps that preserve the ability to inspect and undo a change. Clearly identify any irreversible operation and require a backup or confirmation where appropriate.

## 42. Check claims after copy edits

A wording-only edit can change technical meaning. Re-evaluate operators, qualifiers, scope words, and sequence descriptions after editing, even when no source code changed.
