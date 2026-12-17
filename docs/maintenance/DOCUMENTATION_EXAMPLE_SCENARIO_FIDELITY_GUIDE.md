# Documentation Example and Scenario Fidelity Guide

## Purpose

This guide defines a repeatable method for keeping documentation examples faithful to the current Turtle Race Game implementation. Examples include walkthroughs, input samples, expected outputs, command snippets, scenario descriptions, diagrams, and troubleshooting cases. The purpose is not to add new behavior or promise tests that do not exist; it is to make every example clearly scoped, traceable, and safe to follow.

The source of truth for runtime behavior is `main.py`. This guide governs documentation quality only. It does not authorize changes to application code, dependencies, runtime behavior, or project claims.

## 1. Distinguish an example from a specification

An example illustrates one situation; it does not independently define all supported behavior. State whether a passage is illustrative, exhaustive, or normative. Avoid wording that turns one sample run into a guarantee about every run, especially because movement uses random values.

For this project, a sample race narrative should be described as one possible execution, not as a deterministic transcript. Link normative behavior claims to the relevant source-backed documentation page.
