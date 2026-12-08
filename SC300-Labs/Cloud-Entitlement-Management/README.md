# IAM-014 | Cloud Entitlement Management

**Microsoft Entra ID Governance · SC-300 · Identity Governance and Administration (IGA)**

| Lab details | |
|---|---|
| Date | 8 December 2026 |
| Environment | Microsoft Entra ID cloud lab tenant |
| Scenario | Temporary Finance project access |
| Implementation | Native Entitlement Management, self-service My Access portal and directory audit logs |
| Outcome | Approval-gated provisioning and automated membership removal verified |
| Evidence status | Core workflow validated; explicit expired assignment record not captured |

## 1. Executive summary

This lab implements an approval-based, time-limited access request process using Microsoft Entra Entitlement Management. An eligible employee requests temporary Finance project access through My Access, provides business justification and a project/ticket reference, and receives security group membership only after a designated approver authorizes the request.

A one-hour assignment policy was configured. Directory audit logs confirmed that the same Identity Governance application identity added and subsequently removed the employee's group membership. The group membership changed from **0 → 1 → 0** without manual membership administration during the test.

The project demonstrates the distinction between an employee requesting an entitlement, a human authorizing it, and a workload identity executing the directory change. It builds on the HomeLab's previous dynamic group, Conditional Access, PIM and access review exercises.

## 2. Business scenario and objectives

An employee supporting a temporary Finance project needs limited-duration access. Permanent or manually tracked group membership would create a risk of stale access. The goal is to centralize entitlement requests, require authorization, automate delivery and removal, and retain an auditable record.

Objectives:

- Define a resource catalog and reusable access package.
- Restrict self-service eligibility to selected internal test users.
- Require requestor and approver justification plus a mandatory project/ticket reference.
- Separate the requestor and designated approver for this workflow.
- Grant the group **Member** role, not Owner.
- Verify that pending approval does not grant membership.
- Validate automated provisioning and subsequent deprovisioning.
- Investigate audit actors, target objects and membership changes.

## 3. Architecture

```mermaid
flowchart TD
    E[Eligible employee: Alex Morgan] --> M[My Access: self-service request]
    M --> P[Assignment policy: justification and ticket reference]
    P --> A{Designated approver}
    A -->|Approve - tested| G[Entra Identity Governance service]
    A -->|Deny - design path, not tested| N[No assignment]
    G --> R[Finance security group: Member]
    R --> T[One-hour assignment policy]
    T --> D[Automated membership removal]
    G -. Audit event .-> L[Directory audit logs]
    D -. Audit event .-> L
    subgraph C[CAT-IAM-Finance catalog]
        AP[AP-Finance-Project-Access] --> SG[SG-IAM-Finance-Project]
    end
    P -. Controls .-> AP
    R -. Grants membership in .-> SG
```

The catalog makes resources available for packaging. The access package bundles resource roles; the assignment policy controls eligibility, approval and lifecycle. The security group is the sole resource in this lab. No downstream Finance application or file share was attached or tested.

## 4. Configuration

| Component | Configuration |
|---|---|
| Security group | `SG-IAM-Finance-Project` |
| Group type / source | Security / Cloud |
| Membership type | Assigned |
| Initial direct membership | 0 |
| Catalog | `CAT-IAM-Finance` |
| Access package | `AP-Finance-Project-Access` |
| Resource role | Member |
| Assignment policy | Initial Policy |
| Eligible identities | Selected internal test users (Alex Morgan, Finance Test, IT Support Lab) |
| Request types | Self, Admin (built-in administrative assignment capability) |
| Approval | Required, one stage |
| Approver | Dedicated lab administrator (name redacted) |
| Approval decision window | 14 days |
| Requestor justification | Required |
| Approver justification | Required |
| Requestor question | What is the project or ticket reference for this access request? |
| Question format | Short text, required |
| Assignment expiration | After 1 hour |
| Access reviews | Not selected for this short-duration assignment |
| Custom extensions | None configured |

