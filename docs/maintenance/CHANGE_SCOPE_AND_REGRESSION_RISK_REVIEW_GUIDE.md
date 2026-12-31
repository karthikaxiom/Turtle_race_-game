# Change Scope and Regression Risk Review Guide

## Purpose

This guide provides a practical method for defining change boundaries and reviewing regression risk before and after repository maintenance. It helps contributors identify affected behavior, choose proportionate verification, and communicate what remains uncertain. It is a review aid, not evidence that any particular test has been executed.

## Scope and working method

Use the current source and repository state as the baseline. Start with the requested outcome, inspect the relevant implementation and documentation, then trace nearby dependencies and observable behavior. Keep proposed work within the authorized scope. Record the revision, evidence, and limitations so conclusions remain reproducible.

## 1. Translate the request into an outcome

Describe the result the change is intended to achieve in observable terms. Avoid treating a suggested implementation as the outcome unless the user explicitly requires that implementation. A clear outcome gives reviewers a stable basis for evaluating scope and deciding whether the change is complete.

