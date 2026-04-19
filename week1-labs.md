# Week 1 Labs – Identity & Zero Trust Fundamentals

**Tenant domain:** `secdrivor.com`

---

## Lab 1: Verify Your Tenant & Connect via PowerShell

Sanity check before anything else.

**Portal:** Entra ID → Licences → All Products — confirm *Microsoft Entra ID P1* shows active seats.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All", "Group.ReadWrite.All", "Directory.ReadWrite.All"
Get-MgOrganization | Select-Object DisplayName, Id, CreatedDateTime
```

Confirm your tenant name, ID, and that the connection succeeded cleanly.

---

## Lab 2: Create Test Users

Create these four users — you'll reuse them throughout all 10 weeks so name them consistently. Use different `JobTitle` and `Department` values as you'll need the variety for dynamic groups in Week 2.

**Portal:** Entra ID → Users → New User → Create User

**PowerShell:**
```powershell
$passwordProfile = @{
    Password = "LabUser@2024!"
    ForceChangePasswordNextSignIn = $false
}

# Lab User 01
New-MgUser -DisplayName "Lab User 01" `
    -UserPrincipalName "lab-user01@secdrivor.com" `
    -PasswordProfile $passwordProfile `
    -AccountEnabled `
    -MailNickname "lab-user01" `
    -JobTitle "Developer" `
    -Department "Engineering"

# Lab User 02
New-MgUser -DisplayName "Lab User 02" `
    -UserPrincipalName "lab-user02@secdrivor.com" `
    -PasswordProfile $passwordProfile `
    -AccountEnabled `
    -MailNickname "lab-user02" `
    -JobTitle "Developer" `
    -Department "Engineering"

# Lab Admin 01
New-MgUser -DisplayName "Lab Admin 01" `
    -UserPrincipalName "lab-admin01@secdrivor.com" `
    -PasswordProfile $passwordProfile `
    -AccountEnabled `
    -MailNickname "lab-admin01" `
    -JobTitle "IT Admin" `
    -Department "IT"

# Lab Analyst 01
New-MgUser -DisplayName "Lab Analyst 01" `
    -UserPrincipalName "lab-analyst01@secdrivor.com" `
    -PasswordProfile $passwordProfile `
    -AccountEnabled `
    -MailNickname "lab-analyst01" `
    -JobTitle "Analyst" `
    -Department "Finance"
```

**Verify all four were created:**
```powershell
Get-MgUser -Filter "startsWith(UserPrincipalName, 'lab-')" |
    Select-Object DisplayName, UserPrincipalName, JobTitle, Department
```

---

## Lab 3: Create Groups

Create these four groups — a mix of types and membership modes.

| Group Name | Type | Membership |
|---|---|---|
| `grp-all-engineers` | Security | Assigned (manual) |
| `grp-all-it` | Security | Assigned (manual) |
| `grp-m365-team` | Microsoft 365 | Assigned |
| `grp-dynamic-engineers` | Security | Dynamic |

**Portal — dynamic group:** Entra ID → Groups → New Group → Membership type: Dynamic User → Add dynamic query:
```
(user.jobTitle -eq "Developer")
```

**PowerShell — create a static security group:**
```powershell
New-MgGroup -DisplayName "grp-all-engineers" `
    -MailEnabled:$false `
    -SecurityEnabled `
    -MailNickname "grp-all-engineers"

New-MgGroup -DisplayName "grp-all-it" `
    -MailEnabled:$false `
    -SecurityEnabled `
    -MailNickname "grp-all-it"
```

**PowerShell — add a member to a group:**
```powershell
$group = Get-MgGroup -Filter "DisplayName eq 'grp-all-engineers'"
$user1 = Get-MgUser -Filter "UserPrincipalName eq 'lab-user01@secdrivor.com'"
$user2 = Get-MgUser -Filter "UserPrincipalName eq 'lab-user02@secdrivor.com'"

New-MgGroupMember -GroupId $group.Id -DirectoryObjectId $user1.Id
New-MgGroupMember -GroupId $group.Id -DirectoryObjectId $user2.Id
```

> **Important — CA policy impact:** Both `lab-user01` and `lab-user02` must be in `grp-all-engineers`. In Week 4, the CA003 policy excludes this group from MFA enforcement. If either user is missing from the group they will be required to perform MFA when CA003 is switched to On.

**Verify group membership:**
```powershell
Get-MgGroupMember -GroupId $group.Id |
    ForEach-Object { Get-MgUser -UserId $_.Id } |
    Select-Object DisplayName, UserPrincipalName
```

After a few minutes, check `grp-dynamic-engineers` in the portal — `lab-user01` and `lab-user02` should have been added automatically based on their `JobTitle`.

---

## Lab 4: Create a Break-Glass Emergency Access Account

Do this now, before you touch any Conditional Access policy in Week 4. This account exists to get you back in if you accidentally lock yourself out.

**Portal:** Entra ID → Users → New User → Create User

| Field | Value |
|---|---|
| Display Name | `Break Glass Admin` |
| UPN | `breakglass@secdrivor.com` |
| Password | Long, random — store in a password manager |
| Role | Global Administrator |
| MFA | Do NOT register MFA on this account |

**After creating, assign the Global Administrator role:**

Entra ID → Users → Break Glass Admin → Assigned roles → Add assignment → Global Administrator

**PowerShell:**
```powershell
# Get the user
$bgUser = Get-MgUser -Filter "UserPrincipalName eq 'breakglass@secdrivor.com'"

# Get the Global Administrator role
$gaRole = Get-MgDirectoryRole -Filter "DisplayName eq 'Global Administrator'"

# Assign the role
New-MgDirectoryRoleMember -DirectoryRoleId $gaRole.Id -DirectoryObjectId $bgUser.Id
```

> **Important:** Write the UPN `breakglass@secdrivor.com` somewhere obvious in your lab notes. Every Conditional Access policy you create from Week 4 onwards must explicitly exclude this account.

---

## Lab 5: Explore Sign-In Logs

Sign in as `lab-user01` in a private browser window at [https://myapps.microsoft.com](https://myapps.microsoft.com), then switch back to your admin session.

**Portal:** Entra ID → Monitoring & Health → Sign-in logs

Filter by user: `lab-user01`. Click into the sign-in event and explore each tab — Basic Info, Location, Device Info, Authentication Details. This is the view you'll use in Week 9 for the KQL and monitoring labs.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"

Get-MgAuditLogSignIn -Filter "userDisplayName eq 'Lab User 01'" -Top 5 |
    Select-Object CreatedDateTime, UserDisplayName, AppDisplayName, IpAddress,
    @{N="Status"; E={$_.Status.ErrorCode}}
```

A result with `ErrorCode = 0` means a successful sign-in.

---

## Checklist Before Moving to Week 2

- [ ] Tenant verified, P1 licences confirmed
- [ ] 4 test users created with varied JobTitle and Department
- [ ] 3 static groups created, users added manually
- [ ] 1 dynamic group created — confirm auto-membership populated
- [ ] Break-glass account created with Global Admin role, UPN noted
- [ ] Sign-in log for lab-user01 located in portal and via PowerShell
