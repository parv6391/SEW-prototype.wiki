
# User Guide

## 1. Overview

This guide explains how to navigate and use the current SEW prototype.

SEW (Simulation of End of the World) is a project exploring the evaluation of civilisations and potential technological signatures through a scientific and simulation-based framework.

The current application is a prototype. Its available functionality should not be confused with the proposed account system, persistent storage, or full simulation infrastructure described elsewhere in this Wiki.

This guide documents the existing prototype and identifies functionality that is planned for future development.

## 2. Accessing SEW

The prototype is accessible through its hosted browser application.

Users can open the application through a supported web browser.

No local installation is required to access the hosted version.

The project repository contains the application source code and development documentation.

- **Repository:** https://github.com/parv6391/SEW-prototype
- **Live prototype:** Use the current hosted application link provided by the project.

## 3. Understanding the Prototype

The current prototype provides a browser-based interface for interacting with SEW's demonstration functionality.

Its present scope includes:

- The application interface.
- A questionnaire containing twelve answers.
- Demonstration records and associated information.
- Seed-associated demonstration functionality.
- Classification-related functionality.
- A Save interface.

The presence of these elements does not mean that the complete simulation engine or persistent backend has been implemented.

## 4. Navigating the Application

The application should be approached through its visible interface.

Users should distinguish between the following elements:

| Element | Purpose |
|---|---|
| Main Interface | Provides access to the prototype |
| Questionnaire | Collects the twelve responses |
| Demonstration Data | Displays existing demonstration information |
| Seed | Identifies the seed associated with the demonstration |
| Classification | Represents the category associated with a record |
| Save Interface | Provides the prototype's saving interaction |

The exact arrangement of interface elements may change as development progresses.

## 5. Questionnaire

The prototype includes a twelve-answer questionnaire.

The questionnaire is part of the current demonstration interface.

### 5.1 Completing the Questionnaire

Users should provide responses through the available interface controls.

The submitted answers represent the information collected by the prototype.

### 5.2 Answer Data

Questionnaire responses are associated with the relevant demonstration functionality.

The intended future architecture is to preserve these answers as part of an identifiable simulation record.

The final persistent record structure is described in [[Data Architecture]].

### 5.3 Limitations

The questionnaire must not be interpreted as proof that a complete simulation has been generated.

The current prototype does not implement the complete planned simulation-generation and persistent-record workflow.

## 6. Seeds

A seed is associated with the demonstration functionality.

The project establishes that an original seed must remain immutable once associated with a record.

Users should distinguish between the original seed and other editable record information.

The seed must not be treated as an ordinary editable classification or metadata field.

Further details are documented in [[Seeds and Classifications]].

## 7. Classifications

Classifications are intended to describe and organise records.

Unlike original seeds, classifications are editable.

Changing a classification must not change the original seed or the underlying simulation result.

The complete persistent classification-management system remains part of the proposed architecture.

## 8. Demonstration Data

The current prototype uses demonstration data.

These records exist to support the prototype's interface and demonstration functionality.

They must not be represented as newly generated, scientifically validated simulation results.

The distinction between demonstration records and future genuine simulation records must be maintained throughout development.

## 9. Save Interface

The prototype contains a Save interface.

However, the existence of this interface does not establish that the complete persistent backend is operational.

The final saving behaviour remains under development.

Future development is intended to support persistent records associated with user accounts.

The proposed storage and account architecture is described in:

- [[Data Architecture]]
- [[Backend Architecture]]

## 10. Accounts and Authentication

The current prototype should not be treated as a fully implemented account-based platform.

Google and GitHub authentication are proposed features.

The intended design allows both authentication providers to be associated with one SEW account.

Until the authentication and backend systems are fully implemented and verified, users should not assume that account linking, persistent account storage, or account recovery is available.

## 11. Current Limitations

The following limitations apply to the current prototype:

- It is a static browser-based application.
- It does not have a complete persistent backend.
- It does not provide a fully implemented account system.
- Google and GitHub authentication are not established as operational features.
- Persistent account-based run management is not implemented.
- The complete simulation-generation system is not implemented.
- Existing runs are demonstration data.
- Google Drive archival integration is not implemented.

These limitations are part of the prototype's current development state.

## 12. Troubleshooting

### 12.1 Application Does Not Load

If the application does not load:

1. Check that the hosted application address is correct.
2. Verify that the browser has an active internet connection.
3. Refresh the page.
4. Try another supported browser if the problem persists.

### 12.2 Interface Elements Do Not Respond

If an interface element does not respond:

1. Refresh the application.
2. Repeat the interaction.
3. Check whether the issue persists.
4. Record the affected interface element and the observed behaviour.

### 12.3 Authentication Issues

Authentication functionality is still part of the proposed backend development.

A visible sign-in button should not be assumed to indicate a fully operational authentication system.

### 12.4 Data and Saving Issues

The current prototype does not provide the complete planned persistent storage system.

Do not assume that refreshing or reopening the application will preserve temporary session information.

## 13. Reporting Issues

Issues discovered while using the prototype should be documented with enough information to reproduce the observed behaviour.

Where possible, include:

- The affected page or interface element.
- The action performed.
- The expected behaviour.
- The actual behaviour.
- Relevant error messages.
- Browser information.
- Steps required to reproduce the issue.

Development-related issues and their resolutions should be recorded in the [[Development Log]].

## 14. Future Functionality

The following capabilities are planned for future development:

| Feature | Status |
|---|---|
| Persistent user accounts | Proposed |
| Google authentication | Proposed |
| GitHub authentication | Proposed |
| Account linking | Proposed |
| Persistent simulation records | Proposed |
| Main Runs and Detailed Runs | Proposed |
| Full simulation generation | Planned |
| Persistent classification management | Proposed |
| Anonymous Archive | Proposed |
| Google Drive integration | Proposed |
| Account deletion and anonymisation | Proposed |

These features should only be documented as available after implementation and verification.

## 15. Related Documentation

- [[Home]]
- [[Introduction]]
- [[Project Architecture]]
- [[Simulation Engine]]
- [[Scientific Framework]]
- [[Data Architecture]]
- [[Backend Architecture]]
- [[Seeds and Classifications]]
- [[Development Log]]
- [[Roadmap]]
