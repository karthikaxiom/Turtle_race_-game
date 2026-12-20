# Verification Evidence Quality and Review Confidence Guide

## Purpose and scope

This guide explains how to judge the quality, relevance, and limits of evidence used to review changes in the Turtle Race repository. It is a maintenance aid, not a claim that checks have been executed. The current implementation in `main.py` remains authoritative for runtime behavior. Record what was inspected, distinguish direct observations from assumptions, and make conclusions proportional to the evidence.

## 1. Start with a review question

A useful evidence record begins with a question that can be answered. Examples include whether a proposed documentation statement matches the source, whether a reported startup symptom can be reproduced, or whether a change preserves a known behavior. Avoid collecting screenshots, logs, or notes without stating what they are intended to establish. A narrow question makes it easier to select relevant evidence and prevents unrelated observations from being treated as proof. If the question changes during review, record the revised question and why the scope changed.

## 2. Pin the revision under review

Identify the exact commit or branch state that the evidence concerns. A result from an earlier revision cannot automatically validate a later change, even when the visible file name is unchanged. Include the commit identifier in review notes and retain it alongside screenshots or command output. If the review moves to a new revision, repeat checks affected by that change or explain why existing evidence remains applicable.

