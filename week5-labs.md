# Week 5 Labs – Hybrid Identity: Entra Connect & Cloud Sync

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1–4 labs complete. Entra ID P1 tenant active.

> **Lab environment note:** A full sync lab requires a local VM running Windows Server with Active Directory Domain Services. If you don't have a VM, Labs 1–2 and 4–9 are portal walkthroughs and PowerShell inspection labs that work in a cloud-only tenant. Lab 3 is VM-only and clearly marked.

> **Portal structure note:** The Entra Connect blade is now organised into three sections in the left nav — **Get started**, **Cloud Sync**, and **Connect Sync**. The old "Azure AD Connect sync" label is gone. All portal paths in this lab file reflect the current UI.

> **Deprecation notice:** Microsoft is deprecating the MSOnline PowerShell module. If you have an existing Entra Connect sync installation, ensure you are running version **2.4.18.0 or higher** to avoid being impacted. This warning appears as a banner on the Get started page.

---

## Lab 1: Understand the Hybrid Identity Options

Concept-first lab — no configuration required. Understand the architecture before touching anything.

**The three sync options:**

| Method | How it works | MFA support | On-prem dependency |
|---|---|---|---|
| Password Hash Sync (PHS) | Password hashes synced to Entra ID. Auth happens in the cloud. | Full cloud MFA | Low — sync agent only |
| Pass-Through Authentication (PTA) | Auth request passed to on-prem AD agent in real time. | Full cloud MFA | High — agent must be online |
| Federation (AD FS) | Auth delegated entirely to on-prem AD FS server. | Depends on AD FS config | Very high — AD FS must be online |

**Connect Sync vs Cloud Sync:**

| | Connect Sync | Cloud Sync |
|---|---|---|
| Installation | Full on-prem server agent | Lightweight provisioning agent |
| Topology support | Complex multi-forest | Single or multi-forest with limitations |
| Writeback features | Full (group, device, password) | Limited writeback |
| Updates | Manual or scheduled | Auto-updates via Azure |
| High availability | Manual — second server | Built-in — multiple agents |
| Recommended for | Complex enterprise environments | New deployments, cloud-first, M&A scenarios |

**Key decision point:** For most organisations doing a cloud migration, PHS is the recommended starting point — authentication continues even if on-prem infrastructure goes down, which PTA and Federation cannot guarantee.

**Portal — explore the current Entra Connect structure:**

Entra ID → Entra Connect

You will see three sections in the left nav: **Get started**, **Cloud Sync**, **Connect Sync**. Click through each one to understand the layout before configuring anything.

- **Get started → Learn tab:** Overview of Cloud Sync and its use cases
- **Get started → Access tab:** Confirms you need Hybrid Identity Administrator or Global Administrator role
- **Get started → Manage tab:** Two download buttons — Cloud Sync provisioning agent and Connect Sync agent

---

## Lab 2: Explore Connect Sync Status (Portal Walkthrough)

> **No VM required** — documents what the Connect Sync blade shows before any configuration.

**Portal:** Entra ID → Entra Connect → Connect Sync

You will see several sections on this page. In a clean cloud-only tenant they all show as unconfigured:

**PROVISION FROM ACTIVE DIRECTORY**
- Microsoft Entra Connect sync → **Not installed**
- Last sync → **Sync has never run**
- Password Hash Sync → **Disabled**

**USER SIGN-IN** — all showing Disabled with 0 domains or agents:
- Federation
- Seamless single sign-on
- Pass-through authentication
- Email as alternate login ID

**STAGED ROLLOUT OF CLOUD AUTHENTICATION**
Allows gradual migration from federated auth to cloud auth — useful when moving from AD FS to PHS without a hard cutover.

**ON-PREMISES APPLICATIONS**
Links to Application Proxy — for publishing on-prem web apps through Entra without a VPN.

This entire page is your **baseline screenshot** for your video — it's the "before" state that shows a cloud-only tenant with no hybrid configuration.

