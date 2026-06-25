# Windows Server RDS Learning Path 07 — Validate DC01 DNS SYSVOL and Netlogon

**Level:** Beginner · **Module:** 7/70

## Goal
Validate AD DS, DNS, SYSVOL, Netlogon, time and core services before any RDS server or client joins the domain.

## Setup
1. Run `dcdiag` general and DNS tests.
2. Verify ADWS, DNS, DFSR, KDC, Netlogon, NTDS and W32Time.
3. Confirm SYSVOL and NETLOGON shares.
4. Resolve LDAP and Kerberos SRV records.
5. Review Directory Service, DNS Server, DFS Replication and System logs.
6. Stop and remediate any unexplained core failure.

```powershell
dcdiag.exe /v
dcdiag.exe /test:DNS /v
Get-Service ADWS,DNS,DFSR,KDC,Netlogon,NTDS,W32Time
Get-SmbShare -Name SYSVOL,NETLOGON
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.lab
Resolve-DnsName -Type SRV _kerberos._tcp.corp.lab
w32tm.exe /query /status
```

## Evidence
Save full `dcdiag`, DNS test, service/share state, SRV queries, time status and event summaries under `evidence/`. Record root cause and retest output for every failure.

## Troubleshooting
Advertising failures usually require DNS, Netlogon or SYSVOL investigation. Kerberos issues require correct DNS and time before account resets.

## Security
A successful sign-in is not a health assessment. Preserve raw diagnostics privately and publish only sanitized summaries.

## Rollback
No cleanup; preserve this as the first healthy domain baseline.

## Next
`Windows-Server-RDS-Learning-Path-08-Create-RDS-Users-Groups-and-OUs`
