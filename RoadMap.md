
# Roadmap

## 1. Overview

This roadmap defines the planned development direction of SEW (Simulation of End of the World).

It organises the project's development into milestones covering scientific integration, simulation functionality, application architecture, backend infrastructure, data management, and long-term preservation.

The roadmap is intended to provide a structured view of development priorities and dependencies.

It is not a declaration that proposed features have already been implemented.

## 2. Development Principles

Development must follow these principles:

1. Preserve the established scientific framework.
2. Maintain consistency between research manuscripts and software implementation.
3. Separate simulation functionality from account and storage infrastructure.
4. Preserve existing functionality when introducing new components.
5. Maintain data integrity and seed immutability.
6. Prioritise reliable implementation over premature feature expansion.
7. Document significant decisions and changes.
8. Verify functionality before marking milestones complete.

## 3. Current Project Position

SEW currently has a static browser-based prototype, research documentation, and a developing technical documentation structure.

The current prototype includes demonstration functionality and a twelve-answer questionnaire.

The complete simulation-generation system, persistent backend, account infrastructure, and archival system remain under development or proposed.

### Existing Foundations

| Area | Current Position |
|---|---|
| Research framework | Three-paper research programme |
| Scientific documentation | Established |
| GitHub repository | Available |
| Browser prototype | Available |
| Demonstration functionality | Present |
| Questionnaire | Present |
| Project Wiki | Under construction |
| Persistent backend | Not implemented as a complete system |
| Account management | Proposed |
| Anonymous archive | Proposed |
| Full simulation generation | Planned |

## 4. Development Milestones

## Milestone 1: Project Documentation and Baseline

**Objective:** Establish a consistent and maintainable project foundation.

### Tasks

- [x] Establish the GitHub repository.
- [x] Develop the initial browser prototype.
- [x] Establish the scientific research framework.
- [ ] Complete the GitHub Wiki.
- [ ] Consolidate architectural requirements.
- [ ] Establish a version-controlled decision and development history.
- [ ] Identify all unresolved architectural decisions.

### Completion Criteria

- Project documentation is internally consistent.
- Existing and proposed functionality are clearly distinguished.
- Major requirements are recorded.
- Development decisions have an established documentation process.

## Milestone 2: Scientific Framework Integration

**Objective:** Establish a defensible connection between the research framework and the software implementation.

### Tasks

- [ ] Map established research equations to their intended software responsibilities.
- [ ] Identify the parameters required by the simulation.
- [ ] Document relevant assumptions and constraints.
- [ ] Define the relationship between scientific inputs and simulation outputs.
- [ ] Establish numerical validation requirements.
- [ ] Verify that implementation decisions remain consistent with the research manuscripts.
- [ ] Document any unresolved scientific or computational requirements.

### Completion Criteria

- Every implemented scientific calculation has an identifiable reference.
- Established equations and parameters are preserved.
- Scientific assumptions are documented.
- Numerical behaviour can be independently evaluated.

## Milestone 3: Simulation Engine

**Objective:** Develop the simulation functionality beyond the existing demonstration prototype.

### Tasks

- [ ] Define the simulation engine's complete input structure.
- [ ] Establish the relationship between questionnaire responses and simulation inputs.
- [ ] Implement the required scientific calculations.
- [ ] Integrate the relevant technosignature evaluation frameworks.
- [ ] Establish output structures.
- [ ] Implement seed handling.
- [ ] Preserve the distinction between simulation results and editable classifications.
- [ ] Develop validation and error-handling procedures.
- [ ] Test representative simulation scenarios.

### Completion Criteria

- The simulation engine performs its defined calculations.
- Inputs and outputs follow documented specifications.
- Original seeds are preserved.
- Results can be validated against the scientific framework.
- Demonstration records remain distinguishable from genuine simulation results.

## Milestone 4: Data Architecture and Persistence

**Objective:** Establish reliable storage and management of SEW records.

### Tasks

