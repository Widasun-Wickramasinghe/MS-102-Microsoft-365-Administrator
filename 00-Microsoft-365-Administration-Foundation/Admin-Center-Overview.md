# Microsoft 365 Admin Center – Technical Reference Guide

### MS-102 Learning Journey | Episode 00

![Microsoft 365](https://img.shields.io/badge/Microsoft_365-0078D4?style=for-the-badge)
![MS-102](https://img.shields.io/badge/MS--102-Foundation-0078D4?style=for-the-badge)
![Documentation](https://img.shields.io/badge/Technical-Reference-107C10?style=for-the-badge)

**Author:** Widasun Wickramasinghe  
**Role:** Systems Engineer  
**Environment:** Microsoft 365 Administrator Essentials – Simulation Lab  
**Document Version:** 1.0

---

## 1. Introduction

The Microsoft 365 admin center provides a centralized
administrative interface for managing organizational
identities, subscriptions, collaboration services,
applications, organizational settings, service health,
and other enterprise administrative responsibilities.

This reference guide documents the administrative
menus and submenus observed during my MS-102
foundation learning exercise.

The purpose is to understand the relationship between
administrative capabilities and real-world enterprise
business requirements.

The practical scenarios in this guide are illustrative
use cases, not completed implementations.

Administrative features may vary according to licensing,
permissions, tenant configuration, and Microsoft
service updates.

---

## 2. Administrative Access

**Portal:** https://admin.microsoft.com/

Microsoft 365 administrative access is controlled
through Microsoft Entra identities and administrative
role assignments.

### Security Best Practices

- Use dedicated administrative accounts.
- Enforce strong multifactor authentication.
- Apply least-privilege administrative roles.
- Use Privileged Identity Management where appropriate.
- Review administrative access regularly.
- Monitor administrative activities.
- Maintain protected emergency access accounts.

Global Administrator permissions should not be used
for routine tasks when a less privileged role is sufficient.

---

## 3. Home – Administrative Dashboard

### Foundation

The Home dashboard provides a centralized overview
of organizational activities and administrative priorities.

### Key Capabilities

| Feature | Administrative Purpose |
|---|---|
| User licenses breakdown | Review user and licensing indicators |
| Microsoft 365 usage | Understand service utilization |
| Copilot activity | Review AI adoption indicators |
| Agent activity | Review available agent inventory indicators |
| Top actions | Identify administrative recommendations |
| Service health | Identify reported service issues |
| User health | Review reported account issues |
| Domain health | Review domain configuration status |

### Enterprise Scenario

An administrator begins the working day by reviewing
service advisories, user account issues, licensing
requirements, and organizational recommendations.

### Security Consideration

Dashboard indicators should be validated against
detailed reports before making configuration changes.

---

## 4. Users

The Users section supports organizational identity
and user lifecycle administration.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Active users | Manage organizational user accounts and licenses | Create an account for a new employee |
| Contacts | Manage organizational mail contacts | Add an external supplier to the address book |
| Guest users | Review external collaboration identities | Manage contractor access |
| Deleted users | Review and restore eligible deleted accounts | Recover an accidentally deleted employee account |

### Administrative Responsibilities

- Employee onboarding and offboarding
- Password management
- License assignment
- User account recovery
- Guest access management
- Identity lifecycle governance

### Security Consideration

User deletion and license removal must be coordinated
with mailbox, OneDrive, retention, and business
continuity requirements.

External identities should be reviewed regularly.

---

## 5. Copilot

The Copilot section supports administration and
governance of Microsoft 365 AI capabilities.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Overview | Review Copilot readiness and adoption | Assess organizational AI deployment |
| Connectors | Manage connections to supported organizational data sources | Make approved enterprise knowledge discoverable |
| Prompts | Review or manage available prompt-related capabilities | Support approved departmental AI workflows |
| Settings | Configure available Copilot administrative controls | Apply organizational AI policies |
| Cost management | Review applicable AI consumption and costs | Monitor departmental AI expenditure |

### Enterprise Scenario

An organization introduces Microsoft 365 Copilot
to improve employee productivity while maintaining
appropriate data access and governance controls.

### Security Consideration

Copilot deployment should be accompanied by
permission reviews, information protection,
data governance, and user awareness.

AI capabilities do not replace existing access
control and data protection responsibilities.

---

## 6. Agents

The Agents section provides administrative
capabilities for discovering and governing AI agents.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Overview | Review agent-related administrative information | Assess organizational agent adoption |
| All agents | Review available agent inventory | Identify agents used by business departments |
| Agent map | Explore available agent relationships and visibility | Understand the organizational agent landscape |
| Deleted agents | Review deleted agent records where supported | Investigate an agent lifecycle change |
| Tools | Review supported tools associated with agents | Evaluate access to enterprise capabilities |
| Settings | Configure available agent governance controls | Establish organizational agent policies |

### Enterprise Scenario

A company introduces AI agents to assist with
internal IT support and employee knowledge retrieval.

Administrators need to understand which agents exist,
what resources they can access, and how they are governed.

### Security Consideration

Agent permissions, data access, tool access,
ownership, lifecycle, and consumption should
be governed according to organizational policy.

---

## 7. Apps

The Apps section provides an entry point for
organizational application administration.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Overview | Review available application management capabilities | Assess application deployment requirements |

### Enterprise Scenario

An organization needs to manage approved
productivity applications for its employees.

Application-specific administration may also
require Microsoft Intune, Microsoft Entra,
Integrated apps, or other specialized portals.

### Security Consideration

Review application permissions, publisher trust,
user consent, and deployment requirements before
approving organizational applications.

---

## 8. Teams & Groups

This section supports collaboration groups
and shared organizational resources.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Active teams & groups | Manage available organizational groups and teams | Create a collaboration group for Finance |
| Policies | Configure supported group-related policies | Establish group creation and naming governance |
| Deleted groups | Review and restore eligible deleted groups | Recover an accidentally deleted collaboration group |
| Shared mailboxes | Manage shared organizational email resources | Create a shared IT support mailbox |

### Understanding Group Types

| Group Type | Primary Purpose |
|---|---|
| Microsoft 365 Group | Collaboration and shared resources |
| Security Group | Access control and security assignments |
| Mail-enabled Security Group | Access control and email distribution |
| Distribution Group | Email distribution |

### Enterprise Scenario

A Finance department requires a shared collaboration
workspace, controlled membership, and a shared
email address for business communication.

### Security Consideration

Group ownership, external membership, naming,
expiration, and access permissions should be
reviewed according to organizational requirements.

---

## 9. Roles

The Roles section supports administrative
delegation and permission management.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Role assignments | Assign supported administrative roles | Delegate password management to helpdesk staff |
| Administrative units | Organize supported directory objects for scoped administration | Delegate administration of regional employees |

### Common Administrative Roles

| Role | Primary Responsibility |
|---|---|
| Global Administrator | Broad tenant administration |
| User Administrator | Supported user and group management |
| Helpdesk Administrator | Supported password reset and helpdesk activities |
| License Administrator | License assignment management |
| Exchange Administrator | Exchange service administration |
| SharePoint Administrator | SharePoint and OneDrive administration |
| Teams Administrator | Microsoft Teams administration |
| Security Administrator | Supported security administration |
| Global Reader | Broad read-only administrative access |

### Enterprise Scenario

A multinational organization delegates supported
administrative tasks to regional IT teams without
providing unrestricted tenant-wide permissions.

### Security Consideration

Administrative units only scope supported roles
and operations. They are not a universal isolation
boundary for all Microsoft 365 workloads.

Use the least privileged role required for each task.

---

## 10. Resources

The Resources section supports shared
organizational resources.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Rooms & equipment | Manage resource mailboxes for reservable assets | Configure meeting room booking |
| Sites | Access supported site management capabilities | Review departmental collaboration sites |

### Enterprise Scenario

Employees need to reserve meeting rooms,
projectors, and other shared equipment
through their calendars.

### Security Consideration

Resource booking permissions and site access
should follow organizational policies.

Detailed SharePoint site administration is
performed through the SharePoint admin center.

---

## 11. Marketplace

The Marketplace provides access to available
Microsoft products and services.

### Administrative Purpose

- Discover additional subscriptions.
- Review product offerings.
- Compare supported products.
- Evaluate organizational service requirements.

### Enterprise Scenario

An organization evaluates additional security,
compliance, productivity, or AI subscriptions
before expanding its Microsoft 365 deployment.

### Governance Consideration

Purchasing decisions should consider licensing
requirements, budget approval, service dependencies,
and organizational procurement policies.

---

## 12. Billing

The Billing section supports subscription,
licensing, and financial administration.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Your products | Review organizational subscriptions | Check subscription renewal requirements |
| Licenses | Review and manage license assignments | Identify available employee licenses |
| License requests | Review supported user license requests | Approve additional productivity services |
| Bills & payments | Review invoices and payment information | Reconcile monthly cloud expenditure |
| Billing accounts | Manage supported billing account information | Organize organizational billing arrangements |
| Payment methods | Manage supported payment methods | Update an approved corporate payment method |
| Billing notifications | Configure available billing communications | Notify Finance about billing events |
| Pay-as-you-go | Review supported consumption-based billing capabilities | Enable an approved metered service |
| Cost Management | Review applicable service consumption and costs | Monitor organizational cloud spending |

### Enterprise Scenario

The Finance and IT departments collaborate
to identify unused licenses, monitor subscriptions,
and optimize Microsoft 365 expenditure.

### Governance Consideration

Removing a license does not necessarily reduce
subscription costs immediately.

Subscription commitments, renewal dates,
billing agreements, and data retention requirements
must be considered.

---

## 13. Support

The Support section provides access to
Microsoft technical assistance.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Help & support | Access troubleshooting and support capabilities | Investigate a Microsoft 365 configuration issue |
| View service requests | Review existing support cases | Track an escalated Exchange issue |
| Customer Lockbox Requests | Review eligible Microsoft support data access requests | Approve or reject a support access request |
| Microsoft Surface support | Access supported Surface assistance | Investigate an enterprise Surface device issue |

### Enterprise Scenario

An organization experiences a service issue
that cannot be resolved through internal
troubleshooting.

The administrator collects relevant evidence,
reviews service health, and opens a support request.

### Security Consideration

Customer Lockbox applies to eligible services
and supported access scenarios.

Support requests should not contain unnecessary
credentials, authentication secrets, or
confidential business information.

---

## 14. Settings

The Settings section provides organization-wide
configuration and governance capabilities.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Domains | Manage organizational custom domains | Configure a corporate email domain |
| Search & intelligence | Configure supported enterprise search capabilities | Improve discovery of internal information |
| Org settings | Manage supported organization-wide service settings | Configure organizational collaboration policies |
| Microsoft 365 Backup | Configure supported Microsoft 365 backup capabilities | Protect eligible mailbox and collaboration data |
| Integrated apps | Manage supported centrally deployed applications | Deploy an approved Outlook add-in |
| Viva | Access supported Microsoft Viva settings | Configure employee experience capabilities |
| Partner relationships | Review organizational partner relationships | Review delegated partner administration |
| Microsoft Edge | Access supported Edge management capabilities | Configure enterprise browser settings |

### Enterprise Scenario

A company prepares a new Microsoft 365 tenant
for organizational use by configuring domains,
service settings, applications, and governance policies.

### Security Consideration

Organization-wide changes can affect many users.

Configuration changes should follow approval,
testing, change management, and rollback procedures.

Partner access should be reviewed and unnecessary
delegated permissions removed.

---

## 15. Setup

The Setup section supports deployment,
onboarding, migration, and adoption activities.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Guided setup | Access guided configuration workflows | Deploy Microsoft 365 services |
| Onboarding health | Review available onboarding indicators | Identify incomplete deployment activities |
| Training resources | Access supported learning resources | Train employees on Microsoft 365 |
| Migration resources | Access migration guidance and tools | Plan an email migration |
| Deployment assistance | Access eligible deployment assistance | Support a large enterprise rollout |

### Enterprise Scenario

An organization migrates from an existing
on-premises productivity environment to
Microsoft 365.

Administrators must plan identity integration,
data migration, licensing, security, user training,
and operational readiness.

### Governance Consideration

Migration projects should include pilot testing,
dependency assessment, communication,
validation, and rollback planning.

---

## 16. Reports

The Reports section provides insights into
organizational usage and adoption.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Adoption Score | Review supported technology adoption insights | Identify opportunities to improve collaboration |
| Usage | Review available Microsoft 365 usage reports | Evaluate service utilization and license requirements |
| Organizational messages | Manage supported organizational communications | Communicate a new service rollout to employees |

### Enterprise Scenario

Management requests a report on Microsoft 365
adoption to understand whether employees are
using the organization's licensed services.

### Security Consideration

Usage reports may contain personal information.

Access, reporting scope, and data handling
should comply with organizational privacy policies.

Usage statistics should not be treated as a
complete measure of employee performance.

---

## 17. Health

The Health section supports operational
monitoring and service availability management.

| Submenu | Foundation | Enterprise Scenario |
|---|---|---|
| Service health | Review Microsoft 365 incidents and advisories | Investigate widespread email disruption |
| Windows release health | Review known Windows release issues | Assess an issue affecting managed endpoints |
| Message center | Review service changes and announcements | Prepare for an upcoming Microsoft 365 change |
| Product feedback | Review available product feedback capabilities | Communicate product improvement requirements |
| Network connectivity | Review supported connectivity insights | Investigate poor Microsoft 365 performance |
| Software updates | Review supported software update information | Assess organizational update readiness |

### Incident vs Advisory

| Type | Meaning |
|---|---|
| Incident | A reported service disruption or significant service impact |
| Advisory | A reported issue or condition requiring awareness or investigation |

### Enterprise Scenario

Multiple employees report that Outlook
and Exchange Online are not working correctly.

The administrator reviews service health,
network connectivity, affected users,
and relevant service announcements before
escalating the issue.

### Operational Consideration

Do not assume every user-reported problem
is a Microsoft cloud service outage.

Investigate identity, licensing, network,
endpoint, application, and service conditions.

---

## 18. Specialized Admin Centers

Microsoft 365 administration frequently requires
workload-specific management portals.

| Admin Center | Primary Responsibility | Portal |
|---|---|---|
| Security | Threat detection, investigation and response | https://security.microsoft.com |
| Microsoft Purview | Compliance, information protection and data governance | https://purview.microsoft.com |
| Microsoft Intune | Endpoint and application management | https://intune.microsoft.com |
| Identity | Microsoft Entra identity and access management | https://entra.microsoft.com |
| Azure | Cloud infrastructure and platform services | https://portal.azure.com |
| Exchange | Email and messaging administration | https://admin.exchange.microsoft.com |
| SharePoint | Sites, sharing and content administration | Tenant-specific SharePoint admin URL |
| Teams | Communication and collaboration administration | https://admin.teams.microsoft.com |
| Power Platform | Low-code environments and governance | https://admin.powerplatform.microsoft.com |
| All admin centers | Discover available specialized portals | Microsoft 365 admin center |

### Administrative Navigation Architecture

```mermaid
flowchart TD
    A[Microsoft 365 Admin Center]
    A --> B[Identity and Access]
    A --> C[Security and Compliance]
    A --> D[Endpoint Management]
    A --> E[Collaboration]
    A --> F[Cloud and Applications]

    B --> G[Microsoft Entra]
    C --> H[Defender XDR]
    C --> I[Microsoft Purview]
    D --> J[Microsoft Intune]
    E --> K[Exchange]
    E --> L[SharePoint]
    E --> M[Microsoft Teams]
    F --> N[Microsoft Azure]
    F --> O[Power Platform]
```

This diagram illustrates administrative navigation
and responsibility groupings, not underlying
technical service dependencies.

---

## 19. Cross-Platform Administration

A Microsoft 365 administrator must understand
how different administrative capabilities
contribute to common business requirements.

| Business Requirement | Relevant Administrative Platforms |
|---|---|
| Employee onboarding | Microsoft 365, Entra, Exchange, Intune |
| Employee offboarding | Microsoft 365, Entra, Exchange, Purview |
| Secure application access | Entra, Intune, Defender |
| Endpoint compliance | Intune, Entra |
| Threat investigation | Defender XDR, Entra |
| Data protection | Purview, SharePoint, Exchange |
| Secure collaboration | Teams, SharePoint, Entra |
| Cloud infrastructure | Azure, Entra |
| License optimization | Microsoft 365 Billing and Reports |
| AI governance | Copilot, Agents, Entra, Purview |
| Service disruption investigation | Health, workload admin centers, Support |

---

## 20. Proposed Daily Administration Checklist

The following checklist represents a suggested
operational routine rather than activities
completed during this foundation exercise.

- [ ] Review Microsoft 365 service health.
- [ ] Review relevant Message center announcements.
- [ ] Review user account and licensing issues.
- [ ] Investigate relevant security alerts.
- [ ] Review pending administrative requests.
- [ ] Review support case updates.
- [ ] Review approved configuration changes.
- [ ] Document operational findings.

---

## 21. Security and Governance Principles

Effective Microsoft 365 administration should
incorporate the following principles:

| Principle | Administrative Objective |
|---|---|
| Least privilege | Limit administrative permissions |
| Strong authentication | Protect organizational identities |
| Zero Trust | Verify explicitly and assume breach |
| Data governance | Protect and manage organizational information |
| Change management | Reduce configuration-related risks |
| Monitoring | Identify operational and security issues |
| Business continuity | Maintain service and data availability |
| Financial governance | Optimize licensing and consumption |
| Documentation | Maintain operational knowledge and accountability |

---

## 22. Key Learning Outcomes

Through this administrative foundation exercise,
I developed an understanding of:

- Microsoft 365 administrative navigation.
- User and group lifecycle management.
- Administrative delegation.
- Licensing and financial governance.
- Collaboration and resource management.
- Copilot and AI agent administration.
- Organizational settings.
- Deployment and migration responsibilities.
- Usage reporting and adoption.
- Service health and technical support.
- Specialized administration portals.
- Cross-platform enterprise administration.

This knowledge establishes a foundation for
future hands-on configuration, troubleshooting,
security, and governance exercises.

---

## 23. Official Learning Resources

- [Microsoft 365 Administration](https://learn.microsoft.com/en-us/microsoft-365/admin/)
- [Microsoft Entra](https://learn.microsoft.com/en-us/entra/)
- [Microsoft Intune](https://learn.microsoft.com/en-us/intune/)
- [Microsoft Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Purview](https://learn.microsoft.com/en-us/purview/)
- [Microsoft 365 Copilot](https://learn.microsoft.com/en-us/copilot/microsoft-365/)
- [Microsoft 365 Backup](https://learn.microsoft.com/en-us/microsoft-365/backup/)
- [MS-102 Exam](https://learn.microsoft.com/en-us/credentials/certifications/exams/ms-102/)

---

## About the Author

**Widasun Wickramasinghe**

Systems Engineer | Enterprise Infrastructure |
Multi-Cloud | Cybersecurity

- [LinkedIn](https://www.linkedin.com/in/widasun-wickramasinghe-785081140)
- [GitHub Portfolio](https://github.com/Widasun-Wickramasinghe)

---

[Return to Episode 00](README.md) |
[Enterprise Administration Scenarios](Enterprise-Scenarios.md) |
[Return to MS-102 Learning Journey](../README.md)

> Understand → Implement → Verify → Troubleshoot → Document → Share

