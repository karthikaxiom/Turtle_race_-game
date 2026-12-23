# User Interaction Flow and Usability Review Guide

## Purpose and scope

This guide provides a source-led method for reviewing the user interaction flow of the Turtle Race application. It focuses on the visible and observable journey from launch through input, race participation, result communication, and window closure. It is documentation for reviewers, not a claim that the application includes automated usability analytics, accessibility instrumentation, or persisted user-session records.

## Source authority

Treat the checked-out `main.py` as the authority for implemented behavior. Record the revision under review and revisit source statements after changes. Distinguish implementation facts from user observations, platform-dependent rendering, and improvement proposals.

## Review principle

Assess whether a person can understand what action is requested, provide an appropriate response, follow the race, interpret the outcome, and leave the application. Describe usability issues in terms of observable friction and user impact rather than personal taste alone.

## 4. Identify user goals

Begin by stating the task a person is trying to complete: launch a race, choose a turtle color, watch the contest, understand the winner, and close the window. Keep the review centered on these observable goals.

## 5. Map the complete journey

Draw or list the interaction sequence from program launch to final window closure. Include prompts, visible states, console output, and user actions; do not omit a step simply because it occurs outside the graphical window.

## 6. Separate user and system actions

Label each journey step as user-initiated, program-initiated, or environment-dependent. This makes it easier to identify where the user is expected to act and where the application should respond.

## 7. Launch discoverability

Check whether the launch method and prerequisites are clear to the intended audience. Record missing instructions separately from runtime failures; a usability gap in setup documentation is not necessarily a defect in race logic.

## 8. Startup feedback

Observe what appears after launch and whether the user can tell that the application has started. Note delays, blank intervals, error dialogs, or an absent window with exact reproduction details.

## 9. Window identity

Review whether the window title communicates the application's purpose and whether it remains identifiable among other open windows. Report platform-specific title-bar behavior separately from source-defined text.

## 10. Window dimensions

Compare the configured window size with the usable display area. Record clipping, scaling, or overlap observed on the tested display; do not assume all systems render identical dimensions.

## 11. Prompt timing

Check whether the color prompt appears at an understandable point in the launch flow. Record whether the user can see the prompt, identify the requested action, and respond without needing undocumented steps.

## 12. Prompt wording

Review the prompt for a clear task and an unambiguous expected response. The current prompt asks which turtle will win and requests a color; do not claim it provides examples or a selectable list unless the reviewed source does so.

## 13. Input vocabulary

Compare the requested color response with the six configured turtle colors. Assess whether the accepted vocabulary is discoverable and whether the prompt communicates that users should enter a color name.

## 14. Input case handling

The winner comparison lowercases the entered value. Verify case behavior with a listed color entered in mixed or upper case, and avoid implying that whitespace or other formatting is normalized.

## 15. Input validation expectations

The current flow does not visibly reject every unlisted non-empty response before the race. Record this as a validation or feedback consideration, not as a claim that an input-selection control exists.

## 16. Empty response behavior

Observe what happens when the prompt is left empty or dismissed. Since the loop is conditional on a truthy response, document the skipped race and any resulting uncertainty about what the user should do next.

## 17. Prompt dismissal clarity

Assess whether dismissal is distinguishable from an intentional empty response from the user's perspective. Record the actual dialog behavior on the tested platform rather than assuming all dialog implementations behave identically.

## 18. Error prevention

Identify mistakes that can be prevented through clearer wording, examples, or input constraints. Separate low-cost copy improvements from changes that would require altering runtime behavior.

## 19. Turtle-color recognition

Check whether the six colors are visually distinguishable in the actual display environment. Consider color-vision differences and display quality as review factors; do not infer that color is the only available identity cue unless the interface confirms it.

## 20. Lane comprehension

Observe whether users can associate each turtle with a distinct lane and follow its progress. Record overlapping sprites, clipped lanes, or confusing vertical placement with screenshots when permitted.

## 21. Initial race state

