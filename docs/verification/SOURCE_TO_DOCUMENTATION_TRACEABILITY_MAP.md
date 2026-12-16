# Source-to-Documentation Traceability Map

This register connects the current `main.py` implementation to the canonical documentation pages that explain its behavior. It is intended to help maintainers find the right page to review when a source statement changes, and to help reviewers detect documentation that has become stale.

## Authority and scope

The implementation in `main.py` is authoritative. This map is a navigation and impact-analysis aid; it does not override source inspection, prove that a behavior was tested, or guarantee that every supplementary note is current. The links identify the primary pages to inspect first, not an exhaustive list of every page that mentions a topic.

## How to use this register

1. Identify the source construct that changed.
2. Open the linked canonical page and compare its claims with the target revision.
3. Follow cross-links only where the changed behavior crosses another boundary.
4. Update the canonical explanation first; revise supplementary notes only when they add distinct value.
5. Verify relative links and record what was actually checked.

## Current source snapshot

The map describes the source structure reviewed for this register: imports, screen setup, paired configuration lists, input capture, turtle construction, race flag initialization, nested race loops, threshold detection, result output, random movement, and click-to-close shutdown. Recheck `main.py` before using the map after a source change.

## Traceability entries

### 1. Standard-library imports

**Source construct:** `import turtle` and `import random`. **Primary pages:** [Imports](../IMPORTS.md), [Runtime dependencies](../RUNTIME_DEPENDENCIES.md), and [Dependency boundary](../DEPENDENCY_BOUNDARY.md). Review this mapping when imports, package assumptions, or the boundary between Python modules and the graphical runtime changes.

### 2. Screen object creation

**Source construct:** `turtle.Screen()`. **Primary pages:** [Screen lifecycle](../SCREEN_LIFECYCLE.md), [Screen setup sequence](../SCREEN_SETUP_SEQUENCE.md), and [Runtime prerequisites](../EXECUTION_PREREQUISITES.md). Distinguish object creation from later geometry, title, dialog, and shutdown operations.

### 3. Screen dimensions

**Source construct:** `screen.setup(width=800, height=400)`. **Primary pages:** [Screen configuration](../SCREEN_CONFIGURATION.md), [Screen dimensions](../SCREEN_DIMENSIONS.md), and [Screen geometry](../SCREEN_GEOMETRY.md). Preserve width and height as separate values and do not infer display scaling or physical pixel size.

### 4. Screen title

**Source construct:** `screen.title("Turtle Race ")`. **Primary pages:** [Screen title](../SCREEN_TITLE.md) and [Title text contract](../TITLE_TEXT_CONTRACT.md). Preserve the exact title text, including its trailing space, if documenting literal source behavior.

### 5. Color configuration list

**Source construct:** `colors = ["red", "orange", "yellow", "green", "blue", "purple"]`. **Primary pages:** [Color mapping](../COLOR_MAPPING.md), [Supported colors](../reference/SUPPORTED_COLORS.md), and [Constants and configuration](../CONSTANTS_AND_CONFIGURATION.md). Review the configured values and their order together; do not treat the list as proof of runtime winner order.

### 6. Vertical-position configuration list

**Source construct:** `y_positions = [-70, -40, -10, 20, 50, 80]`. **Primary pages:** [Starting positions](../STARTING_POSITIONS.md), [Vertical lane sequence](../reference/VERTICAL_LANE_SEQUENCE.md), and [Lane spacing contract](../LANE_SPACING_CONTRACT.md). Check both the values and their positional pairing with the color list.

### 7. Configuration-list length relationship

**Source construct:** the `colors` and `y_positions` lists are both indexed by the fixed creation loop. **Primary pages:** [Pairing lists](../PAIRING_LISTS.md), [Participant count contract](../PARTICIPANT_COUNT_CONTRACT.md), and [Configuration pairing](../reference/CONFIGURATION_PAIRING.md). If either list or the loop bound changes, review the complete indexed relationship rather than one list in isolation.

### 8. Input dialog invocation

