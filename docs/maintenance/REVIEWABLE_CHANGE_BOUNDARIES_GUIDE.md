# Reviewable Change Boundaries Guide

This guide defines how to keep a proposed repository change small enough to understand, verify, and review. It complements the source-led behavior pages: it does not authorize a code change, replace inspection of `main.py`, or claim that a check was run.

The central principle is to make the change boundary explicit before editing. A reviewer should be able to identify the requested outcome, the files that may change, the behavior that must remain stable, the evidence that supports the result, and the conditions that would require stopping or expanding the review.

Use this guide for maintenance proposals, documentation updates, defect investigations, and handoffs. Treat every statement about current program behavior as provisional until checked against the target revision.
