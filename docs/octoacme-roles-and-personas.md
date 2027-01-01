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

## UX / Product Designers

### Role Summary
UX / Product Designers turn customer and user needs into clear, usable experiences. They own the research and design outputs for the agreed product scope, while Product Managers remain accountable for product priorities and outcomes.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create and maintain user flows, interaction designs, and design specifications
- Define design acceptance criteria and review implementation for usability and consistency
- Surface accessibility and usability risks early

### Goals
- Make product experiences useful, accessible, and coherent
- Reduce uncertainty about user needs before implementation
- Give Developers and QA/Testing clear, testable design expectations

### Typical Communication
- Research summaries, prototypes, design reviews, and design-system guidance
- Direct feedback with Product Managers, Developers, and QA/Testing during refinement and implementation

### Interactions with Existing Roles
- Partners with Product Managers on problem framing and trade-offs; the Product Manager owns priority and product-scope decisions.
- Partners with Developers on feasibility and implementation details; Developers own technical implementation.
- Partners with QA/Testing on usability scenarios and acceptance evidence; QA/Testing owns test execution and reports quality findings.
- Hands off approved designs and criteria before implementation, and escalates unresolved usability or accessibility risks to the Product Manager.

---

## Release Managers / Delivery Leads

### Role Summary
Release Managers / Delivery Leads coordinate the readiness and execution of releases. They own the release coordination plan and readiness status, not product scope or the overall project priority.

### Responsibilities
- Maintain release milestones, readiness criteria, and deployment coordination
- Coordinate release candidates, verification, release notes, and stakeholder communications
- Confirm rollback or mitigation plans and document go/no-go inputs
- Track release blockers and make readiness gaps visible

### Goals
- Deliver predictable releases with clear ownership and communication
- Identify readiness gaps early and reduce deployment risk
- Ensure teams know the deployment, verification, and rollback plan

### Typical Communication
- Release plans, readiness checklists, deployment-window updates, and release notices
- Readiness reviews with the Project Manager, Developers, QA/Testing, and Operations

### Interactions with Existing Roles
- Partners with Project Managers on milestones, dependencies, and risks; the Project Manager owns the integrated project plan and escalates material delivery risks.
- Partners with Developers on candidate builds, deployment steps, and rollback details; Developers own changes and technical fixes.
- Partners with QA/Testing on acceptance evidence and smoke-test results; QA/Testing reports quality status.
- Partners with Operations on deployment safety and support readiness. The Release Manager records go/no-go inputs and coordinates the release; any approval authority follows the team's release policy.
- Hands off the final release plan, known issues, and status to stakeholders and Customer/Support Representatives.

---

## Operations / Site Reliability Engineers

### Role Summary
Operations / Site Reliability Engineers (SREs) make production readiness and reliability visible. They own operational guidance and reliability recommendations for systems in their remit; service owners and designated incident commanders retain authority defined by the incident process.

### Responsibilities
- Define operational readiness expectations, service-level objectives, and reliability risks
- Advise on observability, capacity, resilience, and recovery requirements
- Review dashboards, alerts, runbooks, and rollback or mitigation plans
- Participate in incident response and document operational follow-up actions

### Goals
- Keep services observable, recoverable, and reliable
- Detect and mitigate production impact quickly
- Ensure operational risks are understood before release

### Typical Communication
- Readiness reviews, dashboards, runbooks, incident updates, and post-incident actions
- Direct coordination with Developers, Release Managers, and on-call responders

### Interactions with Existing Roles
- Partners with Developers on telemetry, resilience, and remediation; Developers implement application changes and service owners address agreed reliability work.
- Partners with Release Managers on safe deployment, verification, and rollback readiness.
- Partners with Project Managers on operational risks, dependencies, and escalation timing; the Project Manager records and tracks project-level risks.
- Hands off operational readiness findings and runbooks to the release team and support responders. Escalates active incidents through the incident process and notifies the appropriate on-call.

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads define applicable security and compliance expectations and coordinate review of relevant risks and controls. Their review identifies required controls and residual risks; approval or risk-acceptance authority follows organizational policy.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Review designs, changes, and evidence against required controls
- Track findings, exceptions, owners, and remediation dates
- Advise on security validation and incident escalation requirements

### Goals
- Address security and compliance risks before they become delivery or customer-impacting issues
- Make control expectations, evidence, and unresolved findings explicit
- Ensure exceptions are documented and routed to an authorized decision-maker

