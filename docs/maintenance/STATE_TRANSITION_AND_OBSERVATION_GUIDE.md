# State Transition and Observation Guide

## Purpose
This guide describes a source-led way to reason about how the turtle race program moves from one execution state to another and what an observer can actually see at each point. It complements the lifecycle overview: the emphasis here is on state, transition triggers, ordering, and observable evidence rather than a second line-by-line walkthrough.

## Scope and reading approach
The current `main.py` remains authoritative. This guide models the behavior visible in that file and does not propose new runtime features. Read each state description as a review aid, then confirm the relevant statements against the current source before relying on them. Distinguish a state that is explicitly stored from a condition inferred from the program's current values.

## State vocabulary
Use **state** for the values and objects that exist at a point in execution, **transition** for a change from one state to another, **trigger** for the condition or statement that causes the transition, and **observation** for evidence available to a user or reviewer. Avoid describing an inferred state as if it were a separately implemented variable.

## State model boundary
The program has setup values, a user-input result, a collection of turtle objects, a race-control flag, per-turtle positions, and a winning-color value assigned when the finish condition is encountered. Some are explicit variables; others are properties of objects or control flow. This distinction matters when documenting what can be inspected directly.


## Startup state
Execution begins with the imported modules and screen setup statements. The screen dimensions and title are configuration values passed to the graphics library; they are not evidence that the race has started. A reviewer should keep successful setup, visible window creation, and race progression as separate observations.

## Configuration state
The color sequence and vertical-position sequence are parallel configuration lists. Their indices establish the association used during turtle creation. When describing participant identity or lane placement, trace the shared index rather than treating either list as an independent ordering guarantee.

## Input-wait state
The text-input call is an interaction boundary: execution waits for the dialog result before constructing the turtle collection. The value returned by that call becomes the program's stored guess. The prompt text describes the requested input but does not itself enforce a valid color.

## Input-result state
After the dialog returns, the program has a value in user_bet. The value may be truthy or falsey, and later behavior depends on that distinction. Do not collapse cancellation, empty text, or a non-empty guess into one generic input outcome.

## Participant-construction state
The creation loop builds one turtle object per configured index and appends each object to the collection. The collection becomes the ordered set traversed by the race loop. Object creation and race movement are distinct phases.

## Participant identity
Each turtle's configured color is assigned from the color list at the same index used for its vertical lane. The object's position and pen color are later observable through turtle methods. Do not infer a participant's identity from screen position alone if the configuration changes.

## Initial placement state
Each newly created turtle is lifted from drawing, placed at the configured left-side x-coordinate and its indexed y-coordinate, and then appended. These operations define the intended starting layout before the race loop begins.

## Collection-complete state
The setup loop ends after all configured participant objects have been appended. At this point, the program has a complete collection but has not necessarily entered a moving race; the next control decision determines whether the loop will execute.

## Race-control initialization
The race_on value is derived from the truthiness of user_bet. This is a stored control flag, not a validation result. A truthy string enables the loop even if its contents do not match any configured color.

## Race-enabled transition
When the input result is truthy, the while condition permits entry into the race loop. This transition is controlled by the stored flag. It should not be described as a separate start button or confirmation action.

## Race-skipped transition
When the input result is falsey, the while condition is false and the movement loop is skipped. The subsequent screen shutdown call remains in the execution path. Distinguish a skipped race from a program that exits before completing setup.

## Outer-loop state
The while loop repeats while race_on remains truthy. The loop condition is evaluated at the boundary of each outer iteration, not before every statement inside the participant traversal. This distinction is central to understanding finish handling.

## Participant traversal state
Within an outer iteration, the for loop visits turtle objects in their collection order. Each participant is handled in turn. The source does not select a fresh random participant order for each pass.

## Position observation
The finish check reads the current x-coordinate of the turtle being visited. It compares that value with the configured finish threshold. This is a point-in-time check; it does not continuously monitor every turtle between statements.

## Pre-movement evaluation
For each visited turtle, the finish condition is evaluated before that turtle's forward movement statement. A position that crosses the threshold during the current movement is therefore observed by a later check, not by the check that preceded that movement.

## Finish-condition trigger
The condition uses a strict greater-than comparison against 370. Equality does not satisfy the condition. Documentation and test scenarios should preserve this boundary exactly rather than paraphrasing it as reaching or touching the finish line.

## Finish-detected transition
When the condition is true, the program assigns false to race_on and reads the current turtle's pen color into winning_color. Both assignments occur inside the participant traversal. The flag change affects the next outer-loop condition, not an automatic interruption of the current for loop.

## Current-pass continuation
After finish handling, execution continues to the movement statement for the same turtle. The source contains no break or return at that point. This ordering is important when interpreting the final position and the evidence visible after a winner is detected.

