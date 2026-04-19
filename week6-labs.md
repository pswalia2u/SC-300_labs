# Week 6 Labs – External Identities & B2B Collaboration

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1–5 labs complete. CA policies from Week 4 active. Break-glass account excluded from all policies.

> **What you need for this week:** A second email address to invite as a guest — a personal Gmail, Outlook.com, or any other Microsoft account works. You do not need a second Entra tenant for most labs. Lab 7 (Cross-Tenant Access) benefits from a second Entra tenant but can be completed as a portal walkthrough without one.

---

## Lab 1: Understand the External Identity Options

Concept-first — understand what B2B is and isn't before configuring anything.

**B2B Collaboration vs B2C vs Cross-Tenant Sync:**

| | B2B Collaboration | B2C | Cross-Tenant Sync |
|---|---|---|---|
| Who it's for | External partners, vendors, guests | End customers (consumers) | Employees across multiple Entra tenants in the same org |
| Identity managed by | The external user's own organisation or personal account | Your tenant (B2C tenant) | The home tenant of the employee |
| Use case | Invite a partner to collaborate on a Teams channel | Build a login for your public app | Multinational company syncing staff across subsidiaries |
| Exam relevance | SC-300, AZ-500, SC-900 | SC-300 (awareness only) | SC-300, AZ-500 |

**The guest user object:**

When you invite an external user via B2B, Entra creates a **guest user object** in your tenant. This object has:
- A UPN format of `user_domain.com#EXT#@secdrivor.onmicrosoft.com`
- User type set to `Guest` (vs `Member` for internal users)
- No password stored in your tenant — they authenticate with their own identity provider
- Access to only what you explicitly grant them

**Portal — explore External Identities:**

Entra ID → External Identities

Note the left nav sections — All identity providers, External collaboration settings, Cross-tenant access settings, Cross-tenant synchronization. These are the four areas you'll work through this week.

---

## Lab 2: Review and Configure External Collaboration Settings

Before inviting any guest, understand and configure who can invite guests and what guests can do by default.

**Portal:** Entra ID → External Identities → External collaboration settings

Review each setting:

**Guest user access:**

| Option | What it means |
|---|---|
| Guest users have the same access as members | Guests can see everything members can — too permissive for most orgs |
| Guest users have limited access to properties and memberships of directory objects | Default — guests can't enumerate all users and groups |
| Guest user access is restricted to properties and memberships of their own directory objects | Most restrictive — guests can only see their own profile |

**Set to:** Limited access (middle option) — this is the secure default.

**Guest invite settings:**

| Option | What it means |
|---|---|
| Anyone in the organisation can invite | All users can send invitations |
| Member users and specific admin roles can invite | Recommended — reduces risk of uncontrolled guest sprawl |
| Only users assigned specific admin roles can invite | Most restrictive |
| No one can invite | Disables B2B entirely |

**Set to:** Member users and specific admin roles can invite.

**External user leave settings:** Allow guests to remove themselves from your tenant — set to **Yes**. This reduces admin burden.

**Collaboration restrictions:** Leave as **Allow invitations to any domain** for the lab. In production you'd whitelist specific partner domains.

**PowerShell — check current collaboration settings:**
```powershell
Connect-MgGraph -Scopes "Policy.Read.All", "Policy.ReadWrite.Authorization"

Get-MgPolicyAuthorizationPolicy |
    Select-Object AllowInvitesFrom,
        AllowedToSignUpEmailBasedSubscriptions,
        @{N="GuestAccess"; E={$_.GuestUserRoleId}} |
    Format-List
```

**PowerShell — update invite settings:**
```powershell
Connect-MgGraph -Scopes "Policy.ReadWrite.Authorization"

Update-MgPolicyAuthorizationPolicy `
    -AllowInvitesFrom "adminsGuestInvitersAndAllMembers"
```

---

## Lab 3: Invite a Guest User

Invite an external user to your tenant. Use a personal email address you have access to.

**Portal:** Entra ID → Users → New User → Invite external user

| Field | Value |
|---|---|
| Email | Your personal email (e.g. yourname@gmail.com) |
| Display name | `Lab Guest 01` |
| Message | Optional — add a note explaining this is a lab invite |

Click **Invite**.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "User.Invite.All", "User.ReadWrite.All"

$invitation = New-MgInvitation `
    -InvitedUserEmailAddress "youremail@gmail.com" `
    -InviteRedirectUrl "https://myapps.microsoft.com" `
    -InvitedUserDisplayName "Lab Guest 01" `
    -SendInvitationMessage

Write-Host "Invite status: $($invitation.Status)"
Write-Host "Guest UPN: $($invitation.InvitedUser.Id)"
```

**Accept the invitation:**

Check the invited email inbox. Click the invitation link and sign in with the external account. You'll be redirected to myapps.microsoft.com and land in your `secdrivor.com` tenant as a guest.

