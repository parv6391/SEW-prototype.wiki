
# Data Architecture

## 1. Overview

The Data Architecture defines how SEW data is organised, associated, stored, maintained, and preserved.

It establishes the logical structure connecting user accounts, simulation records, seeds, classifications, configuration data, and archived records.

The architecture is intended to support future persistent storage without changing the existing simulation engine or its scientific behaviour.

This page describes the proposed data architecture. It does not imply that the proposed database, account system, or archive has already been implemented.

## 2. Current State

The current SEW prototype is a static browser-based application.

Its present limitations include:

- No implemented account database.
- No persistent backend storage system.
- No implemented Google Drive archive integration.
- No established persistent relationship between user accounts and simulation records.
- Existing generated runs are demonstration data.
- New simulation generation and persistent run management are not yet implemented.

The proposed architecture must be developed separately from the current simulation functionality.

## 3. Architectural Principles

The data architecture follows these principles:

### 3.1 Separation of Data

Different categories of data must remain logically distinguishable.

User information, simulation records, seed information, classifications, configuration data, and archived records must not be treated as interchangeable.

### 3.2 Data Integrity

- Existing records must not be silently overwritten.
- Changes must remain traceable.
- Incomplete records must be distinguishable from complete records.
- Corrupted records must not be treated as valid simulation results.
- Historical information should be preserved where required.

### 3.3 Reproducibility

A simulation record should retain sufficient associated information to identify the conditions under which it was produced.

This includes its original seed, relevant answers, configuration, and recorded outputs.

### 3.4 Privacy

Personal account information must remain separate from simulation data wherever practical.

The architecture must support the removal or anonymisation of personal information without unnecessarily destroying eligible simulation records.

### 3.5 Compatibility

Changes to data storage must not independently modify:

- Simulation inputs.
- Scientific equations.
- Calculation procedures.
- Simulation outputs.
- Existing browser behaviour.

The scientific and simulation architecture is documented separately in [[Scientific Framework]] and [[Simulation Engine]].

## 4. Data Categories

SEW data is divided into the following logical categories.

| Category | Description |
|---|---|
| User Data | Account identity and associated user information |
| Authentication Data | Information associated with supported sign-in providers |
| Simulation Data | Recorded answers, inputs, outputs, and run metadata |
| Seed Data | Original seed values associated with simulation records |
| Classification Data | Categories assigned to simulation records |
| Configuration Data | Relevant settings and configuration information |
| Archive Data | Preserved records and associated archive metadata |

These categories describe logical responsibilities. They do not prescribe a final database schema or storage technology.

## 5. User Accounts and Authentication

### 5.1 Account Structure

Each user should have one primary SEW account.

The proposed authentication system supports:

- Google sign-in.
- GitHub sign-in.
- Association of both authentication providers with one SEW account.

A user who signs in through both providers should not automatically receive two independent sets of simulation records.

Where both providers belong to the same verified account, their associated data should be accessible through the same account.

### 5.2 Account Association

Authentication identity and SEW account identity must remain separate.

The authentication provider establishes the user's identity, while the SEW account acts as the logical owner of the associated records.

Account association and any merging of existing records must be traceable.

Where records from multiple authentication identities are associated with one account, timestamps should be retained to support chronological ordering and reconciliation.

### 5.3 User Data Separation

Personal information should be stored separately from simulation records wherever practical.

This separation is necessary to support account management, privacy controls, and future anonymisation.

## 6. Simulation Records

A simulation record represents an individual recorded run or demonstration entry.

It should be possible to associate a record with its owner, original seed, answers, configuration, outputs, classification, and relevant timestamps.

### 6.1 Record Components

| Component | Purpose |
|---|---|
| Record Identifier | Identifies the individual record |
| Account Association | Identifies the associated account, where applicable |
| Original Seed | Preserves the seed used for the record |
| Answers | Preserves the submitted questionnaire responses |
| Inputs | Records the relevant simulation inputs |
| Outputs | Preserves the recorded simulation results |
| Classification | Stores the assigned classification |
| Configuration | Identifies relevant configuration information |
| Creation Timestamp | Records when the entry was created |
| Modification Timestamp | Records subsequent changes where applicable |

The exact field names, data types, and database relationships remain subject to implementation design.

### 6.2 Questionnaire Data

