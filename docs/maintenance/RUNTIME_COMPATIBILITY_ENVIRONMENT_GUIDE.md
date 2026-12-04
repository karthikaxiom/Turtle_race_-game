# Runtime Compatibility and Environment Support Guide

## Purpose

This guide describes how to assess whether the current Turtle Race program can run in a particular Python and desktop environment. It separates source-level requirements from platform capabilities and observed runtime behavior. It does not promise support for environments that have not been tested.

## Source of truth

The current implementation in `main.py` is authoritative. At present it imports only Python's `turtle` and `random` modules, creates an 800 × 400 Turtle graphics window, requests a text input through that window, and waits for a click before closing. Recheck the source whenever implementation details are used to make a compatibility claim.

## 1. Compatibility claim discipline

A compatibility statement should identify the exact source revision, Python runtime, operating system, graphical session, and verification method. Distinguish a platform that appears technically suitable from one on which the application has actually been executed. Avoid broad claims such as “works everywhere” when only one local configuration has been observed.


## 2. Python standard-library availability

The program relies on `turtle` and `random`, both distributed with standard Python installations in typical configurations. Their presence should still be checked in the exact interpreter used to launch the game; a minimal or customized runtime may omit optional GUI components even when core Python is present.


## 3. Python version recording

Record the complete interpreter version, implementation, and executable path when diagnosing a launch issue. A command such as `python --version` is useful but may refer to a different interpreter from the one selected by an IDE, virtual environment, or desktop launcher.


## 4. Operating-system scope

The source does not contain operating-system-specific branches. That does not establish identical behavior across Windows, macOS, and Linux: each platform's Python distribution, windowing system, and Tk integration can differ. Validate each claimed platform independently.


## 5. Desktop-session requirement

Turtle graphics requires a usable graphical display. A normal interactive desktop session is the expected execution context; a shell, service, or remote process without display access may fail before the race becomes visible.


## 6. Headless environments

A headless server or container generally cannot satisfy the interactive window and dialog requirements without a separately configured display service. Do not describe a successful import or syntax check as proof that the complete GUI application works headlessly.


## 7. Tk support check

Python's `turtle` module depends on Tk support. If importing `turtle` or creating its screen fails, inspect whether the selected Python installation includes a working Tkinter/Tk runtime before changing application logic.


## 8. Windows environment checks

On Windows, record the Python installation source and interpreter path, then confirm that its Tcl/Tk components are available. If multiple Python installations exist, launch the script with the intended executable explicitly to avoid testing a different runtime.


## 9. macOS environment checks

On macOS, record whether Python came from the system, python.org, a package manager, or another distribution. Verify that the selected distribution can create Tk windows in the active desktop session; do not assume all distributions package GUI support identically.


## 10. Linux distribution checks

On Linux, note the distribution and release, the Python package source, and the desktop environment. GUI bindings may be packaged separately from the interpreter, so a missing Tk module can be a packaging issue rather than a defect in the race logic.


## 11. Virtual environments

A virtual environment selects an interpreter and installed packages but does not guarantee that system-level GUI libraries exist. Confirm the environment's Python executable and test Tk support using that same executable.


## 12. IDE launch configuration

When launching from an IDE, capture the configured interpreter, working directory, and run configuration. A terminal run and an IDE run can differ because they may select different interpreters or inherit different display-session variables.


## 13. Working-directory assumptions

The current script does not intentionally load project data files. Even so, record the working directory during diagnosis because launchers and future changes may introduce relative-path dependencies. Do not confuse a path-related launcher issue with a Turtle graphics failure.


## 14. File permissions

The script must be readable by the selected interpreter. Check file permissions and whether the repository directory is accessible to the launching account before investigating GUI behavior.


## 15. Network independence

The current source has no network calls or remote service dependency. A network outage should not, by itself, prevent the local race from running. Reassess this statement if future revisions add online assets, telemetry, or remote configuration.


## 16. Dependency inventory

The current imports are limited to `turtle` and `random`. Record that inventory against the reviewed revision; do not add third-party installation instructions unless the source or a verified packaging workflow actually requires them.


## 17. Import smoke check

A minimal import check can help isolate missing standard-library or GUI bindings, but it does not exercise screen creation, the input dialog, turtle movement, or shutdown. Report it as a narrow diagnostic rather than an end-to-end test.


## 18. Screen creation check

The program creates its screen before requesting input. A failure at this stage points toward the display or graphics stack and occurs before participant creation. Capture the full exception and environment details rather than guessing at a source-level cause.


## 19. Input-dialog availability

The race asks for the user's bet through `screen.textinput`. A runtime that can create a drawing window but cannot display or interact with this dialog is not fully compatible with the expected workflow. Verify both window creation and dialog interaction.


## 20. Keyboard and pointer interaction

