# Architecture and build

The lab uses a single forest, tree and domain, `northstar.test`, at Windows Server 2025 domain and forest functional levels. Both writable DCs provide DNS and Global Catalog. The one operational site, CLE, has one mapped VMware NAT subnet. Public diagrams omit host IP addresses.

```mermaid
flowchart LR
    subgraph CLE["CLE site | isolated VMware NAT"]
        C["HR and IT Windows 11 clients"]
        D1["DC01 | AD DS, DNS, GC"]
        D2["DC02 | AD DS, DNS, GC"]
        C --> D1
        C --> D2
        D1 <-->|"AD replication"| D2
    end
    HR["Synthetic Workday HR feed"] -->|"Authoritative employment attributes"| I["SailPoint IdentityIQ 8.3"]
    D1 -->|"Read: LDAPS account and group aggregation"| I
    I -.->|"AD provisioning deferred"| D1
    D1 -.->|"Planned scoped sync"| E["Microsoft Entra ID"]
```

| Controller | FSMO roles in final reported state |
| --- | --- |
| DC01 | Schema Master, Domain Naming Master, PDC Emulator, Infrastructure Master |
| DC02 | RID Master, transferred through ADUC |

## Build sequence

1. Configured VMware NAT, static controller addresses and AD DNS forward/reverse lookup zones. Checked DNS resolution and domain controller discovery.
2. Installed AD DS, promoted DC01, then promoted a second writable controller in the same domain. Joined HR and IT Windows 11 clients and used RSAT for remote administration.
3. Created OUs and synthetic identities. Used group nesting to grant HR access to the test share, then checked access and revocation. Separated regular and administrative accounts and delegated password resets and account unlocks.
4. Linked and tested user Group Policy. Used fine-grained password policy to apply stricter requirements to test administrative accounts. Bulk-provisioned four test users from CSV using PowerShell, tested disable/re-enable and restored a deleted user through AD Recycle Bin.
5. Created the KDS root key and a Payroll gMSA, authorized and installed it on DC01, and checked it with `Test-ADServiceAccount`. This validates one host, not a running application.
6. Created a temporary site, associated a subnet, moved a controller and inspected link cost, interval and schedule. The temporary site was removed; no separate routed network or WAN replication was tested.

## Integration boundaries

The [December 14 integration](identityiq-ldaps.md) used the AD Direct connector over LDAPS to ingest accounts and groups. A lab Enterprise Root CA signed the domain controller certificate, and Tomcat used a dedicated Java truststore. The solid directory-to-IdentityIQ arrow represents the implemented read path. The dashed arrows are separate future work: AD writes and AD-to-Entra sync. SailPoint ISC remains a separate learning track.
