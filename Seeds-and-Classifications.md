
# Seeds and Classifications

## 1. Overview

Seeds and classifications are two distinct components of the SEW data model.

A seed identifies the original seed value associated with a simulation record. A classification describes the category assigned to that record.

Although both are associated with the same record, they have different purposes and modification rules.

The central distinction is:

- **Seeds are immutable.**
- **Classifications are editable.**

This distinction must be maintained throughout the frontend, backend, data storage, and archival systems.

## 2. Seeds

### 2.1 Definition

A seed is the original value associated with a simulation record.

It provides a reference to the initial seed used for that record and must remain identifiable throughout the record's lifecycle.

### 2.2 Seed Immutability

Once a seed has been assigned to a record, its original value must not be changed through ordinary user operations.

The seed must remain unchanged when:

- A classification is edited.
- A record is reorganised.
- A record is moved between storage categories.
- A user changes other editable metadata.
- An account is associated with another authentication provider.
- An eligible record is transferred to the Anonymous Archive.

### 2.3 Seed Preservation

The original seed must be preserved alongside its associated record.

The system must not silently replace an existing seed with a different value.

If a future operation requires a different seed, it must be treated as a separate record or explicitly documented operation rather than an ordinary modification of the original record.

### 2.4 Seed and Reproducibility

Seed preservation supports the identification and potential reproduction of the conditions associated with a record.

However, the seed alone does not necessarily contain every piece of information required to reproduce a result.

Relevant answers, inputs, configuration information, and applicable simulation logic must also be preserved.

## 3. Classifications

### 3.1 Definition

A classification is an editable category associated with a simulation record.

It describes how a record is categorised within SEW.

Unlike the original seed, classification is not intended to be permanently fixed.

### 3.2 Classification Editing

Users should be able to modify classifications without changing the underlying simulation record.

A classification update must not modify:

- Original seed.
- Questionnaire answers.
- Simulation inputs.
- Simulation outputs.
- Original record identity.

### 3.3 Classification Independence

Classification changes must remain independent of the simulation calculation process.

Changing a classification must not trigger a new simulation, modify an existing result, or reinterpret the original seed.

### 3.4 Historical Tracking

Where historical tracking is implemented, classification changes should retain sufficient information to establish:

- Previous classification.
- Updated classification.
- Time of modification.
- Associated record.

The exact history mechanism remains subject to backend implementation.

## 4. Relationship Between Seeds and Classifications

Seeds and classifications are associated with the same record but must remain independent.

| Property | Seed | Classification |
|---|---|---|
| Purpose | Identifies the original seed value | Categorises the record |
| Editable | No | Yes |
| Changes during classification editing | No | Yes |
| Changes simulation results | No | No |
| Must be preserved | Yes | Current value and relevant history |
| Associated with a record | Yes | Yes |

The relationship can be represented as:

```text
Simulation Record
│
├── Original Seed
│   └── Immutable
│
└── Classification
    ├── Current Classification
    └── Historical Changes (if implemented)
```

## 5. Record Identity

The seed and classification must not be used as interchangeable record identifiers.

A record should have its own identifiable record reference.

This is necessary because:

- Different records may have different classifications.
- Classifications may change over time.
- A seed must remain unchanged.
- Multiple records may require independent identification and management.

The final record identifier format remains subject to Data Architecture and Backend Architecture decisions.

## 6. Relationship with the Simulation Engine

The simulation engine is responsible for the simulation process and its outputs.

Seeds and classifications have separate responsibilities within that process.

### 6.1 Simulation Inputs

The original seed and relevant simulation inputs must be preserved as part of the record.

Any future change to simulation inputs must be handled independently of classification editing.

### 6.2 Simulation Outputs

Recorded outputs must not be modified merely because a classification changes.

A classification update is a data-management operation, not a recalculation.

### 6.3 Scientific Consistency

The scientific equations and calculation procedures documented in [[Scientific Framework]] must remain independent of classification-management operations.

The classification system must not introduce undocumented changes to the scientific framework.

## 7. Relationship with Data Storage

The storage system must preserve seeds and classifications as separate record properties.

The proposed record structure is:

```text
Simulation Record
│
├── Record Identifier
├── Original Seed
├── Questionnaire Answers
├── Simulation Inputs
├── Simulation Outputs
├── Classification
├── Configuration
└── Timestamps
```

The exact database fields and relationships will be defined during implementation.

### 7.1 Storage Requirements

- The original seed must be retained.
- Classification must be independently editable.
- Classification updates must not overwrite unrelated record information.
- Record identity must remain stable.
- Relevant modification timestamps must be maintained.
- Historical classification information should be retained where supported.

## 8. Account and Archive Behaviour

Seed and classification rules must remain consistent across account and archival operations.

### 8.1 Account Linking

Associating multiple authentication providers with one account must not change the original seed or classification of existing records.

### 8.2 Account Deletion

When eligible records are anonymised and transferred to the Anonymous Archive:

- The original seed must be preserved.
- The current classification should be preserved.
- Relevant record metadata should remain associated.
- Personal account identifiers must be removed or anonymised as required.

### 8.3 Anonymous Archive

Archived records must retain their seed and classification information wherever legally and technically appropriate.

Anonymisation must not unnecessarily destroy the information required to interpret the simulation record.

## 9. Validation and Integrity Requirements

The system must enforce the following rules:

1. An existing original seed cannot be modified through ordinary record-editing operations.
2. Classification updates must not modify the original seed.
3. Classification updates must not modify simulation inputs or outputs.
4. A record must retain its identity when its classification changes.
5. Seed and classification information must remain associated with the correct record.
6. Invalid or incomplete updates must not silently overwrite valid information.
7. Archived records must preserve their original seed and eligible classification metadata.
8. Any exceptional operation affecting an original seed must be explicitly documented.

## 10. Current and Proposed Behaviour

| Feature | Status |
|---|---|
| Seed values in the demonstration prototype | Present |
| Immutable seed policy | Established project requirement |
| Editable classifications | Established project requirement |
| Persistent seed storage | Proposed |
| Persistent classification storage | Proposed |
| Classification history | Proposed |
| Server-side seed validation | Proposed |
| Server-side classification validation | Proposed |
| Archive preservation | Proposed |

The distinction between the established rules and their technical implementation must be maintained.

## 11. Unresolved Decisions

The following details require further specification:

- Final classification categories.
- Whether users can create custom classifications.
- Whether classifications can be assigned to multiple records.
- Whether classification history is permanent.
- Whether classification changes require additional metadata.
- Exact record identifier format.
- Validation rules for classification updates.
- Archive filtering based on classifications.
- Administrative permissions for classification management.

These decisions should be recorded in the [[Development Log]] when finalised.

## 12. Relationship with Other SEW Components

| Component | Relationship |
|---|---|
| [[Introduction]] | Establishes the project's purpose |
| [[Project Architecture]] | Defines the overall system structure |
| [[Simulation Engine]] | Defines the simulation process |
| [[Scientific Framework]] | Defines the scientific equations and principles |
| [[Data Architecture]] | Defines record organisation and storage |
| [[Backend Architecture]] | Defines server-side implementation |
| [[User Guide]] | Explains user interaction with the application |
| [[Development Log]] | Records decisions and changes |
| [[Roadmap]] | Tracks future development |

## 13. Related Documentation

- [[Home]]
- [[Introduction]]
- [[Project Architecture]]
- [[Simulation Engine]]
- [[Scientific Framework]]
- [[Data Architecture]]
- [[Backend Architecture]]
- [[User Guide]]
- [[Development Log]]
- [[Roadmap]]
