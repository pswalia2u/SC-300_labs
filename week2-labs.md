# Week 2 Labs – Users, Groups, Roles & Administrative Units

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1 labs complete — test users and groups already created.

---

## Lab 1: Audit Existing Role Assignments

Before assigning any new roles, understand what already exists in your tenant. This is the first thing any admin should do when inheriting a tenant.

**Portal:** Entra ID → Roles & administrators → Browse through the list and click into **Global Administrator** — check how many accounts have it. In a clean lab tenant this should only be your root account and `breakglass@secdrivor.com`.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "RoleManagement.Read.Directory"

# List all active role assignments with user details
Get-MgRoleManagementDirectoryRoleAssignment -All |
    ForEach-Object {
        $user = Get-MgUser -UserId $_.PrincipalId -ErrorAction SilentlyContinue
        $role = Get-MgRoleManagementDirectoryRoleDefinition -UnifiedRoleDefinitionId $_.RoleDefinitionId
        [PSCustomObject]@{
            User       = $user.UserPrincipalName
            Role       = $role.DisplayName
            AssignedAt = $_.CreatedDateTime
        }
    } | Sort-Object Role | Format-Table -AutoSize
```

Note down everything that's assigned. This is your baseline — you'll refer back to it after Week 2 labs.

---

## Lab 2: Assign Built-in Roles to Lab Users

Assign scoped admin roles to your lab users — not Global Administrator. The principle here is giving the minimum role needed for the job.

**Roles to assign:**

| User | Role | Reason |
|---|---|---|
| `lab-admin01` | User Administrator | Can manage users and groups but not tenant-wide settings |
| `lab-analyst01` | Reports Reader | Read-only access to usage reports — no admin rights |

**Portal:** Entra ID → Roles & administrators → search for *User Administrator* → Add assignments → select `lab-admin01`

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "RoleManagement.ReadWrite.Directory"

# Get the User Administrator role definition
$role = Get-MgRoleManagementDirectoryRoleDefinition `
    -Filter "DisplayName eq 'User Administrator'"

# Get the user
$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-admin01@secdrivor.com'"

# Assign the role
New-MgRoleManagementDirectoryRoleAssignment `
    -PrincipalId $user.Id `
    -RoleDefinitionId $role.Id `
    -DirectoryScopeId "/"
```

```powershell
# Assign Reports Reader to lab-analyst01
$role = Get-MgRoleManagementDirectoryRoleDefinition `
    -Filter "DisplayName eq 'Reports Reader'"

$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-analyst01@secdrivor.com'"

New-MgRoleManagementDirectoryRoleAssignment `
    -PrincipalId $user.Id `
    -RoleDefinitionId $role.Id `
    -DirectoryScopeId "/"
```

**Verify assignments:**
```powershell
# Check all roles assigned to lab-admin01
$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-admin01@secdrivor.com'"

Get-MgRoleManagementDirectoryRoleAssignment -Filter "principalId eq '$($user.Id)'" |
    ForEach-Object {
        Get-MgRoleManagementDirectoryRoleDefinition -UnifiedRoleDefinitionId $_.RoleDefinitionId
    } | Select-Object DisplayName, Description
```

---

## Lab 3: Test Role Boundaries

Sign in as `lab-admin01` in a private browser window and verify the role does what it should — and nothing more.