The current prototype uses a twelve-answer questionnaire.

The architecture should preserve the answers as part of the associated record rather than treating them as temporary interface information.

The stored representation must remain consistent with the questionnaire and the simulation engine.

Changes to the questionnaire must not silently reinterpret previously recorded answers.

### 6.3 Main Runs and Detailed Runs

The proposed account structure distinguishes between two levels of simulation records.

**Main Runs**

Main Runs provide the primary organisation of a user's recorded simulation activity.

They should allow a user to identify and access individual run records without having to navigate through all associated details.

**Detailed Runs**

Detailed Runs contain the more extensive information associated with a particular run.

They may include the relevant answers, inputs, outputs, configuration information, and associated metadata.

The relationship between a Main Run and its Detailed Run records must remain identifiable.

The two levels are organisational distinctions, not separate simulation engines.

## 7. Seeds and Classifications

Seeds and classifications have different responsibilities and must be handled independently.

### 7.1 Seeds

The original seed associated with a simulation record is immutable.

Its recorded value must not change when a user edits other information associated with the record.

This preserves the identity and reproducibility of the original run.

### 7.2 Classifications

Classifications are editable.

A user may change the classification associated with a record without changing its original seed or rewriting the underlying simulation result.

Classification changes should be traceable where historical tracking is supported.

The detailed rules governing seeds and classifications are documented in [[Seeds and Classifications]].

## 8. Logical Storage Hierarchy

The proposed logical organisation is:

```text
SEW Data
│
├── Users
│   │
│   └── User Record
│       │
│       ├── Account Information
│       │
│       ├── Authentication Associations
│       │
│       ├── Main Runs
│       │   │
│       │   └── Run Records
│       │       ├── Run Metadata
│       │       ├── Original Seed
│       │       ├── Answers
│       │       ├── Inputs
│       │       ├── Outputs
│       │       ├── Classification
│       │       └── Configuration
│       │
│       └── Detailed Runs
│           │
│           └── Detailed Records
│               ├── Associated Run
│               ├── Detailed Data
│               └── Associated Metadata
│
└── Anonymous Archive
    │
    └── Preserved Records
        ├── Anonymised Run Data
        ├── Archive Metadata
        └── Filtering Information
```

This represents a logical hierarchy, not a requirement to reproduce the exact structure as physical folders or database tables.

The final storage implementation may use relational tables, document structures, or another suitable arrangement, provided that the relationships and integrity requirements are maintained.

## 9. Record Lifecycle

The proposed data lifecycle consists of the following stages:

1. **Creation:** A record is created from the information associated with a run.
2. **Association:** The record is associated with the relevant SEW account, where applicable.
3. **Organisation:** The record is placed within the Main Runs and Detailed Runs structure.
4. **Modification:** Editable information, such as classification, may be updated.
5. **Preservation:** Relevant records and metadata are retained according to the storage and archival rules.
6. **Anonymisation:** Eligible records may be separated from personal account information when an account is deleted.
7. **Archival:** Eligible anonymised records may be transferred to the Anonymous Archive.

This lifecycle describes the intended architecture. Its stages are not all implemented in the current prototype.

## 10. Saving and Data Persistence

Persistent storage is a proposed feature.

The existing prototype includes a Save interface, but this must not be confused with a fully implemented account-based persistence system.

The final saving behaviour remains subject to further specification.

The architecture should eventually distinguish between:

- Temporary session information.
- Incomplete records.
- Explicitly saved records.
- Automatically preserved records, if that behaviour is adopted.
- Completed and validated records.

A partially completed record must not be represented as a complete simulation result.

The storage system must also distinguish demonstration data from genuine simulation records.

## 11. Account Deletion and Anonymisation

Account deletion must account for both personal information and associated simulation data.

The proposed approach is to separate these two categories.

### 11.1 Personal Information

Personal account information should be removed or anonymised according to the applicable deletion requirements.

Authentication associations and identifying account information must not remain unnecessarily attached to archived records.

### 11.2 Simulation Records

Eligible simulation records may be retained after personal information has been removed.

Such records must no longer expose the identity of the deleted account holder.

### 11.3 Anonymous Archive Transfer

The proposed destination for eligible records is the Anonymous Archive.

The transfer must preserve the relevant simulation information while removing personal associations.

