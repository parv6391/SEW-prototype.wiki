
# Backend Architecture

## 1. Overview

The Backend Architecture defines the proposed server-side infrastructure for SEW.

Its purpose is to introduce account management, authentication, persistent data storage, and archival capabilities while preserving the existing simulation engine and browser application.

The backend is intended to support the long-term development of SEW without changing the scientific framework, simulation equations, inputs, or outputs.

This document describes the proposed architecture and implementation requirements. It does not imply that all described services are currently operational.

## 2. Current State

The current SEW prototype is a static browser-based application.

Its existing limitations include:

- No fully implemented backend service.
- No persistent account database.
- No operational account-based run storage.
- No completed Google or GitHub authentication integration.
- No implemented Google Drive archival system.
- No established account deletion and anonymisation workflow.

The current prototype contains demonstration functionality and must not be represented as a fully operational simulation platform.

Backend development must account for this existing state rather than assume that the proposed infrastructure is already present.

## 3. Architectural Objectives

The backend should provide the following capabilities:

1. User authentication and account management.
2. Association of multiple authentication providers with one SEW account.
3. Persistent storage of eligible user data and simulation records.
4. Separation of personal information from simulation data.
5. Organisation of records into Main Runs and Detailed Runs.
6. Preservation of original seeds and associated metadata.
7. Support for editable classifications.
8. Account deletion and anonymisation.
9. Anonymous archival of eligible simulation records.
10. Reliable data recovery, backup, and change tracking.
11. Controlled administrative access.

These capabilities must be implemented without introducing unintended changes to the existing application.

## 4. System Architecture

The proposed system consists of the following logical components:

```text
SEW Application
│
├── Frontend
│   ├── User Interface
│   ├── Questionnaire
│   ├── Demonstration Data
│   └── User Interactions
│
├── Authentication Layer
│   ├── Google Authentication
│   ├── GitHub Authentication
│   └── SEW Account Association
│
├── Backend Services
│   ├── Account Management
│   ├── Session Management
│   ├── Data Management
│   ├── Record Management
│   ├── Classification Management
│   └── Administrative Controls
│
├── Persistent Storage
│   ├── User Records
│   ├── Authentication Associations
│   ├── Main Runs
│   ├── Detailed Runs
│   └── Associated Metadata
│
└── Archival System
    ├── Account Deletion Processing
    ├── Anonymisation
    ├── Anonymous Archive
    └── Backup and Recovery
```

This is a logical architecture. The final implementation may distribute these responsibilities across fewer or more services.

## 5. Frontend and Backend Separation

The frontend remains responsible for displaying the application and handling user interactions.

The backend is responsible for authentication, persistence, account associations, and server-side data operations.

The separation is intended to prevent storage and authentication changes from interfering with the simulation engine.

### 5.1 Frontend Responsibilities

- Displaying the SEW interface.
- Collecting questionnaire responses.
- Presenting demonstration information.
- Displaying records available to the authenticated user.
- Sending authorised requests to backend services.
- Presenting the results of successful or unsuccessful operations.

### 5.2 Backend Responsibilities

- Verifying authenticated identities.
- Managing SEW account associations.
- Enforcing access permissions.
- Validating incoming data.
- Managing persistent records.
- Maintaining record relationships.
- Processing permitted modifications.
- Supporting archival and deletion operations.

### 5.3 Separation Constraint

The backend must not independently redefine the simulation process.

It must preserve the existing simulation inputs, equations, calculation procedures, and outputs.

Any future modification to simulation logic must be documented and evaluated separately.

## 6. Authentication System

The proposed authentication system supports Google and GitHub sign-in.

Both providers should be capable of being associated with one SEW account.

### 6.1 Supported Providers

| Provider | Intended Function |
|---|---|
| Google | Authentication through a Google account |
| GitHub | Authentication through a GitHub account |

The authentication provider is not itself the SEW account.

A separate SEW account identity should maintain ownership of the user's associated records.

### 6.2 Account Linking

A user may associate both Google and GitHub authentication with the same SEW account.

The intended result is one account with multiple supported authentication methods.

This prevents the creation of unnecessary independent account records when a user accesses SEW through different providers.

Account linking must verify ownership of the relevant identities before associating them.

### 6.3 Existing Account Reconciliation

If separate account records already exist for identities that are subsequently verified as belonging to the same user, their associated data may require reconciliation.

The process must:

- Verify ownership of both identities.
- Identify the associated records.
- Preserve original timestamps.
- Prevent accidental duplication.
- Preserve record relationships.
- Record the association or reconciliation event.

Records must not be silently discarded during account reconciliation.

## 7. Session Management

The backend must distinguish between an authenticated session and a persistent account.

An authenticated session establishes that a user has successfully signed in.

