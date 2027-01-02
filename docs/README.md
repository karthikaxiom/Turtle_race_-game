# Documentation

This directory explains the behavior of the current implementation in `main.py`. The source is authoritative; these pages describe and help review what the script actually does. Start with the lifecycle overview, then use the focused guides for a particular concern.

## Start here

- [Program lifecycle](PROGRAM_LIFECYCLE.md) — the complete top-to-bottom execution path and its two startup outcomes.
- [Observable behavior checklist](OBSERVABLE_BEHAVIOR_CHECKLIST.md) — manual checks for behavior visible in the current source.
- [Control flow boundaries](CONTROL_FLOW.md) — the nested loops and where execution continues after a finish check.
- [Data flow](DATA_FLOW.md) — how the input, configuration, turtle objects, and result values move through the script.
- [Safe documentation changes](CHANGE_SAFE_ZONE.md) — boundaries for documentation-only maintenance.
- [Documentation rules](DOCUMENTATION_RULES.md) — how to maintain canonical pages and avoid duplicate notes.
- [Contribution guide](../CONTRIBUTING.md) — repository-level expectations for code and documentation changes.

## Setup and input

- [Execution prerequisites](EXECUTION_PREREQUISITES.md) — Python and graphical runtime requirements.
- [Runtime dependencies](RUNTIME_DEPENDENCIES.md) — the modules and GUI support used by the program.
- [Screen configuration](SCREEN_CONFIGURATION.md) — window dimensions and title.
- [Initialization sequence](INITIALIZATION_SEQUENCE.md) — ordering of setup stages.
- [Input lifecycle](INPUT_LIFECYCLE.md) — the dialog and how its return value affects execution.
- [Input normalization boundary](INPUT_NORMALIZATION_BOUNDARY.md) — case conversion, whitespace, and unsupported values.

## Turtles and movement

- [Turtle configuration](TURTLE_CONFIGURATION.md) — creation, appearance, pen state, and placement.
- [Color mapping](COLOR_MAPPING.md) — the configured colors and their participant order.
- [Starting positions](STARTING_POSITIONS.md) — the horizontal start and vertical lanes.
- [Collection traversal](COLLECTION_TRAVERSAL.md) — the order in which turtle objects are processed.
- [Movement semantics](MOVEMENT_SEMANTICS.md) — random movement and per-turn ordering.
- [Determinism boundary](DETERMINISM_BOUNDARY.md) — fixed configuration versus random progression.

## Results and shutdown

- [Threshold detection timing](THRESHOLD_DETECTION.md) — the strict finish comparison and when it is evaluated.
- [Race termination](RACE_TERMINATION.md) — same-pass processing and the end of the outer loop.
- [Output branching](OUTPUT_BRANCHING.md) — win/loss selection and terminal messages.
- [Output and environment](OUTPUT_AND_ENVIRONMENT.md) — the terminal and graphics output surfaces.
- [Screen shutdown](SCREEN_SHUTDOWN.md) — the final click-to-close behavior.

## Supplementary records

- [Reference notes](reference/README_SCOPE.md) — scope of the focused notes in `reference/`.
- [Dated maintenance notes](maintenance/) — chronological records of earlier documentation maintenance.
- [Maintainer change review worksheet](maintenance/CHANGE_REVIEW_WORKSHEET.md) — a pre-merge checklist for change impact, evidence, scope, and documentation quality.
- [Maintenance handoff guide](maintenance/MAINTENANCE_HANDOFF_GUIDE.md) — a source-led handoff reference covering environment checks, behavior evidence, review scope, and maintainer ownership.
- [Verification evidence ledger](verification/VERIFICATION_EVIDENCE_LEDGER.md) — a structured reference for recording source facts, manual observations, test limitations, and review evidence.
- [Change impact review guide](maintenance/CHANGE_IMPACT_REVIEW_GUIDE.md) — a source-led method for tracing proposed changes through runtime behavior, verification, compatibility, and documentation.

- [Post-change validation playbook](maintenance/POST_CHANGE_VALIDATION_PLAYBOOK.md) — a practical source-led checklist for reviewing scope, runtime behavior, evidence, regressions, and sign-off.

- [Operational diagnostics guide](maintenance/OPERATIONAL_DIAGNOSTICS_GUIDE.md) — a source-led guide to investigating startup, GUI, input, movement, output, and shutdown symptoms.