The current application depends on text entry and a later mouse click to close the screen. Confirm that the desktop session accepts both forms of input; a display that is visible but not interactive may still leave the user unable to complete the workflow.


## 21. Window focus and modal dialogs

Window managers and desktop environments can handle focus and modal dialogs differently. If the input prompt appears behind another window, check focus and window placement before concluding that the program did not request input.


## 22. Display scaling

High-DPI scaling can change the physical size and perceived placement of a graphics window. The source requests an 800 × 400 logical window; do not infer a fixed physical pixel size on every display.


## 23. Screen resolution

A screen smaller than or constrained around the requested window may cause clipping or awkward placement. Record display resolution and scaling when reporting a layout issue, and distinguish presentation problems from race-state behavior.


## 24. Remote desktop sessions

Remote desktop tools can introduce display forwarding, focus, latency, or input-capture differences. Record the remote-session product and whether the application is running on the local or remote host when diagnosing these symptoms.


## 25. SSH and display forwarding

Launching over SSH does not automatically provide a graphical display. If forwarding is configured, verify that the remote process can open a basic Tk window in that session before treating the race application as the source of the failure.


## 26. Containers and virtual machines

Containers and virtual machines may lack access to the host display or input devices by default. Document any explicit display forwarding and security configuration; do not imply that installing Python alone makes a GUI container ready.


## 27. Browser-based Python runtimes

A browser-hosted Python environment may not expose a native Tk desktop. Unless its provider documents compatible Turtle GUI support and the workflow has been tested there, classify it as unverified rather than supported.


## 28. Mobile and tablet environments

The source expects a desktop-style Turtle/Tk interface. Mobile Python applications may provide different graphics APIs or input models; do not claim mobile compatibility without a tested implementation of the required window, dialog, and click behavior.


## 29. Randomness and repeatability

Race progression uses `random.randint(0, 10)` for each movement step. Identical runs are not expected to produce identical winners or durations. A varying outcome is normal and should not be reported as an environment incompatibility.


## 30. Timing and responsiveness

The source advances turtles in a loop and does not define a cross-platform timing guarantee. Apparent speed can vary with interpreter performance, graphics event processing, and display conditions. Avoid promising a fixed race duration or frame rate.


## 31. Locale and text rendering

The input prompt and result messages are English text. Font rendering and character presentation can vary by platform. Record any rendering issue precisely and distinguish it from input comparison or race control flow.


## 32. Color rendering

The program uses the named colors red, orange, yellow, green, blue, and purple. Their appearance can vary with display calibration, color profiles, and accessibility settings; the configured color names remain the source-level values.


## 33. Accessibility considerations

The current interaction is visual and mouse-oriented, with a text dialog and colored turtle shapes. Do not claim comprehensive screen-reader, keyboard-only, or color-independent accessibility without separate evaluation and appropriate implementation changes.


## 34. Common import failure

If `import turtle` fails, record the exact traceback and interpreter path, then check the Python installation's GUI/Tk components. Avoid resolving this by installing unrelated third-party packages or editing race logic without evidence.


## 35. Common display failure

If the screen cannot open, confirm that the process has access to an active graphical session and that Tk can initialize. Capture relevant display-session details while avoiding disclosure of unrelated credentials or private environment values.


## 36. Blank or unresponsive window

If a window opens but appears blank or unresponsive, check whether the input dialog is waiting for attention, whether the process is still running, and whether the window has focus. Record the observed state before terminating the process.


## 37. Input dialog does not appear

Verify that screen creation succeeded and inspect window focus or modal-dialog placement. The input prompt occurs before turtle creation, so a missing prompt should be investigated at the GUI interaction stage first.


## 38. Window does not close

The source calls `screen.exitonclick()` after the race loop. The window is expected to remain until a click is received; this is intentional behavior, not necessarily a hang. Confirm that pointer input reaches the window.


## 39. Evidence collection checklist

For a useful compatibility report, capture the repository revision, operating system and release, Python version and executable path, launch method, desktop or remote-session context, exact action taken, full error text, and whether a basic Tk window can open. Redact usernames or paths if sharing them would expose private information.


## 40. Verification levels

Label checks precisely: source inspection, interpreter/import check, GUI initialization check, manual interaction check, and complete race run are different levels of evidence. State which level passed and which remains untested; do not collapse them into a single “tested” label.


## 41. Support decision and retest triggers

Classify an environment as verified only when the relevant workflow has been exercised on the stated configuration. Retest after changes to Python distribution, Tk version, operating system, desktop session, or the application's GUI code. Keep unsupported and unverified environments distinct.


## 42. Compatibility review record

A review record should include date, source commit, environment identifiers, test level, observed result, known limitations, and reviewer. Link the evidence to the exact revision so a later maintainer can reproduce the assessment instead of relying on an informal platform claim.
