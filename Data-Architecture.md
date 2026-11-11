# Data Architecture

## 1. Overview

The Data Architecture defines how SEW organises, stores, retrieves, and preserves information.

Its primary objective is to maintain a clear separation between user information, simulation records, configuration data, and archived data.

The architecture is intended to support reproducibility, data integrity, privacy, and future development without requiring changes to the established simulation framework.

**Status:** Proposed architecture. The current prototype does not yet implement the complete persistent storage system.

## 2. Data Categories

SEW data is divided into the following categories:

| Category | Description |
|---|---|
| User Data | Account identity and associated personal information |
| Simulation Data | Inputs, answers, outputs, and run records |
| Seed Data | Original identifiers associated with simulation configurations |
| Classification Data | Labels and classifications assigned to simulation records |
| Configuration Data | Settings and parameters associated with the application |
| Archive Data | Preserved records retained for historical reference |

These categories must remain distinguishable throughout storage and retrieval.

## 3. Account and Data Separation

User identity and simulation records must be handled as separate data entities.

The proposed system should allow a user to access their records through an authenticated account without making personal account information part of the simulation dataset.

The architecture must support:

- Account-linked records.
- Multiple authentication providers associated with one account.
- Retrieval of records associated with the same account.
- Separation of personal information from simulation information.
- Controlled access to administrative functions.

Authentication and account management are described separately in [[Backend Architecture]].

## 4. Record Organisation

The proposed storage structure follows a hierarchical organisation.

Each user has an associated record space containing separate sections for different categories of simulation records.

Conceptually:

```text
SEW Data
│
├── Users
│   │
│   └── User Record
│       │
│       ├── Main Runs
│       │   ├── Run Records
│       │   └── Run Metadata
│       │
│       └── Detailed Runs
│           ├── Detailed Records
│           └── Associated Metadata
│
└── Anonymous Archive
    ├── Preserved Run Records
    └── Archive Metadata