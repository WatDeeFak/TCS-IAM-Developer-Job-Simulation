# TechCorp Enterprises — IAM Solution Design Proposal

**Prepared for:** TechCorp Enterprises  
**Delivery team:** Tata Consultancy Services (TCS) — Cybersecurity / IAM Design  
**Document type:** Identity and Access Management Solution Design  
**Status:** Proposed target design for simulation review  
**Version:** 1.0  

---

## 1. Executive Summary

TechCorp Enterprises operates in more than 100 countries and employs over 150,000 people. The scenario identifies two priority areas for improvement:

1. **User lifecycle management:** TechCorp needs more reliable onboarding and offboarding, secure provisioning and de-provisioning, and automation that reduces manual effort and human error.
2. **Access control:** TechCorp needs stronger controls for critical data and systems, including Role-Based Access Control (RBAC), least-privilege access, and Multi-Factor Authentication (MFA).

This proposal recommends a **centralised, identity-driven IAM model**. A governed identity lifecycle process will drive account and entitlement changes. A corporate Identity Provider (IdP) will provide central authentication and Single Sign-On (SSO). RBAC will provide understandable business-role access, while selected trusted attributes and resource policies will further scope access. MFA, privileged-access controls, logging, access reviews, and operational monitoring will reduce the risk of unauthorised or excessive access.

The design is **platform-agnostic at the enterprise level**. It does not assume that TechCorp currently uses a particular HR platform, IdP, cloud provider, or provisioning standard. Those dependencies must be confirmed during discovery. An optional AWS reference implementation is included for environments where TechCorp uses AWS.

The intended outcomes are more consistent joiner-mover-leaver (JML) processes, reduced privilege accumulation, stronger protection of sensitive resources, improved operational efficiency, and a better employee sign-in experience.

## 2. Business Context, Requirements, and Scope

### 2.1 Requirements stated in the TechCorp scenario

| Business requirement | IAM capability required | Intended outcome |
|---|---|---|
| Improve onboarding | Automated identity creation and approved baseline access assignment | New employees receive appropriate access at the correct start time |
| Improve offboarding | Timely account disablement, session/token revocation where supported, and downstream de-provisioning | Departing workers cannot continue using corporate access |
| Reduce manual work and human error | Event-driven workflows, automation, exception handling, and reconciliation | More consistent lifecycle administration |
| Strengthen access control | RBAC, least privilege, and controlled access changes | Users receive only the access needed for their work |
| Protect sensitive resources | MFA and stronger controls for privileged or high-risk access | Reduce the likelihood and impact of account compromise |
| Support global operations | Central security standards with governed regional attributes and processes | Consistent controls across the organisation |

### 2.2 Scope

**In scope**

- Workforce identity lifecycle for employees and approved non-employees.
- Joiner, mover, and leaver workflows.
- Provisioning, de-provisioning, and access reconciliation.
- RBAC, least privilege, access requests, and periodic access reviews.
- MFA, SSO, privileged access, audit logging, and operational monitoring.
- Integration patterns for enterprise applications, cloud services, and data repositories.

**Out of scope unless confirmed by TechCorp**

- Selection or replacement of a specific HR information system (HRIS), IdP, or IGA product.
- A full redesign of every application or legacy platform.
- A customer-facing identity platform. If TechCorp operates a client portal, a separate Customer IAM (CIAM) extension should be assessed; workforce IAM should not automatically be reused for external customers.

### 2.3 Assumptions and dependencies to validate

The scenario does not identify TechCorp's existing products or integrations. The following are design assumptions, not confirmed facts:

| Assumption or dependency | Discovery question | Design implication |
|---|---|---|
| An authoritative worker-data source exists | Which HRIS or workforce system owns worker status, start date, manager, department, and job code? | Use the approved HR/workforce source as the authoritative source for workforce lifecycle events. |
| A corporate IdP exists or will be selected | Which platform authenticates employees and supports SSO, MFA, and federation? | Integrate applications with the corporate IdP rather than creating disconnected passwords wherever feasible. |
| Applications have different integration capabilities | Which applications support SCIM, APIs, federation, or only manual administration? | Use standard connectors where possible and controlled alternatives for legacy applications. |
| Cloud provider and account structure are not specified | Does TechCorp use AWS, another cloud provider, or a multi-cloud model? | Apply the relevant cloud-native workforce access pattern after discovery. |
| Worker and application data quality may vary | Are worker IDs, manager relationships, job codes, and application owners accurate and maintained? | Resolve data ownership and quality before automating access decisions. |
| Regional obligations may differ | Which privacy, employment, data-residency, and industry rules apply in each jurisdiction? | Validate local requirements with Legal, Privacy, HR, and Compliance teams before rollout. |