**Source construct:** `screen.textinput(title=..., prompt=...)`. **Primary pages:** [Input lifecycle](../INPUT_LIFECYCLE.md), [Input dialog stage](../INPUT_DIALOG_STAGE.md), and [Input capture](../INPUT_CAPTURE.md). Document the dialog as a synchronous input step in the script's top-to-bottom flow, not as a separate asynchronous event handler.

### 9. Input storage variable

**Source construct:** the dialog result is assigned to `user_bet`. **Primary pages:** [Text input storage](../TEXT_INPUT_STORAGE.md), [Input to race state](../INPUT_TO_RACE_STATE.md), and [Data flow](../DATA_FLOW.md). Review the distinction between the captured value and the later truthiness and comparison operations.

### 10. Turtle collection initialization

**Source construct:** `all_turtles = []`. **Primary pages:** [List storage](../LIST_STORAGE.md), [Collection lifetime](../COLLECTION_LIFETIME.md), and [Turtle collection role](../TURTLE_COLLECTION_ROLE.md). This empty list is the container later populated with object references; it is not itself the set of turtle objects.

### 11. Fixed participant-creation loop

**Source construct:** `for i in range(6)`. **Primary pages:** [Object loop](../OBJECT_LOOP.md), [Turtle count](../TURTLE_COUNT.md), and [Turtle creation order](../reference/TURTLE_CREATION_ORDER.md). The fixed loop bound is a separate source decision from the lengths of the configuration lists.

### 12. Turtle object construction

**Source construct:** `turtle.Turtle(shape="turtle")`. **Primary pages:** [Turtle configuration](../TURTLE_CONFIGURATION.md), [Object creation](../OBJECT_CREATION.md), and [Turtle shape contract](../TURTLE_SHAPE_CONTRACT.md). Review object creation separately from subsequent color, pen, position, and collection operations.

### 13. Turtle color assignment

**Source construct:** `new_turtle.color(colors[i])`. **Primary pages:** [Turtle properties](../TURTLE_PROPERTIES.md), [Color mapping](../COLOR_MAPPING.md), and [Color-to-lane mapping](../reference/COLOR_TO_LANE_MAPPING.md). Verify the index relationship and do not assume the user's guess changes the assigned color.

### 14. Pen-up initialization

**Source construct:** `new_turtle.penup()`. **Primary pages:** [Pen state](../PEN_STATE.md), [Pen-up initialization contract](../PEN_UP_INITIALIZATION_CONTRACT.md), and [Pen state before race](../reference/PEN_STATE_BEFORE_RACE.md). Review drawing state independently from movement and screen rendering.

### 15. Starting-coordinate assignment

**Source construct:** `new_turtle.goto(x=-370, y=y_positions[i])`. **Primary pages:** [Starting positions](../STARTING_POSITIONS.md), [Starting X alignment](../STARTING_X_ALIGNMENT.md), and [Position sequence](../POSITION_SEQUENCE.md). The x-coordinate is shared in this call while the y-coordinate is selected by the current index.

### 16. Collection append operation

**Source construct:** `all_turtles.append(new_turtle)`. **Primary pages:** [Turtle list append](../TURTLE_LIST_APPEND.md), [Collection traversal](../COLLECTION_TRAVERSAL.md), and [List indexing](../LIST_INDEXING.md). The append stores the configured object reference and establishes the order later used by the race loop.

### 17. Race flag initialization

**Source construct:** `race_on = True if user_bet else False`. **Primary pages:** [Race flag initialization](../RACE_FLAG_INITIALIZATION.md), [Race enablement rule](../RACE_ENABLEMENT_RULE.md), and [Input to race flag](../reference/INPUT_TO_RACE_FLAG.md). The decision uses truthiness; it is not a validation that the guess matches one of the configured colors.

### 18. Outer race-loop condition

**Source construct:** `while race_on`. **Primary pages:** [Control flow](../CONTROL_FLOW.md), [Loop condition](../LOOP_CONDITION.md), and [Race state lifecycle](../RACE_STATE_LIFECYCLE.md). The flag is checked at the outer-loop boundary, so setting it false inside the inner loop does not itself exit that inner traversal.

