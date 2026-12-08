# Active Directory & Microsoft Entra IAM Homelab

**Hands-on Identity and Access Management (IAM) and Identity Governance & Administration (IGA) portfolio | AD DS · Microsoft Entra ID · Intune · PowerShell · SC-300**

> **Scope:** Self-directed training in a non-production environment. Organization and employee identities are fictional lab examples. Published evidence should be sanitized. This portfolio demonstrates practical lab experience, not production deployment experience.

## Project overview

I built an identity and endpoint management lab to practice the full **Joiner–Mover–Leaver (JML)** lifecycle, role-based access control (RBAC), least privilege, device management, identity governance and audit investigation. The project combines PowerShell-driven on-premises identity administration with policy-driven cloud access management in Microsoft Entra ID.

The on-premises AD domain and Microsoft Entra tenant are **separate environments**. Microsoft Entra Connect synchronization has not been deployed; this is a hybrid-themed lab, not a synchronized hybrid directory.

## Featured project: Microsoft Entra Entitlement Management

**[IAM-014 — Cloud Entitlement Management](SC300-Labs/Cloud-Entitlement-Management/)** · 8 December 2026

Designed and tested an approval-based, self-service access package for temporary Finance project membership. A test employee requested access through My Access, a separate administrator authorized the request, and Microsoft Entra automatically provisioned and later removed the security group membership.

| Security control | Observed result |
| --- | --- |
| Request and approval | Self-service request remained pending until an approver authorized it |
| Separation of duties | Separate requestor and approver; approver removed from the eligible requestor scope |
| Automated provisioning | Security group membership changed from 0 to 1 after approval |
| Time-limited entitlement | Assignment policy configured for one hour |
| Automated deprovisioning | Group membership returned to 0; successful removal audit event captured |
| Audit traceability | Both membership changes were performed by `Azure AD Identity Governance - Directory Management` |

The group audit events show approximately **65 minutes** between membership addition and removal. The explicit expired-assignment record was not captured; the exact expiration timestamp and cause of the difference from the configured 60-minute duration were not independently established.

## IAM competencies and lab outcomes

| Area | Evidence / outcome |
| --- | --- |
| Active Directory | Domain controller, domain-joined workstation, organizational units and security groups |
| Authorization | AGDLP group nesting, departmental SMB shares, allowed and denied access tests |
| Identity lifecycle | Manual JML for Emma Wilson; automated JML for Daniel Carter and Sophie Brown |
| PowerShell automation | `-WhatIf`, CSV requests, validation, group management, OU moves and audit logging |
| Endpoint management | CLOUDCLIENT01 Entra joined and manually enrolled in Intune; compliance and inactivity policy |
| Software deployment | Intune Win32 packaging, deployment, detection and uninstallation of 7-Zip 26.06 |
| Conditional Access | Conditional Access configuration and testing completed in prior lab work; detailed policies not restated here |
| Dynamic groups | Attribute-driven membership changes tested during a simulated employee transfer, including removal of previous group access and assignment of new group access |
| Privileged Identity Management (PIM) | Request-based temporary privileged access tested, with a reported 30-minute activation period |
| Access Reviews (IAM-013) | Cloud group review completed: one approved and one denied; enforcement of the review results not independently reconfirmed |
| Entitlement Management (IAM-014) | Resource catalog, access package, approval policy, time-limited assignment and automated membership lifecycle validated |
| Administrative Units (Lab 20) | Existing lab documented in the repository; detailed outcomes not reverified here |
| Audit consolidation | 25 events: 23 Success, 1 Started, 1 Failed (duplicate request correctly blocked) |

## Lab architecture

```text
VirtualBox host
├── IT-LAB (isolated internal network)
│   ├── DC01          Windows Server / AD DS / DNS / SMB  192.168.50.10
│   └── CLIENT01      Windows 11 / AD domain joined       192.168.50.20
└── NAT (internet access)
    └── CLOUDCLIENT01 Windows 11 / Entra joined / Intune MDM

AD domain: corp.sunrock.test
Cloud tenant: separate Microsoft Entra environment (not directory-synced)
```

