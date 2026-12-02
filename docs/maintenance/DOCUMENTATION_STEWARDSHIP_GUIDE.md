# Documentation Architecture and Information Stewardship Guide

This guide describes how maintainers can keep the repository's documentation navigable, accurate, and proportionate to the implementation. It focuses on information structure and long-term stewardship rather than runtime troubleshooting. The current source remains authoritative.

## 1. Define the documentation purpose

Every page should help a reader answer a recognizable question about the project, its behavior, contribution process, or maintenance. Before creating a page, state its intended reader and the decision or task it supports. If that purpose cannot be expressed clearly, the material may belong in an existing page or may not need to be documented.

## 2. Identify the primary audience

Name the primary audience, such as a first-time user, contributor, reviewer, or maintainer. Write for that reader's likely knowledge level and avoid mixing onboarding instructions with internal maintenance procedures without a clear reason.

## 3. Choose one canonical home

Give each stable topic one canonical page. Other pages may link to it or summarize only what their audience needs, but should not independently maintain competing full explanations.

## 4. Separate reference from procedure

Reference material describes facts, interfaces, or configuration. Procedures describe ordered actions. Make the distinction visible so readers know whether they are consulting a specification or following a workflow.

## 5. Separate current guidance from history

Keep current instructions in maintained pages. Put dated decisions and historical context in clearly labeled records so old details are not mistaken for present-day requirements.

## 6. Use the index as a navigation map

The documentation index should group links by reader task or subject. Keep descriptions short and useful, and avoid turning the index into a second copy of each page.

## 7. Make page titles searchable

Use specific titles that contain the topic a reader is likely to search for. Avoid vague names such as 'Notes', 'Miscellaneous', or 'Details' when a precise subject is available.

## 8. Start with the reader's question

Organize a page around the questions a reader needs answered. Put essential scope and prerequisites near the beginning, then provide detail in the order it is needed.

## 9. State scope and exclusions

Explain what a page covers and, where confusion is likely, what it does not cover. Clear boundaries prevent readers from treating a focused guide as a complete specification.

## 10. Put prerequisites before actions

List required tools, permissions, environment assumptions, and starting conditions before procedural steps. Readers should discover blockers before investing effort in a workflow.

## 11. Use consistent terminology

Choose one term for each important concept and use it consistently across related pages. If the source uses a precise identifier, preserve it where that precision matters.

## 12. Explain unfamiliar terms once

Define project-specific or potentially ambiguous terms at first meaningful use. Prefer a short definition and a link to a deeper reference over repeated lengthy explanations.

## 13. Prefer concrete headings

Use headings that describe the content beneath them, such as 'Update the index' rather than 'Other things'. This improves scanning and makes section links meaningful.

## 14. Keep paragraphs focused

Give each paragraph one main idea. Split paragraphs when a sentence changes from a rule to an example, limitation, or exception.

## 15. Use lists for parallel items

Use bullets for unordered collections and numbered steps when order matters. Avoid numbering a list merely for visual decoration if sequence has no meaning.

## 16. Use tables selectively

Use a table when readers need to compare the same attributes across several items. For narrative explanation or long procedures, use headings and prose instead.

## 17. Provide examples with boundaries

Examples should demonstrate a specific rule and state important assumptions. Make clear whether an example is illustrative or directly executable.

## 18. Keep commands copyable

Place commands in fenced code blocks, preserve required punctuation, and explain placeholders. Never include secrets or machine-specific values that readers should not reuse.

## 19. Explain placeholders explicitly

Mark values readers must replace and describe their expected format. Avoid examples that look like literal project settings when they are only illustrative.

## 20. Link instead of duplicating

When another page already owns a detailed explanation, link to it and provide only the context needed here. Duplication increases the chance that one copy becomes stale.

## 21. Verify relative links

Check that relative links resolve from the location of the page containing them. Moving a document may require updating links even when the destination file itself is unchanged.

## 22. Use descriptive link text

Write link labels that explain the destination's subject or purpose. Avoid repeated labels such as 'here' that are difficult to interpret out of context.

## 23. Keep images purposeful

Include an image only when it conveys information that prose cannot communicate as efficiently. Give it a useful caption or surrounding explanation and keep it current with the interface or artifact.

## 24. Provide text alternatives

Describe the relevant content of informative images in nearby text or alternative text where supported. Do not make essential instructions available only through an image.

## 25. Avoid decorative complexity

Use formatting to clarify hierarchy and emphasis, not to decorate every paragraph. A restrained, consistent layout makes important warnings and steps easier to recognize.

## 26. Make warnings actionable

A warning should identify the risk, the condition under which it applies, and the action that avoids or mitigates it. Avoid vague alarm language without a practical instruction.

## 27. Distinguish requirements from recommendations

Use clear language to separate mandatory project rules from optional suggestions. Explain the reason for a recommendation when it materially affects a maintainer's choice.

## 28. Mark assumptions visibly

Identify assumptions that affect whether guidance applies, such as a particular branch, operating system, or runtime. Revisit them when the project or supported environment changes.

## 29. Date volatile information

If a page includes information likely to change, record when it was checked and identify the authoritative place to confirm it. Do not add dates to stable facts merely for appearance.

## 30. Assign page ownership

For important or frequently changing pages, identify the responsible role or maintenance process. Ownership should clarify who reviews changes without making routine contributions unnecessarily difficult.

## 31. Review documentation with code changes

When implementation changes, identify affected pages and update them in the same change where practical. If documentation is intentionally unchanged, make sure that decision is deliberate.

## 32. Audit orphaned pages

Periodically look for pages with no incoming links, unclear purpose, or outdated references. Decide whether to link, consolidate, revise, or remove them through normal review.

## 33. Consolidate repeated material carefully

Before merging pages, compare their scope, audience, and unique details. Preserve useful information and redirect or update incoming links rather than deleting content blindly.

## 34. Validate the finished documentation change

Review spelling, heading order, code formatting, relative links, index placement, and factual consistency. Read the rendered page if formatting could change its meaning.

## 35. Keep the structure proportionate

Add a new page when a topic has a durable purpose and enough substance to justify independent navigation. Otherwise, extend a canonical page with a focused section and a clear heading.
