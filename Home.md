# Library Management System - Technical Documentation

This wiki is the primary technical documentation for this Library Management System project. It is designed to scale into a comprehensive, publication-ready reference (when exported to PDF). The goal is to explain what the system does, how it works, and how to build, operate, and extend it.

## Start Here

- If you are new: read the overview, system context, and architecture sections first.
- If you are implementing features: go to backend, frontend, and API sections.
- If you are validating behavior: go to testing and QA sections.
- If you are managing scope: go to project management and roles.

## Current Project State (Snapshot)

This snapshot is anchored to internal project state notes (2026-05-19):

- Auth and login flow are implemented.
- UI templates and admin scaffolding are implemented.
- Circulation endpoints and UI stubs are still pending.

## Existing Wiki Pages

- [Our-system.md](Our-system.md)
- [Admin-Panels.md](Admin-Panels.md)
- [LMS-UI-Information.md](LMS-UI-Information.md)
- [Library-Site-Map.md](Library-Site-Map.md)
- [Library-Website-References.md](Library-Website-References.md)

## Documentation Map (Numbered Chapters)

All wiki pages are stored at the root and numbered by chapter for GitHub Wiki compatibility.

- Chapter 1: Overview
  - [1.0 Overview](1.0-overview.md)
  - [1.1 Mission](1.1-mission.md)
  - [1.2 Scope](1.2-scope.md)
  - [1.3 Glossary](1.3-glossary.md)
  - [1.4 System Context](1.4-system-context.md)
- Chapter 2: Requirements
  - [2.0 Requirements](2.0-requirements.md)
  - [2.1 User Stories](2.1-user-stories.md)
  - [2.2 Acceptance Criteria](2.2-acceptance-criteria.md)
  - [2.3 Functional Requirements](2.3-functional-requirements.md)
  - [2.4 Non-Functional Requirements](2.4-non-functional-requirements.md)
- Chapter 3: Architecture
  - [3.0 Architecture](3.0-architecture.md)
  - [3.1 Component Diagram](3.1-component-diagram.md)
  - [3.2 Data Flow](3.2-data-flow.md)
  - [3.3 Deployment Topology](3.3-deployment-topology.md)
  - [3.4 Design Decisions](3.4-design-decisions.md)
- Chapter 4: Data and Storage
  - [4.0 Data and Storage](4.0-data-and-storage.md)
  - [4.1 Schema](4.1-schema.md)
  - [4.2 Migrations](4.2-migrations.md)
  - [4.3 Seed Data](4.3-seed-data.md)
  - [4.4 Data Retention](4.4-data-retention.md)
- Chapter 5: Backend
  - [5.0 Backend](5.0-backend.md)
  - [5.1 Router Structure](5.1-router-structure.md)
  - [5.2 Auth](5.2-auth.md)
  - [5.3 Domain Services](5.3-domain-services.md)
  - [5.4 Error Handling](5.4-error-handling.md)
  - [5.5 Logging](5.5-logging.md)
- Chapter 6: Frontend
  - [6.0 Frontend](6.0-frontend.md)
  - [6.1 Templ Structure](6.1-templ-structure.md)
  - [6.2 HTMX Patterns](6.2-htmx-patterns.md)
  - [6.3 Component Library](6.3-component-library.md)
  - [6.4 Styling Tokens](6.4-styling-tokens.md)
- Chapter 7: API
  - [7.0 API](7.0-api.md)
  - [7.1 Endpoint Catalog](7.1-endpoint-catalog.md)
  - [7.2 Payloads](7.2-payloads.md)
  - [7.3 Status Codes](7.3-status-codes.md)
  - [7.4 Error Shapes](7.4-error-shapes.md)
- Chapter 8: UX and UI
  - [8.0 UX and UI](8.0-ux-ui.md)
  - [8.1 Design System](8.1-design-system.md)
  - [8.2 Layout Rules](8.2-layout-rules.md)
  - [8.3 Navigation Map](8.3-navigation-map.md)
  - [8.4 Accessibility](8.4-accessibility.md)
- Chapter 9: Security and Privacy
  - [9.0 Security and Privacy](9.0-security-privacy.md)
  - [9.1 Auth Model](9.1-auth-model.md)
  - [9.2 Role Policy](9.2-role-policy.md)
  - [9.3 Threat Model](9.3-threat-model.md)
  - [9.4 Audit Logging](9.4-audit-logging.md)
- Chapter 10: Operations
  - [10.0 Operations](10.0-operations.md)
  - [10.1 Local Setup](10.1-local-setup.md)
  - [10.2 Config](10.2-config.md)
  - [10.3 Backups](10.3-backups.md)
  - [10.4 Environment Variables](10.4-environment-variables.md)
  - [10.5 Troubleshooting](10.5-troubleshooting.md)
- Chapter 11: Testing and QA
  - [11.0 Testing and QA](11.0-testing-qa.md)
  - [11.1 Test Strategy](11.1-test-strategy.md)
  - [11.2 Manual Test Plans](11.2-manual-test-plans.md)
  - [11.3 Regression Checklist](11.3-regression-checklist.md)
- Chapter 12: Project Management
  - [12.0 Project Management](12.0-project-management.md)
  - [12.1 Roles](12.1-roles.md)
  - [12.2 Sprint Cadence](12.2-sprint-cadence.md)
  - [12.3 Decision Log](12.3-decision-log.md)
  - [12.4 Release Notes](12.4-release-notes.md)
- Chapter 13: Appendices
  - [13.0 Appendices](13.0-appendices.md)
  - [13.1 Research Notes](13.1-research-notes.md)
  - [13.2 References](13.2-references.md)
  - [13.3 Glossary Expansion](13.3-glossary-expansion.md)

## Documentation Standards

- Use short, direct sections. Prefer bullets for lists and short paragraphs for explanations.
- Every page should include: purpose, scope, owners, dependencies, and references.
- Diagrams should be Mermaid.js and referenced from the page.
- Keep examples realistic and runnable. Note any assumptions or placeholders.

## How We Will Build This Out

1. Fill in the numbered chapter pages using the sidebar as the navigation map.
2. Move existing research and UI notes into the appropriate numbered chapters.
3. Document API contracts and data model as stubs, then iterate as features land.
4. Expand testing, ops, and security sections before final delivery.
