# Week 10 Labs – Identity Governance: Joiner-Mover-Leaver & PIM

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1–9 labs complete. All test users, groups, CA policies, and audit log familiarity from previous weeks.

> **Licensing note:** The Joiner-Mover-Leaver simulation in Labs 1–5 uses only **P1** features — dynamic groups, manual role assignments, and licences. Labs 6–9 cover Access Reviews, Entitlement Management, and PIM which require **P2**. Activate a P2 trial via Entra ID → Licences → Try/Buy if you want hands-on access.

---

## Lab 1: Understand the JML Lifecycle Concepts

Concept-first lab — understand the full identity lifecycle before simulating it.

**The three JML stages:**

| Stage | Who triggers it | What needs to happen in Entra ID |
|---|---|---|
| **Joiner** | New employee starts | Create account, assign licences, add to groups, assign roles, provision apps |
| **Mover** | Employee changes role or department | Update attributes, change group memberships, revoke old access, grant new access |
| **Leaver** | Employee resigns or is terminated | Disable account immediately, revoke all sessions, remove licences, remove group memberships |

**The P1 vs P2 JML capability boundary:**

| JML Task | P1 approach | P2 approach |
|---|---|---|
| Auto-assign to groups | Dynamic groups | Dynamic groups + Entitlement Management |
| Grant access to apps | Manual assignment | Access packages in Entitlement Management |
| Periodic access review | Manual — admin reviews lists | Automated Access Reviews |
| Privileged role activation | Permanent assignment | PIM — time-limited, approval-gated |
| Leaver tasks (disable/revoke) | Manual via portal or PowerShell | Lifecycle Workflows (P2) |

---

## Lab 2: Joiner — Onboard a New Employee

Simulate onboarding `lab-analyst01` as a new hire in the Finance department using only P1 features.

**PowerShell — Verify user, update attributes, assign licence, and add to group:**

```powershell
# 1. Connect to Microsoft Graph
Connect-MgGraph -Scopes "User.ReadWrite.All", "Group.ReadWrite.All"

# 2. Update the user's attributes in the cloud using Splatting
$userParams = @{
    UserId        = "lab-analyst01@secdrivor.com"
    Department    = "Finance"
    JobTitle      = "Analyst"
    UsageLocation = "GB"
}
Update-MgUser @userParams

# 3. Add the user to the IT group
$group = Get-MgGroup -Filter "DisplayName eq 'grp-all-it'"
$userForGroup = Get-MgUser -Filter "UserPrincipalName eq 'lab-analyst01@secdrivor.com'"
New-MgGroupMember -GroupId $group.Id -DirectoryObjectId $userForGroup.Id

# 4. Fetch the fresh data from the cloud (Explicitly asking for the hidden properties)
$user = Get-MgUser -UserId "lab-analyst01@secdrivor.com" -Property "DisplayName, Department, AccountEnabled"

# 5. Print the results to the screen!
Write-Host ("Name: {0} | Dept: {1} | Enabled: {2}" -f $user.DisplayName, $user.Department, $user.AccountEnabled)
```

---

## Lab 3: Mover — Simulate a Department Transfer

Simulate `lab-analyst01` moving from Finance to IT. 

**PowerShell — Update attributes, groups, and roles:**

```powershell
Connect-MgGraph -Scopes "RoleManagement.ReadWrite.Directory"

# 1. Update Department using Splatting
$updateParams = @{
    UserId     = "lab-analyst01@secdrivor.com"
    Department = "IT"
    JobTitle   = "IT Analyst"
}
Update-MgUser @updateParams

# 2. Add to Engineering Group
$engGroup = Get-MgGroup -Filter "DisplayName eq 'grp-all-engineers'"
$user     = Get-MgUser -Filter "UserPrincipalName eq 'lab-analyst01@secdrivor.com'"
New-MgGroupMember -GroupId $engGroup.Id -DirectoryObjectId $user.Id

# 3. Remove Old Finance Role (e.g., Reports Reader)
$filterString = "principalId eq '{0}'" -f $user.Id
$assignments = Get-MgRoleManagementDirectoryRoleAssignment -Filter $filterString

foreach ($assignment in $assignments) {
    $role = Get-MgRoleManagementDirectoryRoleDefinition -UnifiedRoleDefinitionId $assignment.RoleDefinitionId
    if ($role.DisplayName -eq "Reports Reader") {
        Remove-MgRoleManagementDirectoryRoleAssignment -UnifiedRoleAssignmentId $assignment.Id
    }
}
```

---

## Lab 4: Leaver — Offboard an Employee

Speed is critical in a leaver scenario — the account must be disabled before the person walks out the door.

**PowerShell — The complete P1 Offboarding Script:**

```powershell
$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-analyst01@secdrivor.com'" -Property "Id, AssignedLicenses"

# 1. Disable Account & Revoke Sessions
Update-MgUser -UserId $user.Id -AccountEnabled:$false
Revoke-MgUserSignInSession -UserId $user.Id

# 2. Remove from all groups
$memberships = Get-MgUserMemberOf -UserId $user.Id | ForEach-Object { Get-MgGroup -GroupId $_.Id -ErrorAction SilentlyContinue }
foreach ($group in $memberships) {
    Remove-MgGroupMemberByRef -GroupId $group.Id -DirectoryObjectId $user.Id
}

# 3. Remove Licences
$licenceSkuIds = $user.AssignedLicenses | Select-Object -ExpandProperty SkuId
if ($licenceSkuIds.Count -gt 0) {
    Set-MgUserLicense -UserId $user.Id -AddLicenses @() -RemoveLicenses $licenceSkuIds
}

# 4. Remove Role Assignments
$filterString = "principalId eq '{0}'" -f $user.Id
$assignments = Get-MgRoleManagementDirectoryRoleAssignment -Filter $filterString
foreach ($assignment in $assignments) {
    Remove-MgRoleManagementDirectoryRoleAssignment -UnifiedRoleAssignmentId $assignment.Id
}

Write-Host "Offboarding complete for lab-analyst01."
```