It does not independently determine which simulation records should be retained.

The proposed session system should support:

- Session validation.
- Session expiration.
- Secure sign-out.
- Authentication state checks.
- Protected backend operations.

Sensitive account operations must require appropriate server-side authorisation.

The exact session mechanism remains subject to implementation design.

## 8. Persistent Data Management

The backend should provide persistent storage for the data described in [[Data Architecture]].

### 8.1 User Records

User records should contain the information required to identify and manage a SEW account.

Personal information should remain logically separate from simulation records wherever practical.

### 8.2 Simulation Records

Simulation records should preserve their relevant associated information:

- Record identifier.
- Original seed.
- Questionnaire answers.
- Relevant inputs.
- Recorded outputs.
- Classification.
- Configuration information.
- Creation timestamp.
- Modification timestamp.

### 8.3 Record Organisation

The backend should support the proposed hierarchy:

```text
SEW Data
│
├── Users
│   └── User Record
│       ├── Account Information
│       ├── Authentication Associations
│       ├── Main Runs
│       └── Detailed Runs
│
└── Anonymous Archive
    └── Preserved Records
```

The logical hierarchy does not require a physical folder-based implementation.

Database relationships must preserve the same ownership and association requirements.

## 9. Save and Persistence Operations

The current prototype includes a Save interface, but its presence does not establish that persistent backend storage is operational.

The final saving behaviour remains to be determined.

The backend should eventually support:

- Creating a record.
- Retrieving an existing record.
- Updating permitted information.
- Preserving record metadata.
- Distinguishing incomplete records from complete records.
- Handling unsuccessful storage operations.
- Preventing accidental overwrites.

### 9.1 Save Behaviour

The final system may support explicit saving, automatic preservation, or a combination of both.

This decision must be finalised before implementation.

The backend must not silently treat temporary session information as a permanently saved record.

### 9.2 Record Validation

Incoming records must be validated before persistent storage.

Incomplete or corrupted records must not be presented as valid completed simulation results.

Validation must preserve the distinction between demonstration data and genuine simulation records.

## 10. Seed and Classification Management

The backend must respect the separate responsibilities of seeds and classifications.

### 10.1 Seed Preservation

The original seed associated with a record must remain immutable.

Backend operations must not overwrite or regenerate the original seed during ordinary record modification.

### 10.2 Classification Editing

Classifications may be edited independently of the original seed and simulation result.

A classification update must not modify:

- The original seed.
- The recorded answers.
- The simulation inputs.
- The recorded simulation outputs.

Where historical tracking is implemented, classification changes should remain traceable.

Further details are documented in [[Seeds and Classifications]].

## 11. Administrative Access

The proposed architecture includes a restricted administrative access mechanism.

Administrative access must remain separate from ordinary user authentication.

The planned master access process includes three verification questions.

However, the presence of three questions alone must not be treated as sufficient security.

The final administrative system requires:

- Server-side authorisation.
- Restricted administrative permissions.
- Secure credential handling.
- Protection against unauthorised access.
- Logging of sensitive administrative operations.
- Recovery procedures.

The exact verification mechanism, permissions, and administrative roles remain unresolved.

Administrative access must not provide unrestricted access to personal information by default.

## 12. Archival Integration

The proposed archival system is intended to preserve eligible records independently of active user accounts.

A dedicated Google account and associated Google Drive storage have been considered for this purpose.

This remains a proposed storage direction, not an implemented integration.

### 12.1 Archive Responsibilities

The archival system should support:

- Preservation of eligible records.
- Separation of personal information.
- Anonymisation before archival transfer.
- Organisation of archived records.
- Filtering and retrieval.
- Storage optimisation.
- Backup and recovery.

### 12.2 Archive Separation

The archive must remain logically separate from active user accounts.

Archived records should not retain unnecessary personal identifiers.

The archival system must preserve the relevant simulation information and metadata required for future interpretation.

### 12.3 Storage Technology

Google Drive has been considered as a possible archival destination.

The final architecture must determine whether it is suitable for the required access control, storage organisation, reliability, and long-term maintenance.

The choice of archival technology must not dictate or alter the simulation data model.

## 13. Account Deletion and Anonymisation

Account deletion must handle personal information and simulation records separately.

### 13.1 Deletion Processing

When an account is deleted, the backend should:

1. Identify the account and its associated records.
2. Separate personal information from eligible simulation data.
3. Determine which records may be retained.
4. Remove or anonymise personal identifiers according to the applicable deletion requirements.
5. Transfer eligible anonymised records to the Anonymous Archive.
6. Remove the deleted account's active associations.
7. Record the completion of the permitted deletion and archival operations.

### 13.2 Simulation Data Preservation

Eligible simulation data may remain available in anonymised form after account deletion.