**PowerShell — confirm no sync configured:**
```powershell
Connect-MgGraph -Scopes "Directory.Read.All"

Get-MgOrganization |
    Select-Object DisplayName,
        @{N="OnPremSync"; E={$_.OnPremisesSyncEnabled}},
        @{N="LastSync";   E={$_.OnPremisesLastSyncDateTime}},
        @{N="SyncClient"; E={$_.OnPremisesSyncClientVersion}} |
    Format-List
```

All values should be null or false in a cloud-only tenant.

---

## Lab 3: Install Connect Sync (VM Required)

> **Skip to Lab 4 if no VM is available.** This lab requires a Windows Server VM running Active Directory Domain Services (AD DS). 
> **The Golden Rule of Hybrid Identity:** Always perfectly stage your on-premises Active Directory *before* installing the sync engine.

### Phase 1: The "Non-Routable Domain" Gotcha (SC-300 Alert)
Most lab environments (and many older enterprises) use internal, non-routable root domains like `c2.lab` or `corp.local`. Entra ID cannot verify a `.lab` domain on the public internet. By default, it will forcefully rewrite synced user UPNs to your fallback tenant domain (e.g., `alice@yourtenant.onmicrosoft.com`).

To fix this, we must configure an **Alternative UPN Suffix** so users can log in with your verified public domain (`secdrivor.com`).

> **Pro Tip: Why not just name the local AD `secdrivor.com`?** > Doing so creates a "Split-Brain DNS" nightmare. Your internal Domain Controllers will think they own the entire `secdrivor.com` namespace. If a user tries to access your public website, the DC won't find the record and the connection will fail. Microsoft best practice dictates using an internal non-routable domain (`.lab`) paired with an Alternative UPN Suffix for the user experience.

**Add the Suffix:**
1. On your Windows Server VM, open **Server Manager**.
2. Click **Tools** > **Active Directory Domains and Trusts**.
3. Right-click the very top-level node: **Active Directory Domains and Trusts** *(Do not right-click your domain name)*.
4. Select **Properties**.
5. In the "Alternative UPN suffixes" box, type exactly: `secdrivor.com`
6. Click **Add**, then click **OK**.

### Phase 2: Stage the On-Premises Active Directory
Run the following PowerShell script on your Domain Controller to build a clean `EntraSyncLab` OU, populated with users whose UPNs are perfectly staged with your public domain.

```powershell
# Import the Active Directory module
Import-Module ActiveDirectory

# Define your domains
$localDomain = "c2.lab"
$publicDomain = "secdrivor.com" # The magic variable for a perfect sync
$dcPath = "DC=c2,DC=lab"
$ouName = "EntraSyncLab"
$ouPath = "OU=$ouName,$dcPath"

# 1. Create a dedicated OU for the lab
Write-Host "Creating OU: $ouName..." -ForegroundColor Cyan
try {
    New-ADOrganizationalUnit -Name $ouName -Path $dcPath -ErrorAction Stop
    Write-Host "  -> OU created successfully." -ForegroundColor Green
} catch {
    Write-Host "  -> OU already exists or could not be created." -ForegroundColor Yellow
}

# 2. Define a standard secure password
$securePassword = ConvertTo-SecureString "SyncLab@2026!" -AsPlainText -Force

# 3. Define the sample users
$users = @(
    @{ First="Alice"; Last="Admin"; Dept="IT"; Title="Systems Administrator" },
    @{ First="Bob"; Last="Builder"; Dept="Engineering"; Title="Software Engineer" },
    @{ First="Charlie"; Last="Cloud"; Dept="Engineering"; Title="DevOps Engineer" }
)

# 4. Create the Users with the PUBLIC domain suffix
Write-Host "Creating Users..." -ForegroundColor Cyan
foreach ($u in $users) {
    # Generate UPN using the public domain (e.g., alice.admin@secdrivor.com)
    $upn = "$($u.First.ToLower()).$($u.Last.ToLower())@$publicDomain"
    $sam = "$($u.First.Substring(0,1).ToLower())$($u.Last.ToLower())"

    New-ADUser -Name "$($u.First) $($u.Last)" `
        -GivenName $u.First `
        -Surname $u.Last `
        -DisplayName "$($u.First) $($u.Last)" `
        -UserPrincipalName $upn `
        -SamAccountName $sam `
        -EmailAddress $upn `
        -Department $u.Dept `
        -Title $u.Title `
        -AccountPassword $securePassword `
        -Enabled $true `
        -PasswordNeverExpires $true `
        -Path $ouPath

    Write-Host "  -> Created user: $upn" -ForegroundColor Green
}

# 5. Create Security Groups
Write-Host "Creating Groups..." -ForegroundColor Cyan
$groups = @("grp-onprem-it", "grp-onprem-engineering")

foreach ($g in $groups) {
    New-ADGroup -Name $g -GroupCategory Security -GroupScope Global -Path $ouPath
    Write-Host "  -> Created group: $g" -ForegroundColor Green
}

# 6. Add Users to Groups
Write-Host "Assigning Group Memberships..." -ForegroundColor Cyan
Add-ADGroupMember -Identity "grp-onprem-it" -Members "aadmin"
Add-ADGroupMember -Identity "grp-onprem-engineering" -Members "bbuilder", "ccloud"

Write-Host "Lab setup complete! Your on-prem environment is perfectly staged." -ForegroundColor Green
```

