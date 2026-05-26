# Library Management System - Technical Documentation

This wiki is the primary technical documentation for the Library Management System. It is the source for the PDF cover and the day-to-day reference for the team. The goal is to explain what the system does, how it works, and how to build, operate, and extend it.

## Audience

- Contributors (students) building and maintaining the project.
- Instructor and reviewers evaluating the system and documentation.
- Future students who may reference this project for demos or learning.

## How to use this documentation

- New to the project: start with Chapter 1 (Overview) and Chapter 3 (Architecture).
- Implementing features: use Chapters 4 to 7 (Data, Backend, Frontend, API).
- Reviewing quality and delivery: use Chapters 10 to 12 (Operations, Testing, Project Management).


## Documentation Map (Numbered Chapters)

All wiki pages are stored at the root and numbered by chapter for GitHub Wiki compatibility.

- Chapter 1: Overview
  - [1.0 Overview](1.0-overview)
  - [1.1 Mission](1.1-mission)
  - [1.2 Scope](1.2-scope)
  - [1.3 Glossary](1.3-glossary)
  - [1.4 System Context](1.4-system-context)
- Chapter 2: Requirements
  - [2.0 Requirements](2.0-requirements)
  - [2.1 User Stories](2.1-user-stories)
  - [2.2 Acceptance Criteria](2.2-acceptance-criteria)
  - [2.3 Functional Requirements](2.3-functional-requirements)
  - [2.4 Non-Functional Requirements](2.4-non-functional-requirements)
- Chapter 3: Architecture
  - [3.0 Architecture](3.0-architecture)
  - [3.1 Component Diagram](3.1-component-diagram)
  - [3.2 Data Flow](3.2-data-flow)
  - [3.3 Deployment Topology](3.3-deployment-topology)
- Chapter 4: Data and Storage
  - [4.0 Data and Storage](4.0-data-and-storage)
  - [4.1 Schema](4.1-schema)
  - [4.2 Migrations](4.2-migrations)
  - [4.3 Seed Data](4.3-seed-data)
  - [4.4 Data Retention](4.4-data-retention)
- Chapter 5: Backend
  - [5.0 Backend](5.0-backend)
  - [5.1 Router Structure](5.1-router-structure)
  - [5.2 Auth](5.2-auth)
  - [5.3 Domain Services](5.3-domain-services)
  - [5.4 Error Handling](5.4-error-handling)
  - [5.5 Logging](5.5-logging)
- Chapter 6: Frontend
  - [6.0 Frontend](6.0-frontend)
  - [6.1 Templ Structure](6.1-templ-structure)
  - [6.2 HTMX Patterns](6.2-htmx-patterns)
  - [6.3 Component Library](6.3-component-library)
  - [6.4 Styling Tokens](6.4-styling-tokens)
- Chapter 7: API
  - [7.0 API](7.0-api)
  - [7.1 Endpoint Catalog](7.1-endpoint-catalog)
  - [7.2 Payloads](7.2-payloads)
  - [7.3 Status Codes](7.3-status-codes)
  - [7.4 Error Shapes](7.4-error-shapes)
- Chapter 8: UX and UI
  - [8.0 UX and UI](8.0-ux-ui)
  - [8.1 Design System](8.1-design-system)
  - [8.2 Layout Rules](8.2-layout-rules)
  - [8.3 Navigation Map](8.3-navigation-map)
  - [8.4 Accessibility](8.4-accessibility)
- Chapter 9: Security and Privacy
  - [9.0 Security and Privacy](9.0-security-privacy)
  - [9.1 Auth Model](9.1-auth-model)
  - [9.2 Role Policy](9.2-role-policy)
  - [9.3 Threat Model](9.3-threat-model)
  - [9.4 Audit Logging](9.4-audit-logging)
- Chapter 10: Operations
  - [10.0 Operations](10.0-operations)
  - [10.1 Local Setup](10.1-local-setup)
  - [10.2 Config](10.2-config)
  - [10.3 Backups](10.3-backups)
  - [10.4 Environment Variables](10.4-environment-variables)
  - [10.5 Troubleshooting](10.5-troubleshooting)
- Chapter 11: Testing and QA
  - [11.0 Testing and QA](11.0-testing-qa)
  - [11.1 Test Strategy](11.1-test-strategy)
  - [11.2 Manual Test Plans](11.2-manual-test-plans)
  - [11.3 Regression Checklist](11.3-regression-checklist)
- Chapter 12: Project Management
  - [12.0 Project Management](12.0-project-management)
  - [12.1 Roles](12.1-roles)
  - [12.2 Sprint Cadence](12.2-sprint-cadence)
  - [12.3 Agile Workflow](12.3-agile-workflow)
- Chapter 13: Appendices
  - [13.0 Appendices](13.0-appendices)
  - [13.1 Research Notes](13.1-research-notes)
  - [13.2 References](13.2-references)
  - [13.3 Glossary Expansion](13.3-glossary-expansion)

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
