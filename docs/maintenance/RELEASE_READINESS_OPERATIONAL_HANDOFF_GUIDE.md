# Release Readiness and Operational Handoff Guide

This guide provides a repeatable, evidence-led process for reviewing a proposed Turtle Race game release and handing it to another maintainer. It is a documentation aid, not proof that a release has passed. Confirm all source-dependent statements against the current `main.py`, repository state, and actual runtime.

## Purpose and use

Use this guide before packaging, demonstrating, or handing off a revision. Record what was inspected, what was executed, what remains uncertain, and who owns the next action. Do not turn an untested checklist item into a pass claim.

## 1. Identify the candidate revision

Record the branch, commit SHA, and review date. Ensure every reviewer is referring to the same candidate revision rather than a moving branch tip.


## 2. Confirm repository cleanliness

Inspect the working tree and identify unrelated, generated, or untracked files. Record any exceptions and ensure the release candidate contains only intended changes.

## 3. Review the change summary

Summarize the user-visible and maintenance changes included in the candidate. Link each statement to a file, commit, or verified observation.

## 4. Check source authority

Treat the current main.py as the behavioral authority. Resolve discrepancies between source, older notes, screenshots, and proposed release descriptions.

## 5. Verify documentation alignment

Review affected documentation pages and confirm they describe the current implementation rather than an earlier revision.

## 6. Inspect dependency declarations

Identify the dependencies actually imported or required by the program. Do not add presumed packages without verifying runtime need.

## 7. Confirm Python availability

Record the Python interpreter version used for the check and whether it meets the project's documented requirements.

## 8. Check graphical runtime prerequisites

Verify that the required graphical environment is available in the target session. Record headless or remote-session limitations explicitly.

## 9. Prepare a clean launch

Start from a known working directory and a fresh application process. Record the exact launch command and any environment assumptions.

## 10. Confirm repository cleanliness

Inspect the working tree and identify unrelated, generated, or untracked files. Record any exceptions and ensure the release candidate contains only intended changes.

## 11. Review the change summary

Summarize the user-visible and maintenance changes included in the candidate. Link each statement to a file, commit, or verified observation.

## 12. Check source authority

Treat the current main.py as the behavioral authority. Resolve discrepancies between source, older notes, screenshots, and proposed release descriptions.

## 13. Verify documentation alignment

Review affected documentation pages and confirm they describe the current implementation rather than an earlier revision.

## 14. Inspect dependency declarations

Identify the dependencies actually imported or required by the program. Do not add presumed packages without verifying runtime need.

## 15. Confirm Python availability

Record the Python interpreter version used for the check and whether it meets the project's documented requirements.

## 16. Check graphical runtime prerequisites

Verify that the required graphical environment is available in the target session. Record headless or remote-session limitations explicitly.

## 17. Prepare a clean launch

Start from a known working directory and a fresh application process. Record the exact launch command and any environment assumptions.
