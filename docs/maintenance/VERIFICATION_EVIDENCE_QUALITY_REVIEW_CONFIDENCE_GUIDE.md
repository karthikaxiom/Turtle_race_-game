# Verification Evidence Quality and Review Confidence Guide

## Purpose and scope

This guide explains how to judge the quality, relevance, and limits of evidence used to review changes in the Turtle Race repository. It is a maintenance aid, not a claim that checks have been executed. The current implementation in `main.py` remains authoritative for runtime behavior. Record what was inspected, distinguish direct observations from assumptions, and make conclusions proportional to the evidence.

## 1. Start with a review question

A useful evidence record begins with a question that can be answered. Examples include whether a proposed documentation statement matches the source, whether a reported startup symptom can be reproduced, or whether a change preserves a known behavior. Avoid collecting screenshots, logs, or notes without stating what they are intended to establish. A narrow question makes it easier to select relevant evidence and prevents unrelated observations from being treated as proof. If the question changes during review, record the revised question and why the scope changed.

## 2. Pin the revision under review

Identify the exact commit or branch state that the evidence concerns. A result from an earlier revision cannot automatically validate a later change, even when the visible file name is unchanged. Include the commit identifier in review notes and retain it alongside screenshots or command output. If the review moves to a new revision, repeat checks affected by that change or explain why existing evidence remains applicable.

## 3. Separate source facts from observations

Source facts are statements directly supported by the current code or configuration. Observations are outcomes seen while running or inspecting the program in a particular environment. Keep the two categories distinct: reading a conditional does not demonstrate a GUI interaction, and seeing one successful run does not prove every possible input path. Label each claim so a later reader can understand what kind of evidence supports it.

## 4. Record the environment that matters

Capture only environment details that could affect the reviewed behavior, such as Python version, operating system, desktop session, display availability, and relevant dependency versions. Avoid collecting unrelated machine identifiers or personal information. When an environmental detail is unknown, say so rather than filling the gap with a default assumption. The purpose is to help another reviewer interpret or reproduce the observation.

## 5. Match evidence to the claim

Choose evidence that directly addresses the claim. A source excerpt can support a statement about control flow; a runtime observation can support a statement about what appeared during a particular execution; a dependency check can support a setup claim. Do not use a screenshot of a window to prove a random movement property or a successful import to prove the entire race completes. Evidence should be relevant, not merely available.

## 6. Preserve the original evidence

Keep the original log, screenshot, or command result unchanged when it is being used to support a review conclusion. If annotations or redactions are necessary, retain a clearly identified working copy and explain the transformation. Do not edit output to make it appear cleaner or more conclusive. A reviewer should be able to distinguish the original observation from commentary added afterward.

## 7. Use timestamps with context

Record when an observation was made and the timezone used. A timestamp without a timezone can be misread when contributors work across locations. For a sequence of events, preserve their order and note any clock uncertainty. Timestamps help correlate evidence with revisions and actions, but they do not by themselves establish causation.

## 8. Describe reproduction steps precisely

A reproducible report states the starting state, the actions taken, the input supplied, and the expected and observed outcomes. Use numbered steps when order matters. Avoid phrases such as “run normally” or “try again” unless the exact action is already defined elsewhere. A second person should be able to follow the steps without relying on undocumented knowledge.

## 9. Distinguish expected and observed results

Write the expected result separately from the observed result. The expected result should come from an identified requirement or source-backed behavior, not from what the reviewer hopes will happen. The observed result should describe what actually occurred, including partial completion, delay, or missing output. This separation makes mismatches visible and avoids rewriting expectations after seeing a result.

## 10. Capture the smallest useful excerpt

Prefer a focused excerpt that contains the relevant context over a large undifferentiated log. Preserve enough surrounding lines to show the event sequence and avoid removing warnings that change interpretation. If the excerpt is shortened, note the source and the selection boundary. Large evidence bundles can obscure the important detail and make review slower.

