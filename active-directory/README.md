# Northstar Active Directory lab

**Completed December 8, 2026 · Independent home lab · Windows Server 2025, Windows 11 Pro, VMware Workstation Pro**

Northstar is a fictional organization. The lab addresses three operating needs: give HR staff access to their files, let help desk staff reset passwords without Domain Admin rights, and keep core directory operations available when one controller is offline.

| Scenario | Outcome |
| --- | --- |
| HR file access | Used AGDLP (accounts → global groups → domain local groups → permissions) and share/NTFS controls. A nonmember was denied; a removed member lost access after a fresh sign-in. |
| Delegated help desk | Scoped resets and unlocks to a separate admin identity. Tested authorized operations through RSAT and rejected out-of-scope actions. |
| Controller outage | Tested fresh sign-in, account creation and delegated resets while DC01 was offline. Traced replication error 8524 to DNS lookup failure after restoration, synchronized the DCs and recorded zero reported failures in the recovery check. |

## Explore the lab

- [Architecture and build](architecture.md): two writable controllers, DNS, global catalog, FSMO roles, one site and two domain-joined client workstations.
- [Validation and troubleshooting](validation.md): expected and reported outcomes, evidence limits and read-only verification commands.
- [Northstar AD onboarding in IdentityIQ over LDAPS](identityiq-ldaps.md): December 14 integration, verified read-side results, and the offboarding gap. AD provisioning remains deferred; AD-to-Entra sync remains planned.
- [IdentityIQ lifecycle lab](../README.md): earlier Joiner and Leaver automation against synthetic HR and Oracle.

Results are owner-reported tests in an isolated VM lab. No production use, end-to-end hybrid identity or Microsoft credential is claimed. Raw logs, screenshots and credentials are not included.