## 3. Design Principles

1. **Authoritative identity data:** Use a governed source for worker status and approved attributes. Use a stable, immutable worker identifier as the primary identity key; do not rely on an email address as the only identifier because it can change.
2. **Lifecycle-driven access:** Joiner, mover, and leaver events must trigger controlled access changes rather than relying on manual requests alone.
3. **Central authentication:** Use a corporate IdP for SSO and MFA across integrated applications where feasible.
4. **Least-privilege authorisation:** Use approved business roles as the baseline. Apply trusted attributes and resource-level controls to narrow access where required.
5. **Separation of duties:** Prevent incompatible permissions and separate request, approval, administration, and review responsibilities for sensitive access.
6. **Automation with verification:** Every automated change must be logged, monitored, retried safely where possible, and reconciled against target systems.
7. **Secure exceptions:** Emergency and exceptional access must be approved or justified, time-bound, monitored, and reviewed afterwards.
8. **Phased implementation:** Pilot the design, prove controls and integrations, and roll out by business unit or application group rather than making a high-risk global cutover.

## 4. Proposed Target Architecture

### 4.1 Logical architecture

```mermaid
flowchart TD
    HR[Authoritative HR / Workforce System] -->|Approved worker events and attributes| IGA[Identity Governance and Administration / IAM Workflow]
    IGA -->|Create, update, disable, reconcile| DIR[Corporate Directory and Identity Provider]
    DIR -->|SSO / Federation / MFA| APP[Enterprise Applications]
    IGA -->|Groups, roles, entitlements| APP
    IGA -->|Account assignments and role requests| CLOUD[Cloud Workforce Access Layer]
    DIR -->|Authentication and federation| CLOUD
    IGA --> GOV[Access Governance: approvals, reviews, SoD]
    APP --> LOG[Central Audit and Security Monitoring]
    CLOUD --> LOG
    DIR --> LOG
    IGA --> LOG
    GOV --> LOG
    LOG --> SIEM[Security Operations / SIEM]
```

The architecture separates important responsibilities:

- **HR/workforce system:** owns authoritative employment or contract status and approved workforce attributes.
- **IGA/IAM workflow layer:** evaluates lifecycle events, applies role and policy rules, orchestrates provisioning, manages requests and reviews, and reconciles target access.
- **Corporate IdP/directory:** authenticates users, enforces SSO and MFA policies, and provides identity federation to connected services.
- **Applications and cloud platforms:** enforce authorisation at the point where users or workloads request resources.
- **Governance and monitoring:** provide approvals, access certifications, separation-of-duties controls, audit evidence, alerting, and operational oversight.

A central IAM platform does not remove the responsibility of each application or resource to enforce authorisation. Authentication confirms an identity; authorisation determines what that identity may do.

### 4.2 Identity data model

Use a stable, immutable identifier as the primary identity key. Suggested attributes include:

| Attribute | Example | Purpose |
|---|---|---|
| `worker_id` | `W-104829` | Stable, unique workforce identifier |
| `worker_type` | `employee`, `contractor` | Determines lifecycle and policy differences |
| `employment_status` | `prehire`, `active`, `leave`, `terminated` | Drives access eligibility |
| `department` | `Engineering` | Supports role mapping and access scoping |
| `job_code` | `ENG-DEV-2` | Maps an individual to approved business roles |
| `manager_id` | `W-100231` | Supports approval routing and ownership |
| `country` | `ID` | Supports legitimate regional policy requirements |
| `cost_center` | `CC-410` | Supports business ownership and review routing |
| `business_unit` | `Digital Products` | Supports access scoping and reporting |

Only attributes with a defined owner, reliable data quality, and a legitimate access-control purpose should be used in authorisation decisions. Do not base access on free-text or user-editable profile fields. Changes to sensitive attributes should be traceable to an authorised source.

## 5. Solution A — Enhancing User Lifecycle Management

The lifecycle design follows **Joiner, Mover, Leaver (JML)**. Approved workforce events trigger account and entitlement changes. Applications should not depend solely on individual administrators remembering to update access manually.