## 11. Treat screenshots as limited evidence

A screenshot records a visible state at one moment. It may support claims about displayed text, layout, or a visible dialog, but it cannot establish hidden state, timing outside the captured frame, or behavior across repeated runs. Include a short caption explaining what the image demonstrates and what it does not. Do not present a screenshot as a substitute for source inspection or a complete reproduction record.

## 12. Record unsuccessful attempts

Failed or inconclusive attempts are part of the evidence history when they affect confidence. Note what was attempted, the error or obstacle encountered, and whether the attempt was relevant to the review question. Do not silently discard failures and report only a successful retry if the earlier result reveals an environmental or intermittent issue. Separate an invalid test setup from a genuine product failure.

## 13. Avoid overclaiming from one run

A single successful execution demonstrates that one path worked under one set of conditions. It does not prove reliability, universal compatibility, or correctness for every input. State the number of attempts and the conditions exercised. Where repetition is important, use a small documented sample and report the observed variation rather than implying statistical certainty.

## 14. Verify the test setup before interpreting results

Before treating a result as meaningful, check that the intended revision, dependencies, input, and runtime conditions were actually used. A missing display server or unavailable GUI can prevent a turtle window from opening even when the source logic is unchanged. Record setup failures separately from behavior under test. If a prerequisite is absent, mark the check blocked or not run rather than failed.

## 15. Keep manual checks repeatable

Manual verification is more useful when actions and observations are written consistently. Reuse stable step names, identify the input values, and describe the visible or printed result. Avoid relying on memory after the session. If a manual step is subjective, define the criterion that makes it pass or fail and note any reviewer judgement involved.

## 16. Identify the evidence owner

For each important evidence item, identify who collected it or which automated process produced it. Ownership allows a reviewer to ask about setup details and understand whether the record is first-hand. If evidence is copied from another report, preserve its origin and do not imply that the current reviewer personally reproduced it.

## 17. Check evidence integrity

Confirm that files are readable, links resolve to the intended artifact, and excerpts have not been accidentally truncated. Where a digest or revision identifier is available, retain it to detect later substitution. Integrity checks do not prove that the evidence is correct, but they help establish that the reviewed artifact is the one originally recorded.

## 18. Trace evidence to a requirement or source

Link each material conclusion to the requirement, issue, source construct, or documented behavior it addresses. Traceability helps reviewers see why an artifact was collected and whether an important claim remains unsupported. If no requirement exists, state that the check is exploratory or diagnostic. Do not invent a formal acceptance criterion after the fact.

## 19. Make negative results explicit

A negative result should say what was checked and what was not found. For example, “no error appeared in this run” is narrower and more accurate than “there are no errors.” Define the observation window and conditions so the statement cannot be mistaken for a guarantee. Negative evidence is useful only when the search or check was capable of detecting the condition.

## 20. Record scope exclusions

List relevant paths or scenarios that were not exercised, especially when a review is intentionally narrow. Explain whether they were excluded because they were unaffected, unavailable, too costly, or outside the agreed scope. A concise exclusion record prevents readers from assuming that untested areas were implicitly covered.

## 21. Handle contradictory evidence

When two evidence items disagree, preserve both and investigate differences in revision, environment, input, timing, and method. Do not select the more convenient result without explanation. If the contradiction cannot be resolved, lower the confidence of the conclusion and record the unresolved question. A transparent uncertainty is more useful than an unsupported definitive statement.

## 22. Separate severity from confidence

Severity describes the consequence if a finding is real; confidence describes how strongly the evidence supports that finding. A potentially serious issue can have low confidence when reproduction is incomplete. A minor wording mismatch can have high confidence when directly visible in source. Report both dimensions separately so urgency does not distort the strength of the evidence.

## 23. Use proportionate verification

