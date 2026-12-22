# Race Session Observation and Outcome Reporting Guide

## Purpose and source boundary

This guide defines a repeatable way to observe, describe, and review one execution of the Turtle Race program. It is a documentation aid, not a claim that the application already records structured telemetry or persists session history. The current implementation in `main.py` is the behavioral authority; verify the checked-out revision before relying on this guide. Keep observations separate from source-derived facts, and do not change runtime code as part of a documentation-only review.

## 2. Session identity

Record the repository, branch, commit identifier, execution date, and observer. A session description without a revision is difficult to reproduce because even a small source change can alter the sequence or output.

## 3. Environment snapshot

Note the operating system, Python version, turtle/Tk availability, display environment, and launch method when known. Mark unknown values as unknown rather than filling them from memory.

## 4. Pre-run readiness

Before launch, confirm the intended checkout, readable source, available Python interpreter, and a usable graphical display. Distinguish an environment check from proof that the race itself works.

## 5. Launch observation

Record the exact command or IDE action used to start the program. Note whether the window appeared, whether a prompt was shown, and any startup error verbatim.

## 6. Prompt capture

The program requests a color through a text-input dialog. Record whether the dialog appeared and the wording presented at the observed revision; do not assume a prompt was accepted merely because the window opened.

## 7. Input classification

Classify the input as a listed color, a differently cased listed color, an unlisted value, an empty value, or a dismissed dialog. Preserve the actual input privately only when appropriate; summaries usually need the category, not personal data.

## 8. Input-to-source comparison

Compare the entered value with the six configured color names and the lowercasing performed in the winner comparison. Do not describe trimming, validation, or normalization that the source does not implement.

## 9. Window and participant setup

Observe the configured window dimensions and title, then note whether six turtle objects were visibly created. Record visual deviations without assuming they indicate a source defect; display scaling and platform rendering may affect appearance.

## 10. Lane placement

The source assigns six fixed vertical coordinates and starts each turtle at the same horizontal coordinate. Compare visible placement with those configured values, allowing for screen-coordinate conventions and rendering differences.

## 11. Color and identity

Record the configured color sequence and associate each visible turtle with its color. Avoid identifying a turtle by visual position alone if lanes overlap, are clipped, or cannot be distinguished.

## 12. Race activation

The race loop is enabled when the input value is truthy. Record whether the loop began or was skipped, and keep the observed input category alongside this result to make the relationship understandable.

## 13. Movement observation

Each active iteration visits turtles in list order and advances the current turtle by a random integer from zero through ten. A single turtle may therefore appear stationary during an iteration; that observation alone is not evidence of a hang.

## 14. Iteration variability

Do not expect identical movement traces across runs. The program uses random movement and does not set a fixed random seed in the current source; compare behavior ranges and outcomes rather than exact frame-by-frame paths.

## 15. Boundary observation

The winner check uses a strict greater-than comparison against the right-side threshold. Record the first observed crossing and the check order; do not silently rewrite the condition as greater-than-or-equal.

## 16. Winner determination

The first turtle encountered by the loop whose horizontal coordinate is beyond the threshold ends the race. Record the reported winning color and the order in which the condition was observed, without inferring a separate finish-line system.

## 17. Outcome message

The program prints a win or loss message based on comparison between the winning color and the lowercased input. Capture the exact console text when available and distinguish it from an observer's paraphrase.

## 18. Tie and simultaneous crossing

The implementation does not define a tie-resolution rule. Because turtles are checked sequentially, avoid reporting a simultaneous finish unless independent observation supports it; describe the first detected crossing instead.

## 19. Empty and dismissed prompt

An empty or dismissed text-input result is falsy in the current flow, so the race loop is skipped. Record the dialog action and whether the window remained available for the click-to-exit interaction.

## 20. Unexpected input

An unlisted but non-empty input still permits the race loop to run. The comparison is made against the eventual winning color, so describe the result as a mismatch rather than claiming input validation rejected the value.

## 21. Console evidence

Record whether output appeared in the launching terminal or IDE console, and preserve the exact message and any traceback. A visible race window does not establish that console output was captured.

## 22. Completion and window close

After the loop ends, the source calls the click-to-exit screen behavior. Record whether the window awaited a click and whether it closed cleanly; do not conflate race completion with application-process termination.

## 23. Observation timeline

Use a compact timeline with event, observation time, evidence source, and confidence. If exact times are unavailable, use ordered labels such as launch, prompt, movement, result, and close rather than inventing timestamps.

## 24. Expected-versus-observed record

For each check, state the source-based expectation and the actual observation separately. Use statuses such as matched, differed, not observed, or not applicable; explain the evidence behind each status.

## 25. Evidence capture

Prefer concise screenshots of relevant UI states and exact console text where permitted. Include revision and environment context, and avoid capturing unrelated personal information or open applications.

## 26. Reproduction steps

Write steps in the order needed to reproduce the session: select the revision, prepare the environment, launch, respond to the prompt, observe movement, record the outcome, and close the window. Include only actions actually required by the source.

## 27. Repeat-run comparison

When comparing multiple sessions, hold the revision and environment as constant as practical. Vary one input category at a time and acknowledge that random movement prevents exact path matching.

## 28. Failure classification

Separate launch failure, prompt/display issue, unexpected input handling, movement anomaly, outcome-reporting issue, and shutdown issue. Do not label a symptom as a root cause without supporting evidence.

## 29. Severity and impact

Describe impact in terms of whether a user can start, participate in, understand, or close a race. Keep severity proportional to reproducibility and consequence; avoid escalating a one-off visual artifact without corroboration.

## 30. Known implementation limitations

The current source does not persist session records, expose structured telemetry, seed randomness, or implement a dedicated tie policy. Treat any spreadsheet or report created by an observer as an external review artifact, not a built-in application feature.

## 31. Privacy and retention

Keep evidence limited to what is necessary to explain behavior. Avoid storing names, unrelated desktop content, or private input. Define who can access session records and remove temporary captures when the review no longer needs them.

## 32. Reporting template

A concise report should include revision, environment, launch method, input category, observed lane/color setup, movement notes, detected winner, console result, close behavior, evidence references, and limitations. Mark fields not observed instead of leaving ambiguous blanks.

## 33. Reviewing contradictory evidence

When screenshots, console output, and observer notes disagree, preserve each item and check whether they refer to the same run and revision. Re-run under controlled conditions where possible; do not selectively discard inconvenient evidence.

## 34. Maintainer handoff

A useful handoff states the user-visible symptom, reproduction status, source location or behavior involved, evidence, environmental dependencies, impact, and next verification step. Separate confirmed facts from hypotheses and proposed changes.

## 35. Maintaining this guide

Recheck every source-specific statement against the current `main.py` when behavior changes. Update this guide only for a meaningful change in observation or reporting practice, keep examples consistent with verified behavior, and retain historical reports as dated evidence rather than current specifications.
