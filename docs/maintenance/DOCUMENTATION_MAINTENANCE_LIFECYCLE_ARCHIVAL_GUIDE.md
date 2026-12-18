# Documentation Maintenance Lifecycle and Archival Guide

## 1. Purpose and scope

This guide defines a lightweight lifecycle for maintaining the repository's documentation over time: intake, ownership, drafting, verification, publication, review, supersession, and archival. It is intended for maintainers who need to keep explanations useful without allowing historical notes to become accidental specifications.

The project is a compact Python Turtle game. `main.py` remains the authority for runtime behavior; this guide governs documentation maintenance and does not authorize application-code changes.

## 2. Treat the index as the entry point

Use `docs/README.md` to understand the maintained documentation map. A page that is useful but absent from the index is difficult to discover; an indexed page that no longer exists is a broken navigation promise.

## 3. Assign a clear page purpose

Each maintained page should answer a recognizable reader question. State its scope early and avoid combining unrelated operational, behavioral, and historical topics merely because they share a keyword.

## 4. Prefer one canonical owner

Choose one page as the canonical home for each detailed topic. Other pages should link to it or summarize only what their own audience needs, rather than duplicating full explanations.

## 5. Define the intended audience

Identify whether a page serves a player, contributor, reviewer, or maintainer. Use terminology and detail appropriate to that audience, and avoid making every page repeat the full repository introduction.

## 6. Capture maintenance requests

Record the requested correction, the page or claim involved, and the reason it matters. Separate a reported documentation defect from a proposed runtime change.

## 7. Triage by impact

Prioritize inaccuracies that could mislead a user about setup, input, execution, results, or shutdown. Cosmetic improvements can be scheduled after correctness and discoverability issues.

## 8. Confirm the current source revision

Before changing behavior descriptions, inspect the current `main.py` and identify the relevant statements. Do not rely solely on a previous guide or an old commit's explanation.

## 9. Classify the proposed edit

Decide whether the task is a correction, clarification, navigation change, new reference, or archival action. This classification helps select the smallest suitable change.

## 10. Check whether a page already exists

Search the index and relevant canonical pages before creating another document. If the existing page owns the topic, improve it there unless a distinct audience or purpose justifies a new page.

## 11. Record the reason for a new page

A new page should have a distinct purpose that cannot be served clearly by an existing page. Its introduction should explain its scope and relationship to neighboring references.

## 12. Keep maintenance notes historical

Dated maintenance records describe work performed at a point in time. They should not be treated as current behavioral specifications unless the current source and maintained references independently support the claim.

## 13. Separate facts from recommendations

Label source-derived behavior, manual observations, recommendations, and future proposals distinctly. Readers should be able to tell what the game does from what a maintainer suggests.

## 14. Use precise language for input

When documenting the bet, preserve the distinction between a falsey dialog result and a non-empty string. The current code lowercases the value for comparison but does not trim whitespace or validate it against the configured colors.

## 15. Preserve the movement rule

Descriptions of movement should retain the `random.randint(0, 10)` range, including the possibility of zero. Do not imply deterministic movement or a guaranteed winner.

## 16. Preserve the finish comparison

The source checks whether `xcor()` is strictly greater than 370. Do not change this to an inclusive comparison in prose, examples, pseudocode, or diagrams.

## 17. Preserve loop ordering

The threshold check precedes that turtle's forward movement. The inner participant loop continues after the race flag is set false; explain same-pass behavior without suggesting an immediate break.

## 18. Distinguish output channels

The turtles move in the graphics window, while result messages are printed to the terminal. Keep screenshots and text descriptions clear about which output surface they demonstrate.

## 19. Describe shutdown accurately

The program reaches `screen.exitonclick()` after the race logic, including the cancelled-input path. Do not document an automatic close, restart, or keyboard shortcut that the source does not implement.

## 20. Draft for direct comprehension

Use short paragraphs, descriptive headings, and concrete wording. Introduce specialized terms before relying on them, and avoid vague phrases such as 'the system handles it' when the actual behavior can be named.

## 21. Keep examples proportionate

Include only examples that clarify a real task. Label illustrative transcripts, distinguish them from captured observations, and avoid large snippets that duplicate the source without explaining it.

## 22. Use accessible structure

Use headings in a logical hierarchy and descriptive link text. Do not rely on color alone to convey meaning, and keep paragraphs and lists readable when rendered on narrow screens.

## 23. Write useful link labels

Link text should identify the destination or explain why it is useful. Avoid generic labels such as 'here' when a reader needs to understand the destination before opening it.

## 24. Verify relative paths

Check every relative link from the location of the Markdown file that contains it. A path that works from the repository root may be wrong when resolved from a nested maintenance directory.

## 25. Check anchors and filenames

When linking to a heading, verify its generated anchor and exact spelling. Keep filenames stable, descriptive, and consistent with the repository's uppercase underscore naming convention where that convention is used.

## 26. Avoid unnecessary duplication

Before copying a paragraph into another page, ask whether a short summary and link would serve the reader better. Duplicated detail creates multiple places that can drift after a source change.

## 27. Review neighboring pages for conflicts

A new or revised page should not contradict the lifecycle overview, behavior checklist, or another canonical topic page. If an inconsistency is found, decide which page owns the correction and update dependent summaries.

## 28. Verify code fragments manually

Compare snippets with the current source, including indentation, comparison operators, arguments, and ordering. Mark pseudocode explicitly and do not imply that an altered fragment is copied verbatim.

## 29. Verify command instructions

Check that commands use the actual repository name, entry-point filename, and expected working directory. Avoid platform-specific installation commands unless the operating system is stated.

## 30. State environment limits

GUI behavior depends on Python Tk support and a desktop environment able to display the Turtle window. Make these prerequisites visible in setup and troubleshooting material.

## 31. Do not overstate verification

Distinguish a link check, source inspection, manual GUI run, and automated test. Claim only the checks actually performed; do not imply an automated suite or CI workflow without evidence.

## 32. Publish through the index

After creating or renaming a maintained page, add or update its entry in `docs/README.md`. Keep the description concise and accurate, and ensure the destination path matches the committed filename.

## 33. Review the published navigation

After indexing, fetch the index again and confirm the new entry appears exactly once. Check that it is placed in a sensible section and does not displace or duplicate an existing canonical reference.

## 34. Supersede rather than silently erase

When a page is no longer current, prefer an explicit supersession note and a link to its replacement when that history helps readers. Do not leave an obsolete page looking authoritative or delete context without considering inbound links.

## 35. Archive with context

An archived document should explain why it was archived, what period or purpose it represents, and where current guidance lives. Retain useful historical evidence without allowing it to masquerade as current instructions.

## 36. Remove stale navigation carefully

Before removing an index entry, search for references that point to the page. Redirect readers to a maintained replacement where possible and verify that no remaining navigation path implies the retired page is current.

## 37. Complete the maintenance record

A finished documentation change should leave a clear page purpose, accurate source references, checked links, appropriate index navigation, and an honest statement of verification and limitations. Revisit the page when later source changes affect its claims.
