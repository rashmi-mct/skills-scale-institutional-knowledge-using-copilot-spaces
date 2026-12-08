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

## Release Manager

### Role Summary
Release Managers coordinate release readiness, schedules, communications, and rollback decisions so that changes reach production predictably and safely.

### Responsibilities
- Maintain the release calendar and release plan
- Confirm that acceptance criteria, CI checks, security reviews, and smoke tests are complete
- Coordinate deployment windows and stakeholder announcements
- Lead rollback decisions and coordinate post-release verification

### Goals
- Reduce release risk and deployment disruption
- Make release status and go/no-go decisions visible
- Improve repeatability and recovery from failed releases

### Typical Communication
- Release readiness reviews with Project Managers and QA/Testing
- Deployment coordination with Developers and Support/Operations
- Release notes and launch updates for stakeholders

### Interactions with Existing Roles
- Works with Project Managers to align timelines, risks, and dependencies.
- Works with Developers to confirm merge and deployment readiness.
- Works with QA/Testing to verify acceptance and smoke-test results.
- Coordinates with stakeholders and Support/Operations on announcements and support readiness.

---

## Security Lead

### Role Summary
Security Leads define and coordinate security requirements, reviews, and escalations across the project lifecycle.

### Responsibilities
- Define security requirements and review scope
- Coordinate threat modeling, vulnerability assessments, and compliance checks
- Track and escalate material security risks
- Advise teams on secure implementation and incident response

### Goals
- Reduce security risk introduced by changes
- Ensure security expectations are clear before delivery
- Improve timely escalation of security concerns

### Typical Communication
- Security reviews during design and planning
- Risk updates with Project and Product Managers
- Incident and remediation coordination with Developers and on-call teams

### Interactions with Existing Roles
- Works with Developers and QA/Testing to embed security controls and validation.
- Works with Project Managers to plan security work and track exceptions or risks.
- Works with Product Managers to assess trade-offs and business impact.
- Escalates material risks to stakeholders and follows the security incident runbook.

---

## Business Analyst

### Role Summary
Business Analysts clarify business needs, refine requirements, and maintain traceability from project objectives to deliverable acceptance criteria.

### Responsibilities
- Gather and analyze stakeholder needs and process constraints
- Translate business outcomes into clear, testable requirements
- Maintain requirement and backlog traceability
- Facilitate clarification and resolve requirement ambiguities

### Goals
- Reduce rework caused by unclear requirements
- Ensure delivered work supports measurable business outcomes
- Keep scope and acceptance criteria aligned with stakeholder needs

### Typical Communication
- Discovery and refinement sessions with stakeholders and Product Managers
- Backlog clarification with Developers and QA/Testing
- Scope, dependency, and decision updates with Project Managers

### Interactions with Existing Roles
- Works with Product Managers to refine problem statements and outcome measures.
- Works with Project Managers to document scope, constraints, dependencies, and changes.
- Provides Developers and QA/Testing with clear requirements and acceptance context.
- Uses stakeholder feedback to resolve trade-offs and confirm priorities.

---

## UX/Design Lead

### Role Summary
UX/Design Leads lead user research, interaction design, and usability validation so solutions are useful, accessible, and consistent.

### Responsibilities
- Plan and conduct user research and usability evaluation
- Create or approve interaction flows, prototypes, and design standards
- Define experience acceptance criteria and accessibility expectations
- Validate implemented experiences against approved designs

### Goals
- Improve usability and customer outcomes
- Reduce late-stage design rework
- Maintain a consistent and accessible experience

### Typical Communication
- Design and research reviews with Product Managers and stakeholders
- Implementation collaboration with Developers
- Usability and acceptance validation with QA/Testing

### Interactions with Existing Roles
- Works with Product Managers to turn customer needs into usable solutions and validate outcomes.
- Works with Developers to clarify feasible implementation and resolve design questions.
- Works with QA/Testing to define experience and accessibility acceptance criteria.
- Uses stakeholder and user feedback to inform trade-offs and prioritization.

---

## Support/Operations Lead

### Role Summary
Support/Operations Leads represent operational readiness, monitoring, runbook ownership, and post-launch support throughout delivery.

### Responsibilities
- Define support and operational readiness requirements
- Maintain runbooks, escalation routes, and monitoring expectations
- Prepare support teams for new features and known issues
- Coordinate incident triage and handoffs after launch

### Goals
- Improve operational readiness and customer support
- Reduce mean time to detect and resolve incidents
- Ensure ownership is clear after deployment

### Typical Communication
- Operational readiness reviews with Release Managers and Project Managers
- Monitoring and deployment planning with Developers
- Incident updates and known-issue communication with stakeholders

### Interactions with Existing Roles
- Works with Release Managers and Developers on deployment steps, observability, rollback, and supportability.
- Works with Project Managers to identify operational risks and resource needs.
- Works with QA/Testing and Security on validation and incident scenarios.
- Provides stakeholder-facing teams with service impacts, support guidance, and status updates.

---

## Data Analyst

### Role Summary
Data Analysts define measurement approaches and evaluate whether project and product outcomes are being achieved.

### Responsibilities
- Define success metrics and reporting requirements
- Plan instrumentation and validate data quality
- Analyze usage, outcomes, and experiments
- Communicate findings and recommended improvements

### Goals
- Enable evidence-based decisions
- Ensure reliable measurement of customer and business outcomes
- Identify trends and opportunities for improvement

### Typical Communication
- Metric reviews with Product Managers and stakeholders
- Instrumentation planning with Developers
- Validation and experiment planning with QA/Testing

### Interactions with Existing Roles
- Works with Product Managers to establish and interpret success metrics.
- Works with Developers to define events, dashboards, and instrumentation.
- Works with QA/Testing to validate data completeness and reporting.
- Works with Project Managers to report progress and outcomes against project goals.
- Coordinates with Privacy Leads on data use and measurement obligations.

---

## Privacy Lead

### Role Summary
Privacy Leads define data protection requirements and coordinate privacy reviews for customer and organizational data used by a project.

### Responsibilities
- Identify applicable privacy obligations and data-handling requirements
- Review data collection, retention, access, and deletion practices
- Coordinate privacy impact assessments and approvals
- Track privacy risks and required remediation

### Goals
- Reduce misuse or inappropriate retention of personal data
- Ensure privacy requirements are considered before implementation
- Improve traceability of privacy decisions and approvals

### Typical Communication
- Privacy reviews with Product Managers and Security Leads
- Data-handling planning with Developers and Data Analysts
- Risk and exception updates with Project Managers and stakeholders

### Interactions with Existing Roles
- Works with Product Managers to define appropriate data use and customer transparency.
- Works with Developers and Data Analysts to implement collection, retention, access, and deletion controls.
- Works with Security Leads on security and privacy control alignment.
- Works with Project Managers to schedule reviews and escalate privacy risks.
- Coordinates with stakeholders when approvals or externally visible commitments are required.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
