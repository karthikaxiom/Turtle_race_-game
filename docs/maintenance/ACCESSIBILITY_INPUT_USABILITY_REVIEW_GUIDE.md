# Accessibility and Input Usability Review Guide

This guide provides a source-led method for reviewing the accessibility and usability of the Turtle Race game's visible interface and input flow. It is a review aid, not a claim that unimplemented accessibility features exist. Verify every behavior against the current `main.py` and the actual runtime before recording a finding.

## Review principles

- Separate source facts from observed behavior and recommendations.
- Do not describe a proposed improvement as an existing feature.
- Keep the review scoped to the current implementation and the environment in which it was exercised.
- Record limitations, including checks that could not be performed.

## 1. Define the review scope

Identify the exact revision, files, runtime environment, and user journey being reviewed. State whether the review covers only the startup input dialog, the race window, terminal output, or the complete lifecycle. Exclude unrelated platform or assistive-technology claims unless they were actually tested.


## 2. Record the tested environment

Record the operating system, Python version, display scaling, window manager or desktop session, and relevant GUI toolkit availability. Include only details that affect the observed interaction; avoid assuming all environments behave identically.


## 3. Map the user journey

Describe the sequence from launch through input, race execution, result presentation, and shutdown. Mark optional or conditional paths only when the source or a runtime observation confirms them.


## 4. Inspect keyboard reachability

Determine which visible controls can receive keyboard focus and which actions can be completed without a pointer. Do not infer keyboard support from the presence of a dialog or window.


## 5. Check focus visibility

Observe whether the active control is visually distinguishable during keyboard navigation. Record the control, action, environment, and whether focus indication was clear or absent.


## 6. Review input prompt wording

Check that the prompt communicates what value is expected and what the user should do next. Quote only the minimum text needed to identify ambiguity.


## 7. Review input constraints

Trace accepted values and comparisons in the source. Document case handling, whitespace handling, and unsupported entries separately rather than describing them collectively as validation.


## 8. Check cancellation behavior

Exercise cancellation only if the input mechanism exposes that action. Record the actual returned value and subsequent program behavior without assuming cancellation is handled specially.


## 9. Review error recovery

Determine whether invalid or unexpected input is rejected, retried, normalized, or allowed to continue. State the observed behavior precisely and do not promise recovery where none exists.


## 10. Review regression coverage

After a change, repeat the original reproduction path and check adjacent lifecycle steps that may be affected by the same control or state.


## 11. Record untested areas

List checks that were skipped, blocked, or unavailable and explain why. An untested item must not be reported as passed.


## 12. Prepare a concise findings summary

Summarize the highest-impact verified barriers, their reproduction steps, and recommended next actions. Keep speculative ideas in a separate section.


## 13. Complete review sign-off

Record reviewer, date, revision, environment, outstanding issues, and the evidence supporting the conclusion. Sign-off means the stated scope was reviewed, not that every accessibility standard was certified.


## 14. Check dialog discoverability

Confirm that the initial prompt appears at the expected point in the startup flow and is identifiable as the next required action. Record any delay or ambiguity observed.


## 15. Inspect default selections

If a control has a default value, verify what it selects and whether that default is visible. Do not assume a default is safe or intentional without evidence.


## 16. Review unexpected input types

Test representative unexpected entries only in a safe local run. Record whether the program rejects, converts, or fails on them; avoid destructive or repeated stress input.


## 17. Check whitespace-only entries

Where text entry is supported, observe how blank and whitespace-only values are handled. Distinguish an empty string from spaces if the source treats them differently.


## 18. Review capitalization behavior

Trace whether comparisons are case-sensitive or normalized. Include only examples that reflect the actual accepted input rules.


## 19. Assess prompt consistency

Compare the wording and terminology used across startup, result, and shutdown messages. Note inconsistent labels that could confuse the next action.


## 20. Check visual hierarchy

Observe whether the primary prompt, race area, and final result are distinguishable at a glance. Record any competing elements that reduce clarity.


## 21. Review information density

Check whether important instructions are separated from incidental decoration or status text. Recommendations should preserve the current program's scope.


## 22. Check dialog discoverability

Confirm that the initial prompt appears at the expected point in the startup flow and is identifiable as the next required action. Record any delay or ambiguity observed.


## 23. Inspect default selections

If a control has a default value, verify what it selects and whether that default is visible. Do not assume a default is safe or intentional without evidence.


## 24. Review unexpected input types

Test representative unexpected entries only in a safe local run. Record whether the program rejects, converts, or fails on them; avoid destructive or repeated stress input.


## 25. Check whitespace-only entries

Where text entry is supported, observe how blank and whitespace-only values are handled. Distinguish an empty string from spaces if the source treats them differently.


## 26. Review capitalization behavior

Trace whether comparisons are case-sensitive or normalized. Include only examples that reflect the actual accepted input rules.


## 27. Assess prompt consistency

Compare the wording and terminology used across startup, result, and shutdown messages. Note inconsistent labels that could confuse the next action.


## 28. Check visual hierarchy

Observe whether the primary prompt, race area, and final result are distinguishable at a glance. Record any competing elements that reduce clarity.


## 29. Review information density

Check whether important instructions are separated from incidental decoration or status text. Recommendations should preserve the current program's scope.


## 30. Check display scaling

Repeat key visual checks at a second supported display scaling level when available. Record the actual setting rather than describing it as high or low.


## 31. Review small-screen constraints

If a smaller display is in scope, verify whether the window remains visible and usable without assuming responsive layout behavior.


## 32. Check multi-monitor behavior

If multi-monitor use is relevant, record which display hosts the window and whether placement or scaling causes an observed usability issue.


## 33. Review window title clarity

Check whether the window title identifies the application clearly enough to distinguish it from other open windows. Record the exact title from the tested revision.


## 34. Assess interruption recovery

If the application loses focus or is covered, observe whether the user can return to the same state. Do not infer persistence or recovery behavior.


## 35. Check repeated launch behavior

Launch the application more than once only where safe. Record whether dialogs, windows, or prior state behave consistently across runs.


## 36. Review terminal dependency

Identify any instructions or outcomes that appear in the terminal rather than the graphical window. Note whether users must monitor both surfaces.


## 37. Check error visibility

If a failure occurs, record where the message appears and whether it is understandable to the intended audience. Do not suppress or reinterpret raw error output.


## 38. Review visual distinction of participants

Check whether each participant can be identified consistently during movement and in the final outcome. Record the cues actually present.
