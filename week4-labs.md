# Week 4 Labs – Conditional Access & The What-If Tool

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1, 2, and 3 labs complete. Security Defaults disabled. MFA registered for `lab-user01`. Custom Authentication Strength created. Break-glass account exists at `breakglass@secdrivor.com`.

> **Critical reminder before starting:** Every Conditional Access policy you create in this week must explicitly exclude `breakglass@secdrivor.com`. Skipping this on even one policy is how you get locked out of your own tenant.

---

## Lab 1: Understand the CA Policy Anatomy

Before creating any policy, spend time understanding the structure. Every CA policy has the same building blocks.

**Portal:** Entra ID → Conditional Access → Policies

Review any existing policies. In a fresh tenant with Security Defaults disabled you should see none. This is your clean starting point.

**CA policy structure:**

| Section | What it controls |
|---|---|
| Assignments → Users | Who the policy applies to |
| Assignments → Target resources | Which apps or actions trigger it |
| Assignments → Conditions | Additional signals — location, device, risk, client app |
| Access controls → Grant | What happens when conditions are met — block or require something |
| Access controls → Session | Persistent browser session, sign-in frequency, app-enforced restrictions |
| Enable policy | Report-only, On, or Off |

**PowerShell — connect with CA scopes:**
```powershell
Connect-MgGraph -Scopes "Policy.ReadWrite.ConditionalAccess", "Application.Read.All", "Directory.Read.All"
```

---

## Lab 2: Create a Named Location

Named locations let you define trusted IP ranges or countries. You'll use this in later policies to differentiate trusted vs untrusted locations.

**Portal:** Entra ID → Conditional Access → Named locations → New location → IP ranges location

