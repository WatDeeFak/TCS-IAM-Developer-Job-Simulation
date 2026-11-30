# Task 1 — Explore IAM Fundamentals

[← Back to repository](../README.md)

## Objective

Build a working understanding of IAM concepts and why they matter to cybersecurity in modern enterprises.

## IAM services described in the TCS learning material

The Task 1 material describes several IAM service areas offered by TCS:

- **IAM readiness assessment:** evaluate an organisation's readiness and establish a foundation for an IAM strategy.
- **IAM solution design:** design IAM solutions around business processes and security requirements.
- **IAM platform implementation:** support implementation of an IAM platform and secure access to digital resources.
- **Single Sign-On (SSO) integration:** simplify authentication across connected applications.
- **Access governance and compliance:** establish access-control policies, RBAC, and access reviews to support compliance.
- **Identity as a Service (IDaaS):** simplify identity management in cloud environments.
- **Managed IAM services:** provide ongoing monitoring, maintenance, incident response, and security updates.

The material identifies expertise, customisation, security, compliance, and innovation as reasons clients may choose TCS for IAM services.

## Key IAM concepts

### Digital identity

A digital identity represents a user or entity in a system, application, or network. It may include a unique identifier and attributes such as username, employee identifier, department, or job role.

### Authentication

Authentication verifies the identity of a user or system. Common methods include passwords, Multi-Factor Authentication (MFA), and biometric authentication.

### Authorisation

Authorisation determines which resources or actions an authenticated identity is permitted to access. It is commonly implemented through roles, permissions, policies, or access-control lists.

### Single Sign-On (SSO)

SSO allows a user to authenticate once and access multiple connected applications without repeatedly entering credentials. SSO improves the sign-in experience, but it does **not** automatically grant permission to every connected application. Each application must still enforce authorisation.

### Least-privilege principle

Least privilege means granting only the minimum access required to perform an approved job function. It reduces the impact of mistakes, misuse, and compromised accounts.

## Why IAM matters in enterprise security

The learning material connects IAM with:

- Identity verification before access is granted.
- Access control after identity verification.
- Mitigation of insider threats and misuse of excessive privileges.
- Compliance and auditing, including the need to track user activity.
- Secure collaboration with partners, suppliers, and customers.
- Data protection, user experience, and adaptability as organisations adopt cloud services and remote work.

## Practical distinctions

| Concept | Main question | Example |
|---|---|---|
| Digital identity | Which identity is represented in the system? | Employee ID and user attributes |
| Authentication | Is this user or system who it claims to be? | Password plus MFA |
| Authorisation | What is this identity allowed to do? | Read-only access to a project repository |
| SSO | Can one authentication session be used across connected apps? | Accessing email and an intranet after one sign-in |
| Least privilege | Is the granted access limited to what is necessary? | Developer access to non-production resources, not default production administration |

## Key takeaway

IAM combines identity, authentication, authorisation, and governance. A successful login proves identity; it does not by itself prove that the user should be allowed to access every resource.

## Learning-material screenshots

![TCS IAM services](../assets/screenshots/task-1-iam-services.png)

![Key concepts of IAM](../assets/screenshots/task-1-key-iam-concepts.png)

![IAM security in modern enterprises](../assets/screenshots/task-1-iam-in-enterprises.png)
