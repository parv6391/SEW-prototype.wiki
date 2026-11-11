# Development Log

## 1. Purpose

The Development Log is the authoritative chronological record of SEW's development.

It documents the decisions, requirements, changes, experiments, configurations, and unresolved issues that shape the project.

Its purpose is to maintain continuity, traceability, reproducibility, and accountability throughout the development process.

The log complements GitHub's commit history. It does not replace version control, scientific documentation, or technical specifications.

## 2. Documentation Principles

All significant project decisions and changes must be documented.

The following principles apply:

### 2.1 No Silent Changes

No significant requirement, architectural decision, scientific parameter, configuration, or established project decision should be silently changed or discarded.

Changes must be recorded with sufficient context to understand what was modified and why.

### 2.2 Historical Preservation

Previous decisions and documented requirements should remain accessible.

When a decision is superseded, the earlier entry should be retained and marked as superseded rather than silently rewritten.

### 2.3 Traceability

Each significant change should be traceable to its:

- Original requirement or decision.
- Reason for modification.
- Affected project component.
- Implementation status.
- Relevant commit, issue, manuscript, or documentation page, where available.

### 2.4 Reproducibility

Scientific and simulation-related changes must preserve sufficient information to understand and reproduce the relevant development state.

This includes applicable formulas, parameters, configurations, data structures, and implementation references.

### 2.5 Explicit Uncertainty

Unresolved questions must be documented as unresolved.

Proposals, assumptions, experiments, and implemented features must not be presented as equivalent.

## 3. Scope of the Development Log

The log covers the following categories.

| Category | Information to Record |
|---|---|
| Requirements | New, modified, or retired project requirements |
| Architecture | Frontend, backend, storage, and system design decisions |
| Scientific Framework | Equations, parameters, derivations, and scientific revisions |
| Simulation Engine | Calculation procedures, inputs, outputs, and behaviour changes |
| Data Management | Data structures, record relationships, and persistence decisions |
| Configuration | Environment settings and relevant configuration changes |
| Authentication | Authentication providers, account linking, and access-control changes |
| Interface | User-interface and interaction changes |
| Security | Security requirements, identified issues, and resolutions |
| Testing | Test results, failures, and validation outcomes |
| Documentation | Significant additions, corrections, and restructuring |
| Unresolved Issues | Open questions, dependencies, and decisions awaiting resolution |

## 4. Entry Structure

Each significant development entry should use a consistent structure.

### Standard Entry

```markdown
## YYYY-MM-DD - Entry Title

**Category:** [Category]
**Status:** [Proposed / In Progress / Implemented / Verified / Rejected / Superseded]

### Description
Describe the change, decision, or requirement.

### Reason
Explain why it was introduced or modified.

### Affected Components
- [Component]

### Impact
Describe its effect on existing functionality, architecture, or documentation.

### References
- [Relevant Wiki page, commit, issue, manuscript, or DOI]

### Follow-up
Record remaining work or unresolved questions.
```

Not every field must contain information for every entry. Unavailable details should not be invented.

## 5. Development Status Definitions

The following status labels should be used consistently.

| Status | Meaning |
|---|---|
| Proposed | Suggested but not approved or implemented |
| In Progress | Currently being developed |
| Implemented | Development work has been completed |
| Verified | Implementation has been tested against its requirements |
| Rejected | Considered and explicitly rejected |
| Superseded | Replaced by a later documented decision |
| Unresolved | Requires further investigation or a decision |

Implementation and verification are separate milestones.

A feature must not be labelled Verified solely because its code has been committed.

## 6. Scientific Change Records

Scientific changes require particular care because they can affect the validity and interpretation of simulation results.

The Development Log must record significant changes involving:

- Scientific equations.
- Mathematical derivations.
- Parameters and constants.
- Assumptions.
- Numerical procedures.
- Model limitations.
- Interpretation of results.
- Connections between the research manuscripts and implementation.

### 6.1 Preservation of Established Equations

Existing scientific equations must not be silently replaced or modified.

Any proposed modification must include:

1. The original formulation.
2. The proposed formulation.
3. The reason for the change.
4. The mathematical or scientific justification.
5. The expected implications.
6. The relevant manuscript or supporting reference.
7. The verification status.

### 6.2 Parameter Changes

Changes to existing parameters must be explicitly documented.

New parameters must have a defined purpose and justification.

A parameter introduced during implementation must not automatically become part of the established scientific framework.

### 6.3 Research-to-Implementation Traceability

Scientific implementation decisions should reference the relevant research manuscript and the corresponding technical documentation.

The research framework and its software implementation must remain distinguishable.

## 7. Simulation and Data Change Records

Changes affecting simulation behaviour or stored records must be documented separately from ordinary interface changes.

The log should identify:

- Affected inputs.
- Affected calculations.
- Affected outputs.
- Seed-related implications.
- Classification-related implications.
- Data compatibility requirements.
- Validation results.

The original seed associated with a record must remain immutable.

Classification changes must not be treated as simulation recalculations.

