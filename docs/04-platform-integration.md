# Task 4 — Develop an IAM Platform Implementation Plan for TechCorp

[← Back to repository](../README.md)

## Objective

Create a practical implementation plan for the IAM platform designed in Task 3. The TCS task requires a presentation with a detailed implementation plan, key milestones, resources, timelines, integration challenges, testing, and alignment with business goals.

## Practical implementation steps from the TCS material

1. **Project initiation:** define scope, objectives, stakeholders, and success criteria.
2. **Needs assessment:** assess existing systems, applications, and security infrastructure; identify gaps and improvement areas.
3. **Solution design:** use the Task 3 design to define roles, access controls, architecture, and integration points.
4. **Resource planning:** identify people, hardware, software, budget, and delivery responsibilities.
5. **Implementation:** configure IAM components, authentication methods, and connections to existing systems.
6. **Testing and quality assurance:** validate access behaviour and security controls; identify and resolve defects.
7. **Deployment:** deploy in phases or through a broader rollout based on complexity and risk.
8. **Monitoring and optimisation:** monitor security and performance, resolve issues, and improve the platform over time.

## Proposed delivery roadmap

The accompanying presentation groups these steps into five delivery phases over an **indicative 16-week initial programme**. This is a planning estimate created for the simulation; actual timing must be confirmed during discovery.

| Phase | Indicative timing | Main activities | Milestone |
|---|---:|---|---|
| Mobilise & assess | Weeks 1–2 | Confirm scope, objectives, stakeholders, identity and application inventory, gaps, and dependencies | Scope and inventory approved |
| Design & plan | Weeks 3–4 | Validate target architecture, roles, policies, integration points, resources, budget, and schedule | Design and resource plan signed off |
| Build & integrate | Weeks 5–9 | Configure IAM/IdP, SSO/MFA, lifecycle workflows, and priority application connectors | Pilot environment ready |
| Test & assure | Weeks 10–12 | Run JML, access, authentication, resilience, negative, and user-acceptance tests | Security and business acceptance |
| Deploy & expand | Weeks 13–16+ | Pilot, deploy by application or business-unit waves, train users, monitor, and optimise | First rollout waves stable |

## Integration challenges and responses

| Challenge | Why it matters | Proposed response |
|---|---|---|
| Diverse application ecosystem | SaaS, on-premises, and proprietary applications may use different authentication and provisioning methods | Prefer SAML/OIDC for federation and SCIM for provisioning where supported; use APIs, agents, or controlled adapters for legacy systems. |
| Identity data synchronisation | Changes to role, department, manager, or employment status must propagate correctly | Use a stable worker identifier, trusted attribute mapping, source ownership, event monitoring, and reconciliation. |
| Legacy integration limits | Older systems may not support modern standards or automated provisioning | Prioritise critical systems, document exceptions, use compensating controls, and define a retirement or modernisation path where appropriate. |
| User experience friction | Additional sign-ins or complex access requests can disrupt work | Use SSO where appropriate, risk-based step-up MFA, and clear access-request and support workflows. |
| Connector or workflow failure | A failed provisioning or de-provisioning event can leave access out of sync | Implement retry, alerting, exception queues, reconciliation, and verified closure. |

## Testing and quality assurance

Testing should include both permitted and denied scenarios. A successful login alone does not demonstrate that authorisation is correct.

- **JML testing:** joiner access, mover removal of old permissions, leaver disablement, and downstream de-provisioning.
- **Authentication testing:** SSO, MFA enrolment and recovery, session expiry, and privileged step-up authentication.
- **Authorisation testing:** RBAC boundaries, least privilege, denied access, sensitive data restrictions, and separation-of-duties conflicts.
- **Integration testing:** SCIM/API connectivity, data mapping, duplicate identities, connector failures, retry, and reconciliation.
- **Security and resilience testing:** negative tests, privileged access monitoring, load/failover checks, and audit-trail validation.
- **User acceptance testing:** application-owner sign-off, user workflows, support readiness, and business continuity.

## Deployment and operational readiness

Use a pilot group and a controlled rollout by application or business unit. Do not perform an enterprise-wide cutover until critical integrations, offboarding, access controls, monitoring, support, and rollback arrangements have been validated.

A go-live gate should confirm:

- No unresolved critical defects.
- Priority applications are integrated and tested.
- Offboarding and access revocation have been verified.
- Monitoring, alerting, and operational ownership are active.
- User support and rollback procedures are ready.

## Resources required

- Project Manager — scope, schedule, risks, and stakeholder decisions.
- IAM Architect and IAM Engineers — identity model, workflow, policy, and integrations.
- HRIS and directory owners — workforce data quality and identity source integration.
- Application and cloud owners — connectors, entitlements, and resource-level authorisation.
- Security / SOC — control validation, monitoring, and incident response.
- QA and business testers — functional, security, integration, and user acceptance testing.
- Change management and support — communications, training, operational handover, and user support.

## Success metrics

Establish baselines and agree numerical targets with TechCorp during project initiation. Suggested measures:

- Median time to provision and de-provision access.
- Percentage of priority applications integrated with SSO and automated provisioning.
- MFA coverage and privileged-access review completion.
- Number of excessive, orphaned, or stale entitlements identified and remediated.
- Failed connector events, retry success, and reconciliation closure time.
- Access review completion and overdue remediation.
- Access-request cycle time, sign-in friction, and related support tickets.

## Deliverable

- [Download the IAM Platform Implementation Plan presentation](../deliverables/TechCorp_IAM_Platform_Implementation_Plan.pptx)
- [View the presentation preview](../deliverables/TechCorp_IAM_Platform_Implementation_Plan_Preview.png)

## Key takeaway

IAM implementation is not just a product deployment. It is a controlled programme involving business stakeholders, identity data, application integration, access policy, testing, deployment, and ongoing governance. A phased rollout with measurable acceptance criteria reduces risk and helps maintain business continuity.

## Learning-material screenshots

![Practical steps for IAM platform implementation](../assets/screenshots/task-4-implementation-steps.png)

![Application integration challenges and best practices](../assets/screenshots/task-4-integration-challenges.png)

![Task 4 presentation instructions](../assets/screenshots/task-4-presentation-instructions.png)