- [ ] Finalise the record schema.
- [ ] Determine the database technology.
- [ ] Define relationships between user records and simulation records.
- [ ] Implement Main Runs and Detailed Runs.
- [ ] Implement persistent record creation and retrieval.
- [ ] Establish permitted record modifications.
- [ ] Preserve original seeds.
- [ ] Implement classification management.
- [ ] Establish record validation.
- [ ] Define incomplete and abandoned record handling.
- [ ] Develop backup and recovery procedures.

### Completion Criteria

- Records can be stored and retrieved reliably.
- Record relationships remain intact.
- Seed immutability is enforced.
- Classification editing does not alter simulation results.
- Incomplete and corrupted records are distinguishable.
- Storage operations do not silently overwrite valid information.

## Milestone 5: Backend and Authentication

**Objective:** Introduce the server-side infrastructure required for account-based SEW functionality.

### Tasks

- [ ] Select the backend hosting platform.
- [ ] Establish backend services.
- [ ] Configure Google authentication.
- [ ] Configure GitHub authentication.
- [ ] Implement SEW account identity management.
- [ ] Implement verified account linking.
- [ ] Define account reconciliation procedures.
- [ ] Implement session management.
- [ ] Establish server-side authorisation.
- [ ] Implement restricted administrative access.
- [ ] Test authentication and account-management workflows.

### Completion Criteria

- Users can authenticate through supported providers.
- Multiple verified authentication providers can be associated with one SEW account.
- Account ownership is correctly enforced.
- Unauthorised users cannot access protected records.
- Authentication does not alter simulation behaviour.

## Milestone 6: Application Integration

**Objective:** Integrate the backend with the existing browser application without disrupting its established functionality.

### Tasks

- [ ] Connect the frontend to backend services.
- [ ] Integrate authentication interfaces.
- [ ] Connect account-based record retrieval.
- [ ] Implement the final saving workflow.
- [ ] Integrate Main Runs and Detailed Runs.
- [ ] Implement classification editing.
- [ ] Handle session expiration and sign-out.
- [ ] Implement clear error reporting.
- [ ] Test browser compatibility.
- [ ] Verify existing application behaviour after integration.

### Completion Criteria

- Frontend and backend communicate reliably.
- Authenticated users can access their permitted records.
- Saving and retrieval behave as documented.
- Existing simulation functionality remains unaffected by backend integration.
- Failed operations are handled without silent data loss.

## Milestone 7: Archival and Data Preservation

**Objective:** Establish long-term preservation of eligible simulation records.

### Tasks

- [ ] Finalise the archival storage technology.
- [ ] Define archive organisation.
- [ ] Establish personal-data separation.
- [ ] Implement account deletion processing.
- [ ] Implement anonymisation.
- [ ] Implement transfer of eligible records to the Anonymous Archive.
- [ ] Establish archive filtering and retrieval.
- [ ] Evaluate compression and storage optimisation.
- [ ] Test backup and recovery.
- [ ] Verify that archived records retain their required metadata.

### Completion Criteria

- Eligible records can be preserved independently of active accounts.
- Personal information is appropriately removed or anonymised.
- Archived records remain interpretable.
- Deletion and archival operations handle failures safely.
- Archive access is appropriately controlled.

## Milestone 8: Validation and Reliability

**Objective:** Evaluate the complete system for correctness, consistency, and operational reliability.

### Tasks

- [ ] Validate scientific calculations.
- [ ] Test simulation inputs and outputs.
- [ ] Test seed immutability.
- [ ] Test classification independence.
- [ ] Test authentication and account linking.
- [ ] Test record ownership and access permissions.
- [ ] Test persistence and recovery.
- [ ] Test account deletion and anonymisation.
- [ ] Test archival integrity.
- [ ] Document known limitations.
- [ ] Resolve critical issues before wider release.

### Completion Criteria

- Scientific and computational behaviour meets documented requirements.
- Data integrity is maintained.
- Security and access controls are tested.
- Recovery procedures have been evaluated.
- Major known limitations are documented.

