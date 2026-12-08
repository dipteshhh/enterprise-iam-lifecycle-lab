# Validation and troubleshooting

**E-006 · December 8, 2026 · Owner-reported runtime outcomes.** The checks below summarize tests performed in the isolated Northstar lab. They are not raw captures or an independent reproduction.

| Test | Expected | Reported result |
| --- | --- | --- |
| HR share access | Allow the enrolled test user and deny a nonmember | Both controls behaved as expected. |
| HR group removal | Deny access using a fresh sign-in token | Denied after fresh sign-in; the previous session still had access. |
| Scoped help-desk rights | Permit delegated resets and unlocks; deny unrelated changes | Tested reset and unlock. A reset outside the reset test's OU and user creation were denied. |
| Administrator password policy | Reject a short password and allow a compliant one; enforce lockout | Short password rejected; a 20-character password accepted; three failed attempts triggered lockout. The regular-user control was unaffected by the fine-grained policy. |
| Object recovery | Restore the deleted test user | Restored through AD Administrative Center; identity and location checked. |
| gMSA | Validate on the authorized host | DC01 returned success; no application test. |
| DC01 offline | Continue selected directory operations on DC02 | Fresh domain sign-in, user creation, password-policy tests, admin recovery and delegated resets worked. |
| DC01 restored | Bring replication back to a healthy state | DNS lookup failure (8524) investigated; manual sync followed by zero reported failures in the recovery check. |
| RID Master transfer | Show DC02 as owner after transfer | Ownership verified after the ADUC transfer. |
| Site and subnet | Map a subnet and relocate a DC | Simulated on one existing virtual network; temporary site removed. |

## DNS replication incident

When DC01 returned, AD replication reported error 8524, a DNS lookup failure. The recovery sequence was to investigate name resolution, manually synchronize the controllers after remediation, and check the replication result rather than assuming that powering DC01 on was enough. The recovery check reported zero failures. A fresh replication capture after site cleanup is still pending.

## Read-only evidence checklist

Run only in the isolated lab. Review and sanitize output before publishing.

```powershell
repadmin /replsummary
repadmin /showrepl
netdom query fsmo
Get-ADDomain | Select-Object DomainMode, RIDMaster
Get-ADForest | Select-Object ForestMode, SchemaMaster, DomainNamingMaster
```

Record the date and expected versus actual outcome. For the GPO evidence, retain the winning settings and relevant client result. For group and delegation tests, retain both the allowed and denied cases. Do not commit credentials, tenant exports, real identities or raw screenshots.

The outage sampled operations in one lab. It does not establish a production recovery objective, routed multi-site failover, FSMO seizure, or an in-place functional-level raise. No independently executed AD-to-Entra or IIQ-to-AD result is claimed.