**Verify the guest object was created:**
```powershell
Get-MgUser -Filter "UserType eq 'Guest'" |
    Select-Object DisplayName, UserPrincipalName, UserType, CreatedDateTime |
    Format-Table -AutoSize
```

Note the UPN format — `yourname_gmail.com#EXT#@secdrivor.onmicrosoft.com`. The `#EXT#` suffix identifies this as a guest object.

---

## Lab 4: Assign the Guest to a Group and Test Access

A guest user with no group membership has no access to anything in your tenant. Assign them to a group to grant scoped access.

**Portal:** Entra ID → Groups → `grp-m365-team` → Members → Add members → search for `Lab Guest 01` → Add

**PowerShell:**
```powershell
$group = Get-MgGroup -Filter "DisplayName eq 'grp-m365-team'"
$guest = Get-MgUser -Filter "UserType eq 'Guest' and DisplayName eq 'Lab Guest 01'"

New-MgGroupMember -GroupId $group.Id -DirectoryObjectId $guest.Id
```

**Test access:**

Sign in as the guest in a private browser at [https://myapps.microsoft.com](https://myapps.microsoft.com). The guest should see only the apps and resources scoped to their group membership — nothing else.

**Check what the guest can and cannot see:**

While signed in as the guest, try navigating to [https://entra.microsoft.com](https://entra.microsoft.com) — they should have no admin access at all.

---

## Lab 5: Apply Conditional Access to Guest Users

Guest users are subject to CA policies just like internal users — but you need to ensure your existing policies handle them correctly.

**Check how CA003 applies to guests:**

Your CA003 (`Require MFA for All Users`) targets all users including guests — unless explicitly excluded. This means `Lab Guest 01` will be required to do MFA when signing in. This is the correct behaviour.

**Run What-If for the guest:**

Entra ID → Conditional Access → What If

| Field | Value |
|---|---|
| User | `test(Lab Guest 01)` |
| Target resource | Azure Portal |
| Device platform | Windows |
| Client app | Browser |

Expected results:
- `CA003 - Require MFA for All Users` → **Will apply** — guest is not in `grp-all-engineers` exclusion group
- `CA002 - Require MFA for Admins` → **Not applied** — guest has no admin role

**Create a guest-specific CA policy (optional for lab):**

If you want to require stronger controls specifically for guests — for example, requiring MFA always, regardless of location:

**Portal:** Entra ID → Conditional Access → New policy

| Field | Value |
|---|---|
| Name | `CA005 - Require MFA for All Guests` |
| Users | Include: All guest and external users |
| Target resources | All cloud apps |
| Grant | Require multifactor authentication |
| Enable policy | Report-only |

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "Policy.ReadWrite.ConditionalAccess"

$params = @{
    displayName = "CA005 - Require MFA for All Guests"
    state       = "enabledForReportingButNotEnforced"
    conditions  = @{
        users = @{
            includeGuestsOrExternalUsers = @{
                guestOrExternalUserTypes = "internalGuest,b2bCollaborationGuest,b2bCollaborationMember"
                externalTenants = @{
                    membershipKind = "all"
                }
            }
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

## Lab 6: Review Guest Access and Set an Expiry

One of the most common real-world problems with B2B — guests who were invited for a project and never removed. This lab sets up the governance controls to prevent that.

**Portal — check when the guest was created:**

Entra ID → Users → `test(Lab Guest 01)` → Overview → note Created date and last sign-in date

**PowerShell — find all guests and their last sign-in:**
```powershell
Connect-MgGraph -Scopes "User.Read.All", "AuditLog.Read.All"

Get-MgUser -Filter "UserType eq 'Guest'" `
    -Property "DisplayName, UserPrincipalName, CreatedDateTime, SignInActivity" |
    Select-Object DisplayName, UserPrincipalName, CreatedDateTime,
        @{N="LastSignIn"; E={$_.SignInActivity.LastSignInDateTime}} |
    Format-Table -AutoSize
```

**Identify stale guests — those who haven't signed in for 30+ days:**
```powershell
$cutoff = (Get-Date).AddDays(-30)

Get-MgUser -Filter "UserType eq 'Guest'" `
    -Property "DisplayName, UserPrincipalName, SignInActivity" |
    Where-Object {
        $_.SignInActivity.LastSignInDateTime -lt $cutoff -or
        $_.SignInActivity.LastSignInDateTime -eq $null
    } |
    Select-Object DisplayName, UserPrincipalName,
        @{N="LastSignIn"; E={$_.SignInActivity.LastSignInDateTime}} |
    Format-Table -AutoSize
```

In production this query would drive your guest cleanup process — any guest appearing here should be reviewed and either reactivated or removed.

---

## Lab 7: Explore Cross-Tenant Access Settings

Cross-Tenant Access Settings control what happens when your users access another Entra tenant, and what happens when users from other tenants try to access yours. This is separate from B2B invitation settings.

**Portal:** Entra ID → External Identities → Cross-tenant access settings

You'll see two tabs:

**Default settings tab:**
Controls the baseline behaviour for all external tenants not specifically listed. Review:
- **Inbound access** — what external users from other tenants can do in your tenant
- **Outbound access** — what your users can do in other tenants
- **Trust settings** — whether to trust MFA claims and device compliance from external tenants

**Organisational settings tab:**
Where you add specific tenant-to-tenant trust relationships that override the defaults.

**Explore the default inbound settings:**

Click **Edit inbound defaults** → review three sections:
- **B2B collaboration** — which external users can be invited
- **B2B direct connect** — for Teams shared channels
- **Trust settings** — trust MFA and compliant device claims from external tenants

**Why trust settings matter:**

By default your CA policies require MFA. If a guest from another Entra tenant has already done MFA in their home tenant, your tenant won't trust that — it will prompt them for MFA again. Enabling trust settings removes this double-prompt for specific trusted partner tenants.

**PowerShell — view default cross-tenant access policy:**
```powershell
Connect-MgGraph -Scopes "Policy.Read.All"

Invoke-MgGraphRequest -Method GET `
    -Uri "https://graph.microsoft.com/v1.0/policies/crossTenantAccessPolicy" |
    ConvertTo-Json -Depth 5
```

**PowerShell — view any specific partner tenant configurations:**
```powershell
Invoke-MgGraphRequest -Method GET `
    -Uri "https://graph.microsoft.com/v1.0/policies/crossTenantAccessPolicy/partners" |
    Select-Object -ExpandProperty value |
    ConvertTo-Json -Depth 5
```

---

## Lab 8: Remove a Guest User

Guests who no longer need access must be removed promptly. Demonstrate the full offboarding of `Lab Guest 01`.

**Step 1 — Remove from groups first:**
```powershell
Connect-MgGraph -Scopes "GroupMember.ReadWrite.All", "User.ReadWrite.All"

$group = Get-MgGroup -Filter "DisplayName eq 'grp-m365-team'"
$guest = Get-MgUser -Filter "UserType eq 'Guest' and DisplayName eq 'Lab Guest 01'"

Remove-MgGroupMemberByRef -GroupId $group.Id -DirectoryObjectId $guest.Id
```

**Step 2 — Delete the guest user object:**

**Portal:** Entra ID → Users → `Lab Guest 01` → Delete → Confirm

**PowerShell:**
```powershell
$guest = Get-MgUser -Filter "UserType eq 'Guest' and DisplayName eq 'Lab Guest 01'"

Remove-MgUser -UserId $guest.Id
Write-Host "Guest user deleted: $($guest.UserPrincipalName)"
```

**Step 3 — Verify deletion:**
```powershell
# Guest lands in deleted users for 30 days before permanent removal
Get-MgDirectoryDeletedItemAsUser -Filter "UserType eq 'Guest'" |
    Select-Object DisplayName, UserPrincipalName, DeletedDateTime |
    Format-Table -AutoSize
```

---

## Lab 9: Review External Identity Audit Logs

Every guest invitation, access grant, and deletion is logged.

**Portal:** Entra ID → Monitoring & Health → Audit logs

Filter by:
- Category: `UserManagement`
- Date: Last 7 days
- Search: `Invite`

You should see entries for the invitation sent and accepted.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"

Get-MgAuditLogDirectoryAudit `
    -Filter "activityDateTime ge $sevenDaysAgo" `
    -Top 500 |
    Where-Object {
        $_.ActivityDisplayName -like "*invite*" -or
        $_.ActivityDisplayName -like "*guest*" -or
        $_.ActivityDisplayName -like "*external*" -or
        $_.ActivityDisplayName -like "*redeem*"
    } |
    ForEach-Object {
        [PSCustomObject]@{
            DateTime    = $_.ActivityDateTime
            Activity    = $_.ActivityDisplayName
            InitiatedBy = $_.InitiatedBy.User.UserPrincipalName
            Target      = ($_.TargetResources | Where-Object { $_.Type -eq "User" } | Select-Object -First 1).DisplayName
            Result      = $_.Result
        }
    } |
    Sort-Object DateTime -Descending |
    Format-Table -AutoSize
```

You should see entries covering invitation creation, invitation redemption, group membership add, and guest deletion.

---

## Checklist Before Moving to Week 7

- [ ] External collaboration settings reviewed and configured — invite permissions scoped
- [ ] Guest user `Lab Guest 01` invited via portal and PowerShell
- [ ] Invitation accepted — guest object visible in Entra with `#EXT#` UPN format
- [ ] Guest added to `grp-m365-team` and access tested via myapps.microsoft.com
- [ ] What-If tool run for guest user — CA003 correctly applies
- [ ] `CA005 - Require MFA for All Guests` created in report-only
- [ ] Guest last sign-in and stale guest query run
- [ ] Cross-Tenant Access Settings explored — inbound and outbound defaults reviewed
- [ ] Guest user removed — deleted object verified in deleted users
- [ ] Audit logs reviewed — invitation and deletion events visible