## Later-participant processing
The for loop continues with any remaining objects in the current collection pass after race_on becomes false. Each remaining object still reaches its finish check and movement statement during that pass. Do not claim that the first detected finish immediately freezes every participant.

## Winner-value provenance
winning_color is assigned from the pen color of the turtle whose position satisfied the finish condition. The value is therefore tied to the object currently being visited when the condition is true. It is not selected by comparing all final positions after the loop.

## Result-comparison state
The program compares winning_color with user_bet.lower(). This lowercases the guess at comparison time. It does not trim whitespace or normalize the stored input earlier in the setup sequence.

## Winning-guess branch
When the comparison is equal, the program prints the winning message. The message includes the color value held in winning_color. This is terminal output, not a graphical label drawn in the turtle window.

## Losing-guess branch
When the comparison is unequal, the program prints the losing message and identifies the winning color. An unsupported non-empty guess can reach this branch because truthiness controls loop entry while equality controls the result.

## Output observation
The result is emitted through print. A reviewer should inspect the terminal or process output stream when verifying this behavior. A visible graphics window alone does not prove that the printed result was observed.

## Random-step transition
Each movement statement obtains an integer from random.randint(0, 10) and passes it to forward. The movement amount can therefore vary between calls, including a zero-length step. Do not document a fixed speed or deterministic finish order.

## Movement side effect
The forward call changes the turtle object's position according to the movement amount and its current heading. The program does not explicitly change heading during the race. The resulting x-coordinate is considered by a later finish check.

## Randomness scope
Randomness is applied at each participant movement statement, rather than once to choose a winner. A race outcome emerges from repeated movement updates and the order in which positions are checked.

## Observation timing
A screenshot or coordinate sample records only the state at the moment it is taken. It may not reveal the exact order of earlier checks or random values. Pair visual evidence with source tracing when making claims about transition order.

## Threshold boundary scenario
A useful boundary review distinguishes x-coordinate values below 370, exactly 370, and greater than 370. Only the last satisfies the current condition. These cases can be reasoned about from the source even when a live random race is not controllable.

## Empty-input scenario
An empty string is falsey, so race_on is initialized false and the race loop is skipped. The program proceeds to the final screen click wait. Record this as a no-race path, not as a color mismatch.

## Cancellation scenario
If the graphics library returns a falsey value for cancellation, the same falsey control path applies. The exact dialog behavior may vary by environment, so distinguish the source-level truthiness consequence from an observed platform-specific dialog result.

## Unsupported-guess scenario
A non-empty unsupported value is truthy and therefore enables the race loop. The winner is still determined by the movement and finish condition; the unsupported guess will not match a configured winning color in the ordinary case.

## Case-variation scenario
Because the guess is lowercased at comparison, uppercase letters in an otherwise matching guess do not prevent equality. No equivalent whitespace trimming is performed, so leading or trailing spaces remain significant.

## Same-pass edge case
If a participant meets the finish condition, the flag changes but the current for loop continues. If another participant also meets the finish condition later in that same pass, the source can assign winning_color again. Avoid assuming the first qualifying object is the only possible assignment in the pass.

## Outer-loop exit transition
After the for loop finishes, control returns to the while condition. Since race_on was set false when a finish condition was encountered, the next condition check prevents another outer iteration. This explains the boundary between current-pass continuation and loop termination.

## Shutdown transition
After the race loop ends or is skipped, execution reaches screen.exitonclick(). The call waits for a click to close the graphics window. This is a separate shutdown interaction, not part of winner selection.

## State versus rendering
A turtle object's position is program state exposed through its API; the rendered window is a visual representation of that state. Rendering delay or display differences should not be confused with the ordering of Python statements.

## Evidence mapping
For each documented transition, identify the source statement, the condition or trigger, the resulting value or side effect, and an observation method. This creates a direct path from implementation to review evidence without claiming that an unperformed runtime test passed.

## Model maintenance
If the source changes, revisit every state and transition affected by the edit. Update this model only where it remains useful, and prefer precise corrections over preserving obsolete descriptions for historical consistency.

## Transition review worksheet
For a focused review, write one row or short note per important transition: starting condition, triggering statement, changed value or object property, next control-flow location, and available observation. Mark source-derived facts separately from values that require a live run. This compact record helps reviewers detect missing steps without repeating the full program description.

## Change impact tracing
When a source edit changes a variable, condition, collection operation, or statement order, trace its effect forward to later reads and outward to user-visible observations. Revisit only the affected parts of this model, but check dependent transitions such as loop entry, finish detection, result comparison, and shutdown before declaring the documentation current.