### 19. Inner collection traversal

**Source construct:** `for turtle_ in all_turtles`. **Primary pages:** [Collection traversal](../COLLECTION_TRAVERSAL.md), [Turn order](../TURN_ORDER.md), and [Turn processing order](../reference/TURN_PROCESSING_ORDER.md). Review the stored list order and the fact that each pass visits entries sequentially.

### 20. Position observation

**Source construct:** `turtle_.xcor()`. **Primary pages:** [Coordinate semantics](../COORDINATE_SEMANTICS.md), [State check before movement](../STATE_CHECK_BEFORE_MOVEMENT.md), and [Finish check point](../reference/FINISH_CHECK_POINT.md). This reads the current x-coordinate before the movement call in the same iteration.

### 21. Strict finish-threshold comparison

**Source construct:** `turtle_.xcor() > 370`. **Primary pages:** [Threshold detection](../THRESHOLD_DETECTION.md), [Finish boundary semantics](../FINISH_BOUNDARY_SEMANTICS.md), and [Finish threshold semantics](../reference/FINISH_THRESHOLD_SEMANTICS.md). Preserve the strict greater-than operator; equality at 370 does not satisfy this condition.

### 22. Race flag mutation on detection

**Source construct:** `race_on = False`. **Primary pages:** [Race termination](../RACE_TERMINATION.md), [Race flag transition](../reference/RACE_FLAG_TRANSITION.md), and [Inner loop continuation](../INNER_LOOP_CONTINUATION.md). This mutation affects the next outer-loop condition but does not introduce a `break` from the current `for` loop.

### 23. Winner-color observation

**Source construct:** `winning_color = turtle_.pencolor()`. **Primary pages:** [Winner color source](../WINNER_COLOR_SOURCE.md), [Winner source](../WINNER_SOURCE.md), and [Winner color capture](../reference/WINNER_COLOR_CAPTURE.md). The color is read from the turtle object that meets the threshold check, not from a separate ranking structure.

### 24. Guess normalization at comparison

**Source construct:** `user_bet.lower()`. **Primary pages:** [Input normalization boundary](../INPUT_NORMALIZATION_BOUNDARY.md), [Input case sensitivity](../INPUT_CASE_SENSITIVITY.md), and [Case normalization](../CASE_NORMALIZATION.md). Lowercasing is applied at comparison time; this call does not trim leading or trailing whitespace.

### 25. Winner-guess equality test

**Source construct:** `winning_color == user_bet.lower()`. **Primary pages:** [Result comparison](../reference/RESULT_COMPARISON.md), [Result comparison case](../RESULT_COMPARISON_CASE.md), and [Result branch](../RESULT_BRANCH.md). The comparison is exact after lowercasing the guess; it is not a fuzzy or whitespace-normalized match.

### 26. Winning result message

**Source construct:** the `print(...)` call in the true comparison branch. **Primary pages:** [Output branching](../OUTPUT_BRANCHING.md), [Winner message branch](../WINNER_MESSAGE_BRANCH.md), and [Result messages](../reference/RESULT_MESSAGES.md). Review the text and the condition that selects it together.

### 27. Losing result message

**Source construct:** the `print(...)` call in the false comparison branch. **Primary pages:** [Output branching](../OUTPUT_BRANCHING.md), [Result message branch](../RESULT_MESSAGE_BRANCH.md), and [Result message contract](../reference/RESULT_MESSAGE_CONTRACT.md). The branch means the detected color did not equal the normalized guess; do not infer additional validation.

### 28. Random movement distance

**Source construct:** `random.randint(0, 10)`. **Primary pages:** [Movement semantics](../MOVEMENT_SEMANTICS.md), [Random step range](../RANDOM_STEP_RANGE.md), and [Random step inclusive range](../reference/RANDOM_STEP_INCLUSIVE_RANGE.md). The bounds are inclusive; movement distance may be zero as well as positive.

