# Maintenance Decision Records and Audit Trail Guide

## Purpose

This guide explains how to create useful, proportionate records for repository maintenance decisions. It covers the reasoning behind a change, the evidence considered, alternatives, review outcomes, and follow-up. The aim is not to create paperwork for every edit; it is to preserve context when a future maintainer would otherwise have to reconstruct why a decision was made.

## Scope and working method

Use this guide for decisions with lasting consequences: changing canonical documentation, altering supported environments, reorganizing files, adjusting verification expectations, accepting known limitations, or deferring a material issue. Keep routine low-risk edits lightweight. Records should describe the revision actually inspected and distinguish confirmed observations from assumptions, proposals, and unresolved questions.

## 1. Decide when a record is warranted

Create a decision record when the rationale is not obvious from the diff, when alternatives were considered, when a trade-off affects future maintainers, or when the change establishes a precedent. A one-line typo correction rarely needs a separate record. A change to the canonical run instructions may deserve one because later contributors need to understand the evidence and compatibility assumptions behind it.


## 2. State the decision in one sentence

Write the chosen action as a clear, testable statement. Avoid opening with a long history or vague wording such as “improve things.” A precise decision lets readers distinguish the outcome from the discussion that led to it.

## 3. Identify the decision owner and reviewers

Record the responsible role or contributor and the people who reviewed the change when that information is relevant and known. Do not invent formal approval roles where the project has none. The record should make responsibility traceable without implying a governance structure that does not exist.

## 4. Pin the repository revision

Include the branch and commit identifier used as the decision baseline. If the decision is recorded in the same change, identify the prior revision that was inspected. This avoids ambiguity when the repository moves after the record is written.

## 5. Describe the problem or opportunity

Explain the observed condition that made a decision necessary. Include the affected file, workflow, behavior, or contributor task. Separate the symptom from a suspected cause and avoid presenting an unverified diagnosis as fact.

## 6. Define the scope boundary

State what the decision includes and what it deliberately leaves unchanged. A narrow scope helps reviewers detect accidental expansion and gives future maintainers a clear reference when a related request appears.

## 7. Capture relevant constraints

List constraints that materially shaped the outcome, such as compatibility, source authority, available test environments, repository conventions, or time. Distinguish hard requirements from preferences so future maintainers know which constraints can be reconsidered.

## 8. Record evidence, not impressions

Link or identify the source, check, observation, issue, or discussion that supports the decision. Explain what the evidence demonstrates and its limits. Avoid unsupported adjectives such as “safe,” “complete,” or “fully tested.”

## 9. Record evidence, not impressions

Link or identify the source, check, observation, issue, or discussion that supports the decision. Explain what the evidence demonstrates and its limits. Avoid unsupported adjectives such as “safe,” “complete,” or “fully tested.”

## 10. Separate facts from assumptions

Label facts that were directly observed, assumptions used for planning, and questions that remain unanswered. If an assumption later proves false, the record should make it possible to see which conclusion needs review.

## 11. Describe alternatives considered

Record realistic alternatives, including the option to make no change. Explain why each was accepted or rejected using the same constraints and evidence. A list of options without reasoning does not preserve useful decision context.

## 12. Explain the trade-off

Every meaningful choice may improve one aspect while adding cost or risk elsewhere. State the relevant trade-off plainly, such as simpler navigation versus more files, or broader compatibility versus a narrower tested support claim.

## 13. Document why the selected option fits

Connect the chosen action to the stated problem, evidence, and constraints. Avoid relying on authority or preference alone. The rationale should be understandable to a maintainer who was not part of the original discussion.

## 14. Record expected effects

Describe the intended effect on contributors, users, source behavior, documentation, or maintenance effort. Keep expected outcomes separate from verified outcomes; a decision record is not proof that the implementation achieved its goal.

## 15. Identify potential side effects