| Field | Value |
|---|---|
| Name | `Trusted - Home Lab` |
| Mark as trusted location | Yes |
| IP ranges | Your current public IP (visit [https://whatismyip.com](https://whatismyip.com)) in CIDR format e.g. `203.0.113.10/32` |

Click **Create**.

**PowerShell:**
```powershell
$ipRange = @{
    "@odata.type" = "#microsoft.graph.iPv4CidrRange"
    cidrAddress   = "203.0.113.10/32"  # Replace with your actual public IP
}

$params = @{
    "@odata.type"          = "#microsoft.graph.ipNamedLocation"
    displayName            = "Trusted - Home Lab"
    isTrusted              = $true
    ipRanges               = @($ipRange)
}

New-MgIdentityConditionalAccessNamedLocation -BodyParameter $params
```

**Verify:**
```powershell
Get-MgIdentityConditionalAccessNamedLocation |
    Select-Object DisplayName, Id, AdditionalProperties |
    Format-Table -AutoSize
```

---

## Lab 3: Block Legacy Authentication

Legacy authentication protocols (SMTP, IMAP, POP3, older Office clients) do not support MFA and are a primary vector for password spray attacks. This is one of the first policies any tenant should have.

**Portal:** Entra ID → Conditional Access → Policies → New policy

| Field | Value |
|---|---|
| Name | `CA001 - Block Legacy Authentication` |
| Users | Include: All users / Exclude: `breakglass@secdrivor.com` |
| Target resources | Include: All cloud apps |
| Conditions → Client apps | Tick: Exchange ActiveSync clients, Other clients |
| Grant | Block access |
| Enable policy | On |

**PowerShell:**
```powershell
$breakglass = Get-MgUser -Filter "UserPrincipalName eq 'breakglass@secdrivor.com'"

$params = @{
    displayName = "CA001 - Block Legacy Authentication"
    state       = "enabled"
    conditions  = @{
        users = @{
            includeUsers = @("All")
            excludeUsers = @($breakglass.Id)
        }
        applications = @{
            includeApplications = @("All")
        }
        clientAppTypes = @("exchangeActiveSync", "other")
    }
    grantControls = @{
        operator        = "OR"
        builtInControls = @("block")
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $params
```

**Verify the policy was created:**
```powershell
Get-MgIdentityConditionalAccessPolicy |
    Select-Object DisplayName, State |
    Format-Table -AutoSize
```

---

## Lab 4: Require MFA for Administrators

Any account with an admin role should always require MFA regardless of location or device. This policy targets all directory roles.

**Portal:** Entra ID → Conditional Access → Policies → New policy

| Field | Value |
|---|---|
| Name | `CA002 - Require MFA for Admins` |
| Users | Include: Directory roles → select all admin roles (Global Admin, User Admin, Helpdesk Admin, etc.) / Exclude: `breakglass@secdrivor.com` |
| Target resources | Include: All cloud apps |
| Grant | Require multifactor authentication |
| Enable policy | On |

**PowerShell:**
```powershell
$breakglass = Get-MgUser -Filter "UserPrincipalName eq 'breakglass@secdrivor.com'"

# Get role IDs for common admin roles
$roles = @(
    "62e90394-69f5-4237-9190-012177145e10", # Global Administrator
    "fe930be7-5e62-47db-91af-98c3a49a38b1", # User Administrator
    "729827e3-9c14-49f7-bb1b-9608f156bbb8", # Helpdesk Administrator
    "f28a1f50-f6e7-4571-818b-6a12f2af6b6c"  # SharePoint Administrator
)

$params = @{
    displayName = "CA002 - Require MFA for Admins"
    state       = "enabled"
    conditions  = @{
        users = @{
            includeRoles = $roles
            excludeUsers = @($breakglass.Id)
        }
        applications = @{
            includeApplications = @("All")
        }
    }
    grantControls = @{
        operator        = "OR"
        builtInControls = @("mfa")
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $params
```

---

## Lab 5: Require MFA for All Users (with exclusions)

Extend MFA requirement to all users, not just admins. Exclude your break-glass account and the engineering group temporarily so you don't immediately break access for your test users.

**Portal:** Entra ID → Conditional Access → Policies → New policy

| Field | Value |
|---|---|
| Name | `CA003 - Require MFA for All Users` |
| Users | Include: All users / Exclude: `breakglass@secdrivor.com`, `grp-all-engineers` |
| Target resources | Include: All cloud apps |
| Grant | Require multifactor authentication |
| Enable policy | Report-only first — switch to On after testing with What-If |

> **Why report-only first?** Report-only mode evaluates the policy against real sign-ins and logs what *would* have happened without actually enforcing it. Always start new broad policies in report-only and use the What-If tool before switching to On.

**PowerShell:**
```powershell
$breakglass = Get-MgUser -Filter "UserPrincipalName eq 'breakglass@secdrivor.com'"
$engGroup   = Get-MgGroup -Filter "DisplayName eq 'grp-all-engineers'"

$params = @{
    displayName = "CA003 - Require MFA for All Users"
    state       = "enabledForReportingButNotEnforced"
    conditions  = @{
        users = @{
            includeUsers  = @("All")
            excludeUsers  = @($breakglass.Id)
            excludeGroups = @($engGroup.Id)
        }
        applications = @{
            includeApplications = @("All")
        }
    }
    grantControls = @{
        operator        = "OR"
        builtInControls = @("mfa")
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $params
```

> **Known issue — group exclusion not persisting:** The `Update-MgIdentityConditionalAccessPolicy` cmdlet sometimes silently drops group exclusions when updating nested conditions. After creating CA003, always verify the group exclusion was saved:

```powershell
$policy = Get-MgIdentityConditionalAccessPolicy `
    -Filter "displayName eq 'CA003 - Require MFA for All Users'"

$policy.Conditions.Users | Select-Object ExcludeUsers, ExcludeGroups | Format-List
```

If `ExcludeGroups` is empty, use a direct PATCH call to fix it:

```powershell
$policy     = Get-MgIdentityConditionalAccessPolicy `
    -Filter "displayName eq 'CA003 - Require MFA for All Users'"
$engGroup   = Get-MgGroup -Filter "DisplayName eq 'grp-all-engineers'"
$breakglass = Get-MgUser -Filter "UserPrincipalName eq 'breakglass@secdrivor.com'"

$body = @{
    conditions = @{
        users = @{
            includeUsers  = @("All")
            excludeUsers  = @($breakglass.Id)
            excludeGroups = @($engGroup.Id)
        }
        applications = @{
            includeApplications = @("All")
        }
    }
} | ConvertTo-Json -Depth 10

Invoke-MgGraphRequest `
    -Method PATCH `
    -Uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies/$($policy.Id)" `
    -Body $body `
    -ContentType "application/json"

Write-Host "CA003 group exclusion fixed"
```

---

## Lab 6: Require Phishing-Resistant MFA for Admins

Layer on top of Lab 4 — instead of just requiring any MFA, require specifically phishing-resistant MFA for admin accounts using the built-in Authentication Strength from Week 3.

**Portal:** Entra ID → Conditional Access → Policies → New policy

| Field | Value |
|---|---|
| Name | `CA004 - Require Phishing-Resistant MFA for Admins` |
| Users | Include: Directory roles → Global Administrator / Exclude: `breakglass@secdrivor.com` |
| Target resources | Include: All cloud apps |
| Grant | Require authentication strength → select **Phishing-resistant MFA** (built-in) |
| Enable policy | Report-only |

**PowerShell:**
```powershell
$breakglass = Get-MgUser -Filter "UserPrincipalName eq 'breakglass@secdrivor.com'"

# Get the built-in Phishing-resistant MFA strength ID
$strength = Get-MgPolicyAuthenticationStrengthPolicy |
    Where-Object { $_.DisplayName -eq "Phishing-resistant MFA" -and $_.PolicyType -eq "builtIn" }

$params = @{
    displayName = "CA004 - Require Phishing-Resistant MFA for Admins"
    state       = "enabledForReportingButNotEnforced"
    conditions  = @{
        users = @{
            includeRoles = @("62e90394-69f5-4237-9190-012177145e10") # Global Administrator
            excludeUsers = @($breakglass.Id)
        }
        applications = @{
            includeApplications = @("All")
        }
    }
    grantControls = @{
        operator               = "OR"
        authenticationStrength = @{
            id = $strength.Id
        }
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $params
```

---

## Lab 7: Use the What-If Tool

The What-If tool lets you simulate a sign-in and see exactly which policies would apply — without affecting real users. Always use this before switching a policy from report-only to On.

**Portal:** Entra ID → Conditional Access → Policies → What If

> **Portal notes:**
> - The What-If tool requires a specific app — there is no "All cloud apps" option. Use **Azure Portal** for all three tests (search "Azure portal" in the Resources picker). Since all your CA policies target All cloud apps, any app produces the same evaluation result.
> - **Device platform** and **Client app** are required fields. Use **Windows** and **Browser** for all three tests.

**Test 1 — lab-user01:**

| Field | Value |
|---|---|
| User | `Lab User 01` |
| Target resource | Cloud apps → search and select **Azure Portal** |
| Device platform | Windows |
| Client app | Browser |
| IP address | Leave blank |

Click **What If** and review:
- `CA001 - Block Legacy Authentication` → **Not applied** — reason: Client app. You selected Browser (modern auth), not a legacy client
- `CA002 - Require MFA for Admins` → **Not applied** — reason: Users and groups. `lab-user01` has no admin role
- `CA003 - Require MFA for All Users` → **Policies that will apply / Report-only** — policy is in report-only so it evaluates but does not enforce. Note: if `lab-user01` is correctly excluded via `grp-all-engineers` this should show Not applied
- `CA004 - Require Phishing-Resistant MFA for Admins` → **Not applied** — reason: Users and groups. No admin role

**Test 2 — lab-admin01:**

| Field | Value |
|---|---|
| User | `Lab Admin 01` |
| Target resource | Cloud apps → select **Azure Portal** |
| Device platform | Windows |
| Client app | Browser |

Click **What If**:
- `CA002 - Require MFA for Admins` → **Will apply (On)** — `lab-admin01` has the User Administrator role
- `CA003 - Require MFA for All Users` → **Will apply (Report-only)** — `lab-admin01` is not in `grp-all-engineers` so the exclusion does not protect them
- `CA001 - Block Legacy Authentication` → **Not applied** — reason: Client app. Browser session, not legacy auth
- `CA004 - Require Phishing-Resistant MFA for Admins` → **Not applied** — reason: Users and groups. CA004 only targets Global Administrator, not User Administrator

**Test 3 — break-glass account (most important test):**

| Field | Value |
|---|---|
| User | `Break Glass Admin` |
| Target resource | Cloud apps → select **Azure Portal** |
| Device platform | Windows |
| Client app | Browser |

Click **What If** — **every single policy must appear under "Policies that will not apply"**. If any policy shows under "Policies that will apply" for the break-glass account, stop and fix that exclusion immediately before proceeding.

**PowerShell — list all policies and their current state:**
```powershell
Get-MgIdentityConditionalAccessPolicy |
    Select-Object DisplayName, State, CreatedDateTime |
    Sort-Object CreatedDateTime |
    Format-Table -AutoSize
```

**Note on policy states:** CA001 and CA002 should be fully **On**. CA003 and CA004 should stay **Report-only**. If CA001 is still report-only, run:

```powershell
$policy = Get-MgIdentityConditionalAccessPolicy `
    -Filter "displayName eq 'CA001 - Block Legacy Authentication'"

Update-MgIdentityConditionalAccessPolicy `
    -ConditionalAccessPolicyId $policy.Id `
    -State "enabled"

Write-Host "Enabled: CA001"
```

> CA002 was already confirmed as **On**. Do not change the state of CA003 or CA004 — they stay report-only intentionally.

---

## Lab 8: Configure Sign-In Frequency (Session Control)

Session controls let you define how long a session stays valid before the user must re-authenticate. This is separate from MFA — it controls persistence, not the initial authentication.

**Portal:** Edit `CA003 - Require MFA for All Users` → Access controls → Session → Sign-in frequency

| Setting | Value |
|---|---|
| Sign-in frequency | Every 8 hours |
| Persistent browser session | Never persistent |

**PowerShell — update CA003 to add session controls:**
```powershell
$policy = Get-MgIdentityConditionalAccessPolicy `
    -Filter "displayName eq 'CA003 - Require MFA for All Users'"

$sessionControls = @{
    signInFrequency = @{
        value              = 8
        type               = "hours"
        authenticationType = "primaryAndSecondaryAuthentication"
        frequencyInterval  = "timeBased"
        isEnabled          = $true
    }
    persistentBrowser = @{
        mode      = "never"
        isEnabled = $true
    }
}

Update-MgIdentityConditionalAccessPolicy `
    -ConditionalAccessPolicyId $policy.Id `
    -SessionControls $sessionControls
```

---

## Lab 9: Review CA Policy Audit Logs

Every policy creation, update, and deletion is logged. Check what was captured today.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"

$sevenDaysAgo = (Get-Date).AddDays(-7).ToString("yyyy-MM-ddT00:00:00Z")

Get-MgAuditLogDirectoryAudit `
    -Filter "category eq 'Policy' and activityDateTime ge $sevenDaysAgo" `
    -Top 50 |
    Where-Object { $_.ActivityDisplayName -like "*conditional access*" } |
    ForEach-Object {
        [PSCustomObject]@{
            DateTime    = $_.ActivityDateTime
            Activity    = $_.ActivityDisplayName
            InitiatedBy = $_.InitiatedBy.User.UserPrincipalName
            PolicyName  = ($_.TargetResources | Select-Object -First 1).DisplayName
            Result      = $_.Result
        }
    } |
    Sort-Object DateTime -Descending |
    Format-Table -AutoSize
```

You should see one entry per policy created or updated in this lab session.

---

## Checklist Before Moving to Week 5

- [ ] Named location `Trusted - Home Lab` created with your public IP
- [ ] `CA001 - Block Legacy Authentication` created and set to On
- [ ] `CA002 - Require MFA for Admins` created and set to On
- [ ] `CA003 - Require MFA for All Users` created in Report-only with session controls
- [ ] `CA004 - Require Phishing-Resistant MFA for Admins` created in Report-only
- [ ] Break-glass account excluded from every policy — verified via What-If Tool (Test 3)
- [ ] What-If tool used for lab-user01, lab-admin01, and breakglass scenarios
- [ ] CA audit logs reviewed — all policy changes visible