- [Maintainer decision and scope control guide](maintenance/MAINTAINER_DECISION_AND_SCOPE_CONTROL_GUIDE.md) — a practical framework for classifying proposals, limiting change scope, recording evidence, and documenting decisions.

When pages overlap, prefer the maintained overview linked above and check `main.py` before treating any statement as current. Reference notes are supplementary, and dated maintenance records are historical rather than behavioral specifications.

- [Reproducible review record guide](maintenance/REPRODUCIBLE_REVIEW_RECORD_GUIDE.md) — a practical method for recording revision identity, environment, observations, evidence, limitations, and reproducible conclusions.

- [Release notes authoring guide](maintenance/RELEASE_NOTES_AUTHORING_GUIDE.md) — a source-led method for writing accurate, audience-focused release notes with clear verification and limitation statements.
- [Support triage and reproduction guide](maintenance/SUPPORT_TRIAGE_REPRODUCTION_GUIDE.md) — an evidence-led workflow for classifying reports, reproducing symptoms, recording environment details, and communicating dispositions.
- [Documentation stewardship guide](maintenance/DOCUMENTATION_STEWARDSHIP_GUIDE.md) — practices for page purpose, canonical ownership, navigation, accessibility, link quality, and long-term documentation maintenance.
- [Documentation change control guide](maintenance/DOCUMENTATION_CHANGE_CONTROL_GUIDE.md) — a review lifecycle for scoping, drafting, verifying, approving, indexing, and maintaining documentation changes.
- [Runtime compatibility and environment support guide](maintenance/RUNTIME_COMPATIBILITY_ENVIRONMENT_GUIDE.md) — an evidence-led guide to Python, Tk, desktop-session, platform, GUI interaction, diagnostics, and compatibility verification.
- [User feedback and issue reporting guide](maintenance/USER_FEEDBACK_ISSUE_REPORTING_GUIDE.md) — an evidence-led process for describing symptoms, reproducing reports, protecting private information, triaging, verifying fixes, and closing feedback.

- [Manual acceptance review guide](maintenance/MANUAL_ACCEPTANCE_REVIEW_GUIDE.md) — a source-led workflow for defining acceptance criteria, exercising normal and boundary scenarios, capturing reproducible evidence, reviewing regressions, and making evidence-based decisions.
- [Accessibility and input usability review guide](maintenance/ACCESSIBILITY_INPUT_USABILITY_REVIEW_GUIDE.md) — a source-led review method for keyboard access, prompts, input behavior, visual clarity, assistive-technology evidence, reproducible findings, and verification.
- [Release readiness and operational handoff guide](maintenance/RELEASE_READINESS_OPERATIONAL_HANDOFF_GUIDE.md) — an evidence-led checklist for revision identity, environment checks, runtime verification, release notes, known limitations, and maintainer handoff.
- [Incident communication and escalation guide](maintenance/INCIDENT_COMMUNICATION_AND_ESCALATION_GUIDE.md) — an evidence-led process for incident intake, impact assessment, reproduction, escalation, status updates, verification, and closure.
- [Quality gate and review sign-off guide](maintenance/QUALITY_GATE_AND_REVIEW_SIGNOFF_GUIDE.md) — a practical review standard for scope, acceptance criteria, risk, verification evidence, findings, exceptions, and final approval.
- [Test evidence and reproducibility guide](maintenance/TEST_EVIDENCE_AND_REPRODUCIBILITY_GUIDE.md) — a practical reference for revision-pinned checks, repeatable steps, expected versus observed results, evidence integrity, limitations, and review traceability.
- [State transition and observation guide](maintenance/STATE_TRANSITION_AND_OBSERVATION_GUIDE.md) — a source-led model of execution states, transition triggers, statement ordering, and observable evidence across the race lifecycle.
- [Reviewable change boundaries guide](maintenance/REVIEWABLE_CHANGE_BOUNDARIES_GUIDE.md) — a practical framework for defining scope, preserving invariants, selecting proportionate verification, and producing reviewable maintenance evidence.
- [Source-to-documentation traceability map](verification/SOURCE_TO_DOCUMENTATION_TRACEABILITY_MAP.md) — maps each major construct in `main.py` to its canonical explanation and provides a focused starting point for documentation impact reviews.
- [Documentation example and scenario fidelity guide](maintenance/DOCUMENTATION_EXAMPLE_SCENARIO_FIDELITY_GUIDE.md) — a practical standard for source-faithful walkthroughs, examples, expected outputs, command snippets, screenshots, and scenario assumptions.
- [Contributor onboarding and first-change guide](maintenance/CONTRIBUTOR_ONBOARDING_FIRST_CHANGE_GUIDE.md) — a practical path from repository orientation and source reading to a small, verified, reviewable first contribution.
- [Documentation maintenance lifecycle and archival guide](maintenance/DOCUMENTATION_MAINTENANCE_LIFECYCLE_ARCHIVAL_GUIDE.md) — a lightweight workflow for documentation intake, ownership, drafting, verification, publication, supersession, and archival.

