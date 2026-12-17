# Documentation Example and Scenario Fidelity Guide

## Purpose

This guide defines a repeatable method for keeping documentation examples faithful to the current Turtle Race Game implementation. Examples include walkthroughs, input samples, expected outputs, command snippets, scenario descriptions, diagrams, and troubleshooting cases. The purpose is not to add new behavior or promise tests that do not exist; it is to make every example clearly scoped, traceable, and safe to follow.

The source of truth for runtime behavior is `main.py`. This guide governs documentation quality only. It does not authorize changes to application code, dependencies, runtime behavior, or project claims.

## 1. Distinguish an example from a specification

An example illustrates one situation; it does not independently define all supported behavior. State whether a passage is illustrative, exhaustive, or normative. Avoid wording that turns one sample run into a guarantee about every run, especially because movement uses random values.

For this project, a sample race narrative should be described as one possible execution, not as a deterministic transcript. Link normative behavior claims to the relevant source-backed documentation page.

## 2. Label scenario preconditions

Every scenario should identify the conditions that matter before the first described action: whether the startup dialog receives a value, whether the graphics window can initialize, and whether the example assumes an interactive desktop session. Do not silently assume a valid color guess; the implementation starts the race for any truthy input, while only supported color names can match a winner.

## 3. Separate input cases

Keep cancellation, empty input, supported color input, unsupported non-empty input, mixed case, and surrounding whitespace as distinct cases. The current code uses the truthiness of the dialog result to enable the race and calls `.lower()` for comparison. It does not strip whitespace or validate the value against the color list.

## 4. Explain randomness without inventing outcomes

When documenting movement, describe the configured range and when it is sampled. Do not predict which turtle wins, how many turns a race takes, or the exact sequence of distances unless a recorded run is explicitly identified as an observation. A plausible outcome is not a guaranteed outcome.
