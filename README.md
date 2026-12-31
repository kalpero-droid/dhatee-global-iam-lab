# DHATEE Global | Enterprise Identity and Access Management Lab

**Author:** Osmanu Kalperow, PMP, CompTIA Security+  
**Platform:** Microsoft Entra ID Free  
**Completed:** December 30, 2026 (US Eastern time)  
**Project type:** Hands-on educational simulation

## Executive summary

Built and tested identity lifecycle controls for a simulated shipping and logistics organization in a personal Microsoft Entra tenant. The lab included six fictional employees, one existing administrator, five departmental security groups, delegated password administration, MFA enrollment, a role transfer, and employee offboarding. I evaluated the controls using user-facing behavior and Entra sign-in and audit logs.

This project complements the [DHATEE Global SOC 2 readiness and vendor risk simulation](https://github.com/kalpero-droid/dhatee-global-soc2-tprm) by showing what identity controls look like when implemented and tested in a real administrative interface.

## Business problem

Employee access needs to follow job responsibilities throughout the employment lifecycle. A user transferring between departments may retain outdated permissions; a departed employee may still be able to authenticate; and granting broad administrative roles to support personnel increases the blast radius of account compromise.

The lab therefore focused on least privilege, identity classification, segregation of duties, authentication and auditable deprovisioning.

## Architecture

![Logical Microsoft Entra IAM lab architecture](architecture/iam-architecture.png)

The diagram shows the final logical directory configuration. Department groups represent intended access boundaries. No finance, logistics or other business application was connected, so the lab does not claim to have enforced or tested application-level authorization.

## Implementation highlights

| Workstream | Implemented or assessed |
|---|---|
| Identity provisioning | Created six fictional internal employee accounts and assigned departmental attributes and group membership. |
| Departmental access | Created five assigned-membership security groups and reconciled the final group membership against the employee roster. |
| Administrative RBAC | Delegated the Password Administrator role to an IT support analyst rather than granting Global Administrator. |
| MFA | Enrolled the IT support test account and observed a successful MFA sign-in with Security Defaults applied. |
| Mover lifecycle | Transferred a Finance employee to Logistics, removed old group membership and added the new department group. |
| Leaver lifecycle | Disabled a departing employee, revoked sessions, removed group membership and retained the disabled identity for verification. |
| Identity quality | Identified an employee listed as Guest rather than Member; the classification was corrected in the lab. |
| Logging | Inspected sign-in and directory audit events, including the disabled-account error and group removal properties. |

## Control test results

| Test | Result | Evidence |
|---|---|---|
| Delegated password reset | Pass, operator confirmed | IT support account successfully reset a lab employee's password. |
| Unauthorized user creation | Pass, UI restriction observed | Create new user was disabled under the Password Administrator session; no API test performed. |
| MFA authentication | Pass, log verified | Sign-in succeeded, MFA completed, Security Defaults applied. |
| Mover access review | Pass, operator confirmed | Employee's final membership matched Logistics, not Finance. |
| Offboarding authentication | Pass, log verified | Sign-in failure code 50057: user account disabled. |
| Group access revocation | Pass, log verified | Successful Remove member from group event; modified properties show the prior Finance group value and no replacement. |

See the [control testing report](docs/control-testing-report.md) for the evidence criteria, scope boundaries and observations, and the [access review matrix](docs/access-review-matrix.md) for the expected final state.

## Project documentation

- [Access review matrix](docs/access-review-matrix.md)
- [Control testing report and findings register](docs/control-testing-report.md)
- [Joiner, mover and leaver procedure](docs/joiner-mover-leaver.md)
- [Evidence index and publication checklist](evidence/README.md)
- [Editable architecture source](architecture/iam-architecture.dot)

## Lessons learned

- Directory roles and departmental groups are separate mechanisms. A group must be mapped to a resource or application entitlement before membership confers that resource access.
- Least privilege should account for both role capabilities and assignment scope. Password Administrator is still a privileged role; it is not limited to a department merely because the user is in an IT group.
- A successful control configuration is not proof that the control works. A disabled account was tested through a sign-in attempt and corroborated by a sign-in event.
- A successful positive test and an observed restriction are stronger together than a configuration screenshot alone.
- User type is distinct from the identity provider used for authentication. A Member/Guest correction should be accompanied by a check of the account's identity source.
- Retention, periodic access reviews and business application access need additional validation in a production deployment.

## Scope and limitations

This project uses a dedicated personal Entra Free tenant, fictional users and simulated HR events. No customer or company production data was used. MFA evidence covers one successful test account sign-in; it does not establish organization-wide compliance. Conditional Access, PIM, automated lifecycle workflows and automated access reviews were not deployed. No actual Finance application ACL or network access was tested. No independent external audit or SOC 2 attestation was conducted.

The evidence screenshots are intentionally not included in this documentation bundle until sanitized copies are added. Results are based on screenshots examined during the lab and operator-confirmed steps, as identified in the report.

## References

- [Microsoft Entra roles and permissions](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
- [Microsoft Entra security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Microsoft Entra user access revocation](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
- [Microsoft Entra error 50057](https://learn.microsoft.com/en-us/troubleshoot/azure/entra/entra-id/app-integration/error-code-aadsts50057-user-account-is-disabled)
- [Microsoft Entra external-to-internal user conversion](https://learn.microsoft.com/en-us/entra/identity/users/convert-external-users-internal)
