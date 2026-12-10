# Test Evidence and Reproducibility Guide

## Purpose

This guide explains how to capture, organize, and evaluate evidence from manual or automated checks of the Turtle Race repository. Its goal is to make verification claims traceable and repeatable. It does not imply that the project currently has a test framework, continuous integration service, telemetry, or a formal test laboratory.

## Source authority

The current `main.py` is authoritative for implemented behavior. Documentation can guide a review but must be checked against source. A test record should identify the revision it concerns and distinguish an observed result from an expectation or hypothesis.

## Evidence principles

1. Record what was actually done, not what was intended.
2. Tie results to a specific revision and relevant environment.
3. Keep reproduction steps concise, ordered, and complete.
4. Preserve useful original output without exposing private information.
5. Separate expected results from observed results.
6. Label checks that were blocked, inconclusive, or not run.
7. Avoid claiming exhaustive coverage from a limited sample.
8. Retain enough context for another maintainer to understand the result.

## Minimum evidence record

A useful record includes a check identifier, purpose, revision, environment, prerequisites, steps, expected result, observed result, outcome, evidence location, limitations, and recorder/date. Unknown fields should be marked unknown rather than guessed.


## 01. Check identity

Assign a short stable identifier to each check and use it consistently in notes, evidence filenames, and review comments. The identifier should help locate the record without encoding private information or relying on a temporary machine path.

## 02. Objective and scope

State the behavior or requirement the check is intended to examine. Define what is included and excluded so a passing result is not interpreted as proof of unrelated behavior.

## 03. Revision pinning

Record the full commit SHA and branch or reference used for the check. If local edits are present, record their status and summarize the difference. A branch name alone is insufficient because it can point to a different revision later.

## 04. Environment identity

Capture only environment details that can influence the result, such as operating system, Python version, graphical session, and relevant dependency versions. Avoid unnecessary device identifiers, personal account information, and private paths.

## 05. Prerequisite record

List the prerequisites needed to execute the check and whether each was available. If a GUI display, package, or permission is missing, state that the check was blocked rather than substituting an unverified assumption.

## 06. Test data description

Describe the category and relevant properties of input data without including secrets or personal content. Where exact values matter, use safe synthetic values and explain any transformation applied to the original input.

## 07. Setup instructions

Record the working directory, interpreter or environment selection, and setup actions needed before execution. Keep setup separate from the steps that exercise the behavior so another person can identify where a failure occurred.

## 08. Command capture

Preserve the exact command used when command-line execution is relevant. Include required arguments and note whether the command was run from a repository root or another directory. Redact sensitive values without changing the technical meaning.

## 09. Ordered reproduction steps

Write each action in the order performed, including the starting state and any interaction required. Avoid combining several actions into a vague sentence. Another person should be able to follow the sequence without needing undocumented context.

## 10. Expected outcome

Describe the expected result before recording the observation. Ground expectations in current source, an explicit requirement, or a maintained behavior page. If the expected result is uncertain, mark it as an open question.

## 11. Observed outcome

Record what happened in neutral, concrete terms. Include relevant visible output, state changes, or errors. Do not replace an observation with an interpretation such as 'the GUI is broken' unless the evidence supports that broader conclusion.

## 12. Outcome classification

Use clear outcomes such as passed, failed, blocked, inconclusive, or not run. Explain the reason for blocked and inconclusive outcomes. Do not treat absence of an error message as proof that the intended behavior occurred.

## 13. Evidence selection

Attach only evidence that supports the stated result. A screenshot may show visible state, a terminal excerpt may show an error, and source inspection may support a control-flow claim; each has different evidentiary limits.

## 14. Screenshot context

When capturing a screenshot, retain enough surrounding context to understand the state and action that produced it. Avoid cropping away relevant messages or adding annotations that could be mistaken for original application output.

## 15. Terminal output

Preserve the relevant command and output together where practical. Include the exit status when available. If output is shortened, indicate that it is an excerpt and retain the original evidence in an appropriate private location.

## 16. Error and traceback handling

Copy error text accurately and preserve the order of traceback frames. Record the action that preceded the error. Do not infer root cause solely from the final exception line; inspect the surrounding context and reproduce where possible.

## 17. Input boundary coverage

For input-related checks, select values that represent relevant categories such as ordinary valid input, empty input, whitespace, alternate casing, cancellation, and unsupported entries when applicable. Record only the categories that matter to the behavior under review.

## 18. Random behavior

When behavior includes randomness, record the number of attempts and the observed range or pattern. Do not expect identical outcomes unless the implementation provides a deterministic control. Separate a plausible random variation from a repeatable failure.

## 19. Timing observations

For timing-sensitive observations, record the conditions and method used to judge timing. Avoid unsupported precision from manual observation. If the timing result is approximate, label it approximate and explain the limitation.

## 20. GUI interaction

For graphical checks, record the visible action, resulting state, and whether the window remained responsive. State whether the test was performed in a desktop session or could not be performed because a graphical display was unavailable.

## 21. Repeatability

Repeat a check when repeatability is relevant, keeping the revision and environment stable. Record how many attempts were made and whether the outcome was consistent. If conditions changed between attempts, do not combine them into one repeatability claim.

## 22. Reproduction confidence

Describe confidence based on the quality and consistency of the reproduction. One clear repeatable sequence may be strong evidence for a specific symptom, while an intermittent or environment-dependent report may require more observations.

## 23. Negative results

A check that did not reveal a problem supports only the scenario and conditions actually exercised. State the scope of the negative result and avoid generalizing it to all inputs, systems, or execution paths.

## 24. Test limitations

Record unavailable platforms, missing prerequisites, untested boundaries, and any constraints that reduce confidence. Limitations should be visible near the result rather than buried in a separate unrelated note.

## 25. Source inspection evidence

When source inspection supports a conclusion, identify the relevant file and code area and state what was observed. Source inspection can establish implemented conditions or branches, but it does not prove that a runtime scenario was executed.

## 26. Manual versus automated checks

Label a check as manual or automated and identify the actual method used. Do not call a command-line inspection an automated test suite unless it is executed by a test harness with defined assertions.

## 27. Evidence integrity

Keep original evidence intact. If evidence must be redacted, retain a secure original where appropriate and record that a redacted copy was shared. Do not alter timestamps, output, or other context in a way that changes the interpretation.

## 28. Privacy and secrets

Before sharing evidence, inspect it for passwords, tokens, private account details, personal data, and sensitive filesystem paths. Remove unnecessary sensitive information and never commit credentials or private diagnostic dumps to the repository.

## 29. Evidence naming

Use filenames that identify the check, revision or short SHA, and evidence type. Keep names concise and avoid personal names or confidential data. If multiple attempts exist, include a clear attempt number or timestamp.

## 30. Evidence storage

Store evidence in an approved location with access appropriate to its sensitivity. Do not assume that a local path is available to another reviewer. If evidence is not committed, provide a clear reference and explain access constraints.

## 31. Traceability to findings

Link each finding to the check and evidence that supports it. State whether the finding is confirmed, suspected, or unresolved. A reviewer should be able to move from a summary to the underlying observation without guesswork.

## 32. Retest after changes

When a correction is made, identify the new candidate revision and repeat the relevant check. Evidence from an earlier revision may explain the original defect but cannot by itself establish that the new revision resolves it.

## 33. Evidence review and closure

Before closing a verification record, confirm that the revision and environment are identifiable, the steps and expected result are clear, the observed result is factual, evidence is relevant and safely stored, limitations are visible, and linked findings have a disposition. Keep the record concise, reproducible, and aligned with what was actually checked.
