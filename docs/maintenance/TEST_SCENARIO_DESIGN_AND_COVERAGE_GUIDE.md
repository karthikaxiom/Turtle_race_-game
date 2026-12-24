# Test Scenario Design and Coverage Guide

## Purpose

This guide describes a practical, source-led approach to designing test scenarios for the Turtle Race application. It helps reviewers translate implemented behavior and user-facing expectations into a clear set of checks, while distinguishing verified coverage from assumptions.

## Scope and authority

Use the checked-out `main.py` as the authority for current runtime behavior. Record the revision, environment, and test method. This guide does not claim that an automated test suite, coverage instrumentation, or a continuous-integration test matrix already exists.

## Coverage principle

A useful scenario has a specific objective, controlled preconditions, reproducible steps, observable expected behavior, and a recorded result. Coverage should be described by behavior exercised and evidence collected, not by the number of scenarios written.

## Source-grounded scenario design

Derive scenarios from actual input paths, state transitions, boundaries, output, and shutdown behavior. Keep proposed future behavior in a separate improvement section so test expectations do not accidentally describe features that have not been implemented.

## 3. Record the baseline revision

Capture the commit identifier and branch before designing or executing scenarios. Recheck the revision if the working tree changes; results from different revisions should not be combined as if they describe one build.

## 4. Inventory observable behavior

List user-visible and externally observable behaviors, including startup, prompt presentation, input response, turtle setup, movement, winner detection, printed output, and window closure. Keep internal implementation details separate from observable outcomes.

## 5. Define scenario objectives

Give every scenario one primary question it answers. Avoid combining unrelated checks into one long run because a failure then becomes difficult to localize.

## 6. Specify preconditions

Record the environment, launch method, display availability, and any required setup. State assumptions explicitly and mark unknown preconditions rather than silently treating them as satisfied.

## 7. Write reproducible steps

Use short, ordered actions that another reviewer can follow from a clean launch. Include the exact input category and the point at which observations should be made.

## 8. Define expected observations

Describe what should be visible or printed based on the reviewed source. Avoid vague expectations such as works correctly; state the prompt, movement, outcome, or close behavior that can actually be checked.

## 9. Separate expected and actual

Keep the expected result and observed result in different fields. This prevents an observation from being retroactively presented as the original test expectation.

## 10. Choose evidence proportionately

Use screenshots, console excerpts, revision identifiers, or observer notes only where they help establish the result. Evidence should support the specific assertion made by the scenario.

## 11. Launch success scenario

Start the program using the documented command or launcher and verify whether the expected turtle window appears. Record startup errors and environment details if it does not.

## 12. Startup failure scenario

Where safe and practical, exercise a missing or unavailable prerequisite in a controlled environment. Record the exact failure and recovery path; do not alter a user's normal environment merely to manufacture a failure.

## 13. Prompt visibility scenario

Verify that the color-entry dialog is presented during startup and that its request is understandable. Record the platform and display context because dialog appearance can vary.

## 14. Listed color scenario

Exercise each configured color as a selected value across separate runs where feasible. Confirm the outcome comparison uses the selected color and record the winner reported by that particular run.

## 15. Case variation scenario

Enter a listed color with different letter casing and observe the comparison result. Keep this distinct from whitespace and spelling tests because the source explicitly lowercases the input but does not perform general input cleanup.

## 16. Unlisted value scenario

Use a non-empty value that is not one of the configured color names. Observe whether the race still runs and how the final comparison is reported; do not expect a validation rejection that the source does not implement.

## 17. Empty input scenario

Submit an empty response and observe whether the race loop is skipped. Record what the user sees next and whether the window can still be closed.

## 18. Prompt dismissal scenario

Dismiss the dialog using the platform's available control and record the returned behavior. Treat dismissal separately from entering a non-empty value.

## 19. Turtle count scenario

Verify that six turtle objects are created and can be distinguished in the rendered race window. Record any clipping or rendering issue separately from object-creation evidence.

## 20. Color assignment scenario

Check that each created turtle receives its corresponding configured color. Record the observed association rather than inferring it solely from vertical position.

## 21. Initial placement scenario

Compare the visible starting arrangement with the configured common horizontal start and individual vertical positions. Note display scaling or clipping that could affect the observation.

## 22. Movement range scenario

Observe several movement iterations and confirm that each active turtle can advance by a variable non-negative amount. A zero-distance step is permitted and should not be misclassified as a defect.

## 23. Randomness scenario

Repeat the same input across multiple runs and compare movement traces. Do not require identical traces; the current program uses random movement without a fixed seed.

## 24. Iteration order scenario

Observe that turtles are processed in their list order during each loop pass. Use source inspection alongside runtime evidence if visual timing is too fast to distinguish reliably.

## 25. Right-boundary scenario

Review the strict greater-than boundary condition using source inspection and controlled observations where feasible. Do not equate touching the threshold with crossing it.

## 26. First detected winner scenario

Record which turtle first satisfies the winner check in the loop and the corresponding reported color. Avoid assuming the application evaluates all finishers and then ranks them.

## 27. Winning outcome scenario

Use a run where the entered color matches the detected winning color and verify the printed win message. Record both the input and actual winner rather than assuming a predetermined race outcome.

## 28. Losing outcome scenario

Use a run where the entered color differs from the detected winner and verify the printed loss message. Because movement is random, report the observed winner rather than predicting one.

## 29. Console output scenario

Confirm that the result text is available in the console associated with the launch method. Record whether a graphical-only launch hides or redirects standard output.

## 30. Window persistence scenario

After race completion, observe whether the window remains available for the click-to-exit interaction. Distinguish expected waiting from an unresponsive state using a deliberate click.

## 31. Exit interaction scenario

Click the completed race window as required by the screen-exit behavior and verify whether it closes. Record any exception or process that remains after closure.

## 32. Repeated session scenario

Launch and complete multiple independent sessions to identify setup or shutdown problems that appear only after repetition. Reset the observation record for each run.

## 33. Boundary and edge inventory

Maintain a list of boundary conditions including empty input, mixed case, unlisted input, zero movement, threshold equality, and first detected crossing. Mark each as source-inspected, runtime-tested, or not tested.

## 34. Negative test discipline

Negative scenarios should challenge one assumption at a time and remain safe to execute. Avoid destructive environment changes or unsupported claims based on a single anomalous run.

## 35. Coverage matrix

Map each behavior to its scenarios, execution status, evidence, and known limitations. A matrix makes gaps visible but should not imply completeness merely because every row has a label.

## 36. Coverage claims

Use precise terms such as source-reviewed, manually exercised, observed, or automated. Do not report code coverage percentages unless a suitable measurement tool was run against the stated revision.

## 37. Defect reporting

When a scenario fails, capture the reproduction steps, expected and actual results, environment, revision, evidence, and impact. Separate the observed symptom from the suspected cause.

## 38. Retest and regression

After a fix, rerun the failing scenario and the most relevant neighboring scenarios. Record the new revision and compare results; never overwrite the original failure evidence.

## 39. Guide maintenance

Revalidate source-specific scenarios whenever `main.py` changes. Add or revise cases only when they improve behavioral coverage, and keep unimplemented proposals clearly separated from current test expectations.