Further requirements are documented in [[Simulation Engine]], [[Data Architecture]], and [[Seeds and Classifications]].

## 8. Configuration and Environment Records

Relevant configuration changes must be documented so that the development environment and application behaviour can be understood later.

Where applicable, entries should identify:

- Software and dependency changes.
- Runtime environment.
- Development tools.
- Hosting configuration.
- Authentication configuration.
- Database configuration.
- Environment-specific behaviour.
- Migration requirements.

Sensitive credentials, private keys, authentication tokens, and other secrets must never be copied into the Development Log.

References to configuration names or locations may be recorded without exposing their secret values.

## 9. Implementation and Git History

GitHub provides version control for the source code.

The Development Log provides the contextual history behind significant changes.

Both should be used together.

| GitHub History | Development Log |
|---|---|
| Records commits | Records development decisions |
| Tracks source-code changes | Explains why changes were made |
| Identifies modified files | Identifies affected requirements and components |
| Supports code comparison | Preserves decision context |
| Provides revision history | Records unresolved issues and follow-up work |

Where possible, significant log entries should reference their associated commit or pull request.

A commit message alone should not be considered a substitute for documenting a significant architectural or scientific decision.

## 10. Error, Failure, and Correction Records

Development failures and corrections should be recorded when they materially affect the project.

Examples include:

- Authentication failures.
- Data persistence failures.
- Incorrect simulation behaviour.
- Configuration errors.
- Dependency incompatibilities.
- Failed integrations.
- Reverted changes.
- Data migration problems.

An issue entry should distinguish the observed problem from its suspected cause.

A correction should only be marked Verified after appropriate testing.

Failed approaches may be retained in the historical record when they provide useful technical context.

## 11. Unresolved Decisions

Unresolved questions must remain visible until they are addressed.

Each significant unresolved item should identify:

- The question.
- The affected component.
- Available information.
- Known constraints.
- Dependencies.
- Current status.
- The decision or investigation required.

Resolving an issue should produce a corresponding historical entry.

The relevant Wiki page should also be updated when the decision changes an established requirement or technical specification.

## 12. Backups and Historical Preservation

The Development Log must be maintained in version control.

GitHub's repository history provides a record of committed documentation changes.

Additional backups should be considered for important project documentation and research records.

The preservation strategy should account for:

- Source-code history.
- Wiki documentation.
- Scientific manuscripts.
- Relevant datasets.
- Configuration documentation.
- Architectural decisions.
- Important project records.

Backups should be periodically checked for completeness and recoverability.

A backup should not be assumed valid merely because it exists.

## 13. Relationship with Other SEW Documentation

The Development Log connects the project's documentation and implementation history.

| Component | Relationship |
|---|---|
| [[Introduction]] | Records changes to the project's scope and objectives |
| [[Project Architecture]] | Records architectural decisions and revisions |
| [[Simulation Engine]] | Records simulation implementation changes |
| [[Scientific Framework]] | Records scientific revisions and implementation decisions |
| [[Data Architecture]] | Records data-model and storage decisions |
| [[Backend Architecture]] | Records backend implementation and integration changes |
| [[Seeds and Classifications]] | Records changes to seed and classification handling |
| [[User Guide]] | Records significant user-facing functionality changes |
| [[Roadmap]] | Tracks development priorities and completed milestones |

The Development Log records the history behind these documents. It does not replace their current specifications.

## 14. Maintenance Rules

The following rules govern maintenance of the Development Log:

1. Record significant decisions when they are made.
2. Record material implementation changes.
3. Preserve the original context of superseded decisions.
4. Distinguish proposals from approved requirements.
5. Distinguish implementation from verification.
6. Reference supporting commits and documentation where available.
7. Do not invent missing historical information.
8. Do not expose credentials or private information.
9. Update affected documentation when established requirements change.
10. Preserve unresolved questions until explicitly resolved.

The log should remain useful as the project grows rather than becoming an unstructured collection of development notes.

## 15. Initial Documentation Baseline

The existing project documentation establishes the following major development areas:

| Area | Current Documentation |
|---|---|
| Project scope | [[Introduction]] |
| System organisation | [[Project Architecture]] |
| Simulation functionality | [[Simulation Engine]] |
| Scientific foundation | [[Scientific Framework]] |
| Data organisation | [[Data Architecture]] |
| Backend direction | [[Backend Architecture]] |
| Seed and classification rules | [[Seeds and Classifications]] |
| Prototype usage | [[User Guide]] |

This table identifies the documentation baseline. It does not imply that every proposed feature described in those pages has been implemented.

Historical entries should be added using verifiable project records rather than reconstructed from assumptions.

## 16. Related Documentation

- [[Home]]
- [[Introduction]]
- [[Project Architecture]]
- [[Simulation Engine]]
- [[Scientific Framework]]
- [[Data Architecture]]
- [[Backend Architecture]]
- [[Seeds and Classifications]]
- [[User Guide]]
- [[Roadmap]]