The administrator was initially included in the eligible scope, then removed before testing, as reported during the lab. The configuration screenshot predates that adjustment. Extension and custom timeline toggles were intended to be disabled but were not independently captured in the final screenshots. The approval window is not the assignment lifetime. External users, preview permission remediation and custom extensions were outside the scope of this exercise.

## 5. Implementation walkthrough

### 5.1 Create the group and catalog

1. In Entra ID → Groups → All groups, create a cloud security group with Assigned membership; leave direct members empty.
2. In ID Governance → Entitlement management → Catalogs, create `CAT-IAM-Finance` for internal Finance resources.
3. Open the catalog's Resources page and add the group under Groups and Teams.
4. Confirm the resource addition succeeded.

![Empty Finance security group](Screenshots/01-finance-security-group-created.png)

![Resource added to catalog](Screenshots/03-security-group-added-to-catalog.png)

### 5.2 Create the access package and policy

1. Create `AP-Finance-Project-Access` in the Finance catalog.
2. Add the Finance group with its **Member** resource role.
3. Set the request scope to specific users and groups in the directory. Enable self-service requests, require approval and select a designated approver.
4. Require business justification for both request and decision. Add the mandatory short-text project/ticket reference question.
5. Set assignment expiration to **1 hour** for a practical expiration test. Leave access reviews and custom extensions out of scope.
6. Review the configuration, correct missing resource role and approval settings, remove the administrator from eligible requestors and create the package.

![Access package configuration prior to final scope adjustment](Screenshots/04-access-package-configuration.png)

![Approval and one-hour expiration settings](Screenshots/05-approval-and-lifecycle-policy.png)

### 5.3 Request access as a test employee