### 29. Forward movement call

**Source construct:** `turtle_.forward(...)`. **Primary pages:** [Movement call](../MOVEMENT_CALL.md), [Movement update](../MOVEMENT_UPDATE.md), and [Threshold and movement](../THRESHOLD_AND_MOVEMENT.md). The movement call follows the threshold/result block for the current turtle, including when that block sets the race flag false.

### 30. Movement call placement

**Source construct:** the placement of `forward(...)` after the `if` block inside the `for` loop. **Primary pages:** [Movement call order](../MOVEMENT_CALL_ORDER.md), [Movement after detection](../MOVEMENT_AFTER_DETECTION.md), and [Same-pass processing](../reference/SAME_PASS_PROCESSING.md). Moving this call changes observable sequencing and should trigger a same-pass behavior review.

### 31. Shared shutdown call

**Source construct:** `screen.exitonclick()`. **Primary pages:** [Screen shutdown](../SCREEN_SHUTDOWN.md), [Window close path](../reference/WINDOW_CLOSE_PATH.md), and [Program shutdown](../reference/PROGRAM_SHUTDOWN.md). Both the race-enabled and race-skipped paths reach this final statement.

### 32. Falsey-input execution path

**Source construct:** falsey `user_bet` makes `race_on` false before the `while` statement. **Primary pages:** [No input path](../NO_INPUT_PATH.md), [Input cancellation](../INPUT_CANCELLATION.md), and [Cancelled input path](../reference/CANCELLED_INPUT_PATH.md). Turtle creation still occurs before the race flag is initialized.

### 33. Race-enabled execution path

**Source construct:** truthy `user_bet` initializes `race_on` to true. **Primary pages:** [Race start](../RACE_START.md), [Race flag initialization](../RACE_FLAG_INITIALIZATION.md), and [Program lifecycle](../PROGRAM_LIFECYCLE.md). The loop is eligible to start, but the actual finishing sequence remains dependent on runtime positions and random movement.

### 34. Same-pass processing after detection

**Source construct:** no `break` or `return` follows `race_on = False`. **Primary pages:** [Inner loop continuation](../INNER_LOOP_CONTINUATION.md), [Post-finish movement](../POST_FINISH_MOVEMENT.md), and [Same-pass after finish](../reference/SAME_PASS_AFTER_FINISH.md). Later list entries in the active pass remain subject to the same check-and-move sequence.

### 35. Multiple threshold detections in one pass

**Source construct:** the `for` loop continues after a threshold detection and checks subsequent turtle objects. **Primary pages:** [First detected finish](../FIRST_DETECTED_FINISH.md), [Race termination scope](../RACE_TERMINATION_SCOPE.md), and [Final result order](../reference/FINAL_RESULT_ORDER.md). Do not describe the implementation as enforcing exactly one printed result per pass.

### 36. No input retry or replay branch

**Source construct:** there is no second `textinput` call, retry loop, or race-reset path. **Primary pages:** [No restart flow](../NO_RESTART_FLOW.md), [Race restart model](../RACE_RESTART_MODEL.md), and [One race per launch](../reference/ONE_RACE_PER_LAUNCH.md). Revisit this mapping if a retry or replay feature is introduced.

### 37. Source changes that affect several topics

A change to a shared value or statement order can affect multiple canonical pages. Start from the narrow mapping above, then follow the related links only where the behavior actually crosses boundaries. For example, changing the creation-loop bound affects participant count, list pairing, object creation, and later traversal.

### 38. Canonical page versus supplementary note

Prefer the primary page named in each entry when correcting a behavioral explanation. Supplementary reference notes should remain short and clearly scoped; do not update many near-duplicate pages mechanically without checking whether each contains distinct information.

### 39. Revalidation after implementation changes

After a source change, compare every affected mapping with the new revision, verify the linked pages still exist, and update this register if a canonical page is renamed or replaced. Record checks actually performed; this map itself is not evidence that runtime tests passed.