### Phase 3: Install Connect Sync (Custom Configuration)
We will use **Custom Settings** to perform "OU Filtering." This ensures we only sync our clean lab users, leaving built-in Windows administrative groups behind.

1. Download the agent: Entra ID → Entra Connect → Get started → Manage tab → **Download Connect Sync Agent**
2. Run the installer, accept the terms, and click **Customize** (Do NOT click Express Settings).
3. **Required Components:** Leave defaults and click Install.
4. **User sign-in:** Leave Password Hash Synchronization selected and click Next.
5. **Connect to Microsoft Entra ID:** Enter your cloud Global Administrator credentials.
6. **Connect your Directories:** Add your `c2.lab` forest. 
    > **Security Pro-Tip:** You will receive a red error if you try to use your `Administrator` account for the sync. Entra Connect enforces **Least Privilege** and requires a dedicated `MSOL_` service account. Select **"Create new AD account"** and enter your `Administrator` credentials. Entra Connect will temporarily use them to generate a secure `MSOL_` account in the background, and then forget your admin password. *(Note for Red Teamers: Compromising this `MSOL_` account is a primary path to executing a DCSync attack).*
7. **Entra sign-in configuration:** Check "Continue without matching all UPN suffixes to verified domains" and click Next.
8. **Domain and OU Filtering:** Select "Sync selected domains and OUs". Uncheck the root domain, and check **ONLY the `EntraSyncLab` OU**. This keeps the "junk drawer" out of the cloud.
9. Click **Next** through the remaining screens, ensure "Start the synchronization process" is checked, and click **Configure**.

---

## Lab 4: Inspect Sync Status and Synced Objects

> **Works in cloud-only tenant** — returns empty or null results, useful as the before state.

**Portal:** Entra ID → Entra Connect → Connect Sync

Review the page sections documented in Lab 2. After sync is configured, the USER SIGN-IN section shows which method is active and how many domains or agents are registered.

**PowerShell — check sync status:**
```powershell
Connect-MgGraph -Scopes "Directory.Read.All"

Get-MgOrganization |
    Select-Object DisplayName,
        @{N="OnPremSync"; E={$_.OnPremisesSyncEnabled}},
        @{N="LastSync";   E={$_.OnPremisesLastSyncDateTime}},
        @{N="SyncClient"; E={$_.OnPremisesSyncClientVersion}} |
    Format-List
```