Using a separate browser session, sign in as Alex Morgan at [My Access](https://myaccess.microsoft.com/), select the package and submit the request. The employee's request history displayed **Pending approval**. The Finance group remained empty at this stage, demonstrating that the request alone did not grant membership.

![Pending approval](Screenshots/08-access-request-pending-approval.png)

![Zero members before approval](Screenshots/09-group-membership-before-approval.png)

### 5.4 Approve and validate provisioning

Using the designated approver's separate session, open My Access → Approvals and review Alex Morgan's request. Submit an approval with the recorded justification:

> Verified ticket number and the access is needed for the project.

The portal confirmed the decision. Refreshing the Finance security group's Members page showed one direct member, Alex Morgan. The access package's Assignments page showed **Delivered** under Initial Policy.

![Successful approval](Screenshots/11-access-request-successfully-approved.png)

![Automatically provisioned member](Screenshots/12-automatic-group-membership-provisioning.png)

![Delivered assignment](Screenshots/13-delivered-access-package-assignment.png)

### 5.5 Verify removal and investigate audit evidence

After the configured one-hour assignment window, the group was checked again and had zero direct members. The group audit logs contained a successful `Remove member from group` event. Both the add and remove events identified the same application actor:

`Azure AD Identity Governance - Directory Management`

The original target IDs and service principal ID were compared during the lab. The target user and group matched the provisioning and removal operations, and the service principal ID was identical in both events. Public screenshots mask these identifiers.

![Empty group after automated removal](Screenshots/15-automatic-membership-removal.png)

![Group lifecycle audit events](Screenshots/16-group-lifecycle-audit-logs.png)

## 6. Audit analysis

| Field | Provisioning | Deprovisioning |
|---|---|---|
| Activity | Add member to group | Remove member from group |
| Category | GroupManagement | GroupManagement |
| Result | Success | Success |
| Actor type | Application | Application |
| Actor name | Azure AD Identity Governance - Directory Management | Same application |
| Target user | Alex Morgan | Alex Morgan |
| Target group | SG-IAM-Finance-Project | SG-IAM-Finance-Project |
| Modified properties | Group.ObjectID and Group.DisplayName populated as new values | Same properties recorded as old values |
| Time displayed in directory audit logs | 11:10 AM | 12:15 PM |

![Provisioning application actor](Screenshots/14a-provisioning-audit-actor.png)

![Deprovisioning application actor](Screenshots/17a-deprovisioning-audit-actor.png)

The two directory audit records indicate approximately **65 minutes** between the addition and removal events. The policy was configured for **60 minutes**. The difference is consistent with asynchronous lifecycle processing, but the exact assignment start and expiration timestamps were not captured, so an exact five-minute expiration-to-removal delay cannot be established. Times above are taken from the same directory audit view; My Access displays GMT and its timestamps are not silently converted or combined with local audit timestamps.

The actor type and identity are key evidence: the human approved the request, while the governance service executed the membership operations.

## 7. Functional validation matrix

| ID | Test | Expected | Observed | Result |
|---|---|---|---|---|
| T01 | Discover access package as eligible employee | Package visible | Visible in My Access | PASS |
| T02 | Submit self-service request | Request submitted | Processing notification and request history | PASS |
| T03 | Enforce approval gate | Pending approval; zero group members | Pending approval; zero direct members | PASS |
| T04 | Separate requestor and approver | Different identities | Alex requested; administrator approved | PASS |
| T05 | Require approver justification | Reason required | Required field populated before submission | PASS |
| T06 | Provision resource role | One group member after approval | Alex Morgan present as direct member | PASS |
| T07 | Confirm delivery | Assignment delivered | Delivered, Initial Policy | PASS |
| T08 | Configure limited duration | One-hour policy | One-hour expiry in configuration | PASS |
| T09 | Remove membership automatically | Group returns to zero members | Zero members; successful application-initiated removal | PASS |
| T10 | Trace membership changes | Successful add/remove audit records | Same application actor; matching original target IDs | PASS |
| T11 | Verify explicit expired assignment record | Expired assignment or corresponding expiration reason | Not captured | NOT CAPTURED |
| T12 | Test denial / ineligible user / extension restrictions | No unauthorized assignment | Not exercised | NOT TESTED |
| T13 | Validate downstream Finance resource access | Access granted and revoked at application level | No downstream resource connected | OUT OF SCOPE |

## 8. Lessons learned

- Approval, eligibility and resource role assignment are distinct controls.
- Assigned group membership is appropriate when an access package manages the entitlement. Dynamic membership is instead evaluated from rules and attributes.
- A designated approver authorizes the assignment; a service principal performs the actual directory change.
- Time-limited entitlements help reduce stale access, but lifecycle processing is not necessarily instantaneous.
- Audit evidence should be correlated with user-visible request state, assignment state and target membership instead of relying on the policy configuration alone.
- This lab demonstrates a separation of requestor and approver for the tested self-service workflow, not a tenant-wide separation-of-duties enforcement guarantee; administrators retain administrative assignment capabilities.

## 9. Limitations and follow-up

Core provisioning and deprovisioning tests passed. The one-hour policy and observed service-initiated removal are consistent with expiration. To establish the exact expiration cause and timing, capture the expired access package assignment (My Access → Access packages → Expired) and the corresponding EntitlementManagement audit record (`Remove access package assignment` and any available reason/details). Do not manufacture evidence if the record is unavailable.

Future improvements: test denied access requests, ineligible users, approval timeout, extension behavior, recurring access reviews, and downstream application access. In production, validate licensing, resource ownership, emergency access, monitoring and retention requirements before deployment.

## 10. Evidence and privacy

See [Evidence index](EVIDENCE.md) for all 21 curated screenshots. Public screenshots are flattened PNG copies with opaque redactions and selected crops. Tenant domains, UPNs, administrator identity, object IDs, service principal IDs and correlation IDs are removed where visible; synthetic lab names, resource names and event types are retained. The unredacted originals are not included.

## 11. References

- [Microsoft Learn — What is entitlement management?](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview)
- [Microsoft Learn — Create an access package](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-create)
- [Microsoft Learn — Change lifecycle settings](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-lifecycle-policy)
- [Microsoft Learn — Request an access package](https://learn.microsoft.com/entra/id-governance/entitlement-management-request-access)
- [Microsoft Learn — View reports and logs in entitlement management](https://learn.microsoft.com/entra/id-governance/entitlement-management-reports)

---

**Skills demonstrated:** Microsoft Entra ID · Identity Governance · Entitlement Management · Access Packages · RBAC · Least Privilege · Approval Workflows · Access Lifecycle · Service Principals · Audit Investigation · SC-300
