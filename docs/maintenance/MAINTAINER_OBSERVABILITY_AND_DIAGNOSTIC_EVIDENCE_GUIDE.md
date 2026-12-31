# Maintainer Observability and Diagnostic Evidence Guide

## Purpose

This guide explains how maintainers can reason from observable behavior to carefully bounded diagnostic conclusions in the Turtle Race project. It is a documentation aid, not a claim that the repository contains a logging, telemetry, or automated diagnostics subsystem.

## Scope

The current implementation in `main.py` is authoritative. This guide addresses evidence that can be gathered from source inspection and ordinary manual execution without changing runtime behavior. It does not prescribe speculative instrumentation or claim that unobserved internal states are externally visible.

## Working principle

Separate what the source guarantees, what a particular run visibly demonstrates, what the environment may influence, and what remains unknown. Record the revision and conditions before drawing conclusions.


## 1. Establish the revision under review

Record the branch, commit identifier, and working-tree state before investigating a report. A conclusion tied to an unidentified revision is difficult to reproduce and may describe code that is no longer current.

## 2. Define the reported symptom precisely

Rewrite broad descriptions such as “the race is broken” into a visible outcome: prompt absent, window not appearing, no movement, unexpected winner message, or window remaining open. Avoid adding causes to the symptom statement.

## 3. Separate observation from interpretation

Keep raw observations distinct from explanations. “The prompt returned no value” is an observation; “the GUI toolkit failed” is a hypothesis that needs separate evidence.

## 4. Identify the observable surfaces

For this script, relevant surfaces include the graphics window, the text-input dialog, turtle positions and appearance, terminal output, and the final click-to-close interaction. Do not imply hidden telemetry exists.

## 5. Build a source-led execution outline

Trace screen creation, configuration, input collection, turtle creation, race activation, movement, threshold checks, result output, and shutdown in source order. This outline helps locate where an observed symptom could arise.

## 6. Record environment context

Note Python version, operating system, desktop session, display availability, and relevant turtle/Tk support when known. Mark unknown values explicitly rather than filling them with assumptions.

## 7. Distinguish launch failure from runtime behavior

A process that fails before creating the window has not demonstrated race-loop behavior. Capture the earliest visible error and identify whether execution reached the relevant source statement.

## 8. Verify prompt handling carefully

The text-input dialog may return a color string or a false-like value when cancelled. Record the actual interaction and avoid treating cancellation as proof of a graphics failure.

## 9. Preserve input as observed

Capture the exact entered value, including capitalization and surrounding whitespace, when it is safe and necessary to reproduce the behavior. Do not silently normalize the report before comparing it with the code.

## 10. Understand the activation condition

The race starts only when the input result is truthy. A cancelled or empty response leaves the race loop inactive; this is a source-defined branch, not necessarily a crash.

## 11. Check turtle initialization as a sequence

Review object creation, color assignment, pen-up state, initial coordinates, and collection insertion in order. A partial setup may produce a different visible window from a fully initialized race.

## 12. Compare participant configuration

The color list and vertical-position list are indexed together during creation. When diagnosing a mismatch, verify their lengths and order in the current source rather than relying on an old screenshot.

## 13. Inspect initial placement

The turtles are placed at a common horizontal starting coordinate and separate vertical lanes. Distinguish an initialization placement issue from later movement.

## 14. Treat random movement as variable

Movement uses random values, so two runs need not produce identical trajectories. A different winner alone is not evidence of a regression.

## 15. Record run conditions for comparisons

For manual comparisons, keep the same revision, input, environment, and observation method where possible. State remaining differences, especially the uncontrolled random progression.

## 16. Observe the threshold condition

The finish check uses a strict greater-than comparison against the right-side boundary. A turtle exactly at the boundary does not satisfy that check at that evaluation.

## 17. Respect statement ordering

Within each participant pass, movement and the subsequent threshold check occur in a particular order. Describe the order from the source; do not infer a continuous collision detector.

