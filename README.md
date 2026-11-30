# TCS Cybersecurity – IAM Developer Job Simulation

**Identity & Access Management (IAM): Enterprise Strategy, Solution Design & Implementation**  
*A TATA Consultancy Services (TCS) Cybersecurity Job Simulation on Forage*

> This repository documents a simulated enterprise IAM engagement for **TechCorp Enterprises**. It contains learning notes, an IAM readiness assessment framework, a proposed IAM solution design, and a platform implementation plan. No production environment was accessed or changed.

## Project overview

In this simulation, the role is an **Identity and Access Management (IAM) Developer** within TCS's cybersecurity consulting team. The client scenario, TechCorp Enterprises, is described as a global technology conglomerate operating in more than 100 countries and employing over 150,000 people.

The simulation asks the learner to assess IAM readiness, design solutions aligned with business needs, and plan implementation of an IAM platform. The two primary client focus areas are:

1. **User lifecycle management** — improve onboarding and offboarding, secure provisioning and de-provisioning, and reduce manual effort and human error.
2. **Access control mechanisms** — strengthen access to critical data and systems through RBAC, least privilege, and MFA.

The proposed design is platform-agnostic at the enterprise level. AWS services appear only as an optional reference implementation where an AWS environment is in scope; the simulation does not confirm TechCorp's actual cloud provider, HR platform, or identity provider.

## Simulation tasks

| Task | Focus | Documentation |
|---|---|---|
| Intro & Scenario | Role, client context, and objectives | [00 – Intro & Scenario](docs/00-intro-and-scenario.md) |
| Task 1 | Explore IAM fundamentals | [01 – IAM Fundamentals](docs/01-iam-fundamentals.md) |
| Task 2 | Assess TechCorp's readiness for IAM implementation | [02 – IAM Strategy Assessment](docs/02-iam-strategy-assessment.md) |
| Task 3 | Design security solutions tailored to TechCorp's needs | [03 – Custom IAM Solutions](docs/03-custom-iam-solutions.md) |
| Task 4 | Develop an IAM platform implementation plan | [04 – Platform Integration](docs/04-platform-integration.md) |

## Key deliverables

- **IAM solution design:** [TechCorp IAM Solution Design](deliverables/TechCorp_IAM_Solution_Design.md)
- **Implementation plan presentation:** [TechCorp IAM Platform Implementation Plan (PPTX)](deliverables/TechCorp_IAM_Platform_Implementation_Plan.pptx)
- **Presentation preview:** [View slide preview](deliverables/TechCorp_IAM_Platform_Implementation_Plan_Preview.png)

The implementation presentation contains five slides covering the target architecture, delivery roadmap, integration challenges, testing and quality assurance, delivery resources, governance, and success metrics.

## Proposed solution at a glance

```mermaid
flowchart TD
    HR[Authoritative HR / Workforce Source] --> IGA[Identity Governance & Lifecycle Workflows]
    IGA --> IDP[Corporate Identity Provider]
    IGA --> PROV[Provisioning Connectors]
    IDP -->|SSO / Federation / MFA| APPS[Enterprise Applications]
    PROV --> APPS
    IGA --> CLOUD[Cloud Workforce Access]
    APPS --> LOG[Central Audit & Monitoring]
    CLOUD --> LOG
    IDP --> LOG
    IGA --> LOG
    LOG --> SIEM[Security Operations / SIEM]
```

**Core design principles:**

- Joiner–Mover–Leaver (JML) lifecycle automation.
- RBAC as the governed access baseline, supported by least privilege and selected trusted attributes where needed.
- Central authentication through a corporate IdP, using SSO and MFA where supported.
- Controlled privileged access, separation of duties, and periodic access reviews.
- SCIM, APIs, federation, or managed adapters based on application integration capability.
- Audit logging, monitoring, reconciliation, and exception handling.
- Phased rollout with pilot validation before enterprise-wide expansion.

## Skills practiced

- IAM fundamentals: digital identity, authentication, authorisation, SSO, and least privilege.
- IAM strategy assessment and business requirements analysis.
- User lifecycle management: onboarding, internal transfer, and offboarding.
- RBAC, ABAC concepts, MFA, access governance, and privileged access controls.
- Enterprise integration patterns: SAML, OpenID Connect (OIDC), SCIM, APIs, and legacy application integration.
- IAM architecture and implementation planning.
- Testing, quality assurance, rollout planning, monitoring, and success metrics.
- Technical documentation and security design reasoning.

## Repository structure

```text
TCS-IAM-Developer-Job-Simulation/
├── README.md
├── docs/
│   ├── 00-intro-and-scenario.md
│   ├── 01-iam-fundamentals.md
│   ├── 02-iam-strategy-assessment.md
│   ├── 03-custom-iam-solutions.md
│   └── 04-platform-integration.md
├── deliverables/
│   ├── TechCorp_IAM_Solution_Design.md
│   ├── TechCorp_IAM_Platform_Implementation_Plan.pptx
│   └── TechCorp_IAM_Platform_Implementation_Plan_Preview.png
└── assets/
    └── screenshots/
        └── ... task reference screenshots ...
```

## Important design assumptions

This is a learning simulation, not a verified assessment of a real company's environment. The scenario does not specify TechCorp's actual HRIS, IdP, application inventory, cloud provider, or regulatory obligations. The solution document therefore identifies these as discovery items instead of treating them as confirmed facts.

AWS IAM Identity Center, AWS Organizations, permission sets, IAM roles, and Service Control Policies are discussed as an **optional AWS reference implementation**, not as mandatory components of TechCorp's target architecture.

## Simulation disclaimer

This repository documents a fictional/simulated case study completed for learning purposes. No real employees were targeted, no actual credentials were collected, no malware was deployed, and no production systems were accessed or modified.
