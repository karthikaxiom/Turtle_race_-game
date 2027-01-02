# Maintainer Documentation Quality Assurance Guide

## Purpose

This guide provides a repeatable method for checking whether repository documentation is accurate, useful, navigable, and maintainable. It focuses on review practices for the existing Turtle Race project and does not assert that documentation checks are automated.

## Scope

The current `main.py` remains authoritative for implementation behavior. This guide covers documentation review, evidence, links, examples, terminology, structure, and maintenance decisions. It does not authorize changes to runtime code.

## Review principle

A documentation change should make a specific reader task easier while remaining faithful to the inspected source. Review both correctness and usability, and record limitations rather than implying checks that were not performed.


## 1. Identify the reader task

State what the intended reader is trying to do: understand startup, inspect input behavior, reproduce a symptom, review a change, or navigate the repository. A page without a clear task is difficult to evaluate for usefulness.