Consider neighboring pages, links, scripts, workflows, issue templates, and downstream expectations that may be affected. Mention plausible side effects even when the decision is small, but do not inflate speculative risks into confirmed defects.

## 16. Define verification before implementation

State what evidence would show that the decision was carried out correctly. Examples include checking target paths, reviewing rendered Markdown, comparing source claims, or running a documented command. Choose checks that match the actual risk.

## 17. Record verification results accurately

After the change, report the checks that were actually performed and their outcomes. Include relevant revision identity and environment context. Mark checks as not run or blocked where appropriate rather than implying success through omission.

## 18. Distinguish review from execution

A reviewer reading a diff has not necessarily run the program or exercised a workflow. State whether the evidence came from static inspection, automated execution, manual interaction, or another method. Do not describe review as runtime validation.

## 19. Keep links durable

Prefer repository-relative links for files in the same repository and stable issue or pull-request references for external discussion. Verify that each destination exists at the recorded revision. If a path later moves, update the record or provide a clear successor reference.

## 20. Preserve rejected options without over-documenting

Retain alternatives when their rejection may be questioned later or when they reveal a meaningful constraint. Omit speculative brainstorming that did not influence the decision. The goal is useful context, not a transcript of every thought.

## 21. Record deferred work explicitly

If an issue is postponed, state what remains unresolved, why it was deferred, and what condition should trigger reconsideration. Avoid vague “later” commitments. A deferred item should not be mistaken for a completed fix.

## 22. Explain accepted limitations

Document limitations that remain after the decision, including unsupported environments, manual checks, incomplete evidence, or known behavior boundaries. State their practical impact and avoid presenting a limitation as resolved merely because it has been recorded.

## 23. Make follow-up actions actionable

Each follow-up should name a concrete action and an observable completion condition. Assign an owner only when one is known and accepted. Avoid creating broad tasks that cannot be verified or closed.

## 24. Keep the record proportionate

Use the shortest record that preserves the reasoning future maintainers need. A concise entry can be sufficient for a contained decision; a higher-impact change may need a structured explanation. Repeated boilerplate adds noise and makes important context harder to find.

## 25. Use consistent terminology

Use repository terms and file names consistently across the decision, diff, and related documentation. If a term changes, explain the mapping to its former meaning. Consistent vocabulary improves searchability and reduces ambiguity.

## 26. Avoid retrospective certainty

Do not rewrite a record to make the original choice appear inevitable after the outcome is known. Preserve the evidence and uncertainty available at decision time. If later evidence changes the conclusion, add a dated follow-up or superseding record.

## 27. Handle changed decisions transparently

When a decision is reversed or replaced, link the newer record and state what changed. Do not silently edit history in a way that erases why the earlier decision was reasonable under its original conditions.

## 28. Protect sensitive information

Do not include credentials, private contact details, personal data, or confidential material in decision records. Link to an access-controlled source when necessary and ensure the public record contains only information appropriate for the repository.

## 29. Review the record as part of the change

Check that the record matches the final diff, the named revision, and the verification actually performed. Remove stale draft language and unresolved placeholders before merging. A decision record that contradicts the delivered change is worse than no record.

## 30. Make the audit trail navigable

Use a descriptive title, a predictable location, and links to the related change or issue where available. Add the record to an appropriate index when it is intended as a maintained reference. Avoid adding every small record to the top-level landing page.

## 31. Revisit records when context changes

Review a decision when dependencies, source behavior, supported environments, repository structure, or project goals change materially. The record should guide reconsideration, not freeze a choice indefinitely.

## 32. Use a lightweight decision template consistently

For recurring decision types, a compact template can improve completeness without forcing every change into a lengthy report. Useful fields include context, decision, scope, evidence, alternatives, rationale, verification, limitations, and follow-up. Treat fields as prompts rather than mandatory ceremony: omit what genuinely does not apply, mark unknowns clearly, and never fill a section with invented evidence. The template should make the reasoning easier to review, not replace judgment.
