# Runtime Compatibility and Environment Support Guide

## Purpose

This guide describes how to assess whether the current Turtle Race program can run in a particular Python and desktop environment. It separates source-level requirements from platform capabilities and observed runtime behavior. It does not promise support for environments that have not been tested.

## Source of truth

The current implementation in `main.py` is authoritative. At present it imports only Python's `turtle` and `random` modules, creates an 800 × 400 Turtle graphics window, requests a text input through that window, and waits for a click before closing. Recheck the source whenever implementation details are used to make a compatibility claim.

## 1. Compatibility claim discipline

A compatibility statement should identify the exact source revision, Python runtime, operating system, graphical session, and verification method. Distinguish a platform that appears technically suitable from one on which the application has actually been executed. Avoid broad claims such as “works everywhere” when only one local configuration has been observed.
