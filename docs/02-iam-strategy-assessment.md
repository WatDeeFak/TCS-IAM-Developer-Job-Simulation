# Task 2 — Assess TechCorp's Readiness for IAM Implementation

[← Back to repository](../README.md)

## Objective

Assess whether TechCorp's existing IAM strategy is aligned with its business objectives, security requirements, organisational context, and technology environment.

## Assessment dimensions from the TCS material

### 1. Goal alignment

Determine whether the IAM strategy supports wider business objectives such as stronger security, improved user experience, and operational efficiency.

### 2. User lifecycle management

Review how identities and access are managed through onboarding, role or department changes, and offboarding. Look for timely provisioning and de-provisioning and controls that prevent outdated permissions from accumulating.

### 3. Access controls

Evaluate how the organisation controls access to digital resources. Consider Role-Based Access Control (RBAC), Attribute-Based Access Control (ABAC), or a combination. Assess whether controls protect sensitive data and reflect business responsibilities.

### 4. Compliance and governance

Understand applicable regulatory and industry requirements. Evaluate whether the IAM strategy includes access reviews, audit trails, clear ownership, and security governance. The TCS material mentions GDPR and HIPAA as examples; applicability to TechCorp must be validated rather than assumed.

### 5. Integration capabilities

Examine how the IAM strategy integrates with current systems and applications. A seamless integration approach should avoid unnecessary business disruption and maintain a consistent access experience.

## Factors for tailoring the assessment

| Factor | Assessment question |
|---|---|
| Organisational size | Can the IAM approach support a large, globally distributed workforce and many digital assets? |
| Industry and compliance | Which laws, regulations, and industry standards apply to each business unit and country? |
| User types | How are employees, contractors, partners, and customers represented and governed? |
| Legacy systems | Which older applications need federation, provisioning connectors, APIs, or controlled manual processes? |
| Cloud integration | Which cloud services are used, and how will workforce access be integrated securely? |
| User experience | Can security controls be applied without creating unnecessary friction for employees and partners? |

## Initial assessment themes documented during the simulation

The assessment response focused on three themes:

1. **Operational efficiency:** consider SSO to reduce repeated logins across connected systems.
2. **Business alignment:** ensure IAM initiatives support security, user experience, and operational efficiency.
3. **User lifecycle:** ensure users receive appropriate permissions and that access is removed during offboarding.

These themes are relevant, but a complete readiness assessment should also examine access-control design, compliance and governance, application integration, role ownership, data quality, and operational monitoring.

## Practical assessment checklist

- [ ] Confirm business objectives and IAM success criteria with stakeholders.
- [ ] Identify the authoritative source for employee and contractor status.
- [ ] Map joiner, mover, and leaver processes and identify manual steps.
- [ ] Inventory applications, cloud services, data repositories, and their owners.
- [ ] Review existing roles, groups, permissions, privileged accounts, and access exceptions.
- [ ] Evaluate RBAC/ABAC suitability and least-privilege enforcement.
- [ ] Review MFA, SSO, federation, and authentication recovery processes.
- [ ] Identify applicable privacy, regulatory, and industry requirements.
- [ ] Assess audit logging, access reviews, and incident response integration.
- [ ] Identify legacy-system and third-party integration constraints.
- [ ] Document gaps, risks, dependencies, and recommended priorities.

## Key takeaway

An IAM strategy assessment should identify the business problem and current-state gaps before selecting technologies. The right solution depends on the organisation's users, processes, applications, data sensitivity, compliance obligations, and integration constraints.

## Learning-material screenshots

![Evaluating an enterprise IAM strategy](../assets/screenshots/task-2-iam-strategy-evaluation.png)

![IAM strategy tailoring](../assets/screenshots/task-2-iam-strategy-tailoring.png)

![Task 2 assessment submission](../assets/screenshots/task-2-assessment-submission.png)