### 5.1 Joiner — onboarding

**Proposed workflow**

1. HR or the authorised workforce system creates or approves the worker record, including the unique worker ID, worker type, effective start date, manager, department, job code, country, and business unit.
2. The workflow validates mandatory fields and checks for duplicate or conflicting identity records.
3. The worker is matched to approved baseline business roles using governed role-mapping rules. No administrator or privileged access is granted by default.
4. Access to applications is provisioned through supported connectors, such as SCIM or approved application APIs. Where automation is unavailable, create a controlled task for the application owner and track completion.
5. Cloud access is assigned through approved groups and roles, with permissions scoped to the required accounts, environments, and resources.
6. The user completes MFA registration and security onboarding before accessing protected services. Privileged access requires separate approval and stronger authentication.
7. The workflow records the source event, access decisions, provisioning results, and any exceptions.

**Control objectives**

- Access is not enabled before the approved start time.
- A new worker receives only the access required for the approved role.
- Duplicate identities and incomplete source records are detected before access is provisioned.
- Provisioning failures are visible and assigned to an owner.

### 5.2 Mover — role, department, or location change

A mover event must **recalculate access**, not merely add the new role's permissions on top of the old role.

**Proposed workflow**

1. HR updates the worker's department, job code, manager, country, business unit, or worker type.
2. The IAM workflow compares the new approved attributes with the previous state and calculates which entitlements remain justified.
3. Remove or expire access that is no longer required, including previous-team memberships, sensitive repositories, and elevated permissions.
4. Add the new baseline role and any additional application-specific entitlement only after required approval.
5. Where the business process requires a transition period, document the temporary overlap, its owner, expiry date, and compensating controls. Do not allow old and new access to accumulate indefinitely.
6. Record the change and notify the user, manager, and relevant application owners where appropriate.

**Control objective:** prevent privilege creep when employees change jobs, teams, locations, or responsibilities.

### 5.3 Leaver — offboarding

Offboarding is time-critical because delayed disablement can leave a former worker with valid access.

**Proposed workflow**

1. An approved termination or contract-end event triggers the offboarding workflow. Provide an urgent security-triggered path for involuntary termination or suspected compromise.
2. At the effective termination time, disable the primary corporate identity and block new authentication.
3. Revoke refresh tokens and active application sessions where the platform supports it. Where sessions cannot be centrally revoked, follow the relevant application-specific revocation procedure.
4. Remove group memberships, privileged assignments, cloud account assignments, and application entitlements.
5. Transfer ownership of business data, repositories, scheduled jobs, and shared resources to an approved owner. Do not transfer the former worker's personal authentication factors.
6. Review secrets and credentials the worker could access. Rotate shared secrets when exposure or policy requires it; prefer workload identities and managed secrets over shared credentials.
7. Verify de-provisioning against the application inventory. Failed or delayed removal is escalated to the application owner and Security Operations.
8. Retain identity and access audit records according to approved retention and legal requirements. Disablement should not automatically mean immediate deletion of records needed for audit or investigation.

**Control objective:** minimise the time between the authorised termination event and effective loss of access across connected systems.

### 5.4 Provisioning failure handling and reconciliation

Automation must include failure handling. A central disablement does not prove that every downstream application has removed access.

| Failure scenario | Required control |
|---|---|
| HR event is missing or incomplete | Reject or quarantine the event, alert the data owner, and prevent unsafe default access. |
| Connector or SCIM request fails | Record the failure, retry safely with limits, and alert the integration/application owner if unresolved. |
| Target application is unavailable | Queue the change where supported and continue monitoring until completion; use an urgent manual revocation path for critical leaver events. |
| Target account does not match the worker identity | Stop automatic changes, flag for investigation, and avoid disabling the wrong account. |
| De-provisioning reports success but access remains | Perform reconciliation or targeted access verification and escalate the discrepancy. |
| Application has no supported API or connector | Use a documented manual task with an owner, due time, evidence of completion, and periodic control testing. |

Use idempotent workflow actions where possible so retries do not create duplicate accounts or inconsistent assignments. Maintain an inventory of applications, owners, connectors, criticality, and de-provisioning methods. Define service levels for normal and urgent offboarding.

### 5.5 Contractors and other non-employees

