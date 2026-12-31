# Identity control testing report

**Organization:** DHATEE Global LLC (educational simulation)  
**Assessor:** Osmanu Kalperow  
**Testing date:** December 30, 2026, US Eastern time  
**System:** Microsoft Entra ID Free, dedicated personal lab tenant

## Assessment approach

I compared expected behavior against portal observations, identity records and administrative logs. I distinguish a directly observed log result from an action confirmed verbally by the lab operator. Screenshots are referenced by expected evidence filename; sanitized screenshots must be added by the operator before public release.

| ID | Control objective and test | Expected behavior | Observed or reported result | Conclusion | Evidence reference |
|---|---|---|---|---|---|
| IAM-01 | Provision accounts and departmental groups | Six fictional employees, one lab administrator and five groups | Tenant overview displayed 7 users and 5 groups; final roster reconciliation confirmed by operator | Pass, counts observed | 01, 02 |
| IAM-02 | Delegate a password-reset role without Global Administrator | IT support account has limited Password Administrator role | Operator confirmed password reset succeeded while logged in as Abena | Pass, operator confirmed; inspect reset audit event for additional corroboration | 03 |
| IAM-03 | Restrict unauthorized internal-user creation | Password Administrator cannot create internal users | Create new user option disabled in Abena's session | Pass, portal UI restriction observed; API authorization untested | 04 |
| IAM-04 | Require and complete MFA during test sign-in | MFA required and completed | Abena's successful Azure Portal sign-in showed MFA completed and Security Defaults applied (Dec 30 23:52:38 UTC) | Pass, log verified for one sign-in | 08 |
| IAM-05 | Remove obsolete access on department transfer | Kwame ends in Logistics only | Operator confirmed Finance removal, Logistics membership and updated job details | Pass, operator confirmed; not application-entitlement testing | 05, 09 |
| IAM-06 | Disable departed employee account | Sign-in with disabled account blocked | Akosua's sign-in failed at Dec 31 00:17:44 UTC (Dec 30 7:17:44 PM EST); error 50057, account disabled | Pass, log verified | 06, 07 |
| IAM-07 | Revoke refresh tokens and departmental membership | Revoke sessions and remove from Finance | Operator confirmed session revocation; audit listing showed successful token-validity update; successful removal event identified Akosua and prior DHATEE-Finance group in modified properties | Group removal verified; session revoke action reported and audit listing corroborates change, not every application session | 09, 10 |
| IAM-08 | Reconcile final access | No misplaced group memberships; no active access for leaver | Final manual review confirmed by operator | Pass, operator confirmed, application access out of scope | 01, 02, 05, 06 |

## Observed findings and follow-up

| ID | Finding or observation | Risk / significance | Response | Status |
|---|---|---|---|---|
| F-01 | Kwame appeared as Guest despite the intended internal employee role | Identity classification mismatch may result in unexpected directory permissions or an identity lifecycle mismatch | Operator reported correcting classification. Verify the sign-in identity source in addition to Member/Guest status before treating the identity classification as fully evidenced. | Corrected by operator; identity-source verification not documented |
| F-02 | Privileged assignment used for a defined support duty | Even a narrower password-reset role can be abused if compromised or retained unnecessarily | Limit privilege, review scope and business need, require MFA and remove assignment when no longer needed. | Implemented for lab; periodic review recommended |
| F-03 | External-user invitation option appeared available in the limited role session | Broad invitation settings may allow unnecessary guest creation | Review organization external collaboration settings and define authorized inviters. No external invitation was attempted, so no invitation-policy failure is asserted. | Observation only; not tested |
| F-04 | Department groups lack a connected business application | Group membership alone does not enforce business data access | In a future lab, integrate a test app and validate allowed and denied access using actual resources. | Out of scope for this lab |
| F-05 | MFA coverage evidence is limited to Abena's test sign-in | One passing test does not prove all users are consistently protected | Review security defaults and sign-in records across the entire intended population; assess advanced controls where licensed. | Further testing recommended |

## Audit chronology for the leaver test

The audit list displayed local-time entries on December 30, 2026 in this order:

- Approximately 7:13 PM: Disable account and update user events succeeded.
- Approximately 7:13 PM: Refresh-token validity update succeeded in the audit list.
- Approximately 7:14 PM: Remove member from group succeeded; the target user was Akosua and the modified-property old value was DHATEE-Finance.
- 7:17:44 PM EST: Akosua's interactive sign-in failed with error 50057.

The disable event was visible in the audit list; its individual target details were not separately inspected during the screenshot review. Akosua's specific disabled state was corroborated independently by the sign-in failure. The exercise demonstrates current directory state and selected activities; it does not establish that every already-issued access token or third-party application session ended immediately.

## Evidence handling

Preserve local original screenshots privately, publish only redacted copies, and keep a separate mapping to the original events. Never publish passwords, authentication QR codes, personal account identifiers, IP addresses, session IDs or token identifiers. Do not represent screenshots that have not yet been attached as uploaded evidence.