However, records that cannot be safely anonymised or legally retained must not be preserved merely for archival purposes.

### 13.3 Failure Handling

The deletion and archival process must account for incomplete operations.

A failed archival transfer must not result in silent data loss.

Likewise, archival preservation must not prevent the removal of personal information that must be deleted.

The final workflow requires transaction handling, recovery procedures, and clear operation status.

## 14. Data Integrity and Recovery

The backend must protect the consistency of persistent records.

The following requirements apply:

- Validate data before accepting storage operations.
- Preserve original record associations.
- Prevent unintended overwrites.
- Maintain timestamps.
- Distinguish incomplete records from corrupted records.
- Preserve original seeds.
- Track relevant modifications.
- Handle failed operations explicitly.
- Maintain appropriate backups.
- Support recovery without silently changing valid records.

Data recovery must not create duplicate records or break the relationships between Main Runs and Detailed Runs.

## 15. Security and Privacy Requirements

Security must be considered across authentication, storage, administrative operations, and archival processes.

The backend should follow these requirements:

1. Authentication credentials must not be exposed to the frontend.
2. Sensitive operations must be authorised server-side.
3. Users must only access records they are permitted to access.
4. Administrative permissions must be restricted.
5. Personal information must be separated from simulation records wherever practical.
6. Authentication associations must be verified before account linking.
7. Archived records must not expose unnecessary personal information.
8. Data transfer and storage must use appropriate security protections.
9. Sensitive operations should be traceable.
10. Backup and recovery procedures must account for privacy requirements.

Security controls must be implemented and tested rather than assumed from the choice of a hosting or database provider.

## 16. Relationship with Other SEW Components

| Component | Backend Relationship |
|---|---|
| [[Introduction]] | Defines the purpose and scope of SEW |
| [[Project Architecture]] | Defines the overall system organisation |
| [[Simulation Engine]] | Supplies the simulation functionality that the backend must preserve |
| [[Scientific Framework]] | Defines the scientific principles and equations that must remain unchanged |
| [[Data Architecture]] | Defines the data categories, relationships, and storage organisation |
| [[Seeds and Classifications]] | Defines seed immutability and classification editing |
| [[User Guide]] | Describes the user-facing application |
| [[Development Log]] | Records implementation decisions and changes |
| [[Roadmap]] | Tracks future development |

The Backend Architecture defines the proposed server-side implementation.

The Data Architecture defines how information is organised.

The Simulation Engine defines how simulation operations are performed.

These responsibilities must remain distinct.

## 17. Implementation Constraints

Backend development must follow these constraints:

1. Existing browser functionality must remain unchanged unless a deliberate modification is approved.
2. Authentication must not modify simulation behaviour.
3. Persistent storage must not alter scientific equations or calculation procedures.
4. Original seeds must remain immutable.
5. Classification editing must remain independent of simulation results.
6. Demonstration data must remain distinguishable from genuine simulation records.
7. Account linking must preserve existing associated data.
8. Account deletion must handle personal information separately from eligible simulation records.
9. Failed storage operations must not silently destroy valid data.
10. All significant architectural changes must be documented.

Any change affecting the simulation engine or scientific framework requires separate evaluation.

## 18. Implementation Status

| Component | Status |
|---|---|
| Static browser application | Implemented |
| Demonstration functionality | Present |
| Backend infrastructure | Not implemented as a complete system |
| Google authentication | Proposed |
| GitHub authentication | Proposed |
| Account linking | Proposed |
| Persistent account database | Proposed |
| Main Runs and Detailed Runs storage | Proposed |
| Persistent record management | Proposed |
| Administrative access system | Proposed |
| Google Drive archival integration | Proposed |
| Account deletion workflow | Proposed |
| Anonymisation system | Proposed |
| Backup and recovery system | Not implemented |

## 19. Unresolved Decisions

The following decisions require further specification:

- Final backend hosting platform.
- Database technology and schema.
- Authentication provider configuration.
- Account-linking and reconciliation procedure.
- Session management mechanism.
- Final save and automatic preservation behaviour.
- Main Runs and Detailed Runs implementation.
- Administrative roles and permissions.
- Three-question master access verification design.
- Google Drive integration and archival structure.
- Deletion and anonymisation rules.
- Backup frequency and recovery procedures.
- Data retention policies.
- Storage limits and optimisation.
- Monitoring and error reporting.

Each resolved decision should be recorded in the [[Development Log]].

## 20. Related Documentation

- [[Home]]
- [[Introduction]]
- [[Project Architecture]]
- [[Simulation Engine]]
- [[Scientific Framework]]
- [[Data Architecture]]
- [[Seeds and Classifications]]
- [[User Guide]]
- [[Development Log]]
- [[Roadmap]]
