# Documentation Change Control Guide

This guide defines a repeatable process for proposing, reviewing, approving, and maintaining documentation changes in this repository. It complements the topic-specific guides by focusing on the change lifecycle itself. The current implementation in `main.py` remains the authority for behavior.

## 1. Open a change with a clear purpose

Before editing, describe the reader problem or maintenance need the change addresses. State the intended outcome in one or two sentences and identify the audience affected. A change without a clear purpose is difficult to review and easy to expand beyond its useful scope.

## 2. Identify the change category

Classify the work as correction, clarification, addition, restructuring, deprecation, or removal. The category helps reviewers understand the expected risk and the kind of evidence needed.

## 3. Define the intended scope

List the pages and sections expected to change. Keep unrelated cleanup separate unless it is necessary to make the requested change coherent.

## 4. Identify affected readers

Determine which readers may rely on the existing wording. Consider first-time users, contributors, reviewers, and maintainers rather than assuming every page serves the same audience.

## 5. Establish the source of truth

For implementation behavior, inspect the current source revision before drafting. For contribution policy, use the repository's maintained contribution guidance. Do not treat an older document as authoritative merely because it is detailed.

## 6. Record the source revision

Note the branch and commit used to verify source-dependent statements. This makes later review possible when the implementation changes.

## 7. Separate facts from proposals

Mark current behavior as fact and proposed future behavior as a proposal. Avoid wording that makes an unimplemented idea sound available today.

## 8. Check existing coverage first

Search the documentation index and relevant pages for existing explanations. Extend or correct the canonical page where possible instead of creating a parallel description.

## 9. Explain why a new page is needed

When a new page is justified, state why the topic needs independent navigation, a distinct audience, or a durable workflow. Otherwise prefer a focused addition to an existing page.

## 10. Draft against the reader task

Write the page so readers can complete the task or answer the question that motivated the change. Put prerequisites and critical constraints before detailed steps.

## 11. Preserve accurate terminology

Use the names and identifiers found in the source or established project vocabulary. If terminology changes, explain the transition where existing readers may encounter both forms.

## 12. Make each statement testable

Prefer concrete statements that can be checked against source, policy, or an observed procedure. Replace broad claims such as 'always works' with the actual supported condition.

## 13. Keep examples representative

Choose examples that reflect the current project and do not imply capabilities that are absent. Label hypothetical examples clearly and avoid fabricated output presented as real.

## 14. Explain exceptions

Document relevant exceptions and boundary conditions near the rule they qualify. A reader should not need to discover an important exception in an unrelated page.

## 15. Avoid accidental policy changes

A wording improvement should not silently create a new requirement, remove an existing constraint, or alter contributor expectations. Flag policy changes for explicit review.

## 16. Preserve useful context during edits

When shortening or reorganizing a section, retain prerequisites, warnings, exceptions, and rationale that readers need. Concision should not erase important conditions.

## 17. Use stable section structure

Organize longer pages with a clear introduction, descriptive headings, and a logical progression. Avoid deep heading nesting when a flatter structure is easier to scan.

## 18. Use links with clear destinations

Make link text describe the target page and verify the destination exists. Update links when a page is moved or renamed, and avoid leaving references to removed paths.

## 19. Review incoming links before moving a page

Before relocating or renaming a document, search for references to its current path. Update every maintained incoming link as part of the same change where practical.

## 20. Update the navigation index deliberately

Add new canonical pages to the appropriate index section with a concise description. Remove obsolete entries and correct stale descriptions when a page's purpose changes.

## 21. Avoid duplicate index entries

A page should normally have one primary index entry. If it belongs in more than one navigation context, use a cross-link from the secondary page or section rather than repeating the same entry without explanation.

## 22. Check neighboring documents

Review closely related pages for terminology or statements that the change may make inconsistent. Update them only when needed to preserve a coherent set of guidance.

## 23. Preserve historical records

Do not rewrite a dated record to make it appear that a later decision was made earlier. Add a correction or follow-up note with its own date when historical accuracy matters.

## 24. Mark deprecated guidance

When instructions are superseded, state that they are deprecated and link to the replacement. Remove the warning only when the old material is no longer discoverable or relevant.

## 25. Handle removals with care

Before deleting a page or section, confirm that its unique information is preserved or intentionally retired and that no active workflow depends on it.

## 26. Verify code examples safely

Check that code snippets are syntactically plausible and match the stated context. Do not execute commands that could alter user data or external systems merely to validate a documentation example.

## 27. Check commands in their intended context

Verify the working directory, shell assumptions, and required tools for each command. Explain platform-specific differences rather than implying a command is universal.

## 28. Review formatting in rendered form

Inspect headings, lists, tables, code fences, and links after editing. Raw Markdown can look correct while rendering into a confusing or broken structure.

## 29. Check accessibility of structure

Use headings in a logical order, descriptive link text, and meaningful text alternatives for informative visuals. Do not rely on color, position, or visual styling as the only carrier of meaning.

## 30. Avoid unnecessary jargon

Use plain language where it preserves technical accuracy. Define specialized terms when the intended audience may not know them.

## 31. Keep warnings proportionate

Reserve strong warning language for meaningful risks. Place the warning near the affected action and explain the consequence and prevention step.

## 32. Verify claims about support

Do not promise compatibility, availability, performance, or reliability beyond the evidence. State tested environments and known limitations precisely.

## 33. Request review from the right owner

Route implementation-specific statements to someone able to verify the source, policy changes to the appropriate decision-maker, and editorial changes to a reviewer familiar with the intended audience.

## 34. Provide reviewers with a focused summary

Describe what changed, why it changed, which pages are affected, and what evidence was used. A focused summary reduces review effort and makes omissions easier to spot.

## 35. Identify unresolved questions

List any statement that could not be verified, any missing product decision, and any assumption awaiting confirmation. Do not bury uncertainty in otherwise definitive prose.

## 36. Respond to review comments explicitly

For each substantive comment, either make the requested correction or explain why the current wording is retained. Resolve the underlying concern rather than merely changing words to close a thread.

## 37. Recheck after review edits

Review the final diff after incorporating feedback. A small follow-up edit can introduce a broken link, duplicate heading, inconsistent term, or accidental scope change.

## 38. Confirm the final revision

Record the revision that contains the approved documentation. Ensure the reviewed content and the committed content are the same.

## 39. Communicate material changes

When a documentation change affects a reader workflow, policy, prerequisite, or known limitation, summarize that impact in the appropriate change communication channel.

## 40. Close the change with a maintenance check

Before completion, verify the page purpose, source accuracy, links, index entry, formatting, and any related canonical pages. Record remaining limitations rather than implying every adjacent topic was audited.
