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

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- 

## QA/Testing Lead

### Role Summary
The QA/Testing Lead coordinates quality assurance activities and verifies that deliverables meet acceptance criteria, quality standards, and release requirements.

### Responsibilities
- Define test strategy, coverage, and verification approaches
- Coordinate functional, integration, end-to-end, and smoke testing
- Validate deliverables against acceptance criteria and the Definition of Done
- Facilitate defect triage and track quality risks
- Provide quality evidence and release-readiness recommendations
- Identify gaps in test coverage and recommend improvements

### Goals
- Detect and resolve defects early
- Maintain reliable and repeatable quality checks
- Provide clear, evidence-based release readiness information
- Support predictable delivery of usable, high-quality work

### Interactions with Existing Roles
- Partners with **Developers** to improve testability, reproduce defects, and verify fixes.
- Works with **Product Managers** to clarify acceptance criteria and expected behavior.
- Provides **Project Managers** with quality status, blockers, defects, and release risks.
- Coordinates with the **Release/Deployment Lead** on pre-release verification and post-deployment checks.

---

## Release/Deployment Lead

### Role Summary
The Release/Deployment Lead coordinates release planning, deployment execution, rollback readiness, and post-deployment verification.

### Responsibilities
- Create and maintain release plans and deployment checklists
- Coordinate release windows, dependencies, approvals, and stakeholder communication
- Coordinate deployment execution with delivery teams
- Ensure rollback and mitigation plans are prepared
- Verify production health after deployment
- Document release status and follow-up actions

### Goals
- Deliver releases predictably and with minimal disruption
- Reduce deployment risk through planning and verification
- Ensure rollbacks or mitigations can be executed quickly when needed
- Keep stakeholders informed of release scope and status

### Interactions with Existing Roles
- Works with **Developers** on deployment packages, dependencies, rollback steps, and production fixes.
- Coordinates with the **QA/Testing Lead** to confirm testing and readiness evidence.
- Works with **Product Managers** to confirm release scope, feature communications, and customer impact.
- Coordinates with **Project Managers** on schedules, dependencies, risks, approvals, and stakeholder updates.
- Escalates unresolved release blockers or production incidents to the appropriate project and organizational leads.

---

## Security/Compliance Reviewer

### Role Summary
The Security/Compliance Reviewer helps the project team identify security and compliance requirements, assess risks, and verify that required controls are addressed before release.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Review designs, implementations, dependencies, and release plans for risk
- Advise on security controls and required remediation
- Coordinate security reviews and track findings to resolution
- Verify required scans, approvals, evidence, and policy compliance
- Escalate critical vulnerabilities or compliance gaps
- Support incident response and post-incident reviews when applicable

### Goals
- Prevent unresolved security or compliance risks from reaching production
- Make security and compliance considerations part of routine delivery decisions
- Maintain clear ownership and evidence for required controls
- Improve the team's ability to respond to vulnerabilities and incidents

### Interactions with Existing Roles
- Advises **Developers** on secure implementation, remediation, and risk reduction.
- Partners with the **QA/Testing Lead** on security testing, control verification, and defect tracking.
- Works with **Product Managers** to clarify security or compliance requirements and assess customer and business trade-offs.
- Coordinates with **Project Managers** to track findings, owners, deadlines, risks, and escalations.
- Works with the **Release/Deployment Lead** to confirm that required controls, approvals, and release evidence are complete.
