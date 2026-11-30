# Task 3 — Design Security Solutions Tailored to TechCorp's Needs

[← Back to repository](../README.md)

## Objective

Translate the readiness assessment into a proposed IAM solution that directly addresses TechCorp's two priority areas:

1. Enhance user lifecycle management.
2. Strengthen access control mechanisms.

The solution must also align with business processes, scale with the organisation, integrate with existing systems, and support a usable employee experience.

## TechCorp requirements in the scenario

The Task 3 requirements describe TechCorp as operating in more than 100 countries with over 150,000 employees. TechCorp needs:

- Secure onboarding and offboarding.
- Automated provisioning and de-provisioning to reduce manual effort and human error.
- RBAC and enforcement of least privilege.
- MFA for secure login and access to sensitive resources.

## Design principles from the learning material

| Principle | Design implication |
|---|---|
| Least privilege | Provide the minimum access required for job responsibilities. |
| RBAC | Assign approved permissions through job-related roles. |
| User lifecycle management | Manage accounts and access through onboarding, role changes, and offboarding. |
| Strong authentication | Use MFA to add verification beyond a password. |
| Audit and monitoring | Record and monitor access activity to detect anomalies or unauthorised activity. |
| Stakeholder collaboration | Involve business, HR, application, data, and security owners. |
| Customisation | Fit policies and workflows to TechCorp's actual operating context. |
| Scalability | Support growth in users, systems, and resources. |
| Integration | Connect with existing applications and services while limiting operational disruption. |
| User-centric design | Keep access processes understandable and efficient without weakening controls. |

## Proposed solution summary

The detailed design is provided in [`TechCorp_IAM_Solution_Design.md`](../deliverables/TechCorp_IAM_Solution_Design.md). Its main components are:

### Solution A — User lifecycle management

- Use a governed HR/workforce source for worker status and approved attributes.
- Implement Joiner–Mover–Leaver (JML) workflows.
- Automate account and entitlement provisioning where supported.
- Recalculate permissions during internal transfers to remove outdated access.
- Disable identities, revoke sessions where supported, and de-provision downstream access during offboarding.
- Detect connector failures, retry safely, reconcile target access, and escalate incomplete de-provisioning.
- Apply sponsor, purpose, and expiry controls to contractor identities.

### Solution B — Access control mechanisms

- Use RBAC for understandable job-role baselines.
- Apply least privilege and selected trusted attributes or resource policies to narrow access.
- Use MFA and stronger authentication for privileged or high-risk access.
- Govern access requests, approvals, separation of duties, and time-bound elevation.
- Perform periodic access reviews and maintain auditable records.
- Monitor privileged activity and access-control changes.

## Architecture and technology considerations

The enterprise design is platform-agnostic. It assumes that the actual HRIS, IdP, application estate, cloud providers, and integration capabilities will be confirmed during discovery.

Potential integration methods include:

- **SAML or OIDC:** federation and application sign-in.
- **SCIM:** user and group provisioning where supported.
- **APIs, agents, or adapters:** integration with applications that do not support standard provisioning.
- **RBAC and policy controls:** access decisions based on approved roles and trusted attributes.
- **Central audit and SIEM integration:** monitoring and investigation across connected systems.

AWS IAM Identity Center, AWS Organizations, permission sets, IAM roles, and Service Control Policies are included only as an optional AWS reference implementation—not as confirmed TechCorp infrastructure.

## Customer experience example

The TCS learning material uses a hypothetical **GlobalTech Solutions** client portal to demonstrate customer-facing IAM concepts: unique client identities, RBAC, SSO, and an access-request workflow with approval. This is a learning example, not a confirmed TechCorp requirement. If TechCorp has a customer portal, it should be assessed as a separate Customer IAM (CIAM) use case with explicit tenant-aware authorisation and data isolation.

## Deliverable

[Open the detailed TechCorp IAM Solution Design](../deliverables/TechCorp_IAM_Solution_Design.md)

## Key takeaway

A custom IAM solution should be selected by mapping each client problem to a control, defining how the control will operate, and explaining the expected security and business outcome. Technology selection is not a substitute for understanding the requirement.

## Learning-material screenshots

![Principles of effective IAM solutions](../assets/screenshots/task-3-design-principles.png)

![Aligning IAM with business processes](../assets/screenshots/task-3-business-alignment.png)

![TechCorp enterprise requirements](../assets/screenshots/task-3-techcorp-requirements.png)

![Solution design submission instructions](../assets/screenshots/task-3-solution-design-submission.png)
