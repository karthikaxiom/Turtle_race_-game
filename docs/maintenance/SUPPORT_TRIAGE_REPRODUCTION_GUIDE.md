# Support Triage and Reproduction Guide

This guide provides a disciplined way to investigate reports about the Turtle Race application without confusing observed symptoms with confirmed causes. It is a maintenance aid, not a claim that every scenario has been tested. The current `main.py` remains authoritative.

## 1. Establish the report boundary

Capture the exact user-visible symptom, the action immediately before it, and whether the report concerns startup, the input dialog, the race window, movement, result text, or shutdown. Keep separate issues separate; a report that the window does not appear does not by itself establish a movement defect.

## 2. Identify the revision

Record the branch and commit being examined before reproducing a report. Confirm that the working copy corresponds to the revision named by the reporter, and avoid describing behavior from a different revision as if it were observed on theirs.

## 3. Preserve the original wording

Keep the reporter's exact error text and wording in the case notes. Add an interpretation separately. This prevents a paraphrase from silently changing a detail such as whether the dialog was absent, dismissed, or accepted.

## 4. Record the operating environment

Record operating system, Python version, launch method, and whether a graphical desktop session is available. The application uses Python's standard-library `turtle` and `random` modules, while its graphical runtime depends on Tk support.

## 5. Separate startup from race execution

Determine whether execution reaches the screen setup and input dialog. If it does not, investigate launch and runtime prerequisites before analyzing race-loop behavior.

## 6. Check the GUI prerequisite

A headless shell or missing Tk installation can prevent the graphical interface from starting. Record the exact environment and error; do not label this a race-logic failure without evidence.

## 7. Record the launch command

Capture the exact command, current working directory, and terminal or IDE used. Different launch contexts can expose different Python installations or GUI availability.

## 8. Distinguish dialog outcomes

The input dialog occurs before turtle creation. Record whether the user entered text, submitted an empty value, or cancelled the dialog; these outcomes affect whether the race loop begins.

## 9. Avoid assuming input validation

The current program does not present a separate validation workflow. Any non-empty response makes the race loop eligible to start, while the entered text is later compared after lowercasing.

## 10. Preserve whitespace in reproduction

Do not silently trim the entered guess when reproducing a report. The source lowercases the value but does not call `strip()`, so leading or trailing spaces can affect the comparison.

## 11. Check supported color names

The configured participant colors are red, orange, yellow, green, blue, and purple. Record the exact entered value and compare it with this set without assuming the program rejects unsupported text before the race.

## 12. Confirm the participant count

The source creates six turtle objects in the configured color order. If a report describes a different count, first verify the revision and whether the observation came from this application.

## 13. Verify the lane mapping

The configured vertical positions are -70, -40, -10, 20, 50, and 80. Record visible lane differences as observations; do not infer a source change from a screenshot alone.

## 14. Check initial placement

Each turtle is moved to x = -370 and its configured y coordinate before the race loop. Compare the reported initial positions with the source-defined starting coordinates.

## 15. Check window configuration

The screen setup requests a width of 800 and height of 400. The actual displayed window may also be affected by the operating system's window manager and display scaling.

## 16. Record the title precisely

The configured title string is `Turtle Race `, including a trailing space. Avoid treating that invisible trailing space as a user-visible defect unless a concrete integration depends on it.

## 17. Understand the movement range

Each movement step uses `random.randint(0, 10)`, whose endpoints are inclusive. A turtle can therefore remain in place for a step or advance by as many as ten units.

## 18. Do not infer a fixed race duration

Movement is random and there is no fixed number of turns in the source. A single observed completion time is not a guaranteed duration for later runs.

## 19. Check the finish comparison

The source checks whether a turtle's x coordinate is strictly greater than 370. A coordinate equal to 370 does not satisfy that condition.

## 20. Account for check-before-move ordering

The finish condition is evaluated before the current iteration's movement call. A turtle that crosses the threshold during movement is detected on a later visit through the loop.

## 21. Understand same-pass continuation

Setting `race_on` to false does not break the inner `for` loop. Other turtles later in that same pass can still be checked and moved.

## 22. Avoid assuming only one result line

Because the inner loop continues after the flag changes, more than one turtle may satisfy the finish check during the same pass. Record all terminal messages and their order.

## 23. Identify the reported winner source

The displayed winning color is obtained from the turtle's pen color. Compare the message with the actual turtle object that triggered the finish condition.

## 24. Check guess comparison exactly

The source compares the lowercased guess with the winning color. It does not otherwise normalize spelling or whitespace, so preserve the original input in reproduction notes.

## 25. Distinguish terminal output from canvas output

Win/loss messages are printed to the terminal. The turtle window shows the graphical participants; a missing terminal message and a missing graphical object are different symptoms.

## 26. Capture standard output

When investigating a result-reporting issue, preserve the terminal output from the run. Include whether the process was launched from an IDE, terminal, or another environment.

