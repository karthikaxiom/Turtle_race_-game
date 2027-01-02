# Maintainer Documentation Quality Assurance Guide

## Purpose

This guide provides a repeatable method for checking whether repository documentation is accurate, useful, navigable, and maintainable. It focuses on review practices for the existing Turtle Race project and does not assert that documentation checks are automated.

## Scope

The current `main.py` remains authoritative for implementation behavior. This guide covers documentation review, evidence, links, examples, terminology, structure, and maintenance decisions. It does not authorize changes to runtime code.

## Review principle

A documentation change should make a specific reader task easier while remaining faithful to the inspected source. Review both correctness and usability, and record limitations rather than implying checks that were not performed.


## 1. Identify the reader task

State what the intended reader is trying to do: understand startup, inspect input behavior, reproduce a symptom, review a change, or navigate the repository. A page without a clear task is difficult to evaluate for usefulness.

## 2. Define the page's responsibility

Give each page a distinct purpose and boundary. If a topic already has a canonical explanation, extend or link that page instead of creating a competing account.

## 3. Confirm source authority

Inspect the current main.py before documenting runtime behavior. Treat historical notes, screenshots, and recollection as supporting context rather than authority over the implementation.

## 4. Pin the reviewed revision

Record the commit or revision used for source-sensitive review. This allows a later maintainer to distinguish an outdated statement from a mistake in the original review.

## 5. Separate fact from guidance

Label source-derived behavior, recommended review practice, and hypothetical examples distinctly. Readers should not mistake a suggested workflow for functionality implemented by the project.

## 6. Check every behavioral claim

For each statement about execution, identify the relevant source construct or verify it during a controlled manual run. Remove or qualify claims that cannot be supported.

## 7. Validate terminology

Use the same name for a concept throughout a page and across linked pages. Explain project-specific terms at first use and avoid introducing alternate names that could imply different behavior.

## 8. Review heading hierarchy

Use headings to expose the page's logical structure. Avoid skipped levels, headings that merely decorate paragraphs, and long sequences of headings with no explanatory content.

## 9. Make titles descriptive

A title should communicate the page's subject and intended value without requiring the reader to open it. Avoid vague labels such as “notes” when a more specific name is available.

## 10. Write useful introductions

Open with the page's purpose, scope, and relationship to the source or other documentation. Help readers decide quickly whether the page answers their question.

## 11. Keep paragraphs focused

Give each paragraph one main idea and enough context to understand it. Split dense passages when readers must hold several unrelated conditions in mind.

## 12. Explain sequence explicitly

When order matters, use numbered steps or a clear sequence description. Do not rely on readers to infer ordering from a collection of loosely related bullets.

## 13. Prefer concrete wording

Use direct descriptions of actions and outcomes. Replace ambiguous terms such as “handles” or “works” with the specific operation or observable result where the source supports it.

## 14. Define unfamiliar terms

Briefly define technical terms that a reader needs to understand the page. Avoid over-explaining familiar language or expanding into unrelated background material.

## 15. Use lists for parallel items

Use bullets for comparable items and numbered lists for ordered procedures. Keep list items grammatically consistent and avoid mixing instructions, rationale, and warnings without clear labels.

## 16. Review code formatting

Put filenames, paths, identifiers, commands, and literal values in code formatting. Check spelling and capitalization carefully because readers may copy these references.

## 17. Make examples reproducible

State prerequisites, inputs, actions, and expected observations for examples. Mark illustrative or hypothetical examples so readers do not treat them as verified project output.

## 18. Avoid fabricated output

Only present terminal output or screenshots as actual project evidence when captured from a real run. Otherwise label the content as illustrative and avoid implying execution occurred.

## 19. Check internal links

Open each changed relative link and verify that its target exists at the intended repository path. Confirm that renamed or moved pages have no stale references in nearby navigation.

## 20. Check external links proportionately

Review external destinations when practical and avoid relying on a link as the only explanation. If access or availability cannot be checked, say so rather than claiming the destination works.

## 21. Verify index placement

Add a page to the most relevant section of the documentation index. Use a concise description that tells readers why the link is useful, and avoid duplicate entries.

## 22. Keep navigation balanced

Group related pages under meaningful categories. If one category becomes unwieldy, consider a focused sub-index rather than adding arbitrary headings or repeated links.

## 23. Check link text quality

Use descriptive link labels that make sense out of context. Avoid repeated labels such as “here” when several destinations appear on the same page.

## 24. Review cross-page consistency

Compare terminology, source references, and stated boundaries across pages that cover related topics. Resolve contradictions or explain why their scopes differ.

## 25. Review accessibility

Use meaningful heading order, descriptive links, readable wording, and text alternatives where images are included. Do not rely on color or visual position alone to convey essential meaning.

## 26. Keep tables purposeful

Use a table only when readers need to compare structured attributes. Give columns clear headings, keep cells concise, and prefer lists when the relationship is sequential or narrative.

## 27. Check image context

Ensure each image supports the surrounding explanation and has an accurate caption or alternative description when needed. Remove screenshots that are stale, redundant, or expose unrelated private information.

## 28. Avoid unnecessary duplication

Search nearby documentation before adding repeated explanations. Prefer a canonical page and link to it, while retaining only the context a reader needs at the point of use.

## 29. Preserve useful historical context

Dated maintenance records can explain why a decision was made, but clearly distinguish them from current behavior specifications. Link to current guidance where appropriate.

## 30. State limitations honestly

Identify untested platforms, unavailable environments, manual-only checks, and assumptions. Do not convert absence of a reported issue into a guarantee of correctness.

## 31. Review privacy and security

Inspect examples, screenshots, paths, and copied diagnostics for personal information or secrets. Share only what is necessary for the documentation purpose.

## 32. Check maintenance ownership

Make clear which page is canonical and who or what process should keep it current. If no owner is defined, identify the maintenance responsibility without inventing a named owner.

## 33. Evaluate change size

Keep each documentation update focused enough to review. Separate unrelated reorganizations or topic expansions so reviewers can understand the purpose and evidence for each change.

## 34. Perform a final reader pass

Read the page from the perspective of its intended audience. Check whether the reader can find the purpose, follow the explanation, understand caveats, and reach the next useful resource.

## 35. Record review evidence

Summarize the source revision, links checked, examples inspected, and any manual validation performed. State what was not checked so the record does not overstate assurance.

## 36. Approve only supported claims

Before merging, confirm that the page is internally coherent, source-faithful, navigable, and appropriately qualified. Leave unresolved claims out or mark them clearly for later verification.