Contractors must have a named internal sponsor, approved business purpose, defined start and end dates, and access limited to the project or service they support. Their identity should be clearly marked as a non-employee, reviewed more frequently than standard employee access, and automatically flagged for expiry. Extensions require sponsor re-approval. An expired contract must not silently retain active access.

### 5.6 Non-human identities and workloads

Applications, scripts, services, and automation also need identities. Manage these separately from employee identities.

- Assign every service identity a named technical owner and business purpose.
- Prefer workload identity federation or cloud roles and short-lived credentials over embedded or long-lived access keys.
- Store necessary secrets in an approved secrets-management service; restrict who and what can retrieve them.
- Scope permissions to the specific workload, environment, and resources required.
- Rotate credentials when required and remove unused identities when workloads are retired.
- Log and review privileged workload activity.

Employee MFA is not the control for machine-to-machine authentication. Use workload-specific identity and credential controls.

## 6. Solution B — Strengthening Access Control Mechanisms

### 6.1 RBAC — role-based access control

Define business roles from approved job responsibilities, not from individual access requests. Map users to roles using trusted workforce attributes and governed groups. Application and data owners must approve the entitlements associated with each role.

Illustrative workforce role model:

| Business role | Typical access | Restrictions |
|---|---|---|
| Employee — Standard | Core collaboration and approved employee applications | No sensitive-data access or production administration by default |
| Developer | Source code, development tools, and approved non-production resources | Production write access is not included by default |
| Production Operator | Specific operational actions in named production accounts or services | Time-bound elevation, ticket or change reference, and approval required |
| Security Analyst | Read access to security findings, logs, and monitoring tools | No production security-control changes unless separately approved |
| Application Owner | Configuration and user/role administration for an owned application | Cannot approve their own high-risk access request |
| IAM Administrator | Identity platform and entitlement administration | Separate administrative identity, phishing-resistant MFA, monitored privileged activity |
| Emergency Administrator | Minimum emergency permissions for declared incidents | Break-glass use only, monitored, time-limited where possible, and reviewed afterwards |

The actual role catalogue must be developed with HR, business managers, application owners, data owners, and Security. This table is a starting model, not a claim that these roles already exist at TechCorp.

### 6.2 Least privilege and attribute-based controls

RBAC provides a manageable baseline, but role membership alone may be too broad for a global enterprise. Use selected **Attribute-Based Access Control (ABAC)** or resource-level policies to narrow access where justified.

Examples of trusted attributes include department, business unit, country, project, environment, and data ownership. Use these only where the attribute has a reliable source and a clear policy purpose.

Controls should include:

- Grant only the actions and resources necessary for the job.
- Separate read, write, delete, administration, and approval permissions where practical.
- Restrict production access separately from development and test access.
- Apply time-bound or just-in-time elevation for high-risk tasks.
- Require a documented business reason and appropriate approval for exceptions.
- Review role permissions and remove unused or excessive entitlements.

### 6.3 Role ownership, approvals, and separation of duties

- Assign an accountable owner to each business role and high-risk entitlement.
- Require manager approval for business need and application/data-owner approval for sensitive resource access.
- Prevent a requester from approving their own high-risk access.
- Identify incompatible permission combinations, especially in finance, security administration, and production operations.
- Record the request, justification, approver, scope, start time, and expiry for exceptional access.
- Escalate conflicts that cannot be prevented technically to a documented compensating-control process.

### 6.4 Access reviews and recertification

Conduct periodic access reviews based on risk and business criticality. High-risk and privileged access should be reviewed more frequently than standard low-risk access.

Reviewers should confirm:

1. The user still works for the organisation or has a valid contract.
2. The assigned role still matches current responsibilities.
3. Sensitive or privileged entitlements remain necessary.
4. Temporary access has expired or has a justified extension.
5. Dormant, duplicate, orphaned, or unused accounts are investigated and removed where appropriate.

Record review decisions and verify that revoked access is actually removed from target systems.

### 6.5 MFA and authentication controls

- Require MFA for workforce access to corporate applications and cloud environments, consistent with the scenario's requirement.
- Prefer phishing-resistant methods, such as FIDO2 security keys or passkeys, for administrators and high-risk access where supported.
- Provide secure recovery and alternate authentication methods to reduce account lockout without weakening identity verification.
- Apply risk-based or conditional access using approved signals such as sign-in risk and device compliance. A country value alone must not be treated as proof of malicious activity because TechCorp operates globally.
- Require step-up authentication for sensitive actions and privileged elevation.
- Use workload identities and cloud roles for applications and automation; do not attempt to solve non-human access with employee MFA.