**Sign in at:** [https://entra.microsoft.com](https://entra.microsoft.com) as `lab-admin01@secdrivor.com`

**Things that should work:**
- Create a new user
- Reset a user's password
- Add a member to a group

**Things that should be blocked:**
- Accessing Conditional Access policies
- Viewing billing or licences
- Assigning Global Administrator to anyone

Try each one and note what happens. This hands-on boundary testing is what makes RBAC concepts concrete — both for your own understanding and for your content audience.

---

## Lab 4: Create an Administrative Unit

Administrative Units let you scope a role assignment to a subset of users rather than the entire tenant. This is how you'd give a regional helpdesk team admin rights over only their department's users.

**Portal:** Entra ID → Administrative units → Add

| Field | Value |
|---|---|
| Name | `AU-Engineering` |
| Description | `Administrative Unit for Engineering department` |
| Membership type | Assigned |

After creating, add members: AU-Engineering → Members → Add members → select `lab-user01` and `lab-user02`

**PowerShell — create the AU:**
```powershell
Connect-MgGraph -Scopes "AdministrativeUnit.ReadWrite.All", "RoleManagement.ReadWrite.Directory"

$au = New-MgDirectoryAdministrativeUnit `
    -DisplayName "AU-Engineering" `
    -Description "Administrative Unit for Engineering department"

Write-Host "AU created with ID: $($au.Id)"
```

**PowerShell — add members to the AU:**
```powershell
$au = Get-MgDirectoryAdministrativeUnit -Filter "DisplayName eq 'AU-Engineering'"

$user1 = Get-MgUser -Filter "UserPrincipalName eq 'lab-user01@secdrivor.com'"
$user2 = Get-MgUser -Filter "UserPrincipalName eq 'lab-user02@secdrivor.com'"

$body1 = @{ "@odata.id" = "https://graph.microsoft.com/v1.0/users/$($user1.Id)" }
$body2 = @{ "@odata.id" = "https://graph.microsoft.com/v1.0/users/$($user2.Id)" }

Invoke-MgGraphRequest -Method POST `
    -Uri "https://graph.microsoft.com/v1.0/directory/administrativeUnits/$($au.Id)/members/`$ref" `
    -Body $body1

Invoke-MgGraphRequest -Method POST `
    -Uri "https://graph.microsoft.com/v1.0/directory/administrativeUnits/$($au.Id)/members/`$ref" `
    -Body $body2

Write-Host "Members added to AU-Engineering"
```

**Verify members:**
```powershell
$au = Get-MgDirectoryAdministrativeUnit -Filter "DisplayName eq 'AU-Engineering'"

Get-MgDirectoryAdministrativeUnitMember -AdministrativeUnitId $au.Id |
    ForEach-Object { Get-MgUser -UserId $_.Id } |
    Select-Object DisplayName, UserPrincipalName, Department
```

---

## Lab 5: Assign a Scoped Role Within the AU

Now assign the **Helpdesk Administrator** role to `lab-admin01` but scoped only to `AU-Engineering`. This means `lab-admin01` can manage `lab-user01` and `lab-user02` but cannot touch any other user in the tenant.

**Portal:** Entra ID → Administrative units → AU-Engineering → Roles & administrators → Add assignment → Helpdesk Administrator → select `lab-admin01`

**PowerShell:**
```powershell
$au = Get-MgDirectoryAdministrativeUnit -Filter "DisplayName eq 'AU-Engineering'"
$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-admin01@secdrivor.com'"
$role = Get-MgRoleManagementDirectoryRoleDefinition `
    -Filter "DisplayName eq 'Helpdesk Administrator'"

New-MgRoleManagementDirectoryRoleAssignment `
    -PrincipalId $user.Id `
    -RoleDefinitionId $role.Id `
    -DirectoryScopeId "/administrativeUnits/$($au.Id)"
```

**Verify scoped assignment:**
```powershell
$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-admin01@secdrivor.com'"

Get-MgRoleManagementDirectoryRoleAssignment -Filter "principalId eq '$($user.Id)'" |
    ForEach-Object {
        $role = Get-MgRoleManagementDirectoryRoleDefinition -UnifiedRoleDefinitionId $_.RoleDefinitionId
        [PSCustomObject]@{
            Role  = $role.DisplayName
            Scope = $_.DirectoryScopeId
        }
    } | Format-Table -AutoSize
```

You should see two entries for `lab-admin01` — the tenant-wide **User Administrator** from Lab 2 (scope `/`) and the AU-scoped **Helpdesk Administrator** (scope `/administrativeUnits/<id>`). That scope difference is the entire point of Administrative Units.

---

## Lab 6: Create a Role-Assignable Group

A role-assignable group lets you manage role membership by managing group membership — instead of assigning roles to individuals, you assign the role to a group and control access by adding/removing users from that group.

> **Note:** This requires the group to be a **Private Security group** with role assignment enabled — this setting is permanent and cannot be changed after creation.

**Portal:** Entra ID → Groups → New Group

| Field | Value |
|---|---|
| Group type | Security |
| Group name | `grp-role-useradmins` |
| Membership type | Assigned |
| Privacy | Private |
| Role assignment | Enabled (tick the checkbox) |

After creating the group, assign the **User Administrator** role to the group:

Entra ID → Roles & administrators → User Administrator → Add assignments → select `grp-role-useradmins`

Then add `lab-admin01` as a member of the group and verify they inherit the role.

**PowerShell — create role-assignable group:**
```powershell
New-MgGroup -DisplayName "grp-role-useradmins" `
    -MailEnabled:$false `
    -SecurityEnabled `
    -MailNickname "grp-role-useradmins" `
    -IsAssignableToRole `
    -Visibility "Private"
```

**PowerShell — assign role to the group:**
```powershell
$group = Get-MgGroup -Filter "DisplayName eq 'grp-role-useradmins'"
$role = Get-MgRoleManagementDirectoryRoleDefinition `
    -Filter "DisplayName eq 'User Administrator'"

New-MgRoleManagementDirectoryRoleAssignment `
    -PrincipalId $group.Id `
    -RoleDefinitionId $role.Id `
    -DirectoryScopeId "/"
```

**PowerShell — add lab-admin01 to the group:**
```powershell
$group = Get-MgGroup -Filter "DisplayName eq 'grp-role-useradmins'"
$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-admin01@secdrivor.com'"

New-MgGroupMember -GroupId $group.Id -DirectoryObjectId $user.Id
```

---

## Lab 7: Review Audit Logs for Role Changes

Every role assignment you made today should appear in the audit log. This ties Week 2 directly into Week 9 — get into the habit of checking audit logs after every significant change.

**Portal:** Entra ID → Monitoring & Health → Audit logs

Filter by:
- Category: `RoleManagement`
- Date: Today

You should see entries for every role assignment made in this lab session. Click into one and explore the **Modified properties** tab — it shows the before and after state.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"

Get-MgAuditLogDirectoryAudit `
    -Filter "category eq 'RoleManagement' and activityDateTime ge $(Get-Date -Format 'yyyy-MM-dd')" `
    -Top 20 |
    Select-Object ActivityDateTime, ActivityDisplayName,
        @{N="InitiatedBy"; E={$_.InitiatedBy.User.UserPrincipalName}},
        @{N="Target"; E={$_.TargetResources[0].DisplayName}},
        Result |
    Format-Table -AutoSize
```

---

## Checklist Before Moving to Week 3

- [ ] Existing role assignments audited and baseline documented
- [ ] `lab-admin01` assigned User Administrator at tenant scope
- [ ] `lab-analyst01` assigned Reports Reader at tenant scope
- [ ] Role boundaries tested by signing in as `lab-admin01`
- [ ] Administrative Unit `AU-Engineering` created with `lab-user01` and `lab-user02` as members
- [ ] Helpdesk Administrator role assigned to `lab-admin01` scoped to `AU-Engineering`
- [ ] Role-assignable group `grp-role-useradmins` created
- [ ] Audit logs reviewed — all role changes visible
