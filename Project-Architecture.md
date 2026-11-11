# Project Architecture

## 1. Purpose

This page describes the architectural structure of SEW (Simulation of End of the World), including its existing prototype, proposed components, and intended development direction.

The architecture is designed to support the gradual development of the project while preserving the scientific framework and existing simulation behaviour.

## 2. Architectural Overview

SEW is intended to operate through several distinct but connected components.

| Component | Responsibility | Status |
|---|---|---|
| User Interface | Provides the browser-based interface and user interactions | Implemented |
| Simulation Engine | Handles simulation logic and evaluation | Prototype |
| Scientific Framework | Defines the equations, parameters, and evaluation models | Research established; integration ongoing |
| Data Layer | Manages simulation records and associated information | Proposed |
| Authentication | Manages user identity and account access | Proposed |
| Backend Services | Supports persistent storage and account-related operations | Proposed |
| Archive System | Organizes and preserves stored simulation records | Planned |

The status of each component must be updated as implementation progresses.

## 3. Existing Prototype

The current prototype is a static browser application.

Its existing functionality must remain distinguishable from the proposed architecture.

Current constraints:

- No implemented user-account system.
- No integrated backend database.
- No Google Drive archive integration.
- Existing demonstration runs must remain distinguishable from future generated runs.
- The current simulation inputs, equations, outputs, and browser behaviour must not be unintentionally altered during backend development.

The prototype serves as the baseline for subsequent architectural changes.

## 4. Proposed Component Separation

### 4.1 User Interface

The user interface is responsible for presenting information and receiving user input.

It should remain independent of the internal storage implementation wherever possible.

Backend development must not require unnecessary changes to the existing interface or its established behaviour.

### 4.2 Simulation Engine

The simulation engine is responsible for processing simulation inputs and applying the relevant scientific and computational models.

Its responsibilities should remain separate from:

- User authentication.
- Account management.
- Personal information.
- Data archival.
- Administrative access.

Changes to the engine must preserve the traceability of established equations and parameters.

### 4.3 Scientific Framework

The scientific framework provides the models, equations, parameters, and evaluation principles used by SEW.

Its development is governed by the associated research papers.

Existing parameters must remain available and traceable. Additional parameters may be introduced when scientifically justified.

### 4.4 Data Layer

The data layer is intended to manage persistent project records.

Its proposed responsibilities include:

- User-associated records.
- Simulation run records.
- Detailed run information.
- Classification information.
- Timestamps and record history.
- Data retrieval and archival.

The data layer must not silently modify simulation results or scientific inputs.

### 4.5 Authentication and Backend

The proposed authentication system is intended to support Google and GitHub sign-in.

A user should be able to associate both authentication methods with one account rather than creating separate accounts for each provider.

Account identity and simulation data should remain logically separate.

### 4.6 Archive System

The proposed archive system will organize records in a structured hierarchy.

Its intended structure includes user-associated records, main runs, and detailed runs.

The archive must support traceability and preservation without exposing personal information unnecessarily.

## 5. Architectural Constraints

The following constraints apply to future development:

1. Backend integration must not change existing simulation equations.
2. Existing simulation inputs and outputs must remain consistent.
3. Authentication must not determine scientific evaluation results.
4. Simulation records must retain their associated metadata and timestamps.
5. Existing seeds must remain immutable in their original value.
6. Classifications may be editable without changing the original seed.
7. Personal information must be handled separately from archived simulation data.
8. Changes must be documented and traceable.
9. No existing functionality should be removed without an explicit decision.

## 6. Development Boundaries

The following distinctions must be maintained:

| Area | Permitted development |
|---|---|
| Interface | Improvements that preserve established behaviour |
| Backend | Authentication, storage, and data management |
| Simulation Engine | Controlled refinement of simulation logic |
| Scientific Framework | Refinement and justified addition of parameters |
| Data Architecture | Improved organization, retrieval, and preservation |
| Archive | Structured storage and privacy-conscious retention |

A change in one component should not silently alter the responsibilities or behaviour of another.

## 7. Implementation Status

| Feature | Status |
|---|---|
| Static browser application | Implemented |
| Existing demonstration runs | Available |
| Integrated account system | Proposed |
| Persistent backend database | Proposed |
| Google authentication | Proposed |
| GitHub authentication | Proposed |
| Linked authentication providers | Proposed |
| Persistent archive | Planned |
| Complete simulation architecture | In development |

## 8. Related Documentation

- [[Introduction]]
- [[Simulation Engine]]
- [[Scientific Framework]]
- [[Data Architecture]]
- [[Backend Architecture]]
- [[Seeds and Classifications]]
- [[Development Log]]
- [[Roadmap]]