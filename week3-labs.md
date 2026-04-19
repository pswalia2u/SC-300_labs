# Week 3 Labs – Authentication Methods, MFA & Authentication Strengths

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1 and Week 2 labs complete. Security Defaults disabled. P1 licences assigned to all lab users.

---

## Lab 1: Review the Authentication Methods Policy

Before configuring anything, understand what authentication methods are currently enabled in your tenant. This is the centralised policy that controls which methods users can register and use.

**Portal:** Entra ID → Authentication methods → Policies

You'll see a list of methods — Microsoft Authenticator, SMS, FIDO2, Temporary Access Pass, etc. Click into each one to see which users it's enabled for.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "Policy.Read.All"

# List all authentication method policies and their state
Get-MgPolicyAuthenticationMethodPolicy |
    Select-Object -ExpandProperty AuthenticationMethodConfigurations |
    Select-Object Id, State |
    Format-Table -AutoSize
```

Note which methods are enabled by default. This is your baseline before making any changes.

---

## Lab 2: Enable and Configure Microsoft Authenticator

Enable Microsoft Authenticator for a specific pilot group rather than all users — this is best practice for any rollout. You'll use `grp-all-engineers` from Week 1.

**Portal:** Entra ID → Authentication methods → Policies → Microsoft Authenticator → Enable

| Field | Value |
|---|---|
| Enable | Yes |
| Target | Select group → `grp-all-engineers` |
| Authentication mode | Any (push notifications and passwordless) |

Click **Save**.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "Policy.ReadWrite.AuthenticationMethod"

$group = Get-MgGroup -Filter "DisplayName eq 'grp-all-engineers'"

# Build the include target
$includeTarget = @{
    targetType = "group"
    id         = $group.Id
    isRegistrationRequired = $false
}

# Update the Authenticator policy
$params = @{
    state                        = "enabled"
    includeTargets               = @($includeTarget)
    isSoftwareOathEnabled        = $false
    featureSettings              = @{
        numberMatchingRequiredState = @{ state = "enabled"; excludeTarget = @{ targetType = "group"; id = "00000000-0000-0000-0000-000000000000" } }
        displayAppInformationRequiredState = @{ state = "enabled"; excludeTarget = @{ targetType = "group"; id = "00000000-0000-0000-0000-000000000000" } }
    }
}

Update-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration `
    -AuthenticationMethodConfigurationId "MicrosoftAuthenticator" `
    -BodyParameter $params
```

> **Note:** The `numberMatchingRequiredState` and `displayAppInformationRequiredState` settings enable number matching and app context — these prevent MFA fatigue attacks where a user blindly approves a push notification. Always enable both.

---

## Lab 3: Register MFA for a Lab User

Sign in as `lab-user01` and register Microsoft Authenticator. This simulates the end-user registration experience.

