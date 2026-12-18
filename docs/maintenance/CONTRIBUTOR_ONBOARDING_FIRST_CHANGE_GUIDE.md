# Contributor Onboarding and First-Change Guide

## 1. Purpose and audience

This guide helps a new contributor move from repository orientation to one small, reviewable contribution. It complements the repository contribution guide: it provides a practical learning sequence and working habits, not a replacement for project rules. The implementation remains a compact Python Turtle game, and `main.py` is authoritative for runtime behavior.

## 2. Start with repository orientation

Begin with the root README, then inspect the documentation index and contribution guide. Identify the entry point, the focused behavior references, and the scope of the project before proposing a change. Avoid assuming that a familiar feature from another race game exists here.

## 3. Confirm the source of truth

Read `main.py` directly before making a behavioral statement. Treat README prose and older maintenance notes as explanatory material that may need reconciliation. If a source detail is unclear, record the uncertainty and inspect the relevant statements rather than inferring intent.

## 4. Learn the startup sequence

Trace screen creation, dimensions, title, configuration lists, and the input dialog in source order. This sequence gives context for later object creation and race activation. Do not reorder it in a walkthrough merely to make the narrative shorter.

## 5. Understand the input gate

The dialog result is stored before turtle creation, and the race flag is set from its truthiness afterward. A cancelled or empty result leaves the race inactive; a non-empty value enables it even when it is not a supported color.

## 6. Inspect the participant configuration

Review the color and vertical-position lists together. Their shared index associates each participant color with one lane. Preserve their pairing and ordering when explaining the current setup.

## 7. Trace object construction

Follow the loop that creates six turtle objects, applies each configured color, lifts the pen, positions the object, and appends it to the list. Each step contributes to the initial state used by the race loop.

## 8. Understand the main loop

Read the outer `while race_on` and inner traversal as nested control flow. The outer condition controls whether another pass begins; the inner loop processes the current participant collection.

## 9. Read the finish condition literally

The source tests whether a turtle's x-coordinate is strictly greater than 370. Do not simplify this to greater-than-or-equal or describe it as a drawn finish line.

## 10. Preserve check-before-move ordering

The threshold check happens before that turtle's movement call. A turtle that crosses the threshold during movement is not recognized until a later turn. This ordering is important when describing timing.

## 11. Understand the random range

Each movement call uses `random.randint(0, 10)`. Both endpoints are possible, including a zero-distance turn. Do not predict a fixed winner or duration from this rule.

## 12. Follow the result branch

When a participant qualifies, the code sets the race flag false, reads its pen color, compares it with the lowercased bet, and prints a win or loss message. Keep this sequence intact in explanations.

## 13. Know why the inner pass continues

Setting the outer-loop flag false does not break the inner `for` loop. Remaining participants in that pass are still visited and moved before the outer condition is checked again.

## 14. Identify output surfaces

Movement appears in the Turtle graphics window; result messages are printed to the terminal. A complete manual observation should account for both surfaces.

## 15. Understand shutdown

The final `screen.exitonclick()` call follows the race logic. The window closes on a click; do not claim a timer-based or keyboard-based close action.

## 16. Set up Python

Use a Python 3 installation with the standard-library `turtle` and `random` modules available. The GUI also depends on Tk support supplied by the Python environment.

## 17. Use a graphical desktop

Run the game in an environment capable of opening a desktop window. A headless environment may not support the interactive Turtle window, even if Python itself is installed correctly.

## 18. Run from the repository root

Use the root README's clone and run instructions. Running from the repository root makes the documented relative paths and entry-point command straightforward.

## 19. Launch from a terminal

A terminal launch makes standard-output messages visible. If the script is launched in a way that hides the terminal, the graphics window may appear without an obvious place to see the result text.

## 20. Explore documentation by topic

Use the docs index to choose the narrowest page relevant to the question: input, movement, threshold timing, output, or shutdown. Prefer updating an existing canonical page when it already owns the topic.

## 21. Distinguish current behavior from proposals

