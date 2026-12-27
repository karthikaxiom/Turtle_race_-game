# Repository Navigation and Knowledge Architecture Guide

## Purpose

This guide describes how to organize repository documentation so contributors can find authoritative information, understand page relationships, and move from a question to relevant evidence without confusing historical notes with current instructions. It treats navigation as part of maintainability: a technically accurate page is less useful when its purpose, location, or relationship to other material is unclear.

The guide applies to the Turtle Race repository's Markdown documentation. It does not change application behavior, establish an undocumented product requirement, or replace source inspection. Runtime claims must continue to be checked against the current `main.py` implementation.

## Scope and working method

Use these principles when adding a page, revising an index, consolidating overlapping material, or reviewing whether a contributor can locate an answer. Start with the reader's task, identify the canonical destination, and verify navigation against the actual repository tree. Prefer a small, coherent information structure over a large collection of near-duplicate pages.

## 1. Organize around reader tasks

Group documentation according to the questions a reader needs to answer: getting started, understanding behavior, changing the project, verifying a result, or maintaining the documentation. A directory should help a reader predict where information belongs. Avoid organizing solely around the sequence in which pages happened to be written.


## 2. Define one primary purpose per page

Give each page a clear question or task it serves. A page may contain supporting context, but its title, opening paragraph, and structure should make the primary purpose apparent. If two pages serve the same task, consider consolidation or an explicit distinction.


## 3. Choose titles that describe the subject

Use concise, descriptive titles that help readers predict the content before opening a page. Prefer concrete subject words over vague labels such as miscellaneous, notes, or overview when a more precise name is possible.


## 4. Write a useful opening summary

Begin with the page's purpose, audience, scope, and any important authority boundary. Readers should know whether the page is a current procedure, conceptual explanation, checklist, or historical record.


## 5. Establish canonical ownership

Identify which page is the maintained source for a topic. Other pages should link to it rather than independently restating the same detailed procedure. This reduces conflicting copies when guidance changes.


## 6. Separate current guidance from historical records

Make the status of dated notes explicit. Historical records explain what was recorded at a point in time; they should not be mistaken for current instructions unless reviewed and adopted as such.


## 7. Build a predictable directory structure

Place pages in directories according to their durable subject and role. Avoid moving files merely to make a directory look symmetrical. A path change should improve findability enough to justify updating references.


## 8. Keep the top-level entry point selective

The main documentation index should guide readers to key starting points and important subject collections. Do not turn it into an exhaustive dump of every paragraph or every dated maintenance artifact.


## 9. Use section headings as navigation landmarks

Use headings that describe the information in the section. Keep heading levels hierarchical and avoid skipping levels for visual effect. A reader scanning the outline should be able to locate the relevant step or concept.


## 10. Use links to explain relationships

A link should help readers move to a related source, prerequisite, or next step. Surround it with enough context to explain why the destination matters. Avoid link text such as click here or this when the destination's subject can be named.


## 11. Link to stable repository-relative paths

Prefer relative links for files within the repository so navigation remains useful across clones and branches. Verify the path and filename exactly, including capitalization, because case-sensitive environments may behave differently from a local machine.


## 12. Avoid fragile references to line numbers

Line numbers change as files are edited. Use them only when a task genuinely requires a precise code location and the reference is expected to be short-lived. Prefer linking to a file and naming the relevant symbol or heading.


## 13. Make prerequisite relationships visible

If a page assumes knowledge from another page, identify that prerequisite near the beginning. Keep the dependency focused; do not force readers through a long chain when a short contextual explanation would suffice.


## 14. Provide a clear next step

At the end of a task-oriented page, identify the natural next action or related reference. The next step should follow from the page's purpose rather than being a generic list of unrelated links.


## 15. Keep navigation labels consistent

Use the same name for a page across indexes, cross-links, and prose. Consistent labels reduce uncertainty and make repository searches more reliable. Update references when a canonical title changes.


## 16. Distinguish overview pages from detailed references

An overview should orient readers and point to focused explanations. A detailed reference should answer a specific question thoroughly. Avoid making the overview a second full copy of all detailed pages.


## 17. Use tables only when comparison benefits

Tables work well for compact comparisons with consistent attributes. For long explanations, procedures, or paragraphs, use headings and lists so the content remains readable on narrow screens and accessible to assistive tools.


## 18. Design lists for scanning

Use ordered lists when sequence matters and unordered lists when items are peers. Keep each item focused and parallel in structure. Do not use numbering merely for visual decoration when order carries no meaning.


## 19. Explain acronyms at first use

Expand an acronym at its first meaningful appearance unless it is universally understood by the intended audience. Keep terminology consistent after introducing it and avoid creating unnecessary project-specific abbreviations.


## 20. Keep terminology aligned with the source

Use names and terms that match the implementation where practical. If documentation introduces a more reader-friendly phrase, define its relationship to the source term so readers can map explanation to code.


## 21. Make examples discoverable and bounded

Place examples near the concept they illustrate and label assumptions. An example should clarify a general rule without implying that an illustrative value or scenario is an exhaustive list of supported behavior.


## 22. Label checklists by their completion meaning

A checklist should state what completion means and what evidence is expected. Distinguish required steps from optional suggestions, and do not let a checked box imply that an unperformed runtime check succeeded.


## 23. Keep commands close to their explanation

Explain what a command is intended to inspect or change before presenting it. Identify the expected working directory and any destructive effect. Avoid commands that depend on unstated local paths or credentials.


## 24. Avoid duplicate procedural copies

When a procedure already exists, link to the canonical page and add only the context needed for the current task. If a second copy is unavoidable for a distinct audience, state which copy owns future updates and how synchronization is reviewed.


## 25. Review accessibility of navigation

Use meaningful link labels, logical heading order, descriptive filenames, and text alternatives when images convey information. Do not rely on color, position, or visual styling alone to communicate status.


## 26. Review search terms and synonyms

Use words contributors are likely to search for in titles, headings, and introductory text. Include a small number of useful synonyms when terminology varies, but avoid keyword stuffing or repeating the same phrase unnaturally.


## 27. Keep page metadata useful

Where the repository uses front matter or other metadata conventions, follow the established format consistently. Do not invent a new metadata scheme for a single page without a clear maintenance benefit.


## 28. Make ownership and freshness understandable

If a page is time-sensitive or maintained by a particular role, state the review expectation or owner where the repository's conventions support it. Avoid decorative last-reviewed dates that are not actually maintained.


## 29. Handle superseded pages explicitly

When a page is replaced, mark its status and link to the successor if the old path must remain for historical reasons. Remove obsolete navigation entries when the old page is no longer a useful destination.


## 30. Review navigation after file moves

After renaming or moving a page, search the repository for references to the old path. Update indexes and cross-links, then verify the new destination exists on the target branch.


## 31. Check navigation from a clean checkout

Review links and paths from the repository tree rather than relying only on an editor preview or local untracked files. A clean checkout helps reveal references that accidentally point to files absent from version control.


## 32. Avoid over-fragmenting the knowledge base

Do not split every short concept into its own file. A page should be independently useful and have a clear reason to exist. Combine tightly related material when doing so improves continuity and does not create an unwieldy document.


## 33. Avoid oversized all-in-one pages

A page that mixes unrelated audiences, tasks, and procedures becomes difficult to scan and maintain. Split it when distinct sections have independent purposes and can be linked coherently without losing essential context.