## 18. Account for same-pass processing

After a finish is detected, the loop's remaining statements and participant iteration should be considered when explaining the observed result. Avoid claiming an immediate interruption unless the source performs one.

## 19. Interpret the winner value

The winner is derived from the turtle's pen color when the threshold condition is met. Confirm that the visible participant color and stored pen color correspond before diagnosing a mismatch.

## 20. Compare the user's guess correctly

The comparison lowercases the winning color and compares it with the original input value. Capitalization in the guess is therefore relevant; do not assume all input variants are normalized.

## 21. Distinguish cancellation from a losing guess

Cancellation prevents the race loop from starting, whereas a non-empty guess can lead to a win or loss message. These are different execution paths and should be reported separately.

## 22. Capture terminal output verbatim

Record the exact message and punctuation when investigating result reporting. Paraphrased descriptions can conceal whether the win or loss branch actually ran.

## 23. Diagnose missing output conservatively

No visible terminal message may mean the race did not reach the threshold check, the loop never started, or output was not observed in the expected terminal. Gather evidence before selecting a cause.

## 24. Review the shutdown path

After the result branch, the script waits for a screen click before ending the graphics interaction. A window that remains open may be waiting for that expected interaction rather than being stuck.

## 25. Separate GUI and terminal evidence

The turtle window and terminal are different observation surfaces. Record where an error or message appeared and whether the graphics window remained responsive.

## 26. Preserve error text and traceback

If execution raises an exception, capture the complete traceback and the first relevant project frame. Do not replace it with a guessed summary or omit the exception type.

## 27. Classify evidence by strength

Direct source statements and reproducible observations are stronger than recollection. Screenshots, exact output, environment notes, and revision identifiers help others assess a report.

## 28. Use screenshots with context

A screenshot can show window appearance or a visible state, but usually cannot prove the preceding execution path. Pair it with steps, input, revision, and a short explanation of what it captures.

## 29. Avoid over-reading a single run

One run can establish that a particular outcome occurred under recorded conditions. It cannot establish that random outcomes are deterministic or that a rare failure is impossible.

## 30. Compare expected and observed behavior

Write the expected behavior from the current source, then record the actual observation. If the expectation itself is uncertain, mark it for source review rather than presenting it as fact.

## 31. Check documentation against source

Before updating a diagnostic page, verify relevant statements in main.py. If implementation and documentation disagree, identify the source revision and correct the documentation without changing runtime code.

## 32. Record diagnostic limitations

State what could not be observed, reproduced, or verified. A missing display, unavailable GUI session, or absent traceback limits the conclusion and should remain visible in the record.

## 33. Protect private information

Remove personal paths, usernames, tokens, and unrelated desktop content from shared evidence. Retain only details needed to reproduce or understand the reported behavior.

## 34. Avoid speculative instrumentation claims

Do not describe the project as having structured logs, metrics, tracing, or diagnostic modes unless those mechanisms are present in the inspected revision. Proposed future instrumentation must be labelled as a proposal.

## 35. Choose proportionate next checks

Prefer the smallest source inspection or manual reproduction that can distinguish the leading explanations. Do not expand a narrow report into unrelated testing without a reason.

## 36. Record a diagnostic disposition

Classify the report as reproduced, not reproduced, environment-dependent, insufficient evidence, or resolved only when the available evidence supports that label. Include the reason and remaining uncertainty.

## 37. Link findings to maintenance work

When a finding leads to a documentation or code change, record the related issue or commit and the exact behavior addressed. Keep the diagnostic record separate from assumptions about future fixes.

## 38. Recheck after a change

Repeat the relevant observation on the resulting revision and compare it with the original evidence. A successful edit or clean diff alone does not demonstrate corrected runtime behavior.

## 39. Close with a bounded conclusion

Summarize the symptom, revision, environment, evidence, source explanation, checks performed, and limitations. State only what the evidence supports and identify any follow-up needed.