The README lists possible extensions separately from current features. Do not present restart controls, sound, persistent scores, or speed boosts as implemented behavior unless source changes establish them.

## 22. Make the first contribution small

Choose one narrowly scoped correction, clarification, or missing explanation. Avoid combining unrelated cleanup, feature requests, formatting changes, and behavior changes in a first contribution.

## 23. Write a clear problem statement

Explain what a reader or maintainer cannot currently understand, where the confusion occurs, and what evidence shows the documentation or behavior needs attention. Keep assumptions separate from observed facts.

## 24. Check for an existing owner page

Before creating a new Markdown file, search the index and relevant pages for an existing canonical home. A focused addition to an established page is usually easier to maintain than another overlapping guide.

## 25. Define the intended outcome

State what the contribution should make clearer or safer to review. For documentation work, describe the intended reader outcome; for code work, describe the intended observable behavior and any preserved invariants.

## 26. Keep runtime scope explicit

Say whether the change modifies `main.py` or runtime behavior. Documentation-only work should not imply that the game has been tested or changed. Code changes should identify the affected execution path.

## 27. Preserve project simplicity

The project is a small single-file exercise. Keep additions proportionate, avoid unnecessary frameworks, and explain any proposed dependency in terms of a concrete requirement.

## 28. Avoid unrelated refactoring

Do not reformat or reorganize unrelated code while making a focused change. A small diff makes cause and effect easier to inspect and reduces accidental behavioral changes.

## 29. Use source-backed terminology

Use consistent terms for the input dialog, turtle list, race flag, threshold check, random movement, terminal result, graphics window, and click-to-close action. Avoid introducing alternate names that obscure the implementation.

## 30. Verify documentation links

Check relative Markdown links against the target branch before submitting. Confirm both the path and the destination's relevance; a link that resolves to an unrelated page is still a documentation defect.

## 31. Review code examples

Compare every copied code fragment with the current source. Preserve indentation, condition operators, call arguments, and statement order. Mark pseudocode as pseudocode rather than presenting it as executable source.

## 32. Review claims about tests

The project contribution guide describes manual checks. Do not claim automated tests, CI, coverage, or cross-platform verification unless those facilities exist and have actually been run.

## 33. Plan manual verification

For runtime changes, identify the specific input path and visible behavior to inspect. Include the graphics window and terminal where relevant, and note the environment used.

## 34. Handle randomness appropriately

Verify the movement rule and boundary behavior rather than expecting a specific participant to win. If a captured run is included, label it as one observation, not a deterministic expected result.

## 35. Check cancellation separately

A cancelled dialog is a distinct startup path. Confirm that no race pass begins and that the window remains available for the final click-to-close behavior.

## 36. Check supported and unsupported guesses

Exercise a supported color and an unsupported non-empty value when reviewing input behavior. Remember that comparison lowercases the bet but does not trim surrounding whitespace.

## 37. Review the diff before submission

Inspect changed files, line-level scope, accidental generated files, and any unexpected edits. Confirm that only intended files changed and that no personal machine paths or secrets were included.

## 38. Write a useful contribution summary

State the purpose, files affected, runtime impact, verification performed, and known limitations. Keep claims proportional to the evidence actually collected.

## 39. Respond to review with evidence

When a reviewer identifies an issue, answer with the exact correction or a concise explanation grounded in source or observed behavior. Re-run relevant checks after changing the contribution.

## 40. Leave a maintainable handoff

Ensure the final documentation is indexed, links resolve, canonical ownership is clear, and unresolved limitations are visible. A future maintainer should be able to understand why the change exists and how it was checked.

## 41. First-change completion checklist

Before calling a first contribution ready, confirm that the repository and source were inspected; the issue and intended outcome are clear; scope is narrow; current behavior is distinguished from proposals; documentation links and snippets are checked; runtime verification is proportionate to the change; random outcomes are not overclaimed; the diff contains no unrelated or private material; and the contribution summary records evidence and limitations.