### 6.6 SSO and user experience

Use SSO for connected applications to reduce repeated credential entry and centralise authentication policy. SSO improves the sign-in experience, but it does not automatically grant access to every connected application. Each application must still enforce its own authorisation rules and receive only the required user and group information.

## 7. Audit Logging, Monitoring, and Incident Response

Centralise identity and access events so that IAM operations and Security Operations can detect failures, investigate suspicious activity, and demonstrate control effectiveness.

| Event category | Examples to record or monitor | Operational response |
|---|---|---|
| Identity lifecycle | Account creation, attribute change, disablement, deletion, and de-provisioning result | Detect unexpected changes and failed lifecycle actions |
| Group and entitlement changes | Role assignment, group membership, permission change, approval, and revocation | Identify unauthorised or excessive access changes |
| Authentication | Successful and failed sign-ins, MFA challenges, recovery, and risky sign-in events | Investigate abnormal sign-in patterns and possible account compromise |
| Privileged access | Administrator sign-in, elevation, break-glass activation, and sensitive actions | Alert, investigate, and require post-use review |
| Provisioning integration | SCIM/API errors, retries, delayed updates, and reconciliation differences | Escalate failures before stale access persists |
| Cloud activity | Management-plane activity and changes to identity or resource policies | Investigate unauthorised configuration or access changes |

Send relevant events to a central logging or SIEM platform with appropriate access restrictions, time synchronisation, retention, and integrity controls. Define alert ownership and response procedures; logging without review or response does not provide effective monitoring.

## 8. Optional Reference Implementation — AWS Workforce Access

The TechCorp scenario does not confirm AWS as its cloud provider. The following is an **optional AWS-specific mapping** if discovery confirms that TechCorp uses AWS. It is not a requirement to replace an existing enterprise IdP or HR platform.

### 8.1 Identity and access flow

- Retain the approved corporate IdP as the workforce authentication authority where it already exists.
- Integrate the IdP with AWS IAM Identity Center for workforce access to AWS accounts and supported applications.
- Provision users and groups from an external IdP using SCIM where supported. Confirm the external IdP's de-provisioning behaviour and test it; SCIM behaviour can vary by IdP implementation.
- Assign groups to AWS accounts through AWS IAM Identity Center permission sets rather than maintaining routine direct user-to-account assignments.
- Use temporary role credentials for workforce access. Avoid permanent IAM user access keys for routine human administration.
- Enforce MFA at the corporate external IdP when it is the identity source for IAM Identity Center. Verify MFA policy, recovery, and privileged step-up controls at that IdP.

### 8.2 AWS least-privilege controls

- Create separate permission sets for read-only, developer, operator, security, and administrative tasks.
- Scope each permission set to the accounts, services, resources, and environments required.
- Use short, task-appropriate session durations and separate privileged roles.
- Use AWS Organizations Service Control Policies (SCPs) as organisation-level guardrails. An SCP limits the maximum permissions available in member accounts; it does not grant permissions by itself. Identity-based or resource-based policies are still required to grant access.
- Use resource policies, conditions, and tags to constrain access further where appropriate.
- Validate IAM policies before deployment using IAM Access Analyzer policy validation and review findings before release.
- Use IAM Access Analyzer findings where applicable to identify external access and unused access. Confirm the analyser type, scope, service limitations, and cost before relying on it as an enterprise-wide control; it does not replace application-level access reviews or an IGA process.
- Protect emergency access separately, alert on use, and perform post-event review.

### 8.3 AWS integration and operational notes

When IAM Identity Center uses an external identity provider, the external IdP manages MFA. Users and groups must also be provisioned into IAM Identity Center before they can be assigned to AWS accounts or applications. SCIM provisioning and de-provisioning behaviour must be validated with the chosen IdP. Maintain an urgent offboarding path and reconciliation process rather than assuming a single SCIM event immediately removes every active session and downstream permission.

## 9. Business Process Alignment and Expected Benefits

