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

### Interactions with Other Roles
- Partner with Product Managers to clarify outcomes and acceptance criteria.
- Coordinate with Project Managers on estimates, dependencies, risks, and delivery status.
- Work with QA/Test Leads on testability and defect resolution, and with Design/UX Leads on implementation details.
- Coordinate with Release/Operations Leads on deployability and operational readiness.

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

### Interactions with Other Roles
- Align with the Product Lead/Sponsor on strategy, priority, and major scope decisions.
- Partner with Design/UX Leads on customer needs and usability validation.
- Work with Developers and QA/Test Leads to make outcomes and acceptance criteria clear and testable.
- Use Project Manager updates to communicate trade-offs, risks, and delivery impacts.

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

### Interactions with Other Roles
- Coordinate with Product Managers on scope, trade-offs, priorities, and success metrics.
- Help Developers and QA/Test Leads surface delivery and quality risks.
- Escalate sponsor-level decisions to the Product Lead/Sponsor.
- Facilitate readiness and handoffs with Release/Operations and Customer Support representatives.

---

## Product Lead / Sponsor

### Role Summary
The Product Lead or Sponsor sets strategic direction, approves major scope or funding decisions, and provides authority for unresolved cross-functional escalations.

### Responsibilities
- Set strategic direction and project priorities
- Approve initiation and major scope decisions
- Resolve escalations that require executive or sponsor-level authority
- Review delivery health and business-impacting risks

### Goals
- Ensure projects support business and customer strategy
- Accelerate decisions with clear sponsorship
- Balance value, risk, cost, and organizational constraints

### Typical Communication
- Initiation and decision-gate meetings
- Sponsor and stakeholder updates
- Escalation reviews

### Interactions with Other Roles
- Aligns with Product Managers on outcomes and trade-offs.
- Receives delivery health and risk summaries from Project Managers.
- Provides direction to cross-functional leaders and resolves priorities that exceed team-level authority.

---

## Design / UX Lead

### Role Summary
The Design or UX Lead owns user research, experience design, accessibility considerations, and design acceptance for the solution.

### Responsibilities
- Define user journeys, interaction patterns, and accessible experiences
- Conduct or coordinate user research and usability validation
- Create and maintain design specifications and reusable patterns
- Participate in acceptance review for design and accessibility

### Goals
- Improve usability, accessibility, and user outcomes
- Produce designs that developers can implement consistently
- Validate assumptions with evidence

### Typical Communication
- Design reviews and user research readouts
- Refinement sessions with Product and engineering
- Accessibility and acceptance reviews

### Interactions with Other Roles
- Partners with Product Managers to validate customer needs and success measures.
- Works with Developers to clarify implementation constraints and review delivered experiences.
- Collaborates with QA/Test Leads on accessibility and usability acceptance criteria.
- Raises unresolved design or scope questions to the Project Manager and Product Lead/Sponsor when needed.

---

## QA / Test Lead

### Role Summary
The QA or Test Lead defines the quality approach, coordinates validation, and reports quality and release risks.

### Responsibilities
- Define test strategy and quality risk coverage
- Coordinate unit, integration, end-to-end, and manual test activities
- Review acceptance criteria for testability
- Track defects, quality metrics, and unresolved release risks

### Goals
- Increase confidence in releases
- Detect defects early and reduce escaped defects
- Ensure acceptance criteria are observable and verifiable

### Typical Communication
- Test planning and defect triage
- Quality-risk updates in delivery syncs
- Release readiness reviews

### Interactions with Other Roles
- Collaborates with Developers on testability, automation, and defect resolution.
- Works with Product Managers to confirm acceptance criteria and scope of validation.
- Coordinates with Project Managers on quality risks and release schedules.
- Partners with Release/Operations Leads on smoke testing and post-deploy verification.

---

## Release / Operations Lead

### Role Summary
The Release or Operations Lead coordinates deployment readiness, monitoring, rollback planning, and operational handoff.

### Responsibilities
- Plan deployment windows and release sequencing
- Prepare rollback and incident-mitigation plans
- Coordinate monitoring and post-deploy verification
- Ensure operational ownership and runbooks are ready

### Goals
- Deploy safely and predictably
- Minimize outage duration and release risk
- Provide clear observability and operational ownership

### Typical Communication
- Release readiness reviews
- Deployment and post-deploy status updates
- Incident and rollback coordination

### Interactions with Other Roles
- Works with Developers and QA/Test Leads to verify builds and smoke tests.
- Coordinates with Project Managers on schedules, dependencies, and release risks.
- Aligns with Customer Support representatives on known issues and support preparation.
- Escalates critical operational issues through the Project Manager and agreed incident channels.

---

## Security / Privacy Lead

### Role Summary
The Security or Privacy Lead advises on security and privacy requirements, reviews controls and risks, and owns escalation of material security concerns.

### Responsibilities
- Define applicable security and privacy requirements
- Review designs and implementation plans for relevant risks
- Coordinate security assessments and remediation tracking
- Escalate material security or privacy incidents

### Goals
- Reduce security and privacy risk
- Embed controls into planning and delivery
- Ensure validation and remediation responsibilities are clear

### Typical Communication
- Security and privacy reviews
- Risk and remediation updates
- Incident and escalation coordination

### Interactions with Other Roles
- Partners with Product Managers and Design/UX Leads on requirements and risk trade-offs.
- Advises Developers on implementation and remediation.
- Coordinates validation with QA/Test Leads.
- Works with Project Managers to record risks, owners, deadlines, and escalations.

---

## Customer Support / Service Representative

### Role Summary
The Customer Support or Service Representative brings customer-impact and supportability insight into planning and communicates known issues after launch.

### Responsibilities
- Represent customer support needs and recurring issues
- Review features for supportability and user impact
- Prepare support documentation and escalation guidance
- Communicate release status and known issues to support stakeholders

### Goals
- Reduce avoidable support volume
- Improve customer-facing readiness and issue response
- Return real customer feedback to delivery teams

### Typical Communication
- Planning and release-readiness reviews
- Known-issue and support briefing updates
- Post-release feedback and incident summaries

### Interactions with Other Roles
- Shares customer needs and evidence with Product Managers.
- Coordinates release and known-issue readiness with Release/Operations Leads.
- Provides project and stakeholder updates to Project Managers.
- Gives Developers and QA/Test Leads feedback on usability, supportability, and recurring defects.

---

## Role Accountability and Team Models

A smaller team may assign one person multiple roles, but each responsibility should still have an explicit owner. Teams should document role assignments at project kickoff and confirm handoffs in planning, testing, release, and escalation reviews.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