**Sign in at:** [https://aka.ms/mfasetup](https://aka.ms/mfasetup) as `lab-user01@secdrivor.com`

Steps:
1. Click **Add sign-in method**
2. Select **Authenticator app**
3. Follow the QR code flow on your mobile device
4. Complete the number matching test to verify registration

**Verify registration via PowerShell:**
```powershell
Connect-MgGraph -Scopes "UserAuthenticationMethod.Read.All"

$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-user01@secdrivor.com'"

Get-MgUserAuthenticationMethod -UserId $user.Id |
    Select-Object Id, AdditionalProperties |
    Format-Table -AutoSize
```

You should see a `#microsoft.graph.microsoftAuthenticatorAuthenticationMethod` entry alongside the default password method.

---

## Lab 4: Configure Self-Service Password Reset (SSPR)

SSPR lets users reset their own passwords without calling the helpdesk. Configure it for your engineering group.

> **Portal change note:** Microsoft has unified authentication method configuration. The SSPR **Authentication methods** tab no longer lets you pick individual methods like *Mobile app notification* — it instead says *"Use the auth methods policy to manage other authentication methods."* This means SSPR methods are now controlled entirely from the central Authentication methods policy, which you already configured in Lab 2. Since Microsoft Authenticator is enabled for `grp-all-engineers`, those users automatically have access to app notification and app code for SSPR as well — no separate configuration needed.

**Step 1 — Enable SSPR**

**Portal:** Entra ID → Password reset → Properties

| Field | Value |
|---|---|
| Self-service password reset enabled | Selected (not All — scope it) |
| Select group | `grp-all-engineers` |

Click **Save**.

**Step 2 — Authentication methods tab**

| Setting | Value |
|---|---|
| Number of methods required to reset | 1 |
| Methods available | Leave Security questions unticked — it is being retired March 2027. All other methods are managed via the central Authentication methods policy. |

**Step 3 — Registration tab**

| Setting | Value |
|---|---|
| Require users to register when signing in | Yes |
| Number of days before users are asked to re-confirm | 180 |

**Test SSPR as lab-user01:**

Open a private browser → [https://aka.ms/sspr](https://aka.ms/sspr) → enter `lab-user01@secdrivor.com` → follow the reset flow using the Authenticator app registered in Lab 3.

**PowerShell — check SSPR policy:**
```powershell
Connect-MgGraph -Scopes "Policy.Read.All"

Get-MgPolicyAuthorizationPolicy |
    Select-Object AllowedToUseSSPR, DefaultUserRolePermissions |
    Format-List
```

---

## Lab 5: Create a Temporary Access Pass

A Temporary Access Pass (TAP) is a time-limited passcode that lets a user sign in without their normal credentials — useful for onboarding new users or recovering access when a user loses their phone.

**First enable TAP in the authentication methods policy:**

**Portal:** Entra ID → Authentication methods → Policies → Temporary Access Pass → Enable for `grp-all-engineers`

This targets the same group used throughout Week 3, where `lab-user01` and `lab-user02` already exist.

**PowerShell — enable TAP policy:**
```powershell
Connect-MgGraph -Scopes "Policy.ReadWrite.AuthenticationMethod"

$group = Get-MgGroup -Filter "DisplayName eq 'grp-all-engineers'"

$params = @{
    state          = "enabled"
    includeTargets = @(@{
        targetType             = "group"
        id                     = $group.Id
        isRegistrationRequired = $false
    })
    defaultLength            = 8
    defaultLifetimeInMinutes = 60
    minimumLifetimeInMinutes = 60
    maximumLifetimeInMinutes = 480
    isUsableOnce             = $true
}

Update-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration `
    -AuthenticationMethodConfigurationId "TemporaryAccessPass" `
    -BodyParameter $params
```

**PowerShell — generate a TAP for lab-user01:**
```powershell
Connect-MgGraph -Scopes "UserAuthenticationMethod.ReadWrite.All"

$user = Get-MgUser -Filter "UserPrincipalName eq 'lab-user01@secdrivor.com'"

$tap = New-MgUserAuthenticationTemporaryAccessPassMethod `
    -UserId $user.Id `
    -IsUsableOnce `
    -LifetimeInMinutes 60

Write-Host "Temporary Access Pass: $($tap.TemporaryAccessPass)"
Write-Host "Expires: $($tap.StartDateTime.AddMinutes(60))"
```

Copy the TAP value and test signing in as `lab-user01` using it in a private browser window at [https://myapps.microsoft.com](https://myapps.microsoft.com).

---

## Lab 6: Explore Built-in Strengths and Create a Custom Authentication Strength

Authentication Strengths let you define exactly which MFA methods are acceptable for a given scenario. You'll reference one of these in your Week 4 Conditional Access policies.

**Step 1 — Understand the built-in strengths first**

**Portal:** Entra ID → Authentication methods → Authentication strengths

Microsoft provides three built-in strengths you cannot delete or modify:

| Built-in Strength | What it requires |
|---|---|
| Multifactor authentication | Any valid MFA combination |
| Passwordless MFA | Passwordless methods only |
| Phishing-resistant MFA | FIDO2, Windows Hello for Business, or CBA only |

> For most real-world scenarios requiring phishing-resistant MFA, the built-in **Phishing-resistant MFA** strength is sufficient and should be used directly rather than recreating it. Custom strengths are most useful when you need a non-standard combination not covered by the built-ins.

**Step 2 — Create a custom strength for lab purposes**

You'll create a custom strength to understand the process. Use a distinct name to avoid conflicting with the built-in one.

**Portal:** Authentication strengths → New authentication strength

| Field | Value |
|---|---|
| Name | `Phishing-Resistant MFA Custom` |
| Description | `Custom lab strength - FIDO2 and Windows Hello only` |
| Authentication combinations | Tick everything under **Phishing-resistant MFA (3)**: Windows Hello for Business, Passkeys (FIDO2), Certificate-based Authentication |

Click **Next** → you will see warnings that your admin account is not enabled for some methods — this is expected in a lab environment and safe to proceed. Click **Create**.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "Policy.ReadWrite.ConditionalAccess"

$params = @{
    displayName = "Phishing-Resistant MFA Custom"
    description = "Custom lab strength - FIDO2 and Windows Hello only"
    allowedCombinations = @(
        "fido2",
        "windowsHelloForBusiness",
        "x509CertificateMultiFactor"
    )
}

New-MgPolicyAuthenticationStrengthPolicy -BodyParameter $params
```

**Verify both built-in and custom strengths:**
```powershell
Get-MgPolicyAuthenticationStrengthPolicy |
    Select-Object DisplayName, PolicyType, AllowedCombinations |
    Sort-Object PolicyType |
    Format-Table -AutoSize
```

You should see three built-in entries and one custom entry. In Week 4 you will reference the built-in **Phishing-resistant MFA** strength in a Conditional Access policy — no custom strength needed for that.

---

## Lab 7: Review Authentication Registration Activity

Check which users have registered which authentication methods across your tenant — this is the report an admin would review to track MFA adoption progress.

**Portal:** Entra ID → Monitoring & Health → Authentication methods → User registration details

This shows a per-user breakdown of which methods are registered, whether they're MFA capable, and whether they're passwordless capable.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All", "Reports.Read.All"

# Get registration details for all lab users
Get-MgReportAuthenticationMethodUserRegistrationDetail `
    -Filter "startsWith(UserPrincipalName, 'lab-')" |
    Select-Object UserPrincipalName,
        IsMfaRegistered,
        IsMfaCapable,
        IsPasswordlessCapable,
        MethodsRegistered |
    Format-Table -AutoSize
```

After completing Labs 3 and 5, `lab-user01` should show `IsMfaRegistered = True` and `IsMfaCapable = True`. Other lab users that haven't registered yet will show `False`.

---

## Lab 8: Audit Authentication Method Changes

Check the audit log for all authentication method registrations and changes made today.

**PowerShell:**
```powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"

# Use a 7-day window — auth method changes log under PolicyManagement, not UserManagement
$sevenDaysAgo = (Get-Date).AddDays(-7).ToString("yyyy-MM-ddT00:00:00Z")

Get-MgAuditLogDirectoryAudit `
    -Filter "activityDateTime ge $sevenDaysAgo" `
    -Top 100 |
    Where-Object {
        $_.ActivityDisplayName -like "*authentication*" -or
        $_.ActivityDisplayName -like "*password*" -or
        $_.ActivityDisplayName -like "*MFA*" -or
        $_.ActivityDisplayName -like "*access pass*" -or
        $_.ActivityDisplayName -like "*SSPR*" -or
        $_.Category -eq "Authentication"
    } |
    ForEach-Object {
        [PSCustomObject]@{
            DateTime    = $_.ActivityDateTime
            Category    = $_.Category
            Activity    = $_.ActivityDisplayName
            InitiatedBy = $_.InitiatedBy.User.UserPrincipalName
            Target      = ($_.TargetResources | Where-Object { $_.Type -eq "User" } | Select-Object -First 1).DisplayName
            Result      = $_.Result
        }
    } |
    Sort-Object DateTime -Descending |
    Format-Table -AutoSize
```

> **Note:** Authentication method policy changes log under the `PolicyManagement` category, not `UserManagement`. SSPR activity logs under `UserManagement`. Both are captured by this query. If you see `clientError` entries for Authentication Strength Policy Create, these are expected — they reflect naming conflicts that were resolved in Lab 6.

You should see entries covering:
- `Authentication Methods Policy Update` — from configuring Authenticator and TAP in Labs 2 and 5
- `Self-service password reset flow activity progress` — from the SSPR test in Lab 4
- `Authentication Strength Policy Create` — from Lab 6, including any failed attempts
- `Authentication Strength Policy Update` — if you renamed the custom strength

---

## Checklist Before Moving to Week 4

- [ ] Authentication methods policy reviewed — baseline noted
- [ ] Microsoft Authenticator enabled for `grp-all-engineers` with number matching on
- [ ] MFA registered for `lab-user01` via Authenticator app
- [ ] SSPR configured for `grp-all-engineers` and tested successfully
- [ ] Temporary Access Pass enabled for `grp-all-engineers` and generated for `lab-user01`
- [ ] Built-in authentication strengths reviewed — Multifactor, Passwordless MFA, Phishing-resistant MFA
- [ ] Custom Authentication Strength `Phishing-Resistant MFA Custom` created and verified
- [ ] Registration report reviewed — `lab-user01` shows MFA registered
- [ ] Audit logs reviewed — authentication changes visible