### Cloud access governance workflow

```mermaid
flowchart TD
    A[Eligible test employee] --> B[My Access self-service request]
    B --> C[Assignment policy: justification and project reference]
    C --> D{Separate approver}
    D -->|Approved| E[Identity Governance provisioning]
    D -->|Denied| F[No assignment through this request]
    E --> G[Finance security group membership]
    G --> H[One-hour assignment policy]
    H --> I[Automated membership removal]
    E -.-> J[Entra audit logs]
    I -.-> J
```

The diagram represents the configured workflow. The approved request path was tested in IAM-014; the denial branch is illustrative and was not separately tested in that lab.

## Repository navigation

### Cloud IAM and SC-300 labs

| Project / folder | What it covers |
| --- | --- |
| [Cloud-IAM](Cloud-IAM/) | Earlier cloud identity lab material |
| [SC300-Labs](SC300-Labs/) | Microsoft identity and access administration lab collection |
| [Administrative Units](SC300-Labs/Administrative-Units/) | Lab 20 — administrative scope |
| [Governance](SC300-Labs/Governance/) | Earlier identity governance lab material |
| [Cloud Entitlement Management](SC300-Labs/Cloud-Entitlement-Management/) | IAM-014 — self-service requests, approval, automated provisioning and removal, audit evidence |

### Active Directory, endpoint management and PowerShell

| Guide | What it covers |
| --- | --- |
| [01 — Environment and directory](docs/01-environment-active-directory.md) | VirtualBox, domain, OUs, domain join and basic validation |
| [02 — RBAC and SMB access](docs/02-rbac-file-access.md) | AGDLP, NTFS/share ACLs, positive and negative access tests |
| [03 — Entra and Intune](docs/03-entra-intune.md) | Cloud registration, compliance, lock policy and enrollment caveats |
| [04 — Intune Win32 deployment](docs/04-intune-win32.md) | 7-Zip packaging, assignment, troubleshooting, deployment and uninstall |
| [05 — Manual JML](docs/05-manual-jml.md) | Emma Wilson joiner, mover and leaver |
| [06 — PowerShell JML](docs/06-powershell-jml.md) | Daniel Carter automation, WhatIf and per-action audit logs |
| [07 — CSV-driven JML](docs/07-csv-driven-jml.md) | Sophie Brown requests IAM-006 through IAM-008 |
| [08 — Audit and hardening](docs/08-audit-troubleshooting.md) | Consolidated report, lessons and production gaps |

### Automation and supporting material

- [scripts/](scripts/) — PowerShell IAM automation
- [Requests/](Requests/) — CSV lifecycle requests
- [AuditLogs/](AuditLogs/) — lab audit material
- [Reports/](Reports/) — consolidated reporting

## Lab timeline

| Lab / workstream | Status |
| --- | --- |
| On-premises AD fundamentals, GPO and permissions | Completed in lab; summarized where exact steps were not preserved |
| Entra ID and Intune policies | Completed |
| Lab 10 — Intune Win32 app installation | Verified in Windows and Intune |
| Lab 11 — Intune app uninstallation | Completed according to lab notes |
| Lab 12 — Manual Joiner–Mover–Leaver | Verified |
| Labs 13–14 — Hardcoded PowerShell Joiner/Mover plus Leaver | Verified |
| Lab 15 — CSV Joiner and duplicate prevention | Verified |
| Lab 16 — CSV Mover | Verified in AD and from Windows client |
| Lab 17 — CSV Leaver | Verified |
| Lab 18 — Consolidated audit | Verified |
| Lab 20 — Administrative Units | Existing lab folder; detailed outcomes not reverified |
| Conditional Access | Completed according to prior lab work |
| Dynamic groups and attribute-based access changes | Completed according to prior lab work |
| PIM — temporary privileged access | Completed according to prior lab work |
| IAM-013 — Cloud Group Access Review | Review completed; one approved, one denied; application of decisions not reconfirmed |
| IAM-014 — Cloud Entitlement Management | Provisioning and deprovisioning verified; explicit expiration record not captured |
| Lifecycle Workflows | Proposed next lab; licensing to be checked |
| Enterprise applications and SSO | Planned for further study |
| Application registrations and OAuth 2.0 / OIDC / SAML | Planned for further study |
| Microsoft Graph and access-review automation | Planned for further study |
| Entra Connect and synchronized hybrid identity | Not deployed; future lab |

