# Northstar Active Directory onboarding in SailPoint IdentityIQ

**December 14, 2026 · Independent home lab · Windows Server 2025 and SailPoint IdentityIQ 8.3.** I connected Northstar Active Directory to IdentityIQ over LDAPS to see whether the governance layer could read directory accounts and group membership, match accounts to the authoritative HR source, and reveal access that remained after termination.

The synthetic Workday HR feed supplied authoritative employment attributes to IdentityIQ. Active Directory supplied account and group data through the Active Directory Direct connector. A dedicated Windows Server Enterprise Root CA issued the domain controller certificate; Tomcat’s Java truststore established trust for the connector. Oracle was a separate target with existing leaver automation. This integration did not write to Active Directory.

1. **Directory and authentication.** Ran authenticated LDAP queries from macOS and practiced distinguished names, base DN, search scopes, filters, and service-account authentication. Separately tested Kerberos ticket flows, SPNs, and authentication troubleshooting.
2. **Certificate trust and secure transport.** Deployed AD Certificate Services on a dedicated lab CA, enrolled the DC certificate, and validated the chain, SHA-256 fingerprint, and hostname. Observed TLS 1.3 in the LDAPS transport test; that test alone does not establish which TLS version the connector negotiated.
3. **Java and Tomcat.** Added the lab CA to a dedicated Java truststore while retaining existing trust anchors. Verified that the running Tomcat JVM used it. Resolved a Java 17 module-access error that had interrupted account aggregation.
4. **Connector and correlation.** Configured directory search scope and service authentication, resolved bind and connector errors, and correlated accounts to the HR source by employee ID.

| Check | Observed result |
| --- | --- |
| Directory aggregation | 8 AD accounts and 4 AD groups |
| Identity changes | 2 existing identities updated, 6 new Identity Cubes created for accounts without verified HR matches, and 2 identity entitlements created |
| Individual verification | One HR-to-AD employee-ID match and its HR group membership verified in IdentityIQ |

**Governance finding.** One synthetic worker was terminated in the HR feed and had a disabled Oracle account, but the AD account was still enabled and retained HR group membership. This exposed an offboarding gap. It was not remediated in this exercise, and the observed counts do not establish the accuracy of every match.

**Not implemented:** IQService, AD provisioning, automated AD lifecycle workflows, further investigation of unmatched identities, and AD-to-Entra sync. The results are author-reported hands-on lab observations, not published runtime logs or independent replication.

[Back to the Northstar AD lab](README.md) · [Evidence ledger](../docs/evidence/README.md)