| TechCorp process or objective | Proposed IAM capability | Expected benefit |
|---|---|---|
| Hiring and onboarding | HR-driven provisioning and governed role mapping | Faster and more consistent employee readiness |
| Internal transfers | Attribute updates and entitlement recalculation | Less manual work and reduced privilege accumulation |
| Employee departure | Central disablement, session revocation where supported, and downstream de-provisioning | Smaller window of unauthorised access risk |
| Daily application access | SSO and MFA | Simpler sign-in experience with stronger authentication |
| Sensitive resource access | RBAC, least privilege, approvals, and selected ABAC/resource policies | Better alignment between access and business need |
| Privileged operations | Separate administrative roles, step-up authentication, and time-bound elevation | Reduced exposure from standing privileges |
| Global operations | Central standards with governed regional attributes and local review | Consistent controls while allowing valid local requirements |
| Security assurance | Central logging, monitoring, access reviews, and reconciliation | Better auditability and faster detection of access-control failures |

## 10. Implementation Roadmap

Implement the design in phases. Confirm dependencies and prove controls in a pilot before scaling globally.

| Phase | Main activities | Exit criteria |
|---|---|---|
| 0. Discovery and baseline | Inventory HR sources, IdP, applications, cloud accounts, worker types, role owners, data sensitivity, and regional requirements | Approved system inventory, owners, assumptions, and baseline risks |
| 1. Identity and governance foundation | Agree identity data model, source-of-truth rules, role ownership, approval model, SoD conflicts, and access-review policy | Approved identity standards and governance model |
| 2. Pilot integration | Connect a representative HR/workforce source, corporate IdP, and a small set of applications; test SSO and provisioning | Pilot identities and access changes work end-to-end with audit evidence |
| 3. Lifecycle automation | Implement joiner, mover, and leaver workflows, non-employee expiry, failure handling, and reconciliation | Successful JML tests, including failed-connector and urgent-offboarding scenarios |
| 4. Access control hardening | Implement RBAC, least privilege, sensitive-access approvals, MFA, privileged access, and access reviews | Role permissions approved, high-risk access tested, and review process operational |
| 5. Monitoring and phased rollout | Integrate relevant logs with Security Operations; roll out by application or business unit; train support teams | Monitoring owners, incident runbooks, support processes, and rollout acceptance in place |
| 6. Continuous improvement | Review metrics, tune roles, remove unused access, test integrations, and refresh policies | Regular control reviews and an owned improvement backlog |

## 11. Success Measures and Acceptance Criteria

Establish a baseline during discovery and set measurable targets with TechCorp's stakeholders. Do not invent targets before the current environment and operational constraints are understood.

| Measure | What it demonstrates |
|---|---|
| Median and high-percentile joiner provisioning time | Whether new workers receive approved access on time |
| Mover completion rate and obsolete-access removal rate | Whether old permissions are removed when responsibilities change |
| Leaver de-provisioning completion time | How quickly access is removed after an approved termination event |
| Failed provisioning/de-provisioning events and mean time to resolve | Whether integration failures are visible and remediated |
| Percentage of workforce covered by enforced MFA | Coverage of the required authentication control |
| Percentage of privileged access using approved, time-bound elevation | Reduction of standing privileged access |
| Access-review completion and remediation rate | Whether managers and owners are reviewing and acting on access decisions |
| Number of orphaned, dormant, or excessive entitlements | Whether access hygiene is improving |
| Policy validation findings and remediation rate | Whether access policies are reviewed before deployment |

**Minimum acceptance tests**

- A valid joiner event provisions only the approved baseline access at the effective start time.
- A mover event removes no-longer-justified access and grants new access only after required approval.
- A leaver event disables the primary identity, triggers downstream revocation, and produces evidence of completion or an alert for unresolved systems.
- A simulated connector failure is detected, retried or escalated, and reconciled.
- A user without the required role or resource entitlement is denied access even after successful authentication.
- MFA is required according to the approved policy, and privileged access receives the stronger controls defined by TechCorp.
- A high-risk access request cannot be self-approved and creates an auditable record.
- Security Operations can investigate identity, provisioning, and privileged-access events using central logs.

## 12. Key Risks and Mitigations