## 27. Observe shutdown separately

After the race loop finishes or is skipped, the program calls `screen.exitonclick()`. Record whether the window remains open and whether a click closes it.

## 28. Reproduce the empty-input path

An empty or cancelled input produces a falsey value for the initial `race_on` assignment. In that path the race loop is skipped, and execution proceeds to the screen shutdown call.

## 29. Do not conflate cancellation with a crash

A skipped race after empty input is consistent with the source's truthiness check. Report an exception separately if one is actually raised.

## 30. Record randomness limitations

The source does not set a random seed. Repeated runs are not expected to produce identical movement sequences, and a single run cannot establish a deterministic movement pattern.

## 31. Keep reproduction attempts independent

Restart the application for each distinct reproduction attempt and record its input and outcome. This makes it easier to distinguish a repeatable symptom from ordinary random variation.

## 32. Change one condition at a time

When investigating an environment-dependent issue, vary one factor per attempt, such as launch method or input value. Record the unchanged conditions so the comparison remains meaningful.

## 33. Preserve a clean baseline

Before experimenting, compare the working tree with the intended revision and note any local edits. Local modifications can otherwise be mistaken for repository behavior.

## 34. Avoid speculative fixes during triage

First establish the symptom and its trigger. Do not edit the source merely to make an error disappear before recording the original behavior and evidence.

## 35. Use source references in findings

Tie each code-level conclusion to the relevant statement or block in `main.py`. A symptom description alone is not evidence that a particular branch or loop caused it.

## 36. Separate fact, observation, and hypothesis

Label source-confirmed behavior as fact, a reproduced run as observation, and an unverified explanation as hypothesis. Keep these categories distinct in reports and handoffs.

## 37. Record unsuccessful reproduction

If the reported behavior cannot be reproduced, document the exact revision, environment, steps, and number of attempts. Do not convert a failed reproduction into proof that the report is invalid.

## 38. Describe test coverage honestly

State which paths were exercised and which were not. Do not claim full test coverage based on a single successful launch or one completed race.

## 39. Avoid unsupported platform claims

Record the actual platform and runtime tested. Do not generalize a result from one machine to every operating system or Python installation.

## 40. Keep the issue scope narrow

A support report should identify one primary symptom and any directly related evidence. Track unrelated usability suggestions or feature requests separately from defects.

## 41. Define a useful handoff

A handoff should include revision, environment, exact steps, expected behavior, actual behavior, captured output, reproduction status, and remaining uncertainty.

## 42. Verify documentation against source

Before publishing a triage conclusion, re-check the current source for the relevant behavior. If the implementation has changed, update the explanation rather than carrying forward a historical assumption.

## 43. Close with an evidence-based disposition

Classify the report as reproduced, not reproduced, environment-blocked, or requiring more information. State the evidence supporting the disposition and the next concrete action without overstating certainty.

## 44. Create a minimal reproduction

Reduce the steps to the smallest sequence that still produces the symptom. Keep the original longer sequence in the case record so the reduction remains traceable.

## 45. Distinguish intermittent from random behavior

State whether the symptom occurs on every attempt or only some attempts. Random movement can change race timing, but it does not by itself explain unrelated startup or GUI errors.

## 46. Record timing as approximate

If timing matters, note when the dialog appears, when movement begins, and when output is printed. Use approximate observations unless a reliable timestamping method was used.

## 47. Capture screenshots with context

A screenshot should include enough of the application window to identify the state being reported. Pair it with the input, revision, and terminal output because an image alone may omit important execution details.

## 48. Preserve exception tracebacks

Copy the complete traceback, including exception type and call locations. The final line alone may not identify the original failure point.

## 49. Distinguish warnings from exceptions

Record whether a message is a warning, informational output, or an exception that stops execution. Do not describe every terminal message as a crash.

## 50. Check for stale processes

Confirm that an earlier application instance is not being mistaken for the current attempt. Record how the prior window or process was closed before starting a fresh reproduction.

## 51. Verify the active interpreter

When behavior differs between machines or launch methods, record the executable path and Python version used by the actual process rather than relying on the version installed most recently.

## 52. Confirm module availability

Check that the active Python environment can import the standard-library modules used by the script. Record the exact import error if an import fails.

## 53. Separate installation from configuration

A missing GUI toolkit, an unavailable display, and an application configuration issue are distinct categories. Gather evidence for the specific category before proposing remediation.

## 54. Record display conditions

Note display resolution, scaling, remote-desktop use, and whether the session is local or remote when window sizing or visibility is part of the report.

## 55. Check window focus and visibility

If the application appears not to respond, verify whether its window is behind another window, minimized, or outside the visible desktop before concluding that the program is frozen.

## 56. Observe input dialog focus

Record whether the input dialog receives keyboard focus and whether the user can submit it. Keep focus problems separate from the value returned after submission.

## 57. Record exact input characters