Review the initial positions and whether the starting arrangement communicates that the race has not yet begun or is ready to proceed. Distinguish source-defined placement from any platform rendering effects.

## 22. Movement legibility

Observe whether movement is sufficiently visible to follow the race. Because each turtle advances by a random amount, do not treat variable speed or a zero-distance step as inconsistent behavior by itself.

## 23. Motion pacing

Record whether the race feels too fast, too slow, or uneven for the tested observer, with run conditions and evidence. Avoid claiming a fixed duration because movement is random and no duration setting is defined in the current source.

## 24. Progress awareness

Assess whether the user can tell that the race remains active before a winner is detected. Note any period in which movement is difficult to perceive, while recognizing that the source does not provide a separate progress indicator.

## 25. Winner visibility

Check whether the winning turtle can be identified at the end of movement and whether the visual state remains understandable when the loop stops. Do not claim that the application displays a dedicated winner banner unless one is implemented.

## 26. Result comprehension

Evaluate whether the printed result clearly communicates whether the user's selected color won or lost. Capture the exact output and assess whether it can be seen by the intended user in the launch environment.

## 27. Console dependency

The result is printed to standard output. Verify that the intended launch method leaves the output accessible; a graphical window alone may not make terminal feedback visible to a user who launched the script indirectly.

## 28. Win/loss wording

Review the difference between the win and loss messages and whether each identifies the winning color. Report confusing wording or missing context with the exact observed message.

## 29. Outcome timing

Observe when the result appears relative to the final movement and loop termination. Keep the actual sequence grounded in the source's per-turtle checking order.

## 30. Finish-line interpretation

The source tests whether a turtle's horizontal coordinate is greater than the right-side threshold. Review whether the visible finish area aligns with that logic and document any apparent mismatch between visual expectations and the configured boundary.

## 31. Multiple near-finish turtles

If several turtles appear close to the boundary, record which one is reported and avoid assuming the interface supports a tie. The current implementation stops after the first detected crossing in loop order.

## 32. Post-race state

Check whether users can understand that the race has ended and whether the window remains open awaiting the configured click-to-exit interaction. Distinguish this from a frozen or unresponsive window.

## 33. Exit discoverability

Assess whether the user can discover how to close the completed session. Record whether the click-to-exit behavior is apparent and whether users need extra instructions from the launcher.

## 34. Close behavior

Verify that the window closes after the expected user action and note any lingering process or error. Do not claim graceful cleanup beyond what was actually observed.

## 35. Keyboard and assistive access

Review which interactions can be completed with keyboard, screen reader, or other assistive technology in the tested environment. Do not infer support from the use of a standard dialog or GUI toolkit; record actual checks and limitations.

## 36. Color-independent cues

Consider whether a user can distinguish turtles and the outcome without relying solely on color perception. Record the cues actually available in the interface and propose alternatives separately from current behavior.

## 37. Text readability

Check prompt and result text for legibility, contrast, scaling, and clipping on the target display. Include platform, resolution, and scaling settings so findings can be interpreted.

## 38. Interaction consistency

Compare the prompt, race behavior, result, and exit interaction for consistent expectations. Identify any transition where the user's mental model may differ from the program's actual behavior.

## 39. Recovery after mistakes

Assess whether the user has a clear path after entering an unsupported value, dismissing the prompt, or encountering a launch problem. Do not claim that retry or reset controls exist unless verified.

## 40. First-time user test

Ask a first-time participant to complete the task without coaching, where appropriate. Record hesitation, incorrect assumptions, and questions verbatim with consent; do not convert one participant's experience into a universal claim.

## 41. Task completion criteria

Define completion as a successful launch, understandable prompt response, observable race, interpretable outcome, and successful exit. Mark each criterion independently so a partial success is not reported as full completion.

## 42. Usability finding format

For each finding, include title, affected journey step, user goal, preconditions, reproduction steps, expected experience, observed experience, impact, evidence, and confidence. Keep proposed remediation in a separate field.