- [Verification evidence quality and review confidence guide](maintenance/VERIFICATION_EVIDENCE_QUALITY_REVIEW_CONFIDENCE_GUIDE.md) — a practical standard for revision-pinned evidence, reproducible observations, source traceability, privacy, confidence limits, and auditable review conclusions.

- [Change impact mapping and dependency review guide](maintenance/CHANGE_IMPACT_MAPPING_DEPENDENCY_REVIEW_GUIDE.md) — a practical method for tracing callers, data and control flow, side effects, documentation dependents, risk, and verification scope before changing the repository.

- [Race session observation and outcome reporting guide](maintenance/RACE_SESSION_OBSERVATION_OUTCOME_REPORTING_GUIDE.md) — a source-led method for recording prompt handling, race progression, winner detection, console output, environment context, evidence, and session limitations.
- [User interaction flow and usability review guide](maintenance/USER_INTERACTION_FLOW_USABILITY_REVIEW_GUIDE.md) — a source-led review of the launch-to-exit journey, prompt clarity, input expectations, race visibility, result comprehension, accessibility considerations, and user-facing friction.
- [Test scenario design and coverage guide](maintenance/TEST_SCENARIO_DESIGN_AND_COVERAGE_GUIDE.md) — a source-led approach to reproducible scenarios for launch, input, turtle setup, random movement, winner detection, output, shutdown, and evidence-based coverage claims.
- [Release validation and readiness checklist guide](maintenance/RELEASE_VALIDATION_AND_READINESS_CHECKLIST_GUIDE.md) — an evidence-led release review covering revision identity, scope, prerequisites, runtime checks, documentation, known limitations, risk acceptance, and handoff.

- [Operational readiness, recovery, and maintainer resilience guide](maintenance/OPERATIONAL_READINESS_RECOVERY_AND_MAINTAINER_RESILIENCE_GUIDE.md) — an evidence-led guide to interruption classification, safe recovery, runtime verification, privacy, handoff, and continuity.
- [Repository history and integrity review guide](maintenance/REPOSITORY_HISTORY_AND_INTEGRITY_REVIEW_GUIDE.md) — a Git-focused method for reviewing commit ancestry, branch divergence, tracked content, provenance, history repair, and bounded integrity conclusions.
- [Repository navigation and knowledge architecture guide](maintenance/REPOSITORY_NAVIGATION_AND_KNOWLEDGE_ARCHITECTURE_GUIDE.md) — principles for task-oriented organization, canonical page ownership, readable indexes, stable links, accessibility, and documentation lifecycle.
- [Repository health and maintainability signals guide](maintenance/REPOSITORY_HEALTH_AND_MAINTAINABILITY_SIGNALS_GUIDE.md) — an evidence-led review of repository discoverability, change reviewability, verification quality, compatibility claims, privacy, and sustainable maintenance.
- [Maintenance decision records and audit trail guide](maintenance/MAINTENANCE_DECISION_RECORDS_AND_AUDIT_TRAIL_GUIDE.md) — a practical method for recording decision rationale, evidence, alternatives, trade-offs, verification, limitations, and follow-up.
- [Change scope and regression risk review guide](maintenance/CHANGE_SCOPE_AND_REGRESSION_RISK_REVIEW_GUIDE.md) — a practical framework for defining change boundaries, tracing dependencies, assessing regression risk, selecting verification, and recording residual uncertainty.
- [Maintainer observability and diagnostic evidence guide](maintenance/MAINTAINER_OBSERVABILITY_AND_DIAGNOSTIC_EVIDENCE_GUIDE.md) — a source-led method for recording visible symptoms, environment context, execution evidence, diagnostic limits, and bounded conclusions.
- [Maintainer documentation quality assurance guide](maintenance/MAINTAINER_DOCUMENTATION_QUALITY_ASSURANCE_GUIDE.md) — a practical review standard for source accuracy, structure, examples, navigation, accessibility, privacy, and evidence-backed approval.
