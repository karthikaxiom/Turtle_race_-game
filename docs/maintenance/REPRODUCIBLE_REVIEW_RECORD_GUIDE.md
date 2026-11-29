# Reproducible Review Record Guide

This guide defines a consistent way to capture and share evidence about the Turtle Race program. It emphasizes revision identity, reproducible setup, source-led observations, and honest limits on what a test establishes.

## 1. Purpose and scope

Use this guide to produce a review record that another maintainer can reproduce without relying on undocumented assumptions. It covers evidence capture and traceability; it does not change or redefine program behavior.

## 2. Identify the reviewed revision

Record the full commit SHA and branch before inspecting behavior. A branch name alone is not a stable identifier because its target can move.

## 3. Confirm the source of truth

Inspect `main.py` at the recorded revision. Treat explanatory documentation as navigation and context, not as a substitute for the executable source.

## 4. State the review question

Write one testable question for the review, such as whether an empty input skips the race loop. Avoid combining unrelated behaviors into one result.

## 5. Define the review boundary

List the files, functions, runtime stages, and observable outputs included. Explicitly note areas that were not examined.

## 6. Record the environment

Capture the operating system, Python version, launch method, and availability of a graphical desktop. Include only details that can affect reproduction.

## 7. Check runtime prerequisites

Confirm that the standard-library modules and Tk-based turtle graphics support are available in the chosen Python installation. Do not infer GUI availability from Python installation alone.

## 8. Record the launch command

Save the exact command and working directory used to start the script. This helps distinguish application behavior from path or interpreter selection errors.

## 9. Separate static and runtime evidence

Label source inspection, command output, screenshots, and observed interactions as different evidence types. A source trace is not proof that a GUI session ran successfully.

## 10. Describe the input precisely

Record the exact dialog value, including capitalization, leading or trailing spaces, and whether the dialog was cancelled. These distinctions matter to the current input handling.

## 11. Capture startup ordering

Note that screen setup and the input dialog occur before turtle creation. A report about startup should identify which stage was reached before the symptom appeared.

## 12. Verify the configured participant set

Compare the six configured colors with the six vertical lane positions. Record order as well as membership because traversal follows the constructed list.

## 13. Record initial placement

The participants begin at x = -370 and use the configured y coordinates. Record observed placement separately from values read in source.

## 14. Describe movement evidence

The movement call uses a random integer from zero through ten on each participant visit. A single run does not establish a fixed movement sequence.

## 15. Avoid false determinism claims

Do not promise an exact winner or duration from an ordinary run. The source does not seed the random generator or persist a replay trace.

## 16. Trace one participant turn

For a selected participant, record the order of threshold check, possible result handling, and movement. This order explains delayed recognition at the finish boundary.

## 17. Check the finish comparison

The condition is strictly greater than 370. Equality is not sufficient; record the observed x coordinate and the comparison being evaluated.

## 18. Explain crossing versus detection

A move can carry a turtle beyond the threshold after its check has already occurred. The next visit is when that crossing can be detected.

## 19. Trace the outer loop flag

When a finish is detected, the race flag is set false. Record that assignment, but do not assume it interrupts the current inner loop.

## 20. Inspect same-pass continuation

The participant loop has no break after the finish branch. Remaining participants can still be processed and moved before the outer loop condition is checked again.

## 21. Account for multiple result lines

If more than one participant meets the condition during one pass, multiple messages can be emitted. Preserve their order in the evidence record.

## 22. Verify winner identity

The result branch reads the participant's pen color. Do not infer the winner solely from lane position, screen appearance, or the user's guess.

## 23. Check guess comparison behavior

The guess is lowercased for comparison, but the source does not trim whitespace or validate against the configured colors. Record the exact value used.

## 24. Distinguish empty and unsupported input

An empty or cancelled value makes the race flag false. A nonempty unsupported value still starts the race and will not match a configured winner color.

## 25. Locate result output

The win/loss message is sent to standard output through `print`. Capture the launching terminal, not just the graphics window.

## 26. Record the terminal state

Note whether the process is still running, has returned to the shell, or is waiting in the screen click handler. These states can look similar from the window alone.

## 27. Verify the close interaction

After the race loop ends or is skipped, the script calls `screen.exitonclick()`. Record whether a click was required and whether the window closed.

## 28. Use screenshots carefully

A screenshot can document visible layout or a dialog, but it cannot prove hidden control flow, random values, or terminal output that is outside the captured frame.

## 29. Preserve terminal evidence

Copy exact output lines and retain their order. Include the command prompt context where useful, while removing unrelated personal or machine-specific details.

## 30. Repeat only with a stated purpose

If a second run is needed, state what uncertainty it addresses. Random movement means differences between runs are not automatically regressions.

## 31. Compare runs on equivalent conditions

Keep interpreter, launch method, input, and display environment consistent when comparing behavior. Record unavoidable differences rather than silently treating runs as equivalent.

## 32. Classify the observed symptom

Choose a provisional category: source logic, input interpretation, random progression, GUI/display setup, terminal visibility, or shutdown interaction.

## 33. Separate observation from interpretation

Write what happened first, then the proposed explanation. Mark an explanation as unconfirmed until evidence supports it.

## 34. Record negative results precisely

If a behavior was not observed, state how many attempts were made and under what conditions. Do not generalize a small sample into proof of impossibility.

## 35. Document limitations

List missing GUI access, unavailable logs, incomplete reproduction, or any other constraint that limits confidence. A transparent limitation is better than an unsupported pass claim.

## 36. Link evidence to the revision

Attach the full commit SHA to each evidence set. If source changes during review, restart or clearly split the record by revision.

## 37. Write a reproducible conclusion

Summarize the confirmed behavior, reproduction steps, evidence references, and remaining uncertainty. Keep proposed fixes separate from factual findings.

## 38. Review record completeness

Before sharing, check that another maintainer can identify the revision, recreate the environment, follow the steps, and understand which claims are observed versus inferred.

## 39. Close with ownership and follow-up

Name the next review action or explicitly state that none is required. If follow-up work is opened, link it and avoid implying it is already complete.
