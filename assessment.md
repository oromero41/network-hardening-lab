# Security Risk Assessment | Social Media Organization

## Incident summary

A social media organization reports that a breach exposed customer personal information, including names and addresses. A subsequent review identified shared employee passwords, a default database administrator password, missing inbound and outbound firewall rules, and no use of multifactor authentication (MFA).

The scenario does not provide incident logs or identify the breach path. These findings require remediation, but they do not prove which weakness caused the exposure.

## Part 1 | Selected hardening methods

1. **Credential management and access privileges** to retire shared and default passwords, assign individual accounts and apply least privilege.
2. **Multifactor authentication** for human sign-ins, starting with privileged accounts.
3. **Inbound and outbound firewall filtering** to restrict traffic to approved routes, services and destinations.

## Part 2 | Recommendations

### 1. Credential management and access privileges

Immediately replace the database administrator’s default password with a unique secret stored securely. Retire shared credentials, revoke potentially exposed sessions and use named accounts with only the permissions each role requires. This invalidates old passwords and improves attribution.

**Review cadence and validation.** Review access during onboarding, role changes and offboarding. Review exceptions monthly and rotate a credential when compromise is suspected. In a controlled test, confirm the old password fails over an approved route and verify authorized actions are attributed to the right account. Individual accounts do not prevent a person from sharing a new password.

### 2. Multifactor authentication

Require a second proof of identity for human sign-ins, beginning with administrators. Prefer phishing-resistant security keys and protect factor enrollment and recovery. A stolen password alone cannot complete a sign-in when a second factor is required.

**Review cadence and validation.** Enforce MFA at every interactive sign-in. Review failures and exempt accounts weekly. Compare a password-only attempt with a successful authorized sign-in that includes a valid security key. Existing or stolen sessions may also need to be revoked.

### 3. Inbound and outbound firewall filtering

Inventory required business flows and document each source, destination, service and owner. Permit approved flows, including the application’s database connection. Block direct internet access to the database and new outbound connections to unapproved destinations. Test exceptions and prepare a recovery path before deploying rule changes.

**Review cadence and validation.** Filter continuously, review alerts daily and recertify rules monthly and after changes. Confirm direct external database access and an unapproved outbound connection are blocked while the legitimate application connection succeeds. An allowed route can still be misused if an authorized account or application is compromised.

## Incident investigation

Preserve identity, firewall, VPN or administrative gateway and database audit logs. Align timestamps and correlate accounts, sources, sessions, queries and outbound traffic. A connection record alone does not prove that customer data was copied. Document gaps when evidence is unavailable.

## Conclusion

The three methods address all four reported weaknesses. Simulations 1–5 validate expected blocks. Simulations 6–7 check that approved application and administrator access still works. The review intervals above are recommendations for this learning scenario and should be adapted to organizational risk and policy.
