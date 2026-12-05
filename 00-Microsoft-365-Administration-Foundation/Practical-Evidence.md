# Microsoft 365 Administration Foundation – Practical Evidence

### MS-102 Learning Journey | Episode 00

![Microsoft 365](https://img.shields.io/badge/Microsoft_365-0078D4?style=for-the-badge)
![MS-102](https://img.shields.io/badge/MS--102-Learning_Journey-0078D4?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-Simulation_Lab-107C10?style=for-the-badge)

**Author:** Widasun Wickramasinghe  
**Role:** Systems Engineer  
**Course:** MS-102T00-A – Microsoft 365 Administrator Essentials  
**Learning type:** Guided simulation and administrative exploration  
**Document version:** 1.0

---

## 1. Introduction

As part of my MS-102 learning journey, I explored the Microsoft 365 admin center and its administrative capabilities in a controlled training environment. This document records the interfaces I observed, the technical concepts I studied and their potential application to enterprise IT operations.

The evidence demonstrates foundational exploration, not completed production deployments or validation of every feature shown.

## 2. Learning objectives

- Understand the relationship between on-premises infrastructure and cloud administration.
- Recognize administrator authentication requirements.
- Navigate Microsoft 365 administrative features and specialized portals.
- Understand identity, licensing, collaboration, governance and operational monitoring responsibilities.
- Connect observed features to enterprise use cases.

## 3. Practical evidence

### Evidence 01 – Domain controller environment

![Domain controller environment](Screenshots/01-LON-DC1.png)

**Objective:** Identify the on-premises server environment.

**Practical observation:** The LON-DC1 desktop shows an Adatum domain administrator session and Windows Datacenter Edition.

**Technical understanding:** Active Directory Domain Services provides centralized directory and authentication services. The desktop alone does not verify directory health or synchronization.

**Enterprise application:** Assess an existing directory before planning hybrid identity integration.

---

### Evidence 02 – Domain administrator workstation

![Domain administrator workstation](Screenshots/02-LON-CL1.png)

**Objective:** Recognize a domain account session on a client.

**Practical observation:** LON-CL1 displays an Adatum administrator session.

**Technical understanding:** Domain identities can be used to access authorized domain resources. Domain join health and policy application require separate verification.

**Enterprise application:** Validate domain connectivity and delegated administration on managed workstations.

---

### Evidence 03 – Local administrator workstation

![Local administrator workstation](Screenshots/03-LON-CL2.png)

**Objective:** Distinguish local and domain identities.

**Practical observation:** LON-CL2 displays a local administrator session.

**Technical understanding:** Local accounts are managed on the device rather than through a domain identity. This does not establish the device join state.

**Enterprise application:** Manage local administrator access and evaluate Windows LAPS for supported devices.

---

### Evidence 04 – Administrator multifactor authentication

![Administrator multifactor authentication](Screenshots/04-MFA-Requirement.png)

**Objective:** Recognize privileged authentication requirements.

**Practical observation:** The sign-in interface requests multifactor authentication setup.

**Technical understanding:** MFA adds identity verification beyond a password. The prompt does not establish successful registration or the policy responsible.

**Enterprise application:** Protect administrative accounts with strong authentication and tested access policies.

---

### Evidence 05 – Microsoft 365 admin center

![Microsoft 365 admin center](Screenshots/05-Admin-Center-Dashboard.png)

**Objective:** Explore centralized tenant administration.

**Practical observation:** The Contoso Electronics dashboard and administrative navigation are visible.

**Technical understanding:** The admin center provides centralized access to users, subscriptions, settings and service operations.

**Enterprise application:** Use the dashboard as a starting point for daily tenant administration.

---

### Evidence 06 – Organization overview

![Organization overview](Screenshots/06-Organization-Overview.png)

**Objective:** Interpret tenant dashboard indicators.

**Practical observation:** The dashboard shows 33 active users, 40/40 Microsoft 365 licenses, 20 active users across apps, 437 total agents and no reported Copilot usage yet.

**Technical understanding:** License allocation, usage and agent inventory are distinct metrics. Agent count does not establish active use or licensing.

**Enterprise application:** Review utilization and investigate unexpected inventory before making licensing decisions.

---

### Evidence 07 – Service health and top actions

![Service health and top actions](Screenshots/07-Service-Health-Overview.png)

**Objective:** Recognize operational health indicators.

**Practical observation:** Three services show issues: Exchange Online (one advisory), Microsoft 365 suite (four advisories) and Microsoft Purview (one advisory). No incidents are listed for these services in the captured view.

**Technical understanding:** Advisories and incidents provide different operational signals. A dashboard warning does not prove that every user is affected.

**Enterprise application:** Check service health before escalating widespread email or collaboration problems.

---

### Evidence 08 – User administration

![User administration](Screenshots/08-User-Management.png)

**Objective:** Identify identity lifecycle navigation.

**Practical observation:** Active users, Contacts, Guest users and Deleted users are visible.

**Technical understanding:** User identities, mail contacts and guest identities serve different purposes. Deleted users may be recoverable within applicable retention limits.

**Enterprise application:** Implement approved onboarding, external collaboration and offboarding workflows.

---

### Evidence 09 – Copilot administration

![Copilot administration](Screenshots/09-Copilot-Administration.png)

**Objective:** Identify AI administration controls.

**Practical observation:** Overview, Connectors, Prompts, Settings and Cost management are visible.

**Technical understanding:** AI administration involves access, configuration, connected data and applicable consumption governance.

**Enterprise application:** Review data permissions and pilot readiness before enabling AI capabilities.

---

### Evidence 10 – AI agent administration

![AI agent administration](Screenshots/10-Agent-Administration.png)

**Objective:** Recognize agent governance features.

**Practical observation:** Overview, All agents, Agent map, Deleted agents, Tools and Settings are visible.

**Technical understanding:** Agent inventory, ownership, tools and lifecycle controls support AI governance. Availability depends on licensing and configuration.

**Enterprise application:** Review agent permissions and ownership before approving business automation.

---

### Evidence 11 – Application administration

![Application administration](Screenshots/11-Apps-Administration.png)

**Objective:** Identify the centralized Apps area.

**Practical observation:** The Apps menu displays Overview.

**Technical understanding:** Application administration supports visibility into organizational applications and applicable management capabilities.

**Enterprise application:** Review approved applications and deployment requirements.

---

### Evidence 12 – Teams and groups

![Teams and groups](Screenshots/12-Teams-and-Groups.png)

**Objective:** Identify collaboration administration options.

**Practical observation:** Active teams and groups, Policies, Deleted groups and Shared mailboxes are visible.

**Technical understanding:** Groups support access or collaboration depending on type; shared mailboxes support delegated email access.

**Enterprise application:** Provision departmental collaboration resources and shared support mailboxes.

---

### Evidence 13 – Administrative roles and units

![Administrative roles and units](Screenshots/13-Roles-and-Administrative-Units.png)

**Objective:** Recognize administrative delegation options.

**Practical observation:** Role assignments and Administrative units are visible.

**Technical understanding:** Role-based access control supports least privilege; administrative units scope supported directory operations.

**Enterprise application:** Delegate supported user administration to regional IT teams without unnecessary tenant-wide privilege.

---

### Evidence 14 – Resource administration

![Resource administration](Screenshots/14-Resources.png)

**Objective:** Identify organizational resource management.

**Practical observation:** Rooms and equipment and Sites are visible.

**Technical understanding:** Resource mailboxes support scheduling; sites support collaboration and content management.

**Enterprise application:** Provide meeting-room booking and departmental collaboration sites.

---

### Evidence 15 – Microsoft Marketplace

![Microsoft Marketplace](Screenshots/15-Marketplace.png)

**Objective:** Recognize product discovery and procurement options.

**Practical observation:** The Marketplace displays Microsoft Copilot and Microsoft Agent 365 product offers.

**Technical understanding:** Marketplace supports discovery and purchase of applicable products. An offer does not establish entitlement.

**Enterprise application:** Evaluate licensing, business requirements and procurement approvals before purchasing.

---

### Evidence 16 – Billing and licensing

![Billing and licensing](Screenshots/16-Billing-and-Licensing.png)

**Objective:** Identify subscription and financial administration options.

**Practical observation:** Your products, Licenses, License requests, Bills and payments, Billing accounts, Payment methods, Billing notifications, Pay-as-you-go and Cost Management are visible.

**Technical understanding:** License assignments and subscription commitments are distinct. Removing an assignment does not automatically reduce charges.

**Enterprise application:** Review license utilization, renewal terms and consumption costs with Finance.

---

### Evidence 17 – Microsoft support

![Microsoft support](Screenshots/17-Support.png)

**Objective:** Identify escalation and support governance options.

**Practical observation:** Help and support, View service requests, Customer Lockbox Requests and Microsoft Surface support are visible.

**Technical understanding:** Support requests provide escalation channels; Customer Lockbox supports approval controls for applicable Microsoft support access scenarios.

**Enterprise application:** Track service escalations and review eligible support access requests.

---

### Evidence 18 – Organization settings

![Organization settings](Screenshots/18-Organization-Settings.png)

**Objective:** Recognize tenant-wide configuration areas.

**Practical observation:** Domains, Search and intelligence, Org settings, Microsoft 365 Backup, Integrated apps, Viva, Partner relationships and Microsoft Edge are visible.

**Technical understanding:** Tenant configuration can affect identity, application access, recovery and organization-wide experiences.

**Enterprise application:** Verify domains, review partner permissions and evaluate backup requirements under change control.

---

### Evidence 19 – Deployment and setup

![Deployment and setup](Screenshots/19-Setup.png)

**Objective:** Identify deployment planning resources.

**Practical observation:** Guided setup, Onboarding health, Training resources, Migration resources and Deployment assistance are visible.

**Technical understanding:** Deployment planning includes readiness, migration, user enablement and validation.

**Enterprise application:** Plan a phased Microsoft 365 rollout with pilot users and documented acceptance criteria.

---

### Evidence 20 – Reports and health

![Reports and health](Screenshots/20-Reports-and-Health.png)

**Objective:** Recognize operational reporting and monitoring capabilities.

**Practical observation:** Reports includes Adoption Score, Usage and Organizational messages. Health includes Service health, Windows release health, Message center, Product feedback, Network connectivity and Software updates.

**Technical understanding:** Usage reporting supports adoption assessment; health and change notifications support operational readiness.

**Enterprise application:** Review service advisories, upcoming changes and connectivity when investigating operational issues.

---

### Evidence 21 – Specialized admin centers

![Specialized admin centers](Screenshots/21-Specialized-Admin-Centers.png)

**Objective:** Identify workload-specific administration portals.

**Practical observation:** Security, Microsoft Purview, Microsoft Intune, Identity, Azure, Exchange, SharePoint, Teams, Power Platform and All admin centers are visible.

**Technical understanding:** Specialized portals provide workload-specific management; access and capabilities depend on roles, licensing and configuration.

**Enterprise application:** Route identity, endpoint, messaging, compliance and security tasks to the appropriate administrative portal.

---

## 4. Evidence validation and limitations

| Activity | Evidence status |
|---|---|
| Lab desktop sessions | Observed |
| Administrator MFA registration prompt | Observed; registration outcome not verified |
| Microsoft 365 admin center access | Observed |
| Dashboard and administrative menus | Explored |
| Individual feature configuration and testing | Not established by this evidence |
| Enterprise solution implementation | Proposed future exercises |

## 5. Security and publication considerations

Public evidence must exclude passwords, authentication secrets, sensitive tenant identifiers and confidential information. Only screenshots permitted for publication by the training provider should be included. Dashboard values are point-in-time training environment observations, not production metrics.

## 6. Key learning outcomes

This exploration helped me understand Microsoft 365 as an integrated administration platform spanning identity, productivity, collaboration, licensing, security, compliance and operational governance. I also learned to distinguish administrative visibility from verified configuration outcomes.

My next objective is to implement and validate these concepts through further simulation labs and independent PunchiLab exercises.

## 7. Official learning resources

- [Microsoft 365 administration](https://learn.microsoft.com/en-us/microsoft-365/admin/)
- [Microsoft Entra](https://learn.microsoft.com/en-us/entra/)
- [MS-102 exam](https://learn.microsoft.com/en-us/credentials/certifications/exams/ms-102/)

---

[Return to Episode 00](README.md) | [Technical Reference Guide](Admin-Center-Overview.md) | [Enterprise Scenarios](Enterprise-Scenarios.md) | [Screenshot directory](Screenshots/) | [MS-102 Learning Journey](../README.md)

> Understand → Implement → Verify → Troubleshoot → Document → Share