### Typical Communication
- Security reviews, control checklists, risk-register entries, and written findings
- Timely escalation of critical findings through the security incident or approval path

### Interactions with Existing Roles
- Partners with Developers on secure design, implementation, and remediation; Developers own code changes and provide technical evidence.
- Partners with QA/Testing on security validation and evidence; QA/Testing reports test results.
- Partners with Project Managers on approval gates, risk tracking, and schedule impact; the Project Manager coordinates delivery and escalates overdue or material risks.
- Provides findings and a recommendation to the authorized approver. Unresolved critical risks are escalated through the security process; security incidents follow the security incident runbook and notify Security on-call.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads make product and project outcomes measurable. They own the measurement and analysis plan and advise on data quality; Product Managers own product outcome targets and prioritization.

### Responsibilities
- Define metrics, instrumentation requirements, and analysis plans with product partners
- Specify event definitions and data-quality expectations
- Review instrumentation and validate that reporting supports the intended decisions
- Communicate findings, caveats, and limitations in analysis

### Goals
- Measure whether changes achieve their intended outcomes
- Produce trustworthy, interpretable data for decisions
- Identify instrumentation or data-quality gaps before relying on results

### Typical Communication
- Metric definitions, instrumentation specifications, dashboards, and analysis summaries
- Refinement discussions with Product Managers and Developers, and data-validation reviews with QA/Testing

### Interactions with Existing Roles
- Partners with Product Managers to define success measures; the Product Manager owns the target and product decision informed by the results.
- Partners with Developers on event instrumentation and data access; Developers implement the agreed instrumentation.
- Partners with QA/Testing on event and reporting validation; QA/Testing records validation evidence and defects.
- Hands off metric definitions and caveats before launch, then shares post-release analysis with the Product Manager and Project Manager.

---

## Customer / Support Representatives

### Role Summary
Customer / Support Representatives bring customer needs, recurring support themes, and service impact into delivery planning. They own support-readiness input and customer issue context, while Product Managers own product prioritization.

### Responsibilities
- Summarize customer feedback, support trends, and common reproduction details
- Identify customer impact and support risks for planned changes
- Review support plans, known issues, and customer-facing release information
- Prepare support teams with relevant changes, escalation paths, and troubleshooting guidance

### Goals
- Make customer impact visible in prioritization and release decisions
- Help support teams respond accurately and consistently
- Close the feedback loop between customer experience and product delivery

### Typical Communication
- Support-theme summaries, issue examples, release briefs, and support plans
- Direct updates with Product Managers, Developers, Project Managers, and release partners

### Interactions with Existing Roles
- Partners with Product Managers on customer impact and feedback; the Product Manager decides product priority and scope.
- Partners with Developers to reproduce issues and confirm fixes; Developers own diagnosis and implementation.
- Partners with Project Managers on release communications and escalations; the Project Manager coordinates stakeholder updates.
- Receives release notes, known issues, and escalation contacts from the Release Manager, then hands support guidance to the support team and routes new customer-impacting issues through the agreed escalation path.

---

## Decision Ownership and Handoffs

- **Product decisions:** Product Managers own product priorities, scope trade-offs, and outcome targets. Designers, Customer/Support Representatives, Data/Analytics Leads, Developers, and stakeholders provide evidence and recommendations.
- **Delivery coordination:** Project Managers own the integrated plan, project-level risk tracking, and stakeholder cadence. Release Managers / Delivery Leads own the release coordination plan and readiness status; the team follows its documented release policy for approvals.
- **Discipline outputs:** Designers own design artifacts; Developers own implementation; QA/Testing owns validation execution and evidence; Data/Analytics Leads own measurement plans; Security/Compliance Leads own review findings and control recommendations; Operations/SRE owns operational guidance and readiness findings.
- **Shared work:** Acceptance criteria, release readiness, and risk mitigation need input from multiple disciplines. Name one accountable owner for each decision or work item, record contributors and evidence, and avoid treating consultation as approval.
- **Handoffs and escalation:** Record owners, status, dependencies, and next steps in the backlog, project board, risk register, release plan, or relevant review artifact. Raise team blockers in standup, have the Project Manager coordinate cross-team or schedule escalation, and use the sponsor path for business-impacting decisions. Route security concerns and production incidents through their designated incident processes.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

