# Manual Acceptance Review Guide

## Purpose and authority

This guide provides a repeatable, source-led method for reviewing the Turtle Race application's observable behavior before a change is accepted. The implementation in `main.py` remains authoritative. This guide describes review practice; it does not claim that a test was run or that a behavior exists unless the current source and actual observation support that conclusion.

## 1. Establish the review baseline

Record the target branch, commit SHA, working-tree state, and the exact revision of `main.py`. Compare every observation against that immutable baseline so that reviewers do not accidentally combine behavior from different revisions.

## 2. Define the acceptance question

Turn the proposed change into one observable question. Avoid broad goals such as “works correctly”; specify the input, action, expected visible result, and relevant boundary condition.

## 3. Identify the affected surface

Trace the changed lines to the runtime surface they influence: startup, input dialog, turtle setup, movement, finish detection, result output, or shutdown. Keep the review proportional to the actual dependency path.

## 4. Separate source facts from expectations

Label statements as source-derived, manually observed, or proposed expectation. A code path can establish intended mechanics, but it cannot prove that a desktop environment rendered or responded as expected.

## 5. Prepare a clean execution environment

Record Python version, operating system, graphical-session availability, display configuration, and dependency installation method. Do not treat a missing GUI display as an application behavior failure without recording the environment.

## 6. Verify launch prerequisites

Check that the required interpreter and imported modules are available before launching. Record the exact command and whether startup reached the expected application window.

## 7. Review the input path

Inspect how the input dialog is opened, what value it returns, and how the caller handles that value. Test only input cases supported by the implementation and record unsupported cases as such.

## 8. Review input normalization

Check whether case, whitespace, empty values, or unexpected text are normalized or passed through unchanged. Do not assume forgiving input handling unless the source implements it.

## 9. Confirm participant configuration

Compare participant names, colors, and object creation with the current source. Record the observed mapping rather than relying on an older screenshot or historical note.

## 10. Inspect initial placement

Verify the configured starting positions and lane arrangement against the source. Note window dimensions and scaling because they can affect visual interpretation.

## 11. Observe movement at a safe pace

Watch enough turns to establish that movement occurs and that the visible participants correspond to the configured objects. Avoid inferring randomness quality from a single short run.

## 12. Distinguish randomness from determinism

Separate fixed setup values from random movement outcomes. A different run may produce a different winner without indicating a regression.

## 13. Review movement ordering

Trace the iteration order and the point at which each participant moves. Record any same-turn ordering effects that influence the visible finish sequence.

## 14. Check finish-boundary semantics

Read the exact comparison used for the finish threshold. Record whether equality is sufficient or whether the position must pass the threshold; do not paraphrase the operator loosely.

## 15. Check evaluation timing

Identify when the finish condition is evaluated relative to movement and loop progression. This determines whether other participants can move during the same pass.

## 16. Review termination behavior

Follow the break or return path after a finish condition is met. Confirm whether the enclosing loop ends immediately or whether the current iteration completes.

## 17. Verify result branching

Trace the condition that selects the win or loss message. Confirm the input value used by that comparison and avoid assuming case-insensitive matching.

## 18. Inspect terminal output

Record the exact class of output shown in the terminal and distinguish it from graphics-window content. Capture messages without editing their wording in evidence.

## 19. Inspect graphics output

Observe window title, dimensions, participant visibility, and any rendering anomalies. Screenshots should include enough context to identify the tested revision and environment.

## 20. Verify shutdown interaction

Check the final interaction required to close the graphics window. Record whether the application waits, exits, or remains responsive after the race ends.

## 21. Test a normal scenario

Choose a supported ordinary input and run the application from a fresh process. Record the starting conditions, visible progression, result, and shutdown outcome.

## 22. Test a boundary scenario

Select a boundary case justified by the source, such as an input value at a comparison boundary. State why the case is relevant before interpreting the result.

## 23. Test an unsupported scenario carefully

If exploring invalid input, describe it as exploratory unless the project defines a supported error contract. Do not convert undefined behavior into an acceptance requirement.

## 24. Repeat stochastic scenarios

Repeat runs when evaluating behavior affected by randomness. Record the number of trials and observed range; do not claim statistical reliability from a small informal sample.

## 25. Capture reproducible evidence

For each observation, preserve the revision, command, environment, input, expected result, actual result, and relevant screenshot or log. Keep original evidence unaltered.

## 26. Record a failed observation

Describe the first reproducible divergence, not merely the final symptom. Include the exact steps and distinguish application output from environment or launch errors.

## 27. Avoid overclaiming from screenshots

A screenshot can support a visible-state claim at one moment. It cannot alone establish loop ordering, randomness distribution, internal state, or successful behavior across repeated runs.

## 28. Review regression scope

Compare the changed behavior with neighboring paths that share the same state or control flow. Add checks only where a plausible dependency exists; avoid unrelated expansion.

## 29. Record limitations explicitly

List untested platforms, unavailable GUI environments, unverified input cases, and any missing evidence. A transparent limitation is more useful than an unsupported pass.

## 30. Evaluate accessibility of evidence

Ensure screenshots and written observations identify relevant controls and states in plain language. Do not rely on color alone to communicate participant identity or a pass/fail outcome.

## 31. Review documentation consistency

Check links, headings, terminology, and references against the current documentation index. Remove stale claims and keep historical notes clearly distinguished from current behavior.

## 32. Make an evidence-based acceptance decision

Accept only when the stated criteria are met by evidence tied to the reviewed revision. Otherwise record the unresolved condition, assign a follow-up, and leave the change unaccepted rather than treating missing evidence as success.
