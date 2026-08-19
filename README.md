# edge-patching

Scripts and tooling for scheduling and orchestrating ESXi image-based remediation across standalone branch-office hosts via the vCenter REST API.

Built to solve a specific problem: patching single-host branch sites where VMs can't vMotion, graceful shutdown order matters (SQL → App → DC), and you need to run multiple sites in parallel with a throttle. Native vSphere UI handles none of that.

> Full write-up: [A Better Way to Patch Edge Hosts](https://burdweiser.com/blog/2026-08-19-a-better-way-to-patch-edge-hosts/)

---

## Files

| File | Description |
|---|---|
| `esxi-patching-portal.html` | Self-contained frontend portal — open directly in a browser, no server required. Includes the batch job wizard, host selection table with vLCM compliance view, and active job monitoring. |
| `Get-HostInventory.ps1` | PowerCLI script that connects to vCenter, discovers standalone hosts in a named datacenter (excluding clustered hosts), classifies VMs by type (DC / SQL / APP), and writes inventory to SQL Server via MERGE/UPSERT. |
| `esxi-portal-schema.sql` | SQL Server schema — six tables: `QueryRuns`, `SiteVMs`, `VMInventorySnapshots`, `Jobs`, `JobSites`, `AuditLog`. Includes GRANT statements for the IIS App Pool account and job service account. |

---

## Prerequisites

- **vCenter Server** 7.x or 8.x (REST API v8 used for vLCM calls)
- **PowerShell 7+** with `VMware.PowerCLI` module
- **SQL Server 2019+** — Windows Auth (Integrated Security); no SQL logins required
- **.NET 8 / ASP.NET Core** for the backend API (not included here — see blog post for architecture overview)

---

## Quick Start

### 1. Deploy the SQL schema

Edit `esxi-portal-schema.sql` — replace the two placeholder account names at the bottom with your actual service accounts:

```sql
-- Replace these:
[DOMAIN\svc-iis-esxiportal]
[DOMAIN\svc-esxipatch]
```

Run against a new database:

```sql
CREATE DATABASE ESXiPatchPortal;
GO
-- then run esxi-portal-schema.sql in that database context
```

### 2. Store the vCenter credential

On the web server, under the account that will run the job (`svc-esxipatch`), create a DPAPI-encrypted credential file:

```powershell
Get-Credential | Export-Clixml -Path C:\Secrets\vcenter-svc-cred.xml
```

This file is only decryptable by the same Windows account on the same machine.

### 3. Run the inventory script

```powershell
.\Get-HostInventory.ps1 `
    -VCenterFqdn    vcenter.corp.local `
    -DatacenterName "Branch Offices" `
    -SqlServer       SQL01 `
    -SqlDatabase     ESXiPatchPortal `
    -CredentialFile  C:\Secrets\vcenter-svc-cred.xml `
    -QueryRunId      1
```

`QueryRunId` should match a row you've pre-inserted in `QueryRuns` (the API does this before invoking the script).

### 4. Try the portal demo

Open `esxi-patching-portal.html` directly in a browser — no backend or vCenter connection required. It simulates a full query + batch job workflow against a lab dataset of 100 standalone hosts.

---

## VM Shutdown Ordering

The inventory script classifies each VM by name pattern and assigns default ordering:

| VM Type | Shutdown Order | Power-On Order |
|---------|---------------|----------------|
| APP | 1st (earliest) | 3rd (last) |
| SQL | 2nd | 2nd |
| DC | Last | 1st (first) |

Name patterns used for classification (edit `Get-VMType` in the script to match your naming convention):

```powershell
if ($VMName -match '(?i)(sql|db\d|database)') { return 'SQL' }
if ($VMName -match '(?i)(dc\d|domainctrl|addc)') { return 'DC' }
return 'APP'
```

VMs with `CustomOrdered = 1` in SQL are never overwritten by subsequent inventory syncs — set this flag for any VM whose order you've manually adjusted in the portal.

---

## Key vCenter REST API Calls

**Trigger vLCM image remediation:**
```
POST /api/esx/settings/hosts/{host_id}/software?action=apply
```

**Poll task status:**
```
GET /api/cis/tasks/{taskId}?action=get
```

**Session heartbeat (run every ~20 min to prevent token expiry):**
```
GET /api/session
```

Host MoRef ID from PowerCLI:
```powershell
$hostMoRef = ($vmHost.Id -split ':')[1]   # "HostSystem:host-42" → "host-42"
```

---

## Related

- [hclcheck](https://github.com/burdweiser/hclcheck) — VMware HCL compliance checker
- [burdweiser.com](https://burdweiser.com) — Virtually Wiser