**PowerShell — find any synced users:**
```powershell
Get-MgUser -All -Filter "onPremisesSyncEnabled eq true" |
    Select-Object DisplayName, UserPrincipalName,
        OnPremisesDistinguishedName,
        OnPremisesDomainName,
        OnPremisesSamAccountName |
    Format-Table -AutoSize
```

**PowerShell — find any synced groups:**
```powershell
Get-MgGroup -All -Filter "onPremisesSyncEnabled eq true" |
    Select-Object DisplayName, OnPremisesDistinguishedName,
        OnPremisesDomainName |
    Format-Table -AutoSize
```

---

## Lab 5: Understand Seamless SSO

Seamless SSO lets users on domain-joined machines sign into cloud apps without a password prompt — their Windows Kerberos ticket is used automatically.

**How it works:**
1. User signs into their domain-joined Windows machine
2. They open a browser and navigate to a Microsoft 365 app
3. The browser silently sends a Kerberos ticket to Entra ID
4. Entra validates it against the `AZUREADSSOACC` computer account created in AD during Connect Sync setup
5. User is signed in without any credential prompt

**Portal — view Seamless SSO status:**

Entra ID → Entra Connect → Connect Sync → **USER SIGN-IN** section → **Seamless single sign-on** row

In a cloud-only tenant this shows **Disabled — 0 domains**. After configuring Connect Sync with Seamless SSO enabled, your AD domain name appears here.

**PowerShell — check if Seamless SSO is configured:**
```powershell
Connect-MgGraph -Scopes "Directory.Read.All"

# AZUREADSSOACC computer account only exists if Seamless SSO is configured
Get-MgDevice -Filter "displayName eq 'AZUREADSSOACC'" |
    Select-Object DisplayName, AccountEnabled, OperatingSystem |
    Format-Table -AutoSize
```

Returns nothing in a cloud-only tenant — expected and useful as the before state.

---

## Lab 6: Install and Configure Cloud Sync (VM Required)

> **SC-300 Alert & Golden Rule:** You can run both Entra Connect Sync and Entra Cloud Sync in the same environment, but they must **never** overlap. If they try to manage the same OU or users, it will cause sync conflicts. Because Connect Sync is already managing the `EntraSyncLab` OU from Lab 3, we must create a dedicated OU for Cloud Sync.

Cloud Sync uses a lightweight provisioning agent instead of a full SQL-backed installation. It is the preferred option for new deployments, M&A scenarios, and disconnected forests.

### Phase 1: Stage the Active Directory for Cloud Sync
Run this script on your Windows Server VM to create a new OU and a new test user specifically for this lab.

**PowerShell — Run on Domain Controller:**

    Import-Module ActiveDirectory
    
    $publicDomain = "secdrivor.com"
    $dcPath = "DC=c2,DC=lab"
    $ouName = "CloudSyncLab"
    $ouPath = "OU=$ouName,$dcPath"
    
    # 1. Create the dedicated Cloud Sync OU
    Write-Host "Creating OU: $ouName..." -ForegroundColor Cyan
    try {
        New-ADOrganizationalUnit -Name $ouName -Path $dcPath -ErrorAction Stop
        Write-Host "  -> OU created successfully." -ForegroundColor Green
    } catch {
        Write-Host "  -> OU already exists." -ForegroundColor Yellow
    }
    
    # 2. Create a test user for Cloud Sync
    $securePassword = ConvertTo-SecureString "SyncLab@2026!" -AsPlainText -Force
    $upn = "diana.cloud@$publicDomain"
    
    Write-Host "Creating User: Diana Cloud..." -ForegroundColor Cyan
    New-ADUser -Name "Diana Cloud" `
        -GivenName "Diana" `
        -Surname "Cloud" `
        -DisplayName "Diana Cloud" `
        -UserPrincipalName $upn `
        -SamAccountName "dcloud" `
        -Department "Marketing" `
        -AccountPassword $securePassword `
        -Enabled $true `
        -PasswordNeverExpires $true `
        -Path $ouPath
    
    Write-Host "Lab setup complete! Diana Cloud is ready in the $ouName OU." -ForegroundColor Green


