# Surf Life Saving Incident Management Application

A digital incident reporting and management application to streamline communication, emergency response and data collection between civilians and surf lifesaving patrollers during beach incidents.

A low-code incident reporting and management application designed to streamline communication between beachgoers and surf lifesaving patrollers during beach rescues and emergencies.

Built using Microsoft Power Apps and Dataverse, the application provides separate civilian and patroller interfaces for reporting incidents, monitoring active emergencies and recording response actions.

## Features

### Civilian Portal
- Account registration, login and guest access.
- Incident reporting for drowning, rip currents and injuries.
- Incident descriptions, location input and GPS coordinate capture.
- Severity selection interface with low, medium and high options.
- Report submission confirmation and personal report history.

### Patroller Portal
- Dedicated login screen and dashboard.
- Overview of active and unresolved incidents.
- Detailed incident records and response controls.
- Incident acknowledgement, dispatch and resolution.
- Timestamped response action records.
- In-app notifications and an incident map interface.
- Patroller profile and logout functionality.

## System Design

The project included user interface design and interaction flows in Figma, alongside UML activity and sequence diagrams to model system behaviour, user interactions and incident response workflows. These design artifacts are not included in the current solution export.

The canvas application contains 13 screens and uses Power Fx to handle navigation, form validation, data retrieval, record creation and incident status updates.

## Incident Management Workflow

1. A civilian submits an incident report with a description and location.
2. The application creates an incident record and an in-app notification.
3. A patroller opens the incident from the active incident dashboard.
4. The patroller can acknowledge, dispatch or resolve the incident.
5. The application updates the incident status and creates a timestamped response action record.
6. Resolved incidents are excluded from the active incident dashboard.

## Data Architecture

Microsoft Dataverse provides structured storage for the application.

| Table | Purpose |
| --- | --- |
| `SLS_Users` | Application user accounts and role information |
| `SLS_Incidents` | Incident records, descriptions, locations and status |
| `SLS_Dispatchs` | Response actions and timestamps |
| `SLS_Notifications` | Incident notification records |
| `SLS_Attachments` | Schema for incident attachments |

## Technology Stack

- **Microsoft Power Apps** — low-code canvas application development
- **Power Fx** — application logic and data operations
- **Microsoft Dataverse** — structured data storage
- **Power Apps Spatial Services** — map interface
- **Figma** — UI/UX design and interaction flows
- **UML** — activity and sequence modelling

## Installation and Setup

1. Download the Power Apps solution ZIP from this repository without extracting it.
2. Sign in to [Microsoft Power Apps](https://make.powerapps.com/).
3. Select a Power Platform environment with Dataverse available.
4. Navigate to **Solutions** and select **Import solution**.
5. Upload the solution ZIP and complete the import process, resolving any required connections or dependencies.
6. Open the Surf Life Saver canvas application and configure the required data access and test accounts.
7. Save, publish and test the application in your environment.

## Current Scope and Limitations

This project is an academic prototype, not a production emergency response system.

- Severity selection is present in the reporting interface but is not persisted by the current submission formula.
- GPS coordinates can be captured as location text; the map requires populated latitude and longitude fields, which the report submission formula does not currently populate.
- An attachment table is defined, but photographic upload functionality is not implemented in the exported screens.
- Separate civilian and patroller interfaces do not constitute enforced role-based security. Production deployment would require secure authentication and Dataverse security roles. The prototype stores passwords directly in a field named `PasswordHash` rather than hashing them.
- The solution has been inspected statically; successful import and runtime operation depend on the target Power Platform environment.

## Project Objective

Demonstrate how low-code development, structured data management, user-centred design and systems modelling can be combined to digitise incident reporting and coordinate surf lifesaving response workflows.