## Milestone 9: Long-Term Development

**Objective:** Expand SEW after its core scientific, simulation, and infrastructure requirements have been established.

Potential areas of development include:

- Additional simulation scenarios.
- More extensive planetary and system-level evaluations.
- Improved civilisation and technosignature modelling.
- Expanded comparative analysis.
- Improved visualisation and data exploration.
- More advanced archival analysis.
- Performance and scalability improvements.
- Additional scientific integrations.

Any expansion must remain consistent with the established scientific framework or be documented as a proposed extension.

## 5. Development Dependencies

The milestones are related and should not be treated as entirely independent.

The following dependency structure represents the intended development sequence:

```text
Documentation and Baseline
          │
          ▼
Scientific Framework Integration
          │
          ▼
Simulation Engine
          │
          ▼
Data Architecture and Persistence
          │
          ▼
Backend and Authentication
          │
          ▼
Application Integration
          │
          ▼
Archival and Data Preservation
          │
          ▼
Validation and Reliability
          │
          ▼
Long-Term Development
```

Some infrastructure and documentation activities may proceed in parallel.

However, implementation must respect the dependencies between scientific specifications, simulation behaviour, data structures, and backend services.

## 6. Cross-Milestone Requirements

The following requirements apply throughout development.

### 6.1 Scientific Integrity

- Established equations must not be silently modified.
- Existing parameters must remain identifiable.
- New parameters require justification.
- Implementation must remain traceable to the scientific framework.

### 6.2 Data Integrity

- Original seeds remain immutable.
- Classification changes remain independent of simulation calculations.
- Record associations must be preserved.
- Incomplete and corrupted data must be distinguishable.
- Significant data changes must be documented.

### 6.3 Privacy and Security

- Personal information must be protected.
- Authentication must be verified.
- Access permissions must be enforced server-side.
- Archival operations must respect deletion and anonymisation requirements.
- Credentials and secrets must not be committed to the repository.

### 6.4 Documentation

- Significant decisions must be recorded in the [[Development Log]].
- Architectural specifications must reflect approved decisions.
- Proposed functionality must not be presented as implemented.
- Changes affecting scientific or technical requirements must be traceable.

## 7. Priority and Status Management

Milestone completion should be based on verified outcomes rather than the amount of code written.

The following labels should be used:

| Status | Meaning |
|---|---|
| Not Started | Work has not begun |
| In Progress | Work is actively underway |
| Blocked | Work depends on an unresolved issue |
| Implemented | Development work is complete |
| Verified | Requirements have been tested and satisfied |
| Deferred | Work has intentionally been postponed |

A milestone should only be marked complete when its completion criteria have been satisfied.

Individual tasks may have different statuses within the same milestone.

## 8. Unresolved Strategic Decisions

The following decisions may affect the development sequence:

- Final backend hosting platform.
- Database and storage technology.
- Final authentication implementation.
- Exact simulation input and output schemas.
- Final saving behaviour.
- Administrative permissions.
- Archive storage technology.
- Anonymisation and retention policies.
- Validation standards for scientific calculations.
- Long-term hosting and maintenance strategy.

These decisions should be documented in the [[Development Log]] when resolved.

## 9. Roadmap Maintenance

The roadmap is a living planning document.

It should be updated when:

- A milestone is completed.
- A major requirement changes.
- A dependency is identified.
- A development priority changes.
- Work is blocked or deferred.
- A new major development area is approved.

Completed milestones should retain their historical significance.

Changes to the roadmap must not silently erase established requirements or previous development decisions.

## 10. Related Documentation

- [[Home]]
- [[Introduction]]
- [[Project Architecture]]
- [[Simulation Engine]]
- [[Scientific Framework]]
- [[Data Architecture]]
- [[Backend Architecture]]
- [[Seeds and Classifications]]
- [[User Guide]]
- [[Development Log]]