### Phase 2: Install the Provisioning Agent
You will install the lightweight agent on the exact same VM where Entra Connect Sync is installed.

1. **Portal:** Entra ID → Entra Connect → Get started → Manage tab → **Download Provisioning agent**.
2. Transfer the installer to your Windows Server VM and run it.
3. Accept the terms and click **Install**.
4. The Configuration Wizard will open. Click **Next**.
5. **Select Extension:** Choose **HR-driven provisioning and Microsoft Entra Cloud Sync** and click Next.
6. **Connect to Entra ID:** Authenticate with your Global Administrator account.
7. **Configure Active Directory:** Click **Add Directory**, enter your local `c2.lab` domain, and provide your `c2\Administrator` credentials. 
8. Click **Confirm** and let the agent register. Once complete, click **Exit**.

### Phase 3: Configure Cloud Sync Scope in the Portal
Now we configure the sync engine in the cloud to grab our new OU.

1. **Portal:** Entra ID → Entra Connect → Cloud Sync → **Configurations**.
2. Click **New configuration** and select **AD to Entra ID sync**.
3. Select your `c2.lab` domain from the dropdown. Leave "Enable password hash sync" checked, and click **Create**.
4. You are now on the configuration screen. Click on **Scope filters** (under Manage).
5. Change the dropdown from "All users" to **Selected organizational units**.
6. Type exactly: `OU=CloudSyncLab,DC=c2,DC=lab` and click **Add**.
7. Click **Save** at the top.
8. Back on the main configuration screen, under **Settings**, change the configuration status to **Enable**.
9. Click **Save** at the top.

### Phase 4: Verify the Sync
Cloud Sync operates on a much faster timer than Entra Connect (every 2 minutes instead of every 30 minutes).

**Portal — Check Provisioning Logs:**
Entra ID → Entra Connect → Cloud Sync → **Provisioning logs**. 
Within a few minutes, you should see an "Export" action successfully creating Diana Cloud in Entra ID.

**PowerShell — Verify the User:**

    Connect-MgGraph -Scopes "Directory.Read.All"
    
    Get-MgUser -Filter "UserPrincipalName eq 'diana.cloud@secdrivor.com'" |
        Select-Object DisplayName, UserPrincipalName, OnPremisesSyncEnabled |
        Format-List

If Diana shows up with `OnPremisesSyncEnabled` set to `True`, your Cloud Sync configuration was a complete success!

---

## Lab 7: Understand Attribute Flow and the ImmutableId

Understanding what syncs and in which direction is exam-critical content.

**Sync direction:**

| Direction | What it means |
|---|---|
| Inbound (AD → Entra) | User attributes flow from AD to Entra — display name, UPN, department etc. |
| Outbound (Entra → AD) | Writeback — password writeback, group writeback, device writeback |

**Key attributes that sync by default:**

| AD Attribute | Entra Attribute |
|---|---|
| `sAMAccountName` | `onPremisesSamAccountName` |
| `userPrincipalName` | `userPrincipalName` |
| `mail` | `mail` |
| `department` | `department` |
| `memberOf` | Group membership |
| `pwdLastSet` | `onPremisesLastPasswordChangeDateTime` |
| `objectGUID` | `onPremisesImmutableId` |

The `onPremisesImmutableId` is the most important — derived from the AD `objectGUID`, it permanently links the cloud object to the on-prem object. This prevents duplicate accounts during sync and is what soft-matching and hard-matching use during migrations.

**PowerShell — inspect a synced user's on-prem attributes (run after sync is configured):**
```powershell
# We will inspect Alice Admin to view her ImmutableId
$user = Get-MgUser -Filter "UserPrincipalName eq 'alice.admin@secdrivor.com'" `
    -Property "DisplayName, UserPrincipalName, OnPremisesSyncEnabled,
               OnPremisesDistinguishedName, OnPremisesSamAccountName,
               OnPremisesDomainName, OnPremisesLastSyncDateTime,
               OnPremisesImmutableId"