| Risk | Potential impact | Proposed mitigation |
|---|---|---|
| Inaccurate HR or worker attributes | Incorrect role assignment or inappropriate access | Data ownership, validation, exception queues, and periodic source-data review |
| SCIM/API integration failure | Stale or incomplete access changes | Retry, alerting, reconciliation, application owner escalation, and urgent revocation procedure |
| Role design becomes too broad or fragmented | Excessive access or unmanageable role sprawl | Role owners, least-privilege design, role-mining/usage review, and periodic recertification |
| Long-lived or standing privileged access | Greater impact if an account is compromised | Separate admin identities, phishing-resistant MFA, time-bound elevation, and monitoring |
| Legacy application lacks automated provisioning | Manual access errors and delayed offboarding | Named application owner, controlled manual workflow, evidence, SLA, and periodic testing |
| Regional legal requirements differ | Non-compliant processing or inappropriate data access | Local Legal, Privacy, HR, and Compliance review before regional rollout |
| Emergency process is overused | Bypass of normal access governance | Restricted break-glass procedure, alerting, time limits where possible, and mandatory post-event review |
| Non-human credentials are unmanaged | Persistent access from abandoned workloads or exposed secrets | Workload identity ownership, short-lived credentials, secrets management, and retirement process |

## 13. Governance and Operational Ownership

Successful IAM implementation requires clear accountability.

| Stakeholder | Primary responsibility |
|---|---|
| HR / Workforce Operations | Accuracy and authorisation of workforce status and attributes |
| IAM Product / Platform Owner | IAM platform operation, lifecycle workflows, integrations, and control health |
| Corporate IdP Team | Authentication, SSO, MFA, federation, and identity-source configuration |
| Business Manager | Confirmation of job-related access need and mover information |
| Application Owner | Application role design, entitlement approval, and downstream provisioning support |
| Data Owner | Classification and approval of access to sensitive data |
| Cloud Platform Team | Cloud account structure, permission boundaries, role design, and technical guardrails |
| Security Operations | Monitoring, alert response, investigation, and evidence preservation |
| Risk / Compliance / Privacy | Regulatory interpretation, control requirements, and assurance oversight |

## 14. Optional Extension — Customer Identity (CIAM)

The training material includes a hypothetical client-portal example for GlobalTech Solutions. It does not establish that TechCorp has the same requirement. If TechCorp confirms a customer-facing portal, assess it as a separate CIAM workstream.

A CIAM design should include:

- Separate customer identity lifecycle and ownership from workforce identities.
- Strong tenant-aware authorisation so each customer can access only its own records and projects.
- Customer roles such as Project Manager, Developer, and Viewer, with permissions approved by the relevant customer or service owner.
- SSO or federation where supported and appropriate for the customer relationship.
- A controlled access-request and approval workflow for additional permissions.
- Audit logs for customer sign-ins, role changes, access requests, and sensitive data actions.
- Security testing for cross-tenant access, insecure direct object references, and other authorisation failures.

A distinct login alone does not guarantee data separation. The portal and its APIs must enforce tenant and resource authorisation on every relevant request.

## 15. Conclusion

The proposed design makes workforce identity lifecycle events the trigger for access changes and uses a corporate IdP as the primary authentication control point. RBAC provides understandable business-role access; least privilege, selected trusted attributes, approvals, and separation-of-duties controls constrain that access. MFA protects authentication, while logging, monitoring, access reviews, and reconciliation help verify that controls continue to work.

The most important operational requirement is that automation must be **observable and verifiable**. A workflow is not complete simply because an IAM platform sent a provisioning request. TechCorp must know whether the target application applied the change, whether a failure occurred, who owns remediation, and whether access is actually removed.

For AWS environments, IAM Identity Center, permission sets, federation, temporary credentials, AWS Organizations guardrails, and IAM Access Analyzer can support the cloud workforce access design. These AWS components are optional implementation choices and must be validated against TechCorp's actual cloud architecture and scale.

This approach aligns access with business responsibilities while reducing manual administration, privilege accumulation, and persistent access after a worker changes roles or leaves the organisation.

---

## References — AWS Official Documentation

These references support the optional AWS implementation section. They do not imply that TechCorp has confirmed AWS as its cloud provider.

1. [AWS IAM Identity Center — External identity providers](https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source-idp.html)
2. [AWS IAM Identity Center — Automatic provisioning with SCIM](https://docs.aws.amazon.com/singlesignon/latest/userguide/provision-automatically.html)
3. [AWS IAM Identity Center — Users, groups, and provisioning](https://docs.aws.amazon.com/singlesignon/latest/userguide/users-groups-provisioning.html)
4. [AWS Organizations — Service control policy examples and behaviour](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_examples.html)
5. [AWS IAM Access Analyzer — Policy validation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html)
6. [AWS IAM Access Analyzer — Findings and unused access](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-findings.html)