Lab numbers and IAM request/project identifiers are retained from their original workstreams; they are not a single chronological numbering sequence.

## Key IAM security lessons

1. **Group membership is not the whole effective-access story.** Emma retained Finance access because `BUILTIN\Users` had broad NTFS permissions; fixing the ACL resolved the exposure.
2. **Logon tokens and sessions matter.** Existing Windows sessions may retain old group memberships after AD changes. Sign out and sign back in; check SMB sessions separately.
3. **Device identity matters.** A manual MDM record and an Entra-joined device initially had different identities, preventing reliable Win32 deployment. Re-enrollment aligned the IDs.
4. **Validation and audit logging matter.** A repeated Sophie Joiner request was rejected as a duplicate and recorded in the audit log.
5. **Authorization and provisioning are separate.** In IAM-014, a human approved access while an Identity Governance application executed the directory changes.
6. **Access must have a lifecycle.** Time-limited entitlements and automated removal reduce stale access. Assignment expiry, directory changes and effective access in downstream applications may occur at different times.
7. **Evidence beats assumptions.** Validate both positive and negative access states, inspect actor and target details in audit logs, and document remaining evidence gaps rather than treating configuration alone as proof.

## Running the automation labs

The original tested scripts are stored on the lab DC at `C:\IAMLab\Scripts`. Verify that the actual tested `.ps1` files are present in [`scripts/`](scripts/) before running them; do not substitute unverified recreations.

On DC01, use `-WhatIf` first and review the target identity and expected changes:

```powershell
Set-Location C:\IAMLab\Scripts

.\Invoke-IAMJoinerFromCSV.ps1 -Path '..\Requests\IAM-006.csv' -WhatIf
.\Invoke-IAMMoverFromCSV.ps1 -Path '..\Requests\IAM-007.csv' -WhatIf
.\Invoke-IAMLeaverFromCSV.ps1 -Path '..\Requests\IAM-008.csv' -WhatIf

# Consolidate existing local audit files
.\Get-IAMAuditReport.ps1
```

See the individual guides for chronological steps and verification commands. Do **not** replay these requests against an already-used AD domain: the documented users were already provisioned, transferred and/or disabled. Treat CSV `ApprovalStatus=Approved` as a simulation, not a trusted approval source.

## Career relevance

This independent project demonstrates practical lab experience relevant to IAM Analyst, IAM Engineer and Identity Governance roles: identity lifecycle administration, access management, least privilege, RBAC, AD DS, Microsoft Entra ID, Intune, approval workflows, privileged access, access certification, audit investigation and PowerShell automation.

The cloud labs support preparation for **Microsoft SC-300: Identity and Access Administrator** topics. Completion of a lab does not imply a certification or production experience.

## Security and publication notes

Never publish passwords, SecureString values, tokens, private keys, certificates containing sensitive material, live employee data, sensitive tenant/device identifiers or unredacted security logs. Review all evidence before publishing publicly. Retain fictional test names only when appropriate; redact real administrator identities, UPNs, tenant domains and unnecessary object, service principal and correlation IDs. See the [audit and hardening notes](docs/08-audit-troubleshooting.md) for additional safeguards.
