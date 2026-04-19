# Week 7 Labs – App Registrations, Enterprise Apps & Consent

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1–6 labs complete. A basic understanding of what an API is.

---

## Lab 1: Understand the Architecture (Concept)

Before clicking anything, you must understand the difference between an **App Registration** and an **Enterprise Application** (Service Principal). Microsoft loves to test this exact distinction.

| | App Registration | Enterprise Application (Service Principal) |
|---|---|---|
| **What is it?** | The "Blueprint" or global definition of the app. | The "Instance" or local identity of the app in your tenant. |
| **What does it hold?** | The Application ID, Redirect URIs, Secrets/Certificates, and requested API permissions. | Who can access the app, conditional access rules, and the actual granted permissions. |
| **Analogy** | The blueprint of a house.OR A class in object orented programming. | The physical house built on your street.OR An object of a class. |

**The Golden Rule:** Every application needs a Service Principal to function in a tenant. If you register a custom app in your tenant, Entra creates both. If you add a third-party app (like Salesforce) from the gallery, Entra only creates the Enterprise Application (the blueprint lives in Salesforce's tenant).

---

## Lab 2: Register a Custom Application

Create a custom application that will act as a generic data-fetching script in later testing.

**Portal:** Entra ID → App registrations → New registration

| Field | Value |
|---|---|
| Name | `Lab-Graph-Explorer-App` |
| Supported account types | Accounts in this organizational directory only (Single tenant) |
| Redirect URI | Web → `https://localhost` |

Click **Register**.
Once created, note the **Application (client) ID**.

**PowerShell — Create the App Registration and its Service Principal:**
```powershell
Connect-MgGraph -Scopes "Application.ReadWrite.All"

# 1. Create the App Registration (The Blueprint)
$app = New-MgApplication `
    -DisplayName "Lab-Graph-Explorer-App" `
    -SignInAudience "AzureADMyOrg" `
    -Web @{
        RedirectUris = @("https://localhost")
    }

Write-Host "App Registration Created! Client ID: $($app.AppId)"

# 2. Create the Enterprise Application (The Service Principal)
$sp = New-MgServicePrincipal -AppId $app.AppId

Write-Host "Service Principal Created! Object ID: $($sp.Id)"
```

---

## Lab 3: Configure API Permissions (Delegated vs Application)

Applications often need to read data from your tenant. They do this by calling the Microsoft Graph API. You must specify *how* they authenticate.

* **Delegated Permissions:** The app acts *on behalf of a signed-in user*. It can only see what the user can see.
* **Application Permissions:** The app runs as a background service without a user. It has full, tenant-wide access to whatever permission it is granted. (Highly dangerous, requires Admin Consent).

**Portal:** Entra ID → App registrations → `Lab-Graph-Explorer-App` → API permissions

1.  *Notice that `User.Read` (Delegated) is already listed. Entra ID adds this basic profile permission by default.*
2.  Click **Add a permission** → **Microsoft Graph**.
3.  Select **Application permissions** → Search for `User.Read.All` → Check the box.
4.  Click **Add permissions**.

*Notice the "Status" column. `User.Read.All` requires Admin Consent and will show a yellow warning triangle.*

**PowerShell:**
~~~powershell
Connect-MgGraph -Scopes "Application.ReadWrite.All", "Directory.Read.All"

$app = Get-MgApplication -Filter "DisplayName eq 'Lab-Graph-Explorer-App'"
$graphSp = Get-MgServicePrincipal -Filter "AppId eq '00000003-0000-0000-c000-000000000000'" # Microsoft Graph ID

# Find the specific Permission IDs
$delegatedPermissionId = ($graphSp.Oauth2PermissionScopes | Where-Object { $_.Value -eq "User.Read" }).Id
$appPermissionId = ($graphSp.AppRoles | Where-Object { $_.Value -eq "User.Read.All" }).Id

# Apply the permissions to the App Registration
# Note: We MUST include the default User.Read here, otherwise PowerShell will overwrite and delete it!
$resourceAccess = @(
    @{
        Id = $delegatedPermissionId
        Type = "Scope" # Scope = Delegated
    },
    @{
        Id = $appPermissionId
        Type = "Role"  # Role = Application
    }
)

$requiredResourceAccess = @{
    ResourceAppId = $graphSp.AppId
    ResourceAccess = $resourceAccess
}

Update-MgApplication -ApplicationId $app.Id -RequiredResourceAccess @($requiredResourceAccess)
Write-Host "API Permissions successfully assigned."
~~~

---

## Lab 4: Grant Tenant-Wide Admin Consent

Because `User.Read.All` (Application Permission) allows the app to read every single user in the company without anyone logging in, a Global Administrator must authorize it.

**Portal:** Entra ID → App registrations → `Lab-Graph-Explorer-App` → API permissions

Click the button that says **Grant admin consent for secdrivor**. Click **Yes** to confirm. 
*The yellow warning triangles should turn into green checkmarks.*

**PowerShell — Granting Admin Consent (Service Principal mapping):**
```powershell
Connect-MgGraph -Scopes "AppRoleAssignment.ReadWrite.All", "DelegatedPermissionGrant.ReadWrite.All"

$sp = Get-MgServicePrincipal -Filter "DisplayName eq 'Lab-Graph-Explorer-App'"
$graphSp = Get-MgServicePrincipal -Filter "AppId eq '00000003-0000-0000-c000-000000000000'"

# 1. Grant the Application Permission (App Role Assignment)
$appRole = $graphSp.AppRoles | Where-Object { $_.Value -eq "User.Read.All" }
New-MgServicePrincipalAppRoleAssignment `
    -ServicePrincipalId $sp.Id `
    -PrincipalId $sp.Id `
    -ResourceId $graphSp.Id `
    -AppRoleId $appRole.Id

# 2. Grant the Delegated Permission (OAuth2 Permission Grant)
$delegatedScope = "User.Read"

New-MgOauth2PermissionGrant `
    -ClientId $sp.Id `
    -ConsentType "AllPrincipals" `
    -ResourceId $graphSp.Id `
    -Scope $delegatedScope

Write-Host "Tenant-wide Admin Consent granted for Application and Delegated permissions!"
```

---

## Lab 5: Configure the Admin Consent Workflow

By default, if a standard user tries to log into a shiny new third-party app that requires read access to their email, they might be blocked. Instead of them hitting a dead end, you can configure a workflow where they can *request* access from IT. You must first disable standard user consent to ensure the workflow triggers.

**Step 1 — Disable standard user consent**

**Portal:** Entra ID → Enterprise applications → Consent and permissions → User consent settings
1. Select **Do not allow user consent**.
2. Click **Save**.

**Step 2 — Configure the Admin Consent Workflow**

**Portal:** Entra ID → Enterprise applications → Consent and permissions → Admin consent settings

| Field | Value |
|---|---|
| Users can request admin consent... | **Yes** |
| Select users to review requests | Select `lab-admin01` |
| Selected users will receive email notifications | **Yes** |
| Users will receive expiration reminders | **Yes** |

Click **Save**.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "Policy.ReadWrite.Authorization", "Policy.ReadWrite.AdminConsentRequest"

# 1. Disable standard user consent
Update-MgPolicyAuthorizationPolicy -DefaultUserRolePermissions @{
    PermissionGrantPoliciesAssigned = @()
}

# 2. Enable and route the Admin Consent Request policy
$admin = Get-MgUser -Filter "UserPrincipalName eq 'lab-admin01@secdrivor.com'"

$params = @{
    isEnabled = $true
    notifyReviewers = $true
    remindersEnabled = $true
    version = 1
    reviewers = @(
        @{
            query = "/users/$($admin.Id)"
        }
    )
}

Update-MgPolicyAdminConsentRequestPolicy -BodyParameter $params
Write-Host "User consent disabled. Admin Consent Workflow enabled and routed to Lab Admin 01."
```

---

## Lab 6: Lock Down Enterprise App Assignment

By default, anyone in your tenant can log into your custom application. In an enterprise, you usually want to restrict access to a specific group of users. 

**Portal:** Entra ID → Enterprise applications → Search for `Lab-Graph-Explorer-App` → Properties

1.  Set **Assignment required?** to **Yes**. 
2.  Click **Save**.
3.  Go to **Users and groups** (in the left nav under Manage).
4.  Click **Add user/group** → Select `grp-all-engineers` → Assign.

*Now, only members of the engineering group can authenticate to this specific application.*

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "Application.ReadWrite.All", "AppRoleAssignment.ReadWrite.All"

$sp = Get-MgServicePrincipal -Filter "DisplayName eq 'Lab-Graph-Explorer-App'"
$group = Get-MgGroup -Filter "DisplayName eq 'grp-all-engineers'"

# 1. Require Assignment
Update-MgServicePrincipal -ServicePrincipalId $sp.Id -AppRoleAssignmentRequired $true

# 2. Assign the Group to the default App Role (ID: 00000000-0000-0000-0000-000000000000)
New-MgServicePrincipalAppRoleAssignment `
    -ServicePrincipalId $sp.Id `
    -PrincipalId $group.Id `
    -ResourceId $sp.Id `
    -AppRoleId "00000000-0000-0000-0000-000000000000"

Write-Host "App locked down. Only grp-all-engineers can access it."
```

---

## Lab 7: Review Audit Logs for App Management

Ensure you can track when applications are created or when their permissions are modified, as malicious app registration is a common persistence technique for attackers.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"

$today = (Get-Date).ToString("yyyy-MM-ddT00:00:00Z")

Get-MgAuditLogDirectoryAudit `
    -Filter "activityDateTime ge $today" `
    -Top 500 |
    Where-Object {
        $_.Category -eq "ApplicationManagement" -or
        $_.Category -eq "ServicePrincipalManagement"
    } |
    ForEach-Object {
        [PSCustomObject]@{
            DateTime    = $_.ActivityDateTime
            Activity    = $_.ActivityDisplayName
            InitiatedBy = $_.InitiatedBy.User.UserPrincipalName
            Target      = ($_.TargetResources | Select-Object -First 1).DisplayName
        }
    } |
    Sort-Object DateTime -Descending |
    Format-Table -AutoSize
```

You should see entries for `Add application`, `Add service principal`, `Update application`, and `Consent to application`.

---

## Checklist Before Moving to Week 8

- [ ] Can clearly explain the difference between an App Registration and an Enterprise App
- [ ] Understand the difference between Delegated and Application API permissions
- [ ] Custom `Lab-Graph-Explorer-App` registered
- [ ] `User.Read` and `User.Read.All` permissions requested and Admin Consent granted
- [ ] Standard user consent disabled to ensure workflows trigger
- [ ] Admin Consent Request workflow enabled and routed to `lab-admin01`
- [ ] Enterprise App locked down (Assignment required = Yes) and restricted to `grp-all-engineers`
- [ ] Audit logs verified for Application Management events