Records that cannot be safely anonymised or legally retained must not be transferred merely to preserve archive volume.

The precise retention and deletion rules require further specification before implementation.

## 12. Anonymous Archive

The Anonymous Archive is intended to preserve eligible simulation records independently of active user accounts.

Its proposed purposes include:

- Long-term preservation of eligible records.
- Filtering and organisation of archived data.
- Aggregate analysis.
- Storage optimisation and compression.
- Separation of archived simulation information from personal account information.

Archive records should retain the metadata necessary to understand their origin and recorded conditions without exposing the former account holder.

The archive must not be treated as a general public database of user information.

Access permissions, publication rules, and the extent of aggregate analysis remain to be defined.

## 13. Data Integrity and Change Tracking

The data system must support reliable record management.

The following requirements apply:

- Records must have identifiable associations.
- Original seeds must remain unchanged.
- Classification changes must not alter simulation results.
- Relevant timestamps must be preserved.
- Incomplete and corrupted records must be distinguishable.
- Data migrations must not silently discard existing information.
- Changes to stored information should be traceable.
- Backups and recovery procedures must be considered before persistent storage is deployed.

No storage operation should silently replace an existing valid record with incomplete or corrupted data.

## 14. Relationship with Other SEW Components

The Data Architecture is connected to the other parts of SEW.

| Component | Relationship |
|---|---|
| [[Introduction]] | Establishes the project's purpose and scope |
| [[Project Architecture]] | Defines the overall organisation of SEW |
| [[Simulation Engine]] | Defines the simulation process and the information it produces |
| [[Scientific Framework]] | Defines the scientific principles and equations that the data must preserve |
| [[Seeds and Classifications]] | Defines the treatment of original seeds and editable classifications |
| [[Backend Architecture]] | Defines the proposed backend services and implementation direction |
| [[User Guide]] | Explains how users interact with the application |
| [[Development Log]] | Records architectural decisions and changes |
| [[Roadmap]] | Tracks planned development and unresolved work |

The Data Architecture defines the organisation and relationships of information.

The Backend Architecture defines how those requirements may be implemented.

The Simulation Engine defines how simulation information is generated and processed.

These responsibilities must remain separate.

## 15. Implementation Constraints

Future implementation must respect the following constraints:

1. Introducing persistent storage must not change the existing simulation equations.
2. Account authentication must not determine or modify simulation results.
3. Data storage must not silently modify simulation inputs or outputs.
4. Seed immutability must be enforced independently of classification editing.
5. Demonstration records must remain distinguishable from genuine simulation records.
6. Account deletion must account for personal information and eligible simulation data separately.
7. The proposed archive must not expose personal information.
8. Data migration and recovery must preserve record integrity.

Any implementation that affects the simulation engine must be evaluated separately and documented before adoption.

## 16. Unresolved Decisions

The following decisions require further specification:

- Final database and storage technology.
- Exact record schema and field types.
- Final relationship between Main Runs and Detailed Runs.
- Whether saving will be explicit, automatic, or a combination of both.
- Rules for incomplete and abandoned records.
- Record versioning and historical change retention.
- Account association and authentication-linking procedures.
- Exact anonymisation requirements.
- Archive access permissions.
- Archive retention and deletion policies.
- Backup, recovery, and migration procedures.
- Storage limits and compression strategy.

These decisions must be recorded in the [[Development Log]] as they are resolved.

## 17. Implementation Status

| Feature | Status |
|---|---|
| Static browser prototype | Implemented |
| Twelve-answer questionnaire | Present in prototype |
| Demonstration records | Present |
| Persistent account-based storage | Not implemented |
| Google and GitHub account association | Proposed |
| Main Runs and Detailed Runs hierarchy | Proposed |
| Persistent simulation records | Proposed |
| Editable stored classifications | Proposed |
| Anonymous Archive | Proposed |
| Account deletion and anonymisation workflow | Proposed |
| Automated backup and recovery | Not implemented |

## 18. Related Documentation

- [[Home]]
- [[Introduction]]
- [[Project Architecture]]
- [[Simulation Engine]]
- [[Scientific Framework]]
- [[Backend Architecture]]
- [[Seeds and Classifications]]
- [[User Guide]]
- [[Development Log]]
- [[Roadmap]]
