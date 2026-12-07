# SailPoint IdentityIQ (IIQ 8.2) & Microsoft Entra ID — Enterprise JML & ICAM Lab
An end-to-end Identity Governance and Administration (IGA) and Identity & Access Management
(IAM) lab environment built from scratch to simulate enterprise Joiner-Mover-Leaver (JML)
lifecycles, RBAC/SoD governance, and hybrid cloud provisioning.
**Author:** Mohammed Azharuddin
**LinkedIn:** [linkedin.com/in/mohammed-azharuddin-65b77b253](https://www.linkedin.com/in/
mohammed-azharuddin-65b77b253)
**Target Roles:** IAM / ICAM Engineer | SailPoint IdentityIQ Developer | IAM Technical
Analyst
---
## Architecture Overview
```text
[Authoritative HR CSV] ──▶ [SailPoint IIQ 8.2 (Tomcat 9 / JVM 2GB)] ──▶ [MySQL 8 Backend
(spt_identity)]
│
▼
[JML Lifecycle Events & BeanShell Rules]
│
▼
[Microsoft Entra ID / Graph API (OAuth 2.0)]
```
### Lab Infrastructure Stack
* **IGA Engine:** SailPoint IdentityIQ (IIQ 8.2)
* **Application Server:** Apache Tomcat 9 (JVM Heap tuned via `setenv.bat` to `-Xms1024m -
Xmx2048m`)
* **Database Backend:** MySQL (Schema inspection via `spt_identity`, Hibernate cache
management)
* **Cloud Directory & Automation:** Microsoft Entra ID (Azure AD), Microsoft Graph API
(`client_credentials` OAuth 2.0 flow), PowerShell
---
## Repository Structure
* **`/01-infrastructure-and-tuning`** — Tomcat 9 deployment, MySQL setup, JVM heap optimization
for 16GB host constraints, and `iiq encrypt` keystore diagnostics.
* **`/02-jml-department-mover-rca`** — Root Cause Analysis (RCA) of a multi-session debugging
effort resolving Mover workflow failures caused by unmapped `department` attributes in IIQ 8.2
`ObjectConfig`.
* **`/03-nhi-and-rbac-governance`** — Authoritative HR CSV ingestion, birthright RBAC role
assignment, Separation of Duties (SoD) policy enforcement, and JSON Non-Human Identity (NHI)
modeling.
* **`/04-entra-graph-api-automation`** — Headless Service Principal configuration and
PowerShell Graph API scripts for Joiner provisioning, Rehire reactivation, and Severity-1
Leaver containment (`revokeSignInSessions`).
---
## Key Engineering Highlights
* **Full JML Lifecycle Execution:** Built and validated complete Joiner (onboarding 5 test
identities), Mover (department transfer/promotion), and Leaver (termination and access
revocation) workflows.
* **Tier 2/3 Root Cause Diagnostics:** Combined IIQ Debug Console (`/debug`), IIQ Console CLI
(`iiq console`), and direct MySQL queries (`spt_identity`) to isolate schema mapping gaps from
application-layer workflow triggers.
* **Zero-Trust Cloud Containment:** Automated offboarding via Microsoft Graph API to
immediately revoke active refresh tokens, disable accounts, and strip security group
memberships without privilege creep.