The amount of verification should reflect the change's reach and risk. A link correction may need a focused destination check, while a change to execution flow requires source review and relevant runtime scenarios. Avoid both extremes: an elaborate test suite for a trivial edit and a cursory glance for a change with broad effects. Explain why the selected checks are proportionate.

## 24. Review evidence freshness

Evidence can become stale when source code, dependencies, operating systems, or documentation change. Before reusing an older result, compare its revision and environment with the current review. Re-run checks when the underlying assumptions no longer hold. If evidence is retained only as historical context, label it as such and avoid using it as current verification.

## 25. Preserve privacy in evidence

Remove credentials, access tokens, private contact details, and unrelated personal data before sharing evidence. Keep enough technical context to support the finding while minimizing exposure. If sensitive content is discovered in a repository artifact, avoid reproducing it in issue text or screenshots and follow the appropriate remediation process. Privacy redaction should be documented without copying the secret into the record.

## 26. Explain tool limitations

If a tool, environment, or connector cannot perform a requested check, record the limitation and its effect on the conclusion. A command that was unavailable is not a failed test, and a partial API response is not a complete inventory. State what was accessible, what remained unchecked, and whether an alternative method was used. Never imply that an unavailable check passed.

## 27. Avoid confusing absence with proof

The absence of a reported issue may mean that no issue exists, that the check did not cover it, or that the evidence was incomplete. Describe the actual search boundary and avoid turning silence into assurance. For example, a clean short run does not establish that all input values or all desktop environments are supported.

## 28. Make review conclusions auditable

A conclusion should point to the evidence items, identify the revision, and state the reasoning that connects them. Another maintainer should be able to retrace the judgement without reconstructing an undocumented conversation. Keep the conclusion short, but include any caveat that materially changes its meaning. If the conclusion depends on an assumption, name that assumption.

## 29. Record decisions and follow-up owners

When evidence leads to a decision, record the outcome, rationale, and any follow-up action. Assign an owner and a practical trigger or due point where possible. Unassigned follow-ups tend to disappear, while a decision without rationale is difficult to revisit. If no action is required, state why the evidence is sufficient for closure.

## 30. Keep evidence naming consistent

Use descriptive file names that identify the subject, revision or date, and evidence type without becoming excessively long. Avoid ambiguous names such as `final2.png` or `test-output-new.txt`. Consistent naming helps maintainers locate the correct artifact and reduces the risk of attaching evidence from a different review.

## 31. Summarize evidence without replacing it

A short summary helps readers understand a bundle, but it should not replace the underlying evidence when that evidence is needed to verify a claim. Include links or paths to the original artifacts and describe any omitted details. Summaries should preserve uncertainty and scope limits rather than compressing them away.

## 32. Review documentation claims against current code

For this repository, verify behavioral statements against the current `main.py` before publishing them. A historical maintenance note may explain why a decision was made, but it is not authoritative for present runtime behavior. When the source does not establish a claim, label it as an assumption, user-facing expectation, or unverified observation instead of stating it as fact.

## 33. Avoid evidence duplication

Do not store multiple identical copies of the same artifact unless there is a clear archival or distribution reason. Link to a canonical record and note any transformed version. Duplication creates uncertainty about which copy is authoritative and makes later corrections harder to propagate.

## 34. Close the evidence record deliberately

Before closing a review, confirm that each material finding has a disposition, unresolved limitations are visible, and follow-up actions have owners. Mark checks as passed, failed, blocked, or not run using their actual outcomes. Do not convert blocked checks into passes merely because the review deadline has arrived. A deliberate closeout preserves the difference between verified behavior and remaining uncertainty.

## 35. Reassess confidence when context changes

Confidence is not permanent. A new reproduction, source change, environment report, or contradictory observation may strengthen or weaken an earlier conclusion. Reopen the evidence record when new information materially changes the reasoning, and preserve the prior conclusion as history rather than silently rewriting it. The goal is a traceable judgement that evolves with evidence.

