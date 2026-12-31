# Joiner, Mover, Leaver procedure

**Proposed operational procedure for the simulated organization.** Manual changes were exercised in Entra ID Free; the approval workflow and service targets below are recommended design elements, not implemented automation.

## Joiner

1. HR supplies approved employee identity details, business role, department and start date.
2. IT confirms the requester and approval, then provisions an internal user with a unique identifier.
3. Give the user only the group memberships and privileges necessary for approved duties.
4. Securely deliver first-use credentials; require the user to change the temporary password and complete required MFA registration.
5. Validate access against the approved request and preserve the ticket and relevant audit evidence.

## Mover

1. HR and relevant department owners approve the role change and effective date.
2. Review existing groups, application permissions and administrative roles.
3. Remove obsolete access and assign the approved new access.
4. Update department and job title; verify effective access, including any direct or inherited assignments.
5. Record the change, time, owner and verification.

**Lab example:** Kwame moved from Finance to Logistics. His Finance membership was removed and Logistics membership assigned. No business application entitlement was connected in this test.

## Leaver

1. HR sends the approved termination notice and effective time to IT through a tracked process.
2. At the authorized time, disable sign-in and revoke sessions; coordinate revocation of access in separately managed applications.
3. Remove group memberships, privileged roles, direct app assignments and credentials as appropriate.
4. Preserve relevant account and audit records in accordance with the organization's retention policy; transfer ownership of business assets and data when authorized.
5. Verify denied authentication, review remaining entitlements and document confirmation to HR. Do not delete the account until approved retention and ownership requirements are met.

**Lab example:** Akosua was disabled, sessions were revoked and Finance membership was removed. Sign-in error 50057 confirmed blocked authentication. The audit log confirmed the group removal.

## Recommended operational metrics

- Percentage of joiner requests completed by their approved start time.
- Percentage of employee transfers reconciled by the approved effective date.
- Percentage of leaver accounts disabled by termination time.
- Number of overdue revocations and privileged-role exceptions.
- Percentage of sampled lifecycle records with approval, execution and verification evidence.

No production targets or performance percentages are claimed in this simulated exercise.
