# Final access review matrix

**Scope:** DHATEE Global IAM educational simulation, December 30, 2026.  
**Review basis:** Fictional employee roster, reported final review of group memberships and directory roles, and selected audit and sign-in events. The following table represents the expected final state confirmed by the lab operator; sign-in and audit evidence for individual tests is described separately in the control testing report.

| Employee ID | Fictional identity | Current role | Department | Account state | Expected departmental group | Directory role | Review conclusion |
|---|---|---|---|---|---|---|---|
| EMP001 | Kwame Mensah | Logistics Analyst | Logistics | Enabled | DHATEE-Logistics | None | Transfer complete; prior Finance membership removed (operator reported). |
| EMP002 | Ama Boateng | HR Specialist | HR | Enabled | DHATEE-HR | None | Matches job function. |
| EMP003 | Kofi Asante | Logistics Coordinator | Logistics | Enabled | DHATEE-Logistics | None | Matches job function. |
| EMP004 | Abena Owusu | IT Support Analyst | IT | Enabled | DHATEE-IT | Password Administrator | Delegated role used to perform password-reset test; periodically review privileged access. |
| EMP005 | Yaw Osei | CEO | Management | Enabled | DHATEE-Management | None | Executive job title does not require directory administration. |
| EMP006 | Akosua Addo | Former Finance Assistant | Former Finance | Disabled | None | None | Sign-in blocked; Finance removal audit event examined. |
| N/A | Lab administrator | Directory administrator | Lab administration | Enabled | None | Global Administrator | Existing administrator retained for lab management. |

## Reconciliation

| Security group | Expected members | Expected count |
|---|---|---:|
| DHATEE-Finance | None | 0 |
| DHATEE-HR | Ama | 1 |
| DHATEE-Logistics | Kofi, Kwame | 2 |
| DHATEE-IT | Abena | 1 |
| DHATEE-Management | Yaw | 1 |

Expected totals: 7 directory accounts, 6 fictional employees, 1 disabled employee, 5 enabled fictional employees, 5 departmental groups and 5 departmental membership links. The existing lab administrator is counted separately from the six employees.

## Review procedure

1. Compare the HR roster, account status, employee department and security group membership.
2. Review direct and group-based directory roles separately from group membership.
3. Confirm employees do not hold unrelated department memberships.
4. Validate mover and leaver events against audit logs and sign-in results.
5. Record discrepancies, assign remediation ownership and request independent revalidation.
6. Remove nonessential privileged assignments after the exercise and review emergency-access and recovery arrangements before future tenant changes.

The exercise is a point-in-time manual review, not a licensed automated access review or independent access certification. Departmental security groups were not mapped to business applications.