$user | Format-List
```

---

## Lab 8: Password Hash Sync Deep Dive

PHS is the most commonly tested sync method and the most misunderstood.

**What PHS actually syncs:**
- A hash of the hash of the password — not the plaintext and not the original NTLM hash
- The hash is salted and encrypted before leaving on-prem
- Changed passwords sync within 2 minutes

**What PHS does NOT sync:**
- Plaintext passwords
- The original NTLM hash
- Smart card or certificate credentials

**Security implications worth explaining.**
- Microsoft cannot reverse the synced hash to recover the original password
- If Entra is breached, on-prem passwords are not exposed
- If AD is compromised and passwords change, those changes reach Entra within 2 minutes — both a feature and a risk

**Unique benefit of PHS — leaked credentials detection:**

PHS enables Entra ID Protection to compare your synced hashes against Microsoft's database of credentials found in public breach dumps. If a match is found, the user is flagged as high-risk automatically. This feature is **only available with PHS** — not PTA or Federation.

**Portal — confirm PHS status:**

Entra ID → Entra Connect → Connect Sync → **PROVISION FROM ACTIVE DIRECTORY** section → **Password Hash Sync** row

Cloud-only tenant shows **Disabled**. After Connect Sync with PHS is configured it shows **Enabled**.

**Portal — where leaked credential detections appear:**

Entra ID → ID Protection → Risky users

---

## Lab 9: Sync Health and Common Errors

> **Works in cloud-only tenant** — returns empty results, useful as the before state.

**Portal — sync health:**

Entra ID → Entra Connect → Connect Sync → **HEALTH AND ANALYTICS** section → Microsoft Entra Connect Health

**Portal — Cloud Sync provisioning logs:**

Entra ID → Entra Connect → Cloud Sync → Provisioning logs

Shows per-object sync activity — created, updated, skipped, or failed entries.

**Common sync errors to know for the exam:**

| Error | Cause |
|---|---|
| `AttributeValueMustBeUnique` | Duplicate UPN or ProxyAddress across objects |
| `InvalidSoftMatch` | Object matching conflict between cloud and on-prem |
| `ExportErrorThresholdExceeded` | Sync stopped — too many deletions detected in one cycle |
| `DataValidationFailed` | Attribute value violates Entra validation rules |

**PowerShell — check provisioning logs:**
```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"

$sevenDaysAgo = (Get-Date).AddDays(-7).ToString("yyyy-MM-ddT00:00:00Z")

Get-MgAuditLogProvisioning `
    -Filter "activityDateTime ge $sevenDaysAgo" `
    -Top 20 |
    Select-Object ActivityDateTime, ActivityDisplayName,
        StatusInfo, SourceIdentity, TargetIdentity |
    Format-Table -AutoSize
```

**PowerShell — check tenant sync timestamps:**
```powershell
Get-MgOrganization |
    Select-Object DisplayName,
        OnPremisesSyncEnabled,
        OnPremisesLastSyncDateTime,
        OnPremisesSyncClientVersion |
    Format-List
```

---

## Checklist Before Moving to Week 6

- [ ] Understood the three hybrid identity options — PHS, PTA, Federation — and when to use each
- [ ] Understood the difference between Connect Sync and Cloud Sync
- [ ] Explored Get started blade — noted Learn, Access, and Manage tabs and deprecation warning
- [ ] Explored Connect Sync blade — documented all sections and baseline state
- [ ] Explored Cloud Sync blade — noted Configurations, Agents, Provisioning logs, Insights structure
- [ ] Understood Seamless SSO flow and the AZUREADSSOACC account
- [ ] Understood what PHS syncs, what it does not sync, and the leaked credentials detection benefit
- [ ] Reviewed common sync errors and what causes them
- [ ] If VM available: Connect Sync agent installed via Custom Settings, initial sync completed, and only `EntraSyncLab` users visible in Entra.