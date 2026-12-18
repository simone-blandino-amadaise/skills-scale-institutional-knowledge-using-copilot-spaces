# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and delivery facilitators help teams follow agreed delivery practices, run effective ceremonies, and remove impediments that slow work.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Remove or escalate team-level blockers and process impediments
- Encourage predictable workflow, focus, and continuous improvement
- Help the team identify and manage delivery risks and dependencies

### Goals
- Improve delivery flow and team predictability
- Reduce avoidable blockers and recurring process waste
- Create a safe environment for feedback and collaboration

### Typical Communication
- Daily standups and delivery-team planning sessions
- Impediment and dependency updates
- Retrospective facilitation and improvement follow-up

### Interactions with Other Roles
- Partners with Project Managers on risks, dependencies, and delivery plans.
- Works with Developers and QA to improve workflow and resolve team-level blockers.
- Coordinates with Product Managers so prioritization and acceptance criteria are clear before work begins.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure deployments, rollback plans, communications, and approvals are handled consistently.

### Responsibilities
- Coordinate release plans, windows, approvals, and release communications
- Confirm that acceptance criteria, tests, security checks, and rollback plans are complete
- Track deployment status and communicate release outcomes
- Maintain and improve the release process and release evidence

### Goals
- Deliver releases safely and predictably
- Reduce deployment surprises and recovery time
- Ensure stakeholders receive timely release information

### Typical Communication
- Release readiness reviews
- Deployment plans and go/no-go updates
- Post-deployment verification and release announcements

### Interactions with Other Roles
- Works with Developers and QA to confirm implementation and test readiness.
- Partners with Project Managers to align the release with plans and dependencies.
- Coordinates with Operations/SRE engineers on deployment, monitoring, rollback, and incident readiness.
- Communicates security requirements and findings with Security Leads.

---

## Site Reliability / Operations Engineers

### Role Summary
Site Reliability and Operations Engineers help ensure services are observable, reliable, operable, and prepared for incidents.

### Responsibilities
- Define monitoring, alerting, capacity, backup, and operational readiness requirements
- Support deployment, rollback, incident response, and service recovery
- Partner with delivery teams to improve reliability and observability
- Review operational risks and track follow-up actions

### Goals
- Maintain reliable, observable production services
- Reduce incident frequency and recovery time
- Make operational needs visible during planning and delivery

### Typical Communication
- Operational readiness reviews
- Monitoring and incident-response plans
- Incident updates and post-incident reviews

### Interactions with Other Roles
- Partners with Developers on instrumentation, failure modes, and maintainability.
- Coordinates with Release Managers on deployment and rollback procedures.
- Works with Security Leads on incident controls and security events.
- Provides Project Managers with operational risks and delivery dependencies.

---

## Security Leads

### Role Summary
Security Leads provide guidance and accountability for identifying, prioritizing, and mitigating security risks across project delivery.

### Responsibilities
- Define applicable security requirements and review points
- Identify and prioritize project security risks
- Guide remediation of vulnerabilities and implementation of security controls
- Verify security checks and approve or escalate release exceptions

### Goals
- Reduce security risk in delivered solutions
- Make security responsibilities clear throughout delivery
- Enable timely, risk-informed decisions

### Typical Communication
- Security reviews and risk assessments
- Vulnerability remediation updates
- Release security and exception decisions

### Interactions with Other Roles
- Guides Developers on secure implementation and remediation.
- Works with QA to incorporate security validation into testing.
- Provides risk information to Project Managers and Executive Sponsors.
- Coordinates with Release Managers and Operations/SRE on security checks and incident response.

---

## UX / Design Leads

### Role Summary
UX and Design Leads ensure proposed solutions are usable, accessible, consistent, and aligned with customer needs.

### Responsibilities
- Lead or review discovery, interaction design, accessibility, and usability work
- Translate customer and stakeholder needs into design requirements
- Validate designs and prototypes with users and delivery teams
- Define design acceptance criteria and support implementation reviews

### Goals
- Improve customer value and usability
- Reduce rework caused by unclear or untested experiences
- Keep designs consistent across the product

### Typical Communication
- Discovery workshops and design reviews
- Usability findings and design specifications
- Acceptance reviews for user-facing work

### Interactions with Other Roles
- Partners with Product Managers to align customer outcomes and prioritization.
- Works with Developers to ensure designs are feasible and implemented accurately.
- Supports QA in validating usability, accessibility, and acceptance criteria.
- Shares customer insights with Project Managers and Stakeholders.

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes are measured and ensure teams collect, analyze, and report reliable data.

### Responsibilities
- Define success metrics and supporting instrumentation requirements
- Review data quality, definitions, and reporting approaches
- Analyze outcomes and communicate findings and limitations
- Identify measurement risks and follow-up experiments

### Goals
- Make project outcomes measurable and comparable
- Improve the quality of data-informed decisions
- Close the feedback loop from delivery to results

### Typical Communication
- Metrics and instrumentation reviews
- Dashboard and reporting updates
- Outcome and experiment analysis

### Interactions with Other Roles
- Partners with Product Managers to define success measures and interpret outcomes.
- Works with Developers to instrument features and verify data accuracy.
- Provides evidence and findings to Project Managers and Executive Sponsors.
- Supports QA in validating event, reporting, and acceptance-criteria behavior.

---

## Executive Sponsors / Stakeholders

### Role Summary
Executive Sponsors and Stakeholders provide strategic direction, confirm priorities, approve high-impact decisions, and remove organization-level barriers.

### Responsibilities
- Define or endorse project objectives and strategic constraints
- Resolve high-impact trade-offs and resource decisions
- Review milestone and business outcomes
- Support escalation and unblock cross-organizational dependencies

### Goals
- Keep projects aligned to strategic outcomes
- Ensure effective sponsorship and timely decisions
- Increase organizational support and adoption

### Typical Communication
- Milestone updates and sponsor reviews
- Decision briefings and escalation meetings
- Business outcome and adoption updates

### Interactions with Other Roles
- Receive status and escalation support from Project Managers.
- Align priorities and trade-offs with Product Managers.
- Approve major scope, resource, or risk decisions based on input from delivery, security, and operations leaders.
- Provide business context to UX/Design and Data/Analytics Leads.

---

## Responsibility and Interaction Overview

| Activity | Primary owner | Key collaborators |
|---|---|---|
| Product direction and prioritization | Product Manager | Executive Sponsor, UX/Design, Data/Analytics |
| Delivery coordination and risk management | Project Manager | Scrum Master, Release Manager, dependent teams |
| Team workflow and impediment removal | Scrum Master / Delivery Facilitator | Developers, QA, Project Manager |
| Implementation and technical delivery | Developers | Product Manager, QA, UX/Design, Security |
| Quality validation | QA / Testing | Developers, UX/Design, Security, Release Manager |
| Release readiness and communication | Release Manager | Developers, QA, Project Manager, Operations/SRE |
| Production operations and incident response | Operations / SRE | Developers, Release Manager, Security Lead |
| Security risk and remediation | Security Lead | Developers, QA, Project Manager |
| User experience and accessibility | UX / Design Lead | Product Manager, Developers, QA |
| Outcome measurement and analysis | Data / Analytics Lead | Product Manager, Developers, Executive Sponsor |
| Strategic decisions and escalation | Executive Sponsor / Stakeholder | Project Manager, Product Manager |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

