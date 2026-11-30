# Release Notes Authoring Guide

This guide describes how to write accurate, reader-focused release notes for the Turtle Race repository. Its central rule is to trace every release claim to the exact target revision and evidence actually collected.

## 1. Purpose and audience

Use this guide to prepare concise release notes that explain what changed for users and maintainers. Release notes summarize a particular revision; they do not replace source documentation, test evidence, or a changelog.

## 2. Choose the release boundary

Identify the exact commit or tag being described and the previous release used for comparison. Do not describe an open-ended branch as though it were a finalized release.

## 3. Verify the comparison range

Inspect the commits and changed files between the two release references. Confirm that the range is complete and that merge commits or reverted work are interpreted correctly.

## 4. Read the final source state

Review the implementation at the release target, not only intermediate commits. A later change in the same range may alter or remove an earlier behavior.

## 5. Separate shipped work from proposals

Include only changes present in the target revision. Keep planned improvements, unmerged pull requests, and ideas in a separate roadmap or issue.

## 6. Write for the intended reader

Decide whether the note is aimed at a player, a person running the script, or a maintainer. Explain technical details only to the extent that they help that reader act.

## 7. Lead with the practical outcome

Begin with the most useful user-visible result. Avoid leading with internal commit counts, file names, or implementation trivia unless the audience is maintainers.

## 8. Describe changes in plain language

Translate code-level edits into observable effects. If a change has no user-visible effect, label it as maintenance or documentation rather than implying a gameplay improvement.

## 9. Distinguish features from maintenance

Use separate headings for new behavior, behavior changes, fixes, maintenance, and documentation. This prevents a documentation addition from being mistaken for a runtime feature.

## 10. Avoid unsupported benefit claims

Do not claim the race is faster, fairer, more reliable, or more accessible unless the implementation and evidence support that statement.

## 11. State unchanged behavior when relevant

If a release is documentation-only, say that runtime behavior is unchanged. This is clearer than allowing readers to infer that the program has new features.

## 12. Describe input behavior accurately

When input handling changes, state what values are accepted and how cancellation or empty input behaves. Do not promise validation or normalization that the source does not implement.

## 13. Explain participant changes

If the number, color, or order of turtles changes, describe the visible participant impact and verify that configuration and placement remain consistent.

## 14. Explain movement changes

If movement logic changes, describe the range or rule that users can observe. Distinguish a changed random range from a claim that a particular turtle will win.

## 15. Describe finish-line changes

State the actual threshold and comparison semantics when they matter to the release. Avoid ambiguous phrases such as 'crosses the line immediately' if detection occurs on a later loop visit.

## 16. Explain result-output changes

Identify whether result messages appear in the terminal, graphics window, or another surface. Do not imply an on-screen announcement when output is printed to the console.

## 17. Document shutdown changes

If close behavior changes, explain the user interaction required and the circumstances in which the window exits. Do not conflate race completion with window closure.

## 18. List runtime prerequisites

Mention the Python runtime and graphical support requirements when a release changes setup expectations. Avoid listing optional tools as mandatory dependencies.

## 19. Describe platform limitations

State known display or GUI constraints only when they are confirmed and relevant. Separate a platform limitation from a defect in the program logic.

## 20. Summarize verification honestly

List the checks actually performed, such as source inspection, automated checks, or a manual GUI run. Do not turn an intended test plan into a passed result.

## 21. Record untested areas

Mention meaningful areas that were not exercised, especially where GUI availability or nondeterministic movement limits confidence. Keep this section factual and proportionate.

## 22. Explain randomness to readers

If movement remains random, avoid fixed race-duration or winner guarantees. If randomness changes, describe the new mechanism without promising deterministic outcomes unless a seed or replay feature exists.

## 23. Call out compatibility impact

State whether existing launch commands, Python versions, input expectations, or file layouts need to change. If there is no known migration, say so only after checking.

## 24. Provide upgrade or setup steps

Give the minimum actions needed to use the release, such as obtaining the updated source or installing a required runtime component. Do not invent package installation steps.

## 25. Identify known issues

Include reproducible unresolved issues that materially affect use. Link each issue to its tracker entry when available rather than presenting speculation as a defect.

## 26. Avoid overstating fixes

For a fix, describe the symptom addressed and the evidence that confirms it. Do not claim all related failures are eliminated unless the scope was tested.

## 27. Link authoritative references

Link the release tag, comparison, relevant documentation, and issue records. Prefer stable repository URLs over copied fragments that can become stale.

## 28. Keep version metadata consistent

Check that the release title, tag, date, and commit reference agree. If the repository has no formal version tag, identify the exact commit instead of inventing a version number.

## 29. Review wording for ambiguity

Replace vague terms such as 'improved', 'optimized', or 'fully fixed' with specific behavior. Define technical terms that a non-maintainer reader may not know.

## 30. Use a repeatable note structure

A practical structure is: summary, user-visible changes, maintenance, verification, known limitations, and setup or compatibility notes. Omit empty headings rather than filling them with generic text.

## 31. Perform a final source-to-note check

For every factual sentence, identify the source change or evidence that supports it. Remove claims that cannot be traced to the release target.

## 32. Preserve release-note history

Keep published notes associated with the release they describe. When correcting a note, make the correction visible rather than silently rewriting historical claims.