---

## Lab 5: Document the P1 Gaps

Document exactly what you could not automate without P2. 

| JML Task | Manual step required (P1) | P2 solution |
|---|---|---|
| Trigger onboarding | None — account must be pre-created | Lifecycle Workflows + HR connector |
| Auto-provision app access | None — manual app assignment | Entitlement Management access packages |
| Periodic review of groups | None — admin must manually review | Access Reviews |
| Privileged role activation | Roles are permanent once assigned | PIM — just-in-time activation |

---

## Lab 6: Explore Access Reviews (P2)

Access Reviews allow you to periodically certify that users still need the access they have to prevent Privilege Creep.

**Portal:** Entra ID → ID Governance → Access reviews → **+ New access review**

1. **Review type:** Select `Teams + Groups`.
2. **Review scope:** Choose `Select Teams + groups`. Search for and select `grp-all-engineers`.
3. **Scope (Crucial Step):** Set to **All users**. *(Do not leave on Guest users only!)*
4. **Reviews Tab:** * Select Reviewers: `Group owner(s)`
   * Duration: `14` days
   * Recurrence: `Quarterly`
5. **Settings Tab (The Automation):**
   * Auto apply results to resource: **Enable**
   * If reviewers don't respond: **Remove access**
6. **Review + Create:** Name it `Review - grp-all-engineers membership` and click **Create**.

---

## Lab 7: Explore Entitlement Management (P2)

Bundle groups, apps, and sites into **access packages** that users can easily request, bypassing the IT Helpdesk.

**Portal:** Entra ID → ID Governance → Entitlement management → Access packages → **+ New access package**

1. **Basics Tab:** Name it `Engineering Team Access`.
2. **Resource Roles Tab:** * Click **+ Groups and Teams**.
   * *Gotcha:* Check the box for **"See all Group and Team(s) not in the 'General' catalog..."** to find your newly created groups.
   * Search for and select `grp-all-engineers`.
   * *Gotcha:* Under the far-right **Role** column, change it from "*No role selected*" to **Member**.
3. **Requests Tab:** * Scope: Select `For users, service principals...` → `Specific users and groups`. Add `lab-user01`.
   * *Gotcha:* Under **Who can request access**, check the box for **Self**.
   * Approval: Require approval (`Yes`), Require justification (`Yes`). Set First Approver to `Specific approvers` and select `lab-admin01`.
4. **Requestor Information Tab:** Leave blank.
5. **Lifecycle Tab:** Select `Number of days` and set expiration to **90 days**.
6. **Review + Create:** Click **Create**. *(If the portal glitches and fails to save the Request Policy, simply click into the package, go to Policies, and recreate it).*

**Test the flow:** Sign in to `myaccess.microsoft.com` as `lab-user01` to request the package, then switch to `lab-admin01` to approve it!

---

## Lab 8: Explore PIM — Privileged Identity Management (P2)

PIM replaces **permanent** role assignments with **eligible** role assignments. 

**Portal — Make a role eligible:**
1. Entra ID → ID Governance → Privileged Identity Management → Azure AD roles → Assignments
2. **Role:** User Administrator
3. **Assignment type:** Eligible
4. **Member:** `lab-admin01@secdrivor.com`

**Portal — Activate the role:**
Sign in as `lab-admin01`, navigate to PIM → **My roles** → click **Activate**, and enter a justification.

---

## Lab 9: Review Identity Governance Audit Logs

Every JML action, access package request, and PIM activation is logged.

**PowerShell — Find JML actions from this week:**

```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"

# Define the timeframe
$sevenDaysAgo = (Get-Date).AddDays(-7).ToString("yyyy-MM-ddT00:00:00Z")
$filterString = "activityDateTime ge {0}" -f $sevenDaysAgo

# Fetch the logs
$auditLogs = Get-MgAuditLogDirectoryAudit -Filter $filterString -Top 100

# Filter and format the output
$auditLogs | Where-Object {
    $_.ActivityDisplayName -match "user|licence|group member|role|session" -or
    $_.Category -in @("EntitlementManagement", "PrivilegedIdentityManagement")
} | ForEach-Object {
    [PSCustomObject]@{
        DateTime    = $_.ActivityDateTime
        Category    = $_.Category
        Activity    = $_.ActivityDisplayName
        InitiatedBy = $_.InitiatedBy.User.UserPrincipalName
        Target      = ($_.TargetResources | Select-Object -First 1).DisplayName
    }
} | Sort-Object DateTime -Descending | Format-Table -AutoSize
```

---

## Final Checklist — Full 10-Week Plan Complete!

- [ ] Week 1 — Users, groups, break-glass account, sign-in logs
- [ ] Week 2 — RBAC, Administrative Units, role-assignable groups
- [ ] Week 3 — MFA, SSPR, TAP, authentication strengths
- [ ] Week 4 — CA policies CA001–CA004, What-If tool, session controls
- [ ] Week 5 — Hybrid identity concepts, Entra Connect and Cloud Sync
- [ ] Week 6 — B2B guest invite, collaboration settings, cross-tenant access
- [ ] Week 7 — App registration, API permissions, admin consent workflow
- [ ] Week 8 — ID Protection dashboards, CA006–CA007 risk-based policies
- [ ] Week 9 — Sign-in and audit log queries, KQL fundamentals, Workbooks
- [ ] Week 10 — JML lifecycle, Entitlement Management, Access Reviews, and PIM