For comparison failures, preserve capitalization, spaces, punctuation, and the complete entered string. Avoid replacing the input with a normalized example in the evidence record.

## 58. Distinguish case from spelling

The source lowercases the guess for comparison, but lowercasing does not correct misspellings or map aliases to configured colors. Record these as separate input conditions.

## 59. Check result wording verbatim

Compare the full printed win/loss sentence, including the reported color, with the source branch. Record terminal encoding or truncation if the displayed text differs.

## 60. Avoid relying on visual lane order alone

Use the configured color list and y-position list as the source of participant identity. Screenshots, themes, or display rendering can make color perception ambiguous.

## 61. Note movement observations carefully

A turtle that appears stationary for one moment may have received a zero movement step. Observe multiple turns before treating a single pause as a failure.

## 62. Distinguish slow rendering from no movement

Allow the interface a reasonable observation interval and note whether the window is responsive. Do not infer that the loop has stopped solely because movement is not immediately visible.

## 63. Check the event-loop context

The turtle graphics window relies on its GUI event handling. Record whether the window becomes responsive after the expected interaction, and avoid assuming that terminal output alone describes GUI responsiveness.

## 64. Record resource constraints

If the application is run on a constrained or remote machine, note CPU load and session conditions. Treat resource pressure as a possible environmental factor, not a confirmed cause without supporting evidence.

## 65. Compare a known-good environment

When practical, repeat the same revision and steps in a separate environment known to support Tk. Keep the comparison controlled and record any differences in interpreter or display setup.

## 66. Do not modify dependencies without evidence

The script imports only `turtle` and `random`. Before adding packages or changing dependency files, identify a concrete requirement or failure that justifies the change.

## 67. Keep environment repair reversible

If a local runtime adjustment is needed, record the original setting and the exact change. Prefer a reversible environment-level correction over an unrelated source edit.

## 68. Keep logs privacy-conscious

Include only information needed to investigate the behavior. Remove unrelated personal data, credentials, and private paths before sharing logs or screenshots.

## 69. Avoid collecting secrets

Never request passwords, access tokens, or account credentials as part of application triage. A local reproduction should not require disclosure of secrets.

## 70. Label attachments consistently

Use filenames that identify the issue, revision, and evidence type without embedding personal information. Keep original files unchanged when creating redacted copies.

## 71. Maintain an evidence chronology

Order observations by time: launch, dialog interaction, first visible movement, finish detection, printed result, and shutdown. This helps reviewers understand the sequence without inferring missing events.

## 72. Record expected and actual separately

Write the expected outcome and the actual outcome in separate fields. If expected behavior is not specified by the source or product owner, label it as an expectation supplied by the reporter.

## 73. Avoid converting preference into defect

A request for faster movement, different colors, or another result presentation may be a feature suggestion rather than a defect. Classify it separately unless current documented behavior is violated.

## 74. Prioritize by user impact

Describe who is blocked and which part of the application is affected. Prioritization should reflect the demonstrated impact and scope, not only the intensity of the wording in a report.

## 75. Separate severity from confidence

A potentially serious symptom can still have an uncertain cause. Record impact and confidence independently so urgency does not become mistaken certainty.

## 76. Identify a safe workaround

If a workaround is known, state its exact conditions and limitations. Do not recommend bypassing runtime safeguards or making unreviewed code changes merely to close a support case.

## 77. Record workaround side effects

Note whether a workaround changes launch steps, input behavior, window handling, or the evidence available for later diagnosis. A workaround is not equivalent to a verified fix.

## 78. Define a retest trigger

State which change or new evidence should cause the issue to be retested, such as a source revision, interpreter change, GUI installation, or clarified reproduction step.

## 79. Recheck after a proposed fix

Repeat the original reproduction steps against the candidate revision and compare the outcome with the baseline. Also check adjacent paths that the change could affect.

## 80. Confirm the fix is in the tested revision

Record the exact commit containing the proposed fix and confirm that the reproduction environment is running that revision. Avoid validating an uncommitted local edit while reporting the result as a repository fix.

## 81. Review adjacent execution paths

If a change touches input handling, check both non-empty and empty input paths. If it touches race-loop behavior, consider finish detection, same-pass continuation, and result output as related review areas.

## 82. Preserve the original issue record

Do not replace the initial report with a later interpretation. Append reproduction findings, clarifications, and disposition so the history of the investigation remains understandable.

## 83. Communicate uncertainty plainly

Use direct language such as 'not yet reproduced' or 'consistent with the current source' when evidence is incomplete. Avoid definitive root-cause statements until the cause is demonstrated.

## 84. Close the reporter feedback loop

Share the disposition, the revision tested, and any remaining limitation with the reporter. If more information is required, ask for a specific missing observation rather than a broad request to investigate further.

## 85. Retain only useful case evidence

Keep the minimal steps, relevant output, environment details, and source references needed for future review. Remove duplicate or unrelated material while preserving the original record where retention is required.
