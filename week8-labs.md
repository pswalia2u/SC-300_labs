# Week 8 Labs – Entra ID Protection & Risk-Based Access

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1–7 labs complete. MFA registered for `lab-user01`. Entra ID Premium P2 trial activated (see Lab 0).

---

## Lab 0: Activate Entra ID Premium P2 Trial

While some risk signals are visible in P1, automated remediation (like requiring a password change) requires **Entra ID Premium P2**.

**Portal:**
1. Navigate to **Entra ID** → **Usage & insights** → **Get a free trial**.
2. Select **Microsoft Entra ID P2** and click **Free trial**.
3. Once active, go to **Licenses** → **All products** and ensure licenses are assigned to your `admin` account and `lab-user01`.

---

## Lab 2: Understand Risk Detection Concepts (Concept)

Entra ID Protection analyzes signals to determine the likelihood that a sign-in or a user account is compromised.



| Feature | Sign-in Risk | User Risk |
|---|---|---|
| **What it measures** | Suspicion of a *specific* sign-in attempt. | Likelihood the *entire account* is compromised. |
| **Typical Triggers** | Anonymous IP (Tor), Unfamiliar location. | Leaked credentials found on the dark web. |
| **Remediation** | Successfully completing MFA. | Secure password change + MFA. |

---

## Lab 2: Explore the ID Protection Dashboards

**Portal:** Entra ID → Protection → Identity Protection.

Explore the three core reports:
* **Risky users:** Shows users whose accounts are flagged as potentially compromised.
* **Risky sign-ins:** Shows individual authentication attempts that triggered risk signals.
* **Risk detections:** The raw data showing exactly *why* a risk was triggered (e.g., "Anonymous IP address").

**PowerShell — View Risky Users:**
~~~powershell
Connect-MgGraph -Scopes "IdentityRiskEvent.Read.All", "IdentityRiskyUser.ReadWrite.All"

Get-MgRiskyUser -All |
    Select-Object UserDisplayName, UserPrincipalName,
        RiskLevel, RiskState, RiskLastUpdatedDateTime |
    Format-Table -AutoSize
~~~

---

## Lab 3: Simulate a Risk Event (The Tor Method)

Simply switching networks often won't trigger risk in a new tenant because Entra hasn't learned your "normal" behavior yet. Using the Tor Browser is a "loud" signal that usually triggers a detection within minutes.

**Step 1 — Generate the Signal**
1. Download and open the **Tor Browser**.
2. Navigate to `https://myapps.microsoft.com`.
3. Sign in as `lab-user01@secdrivor.com`.
4. Close the Tor Browser once you reach the dashboard (or get a prompt).

**Step 2 — Verify in Portal**
Go to **Entra ID → Protection → Identity Protection → Risky sign-ins**.
*Note: It may take 5–15 minutes for the event to process and appear in the dashboard.*

---

## Lab 4: Create Risk-Based Conditional Access Policies

You will now automate the tenant's defense using the signals detected in Lab 3.

**Policy A: Sign-In Risk (MFA Challenge)**
* **Name:** `CA006 - Require MFA on Medium+ Sign-in Risk`
* **Users:** Include: All users / Exclude: `breakglass@secdrivor.com`
* **Target resources:** All resources (formerly 'All cloud apps')
* **Conditions → Sign-in risk:** Medium, High
* **Grant:** Require multifactor authentication
* **State:** On (or Report-only for testing)

**Policy B: User Risk (The Self-Remediation Flow)**
* **Name:** `CA007 - Require Password Change on High User Risk`
* **Users:** Include: All users / Exclude: `breakglass@secdrivor.com`
* **Target resources:** All resources (formerly 'All cloud apps')
* **Conditions → User risk:** High
* **Grant:** **Require multifactor authentication AND Require password change**
* **State:** Report-only

**PowerShell — Create CA006:**
~~~powershell
$breakglass = Get-MgUser -Filter "UserPrincipalName eq 'breakglass@secdrivor.com'"

$params = @{
    displayName = "CA006 - Require MFA on Medium+ Sign-in Risk"
    state       = "enabled"
    conditions  = @{
        users = @{
            includeUsers = @("All")
            excludeUsers = @($breakglass.Id)
        }
        applications = @{
            includeApplications = @("All")
        }
        signInRiskLevels = @("medium", "high")
    }
    grantControls = @{
        operator        = "OR"
        builtInControls = @("mfa")
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $params
~~~

---

## Lab 5: Validate with the What-If Tool

**Portal:** Entra ID → Conditional Access → Policies → What If

**Test 1 — lab-user01 with High Sign-in Risk:**
* **Sign-in risk:** Select **High**.
* **Result:** `CA006` should show under **Policies that will apply**.

**Test 2 — break-glass with High Sign-in Risk:**
* **Sign-in risk:** Select **High**.
* **Result:** No policies should apply (proving your exclusion works).

---

## Lab 6: Admin Remediation & Dismissal

If a user is blocked by risk and cannot self-remediate (e.g., they lost their MFA device), an admin must intervene.

**Portal:**
1. Entra ID → Protection → Identity Protection → **Risky users**.
2. Select `Lab User 01`.
3. Click **Dismiss user risk** (if it's a false positive) or **Confirm user compromised** (if real).

**PowerShell — Dismiss Risk:**
~~~powershell
$riskyUser = Get-MgRiskyUser -Filter "userPrincipalName eq 'lab-user01@secdrivor.com'"

if ($riskyUser) {
    Invoke-MgDismissRiskyUser -UserIds @($riskyUser.Id)
    Write-Host "Risk successfully cleared for Lab User 01." -ForegroundColor Green
}
~~~

---

## Lab 7: Review Audit Logs for Risk Management

Every risk detection and admin action is logged for compliance investigations.

**PowerShell:**
~~~powershell
$today = (Get-Date).ToString("yyyy-MM-ddT00:00:00Z")

Get-MgAuditLogDirectoryAudit `
    -Filter "activityDateTime ge $today" `
    -Top 50 |
    Where-Object {
        $_.Category -eq "RiskyUser" -or
        $_.ActivityDisplayName -like "*risk*"
    } |
    ForEach-Object {
        [PSCustomObject]@{
            DateTime    = $_.ActivityDateTime
            Activity    = $_.ActivityDisplayName
            InitiatedBy = $_.InitiatedBy.User.UserPrincipalName
            Target      = ($_.TargetResources | Select-Object -First 1).DisplayName
        }
    } |
    Format-Table -AutoSize
~~~

---

## Checklist Before Moving to Week 9

- [ ] Entra ID P2 Trial activated and licenses assigned
- [ ] Understand the difference between Sign-In Risk and User Risk
- [ ] Successfully triggered a "High" risk detection via Tor/VPN
- [ ] `CA006` (Sign-in Risk) and `CA007` (User Risk) created
- [ ] Confirmed break-glass account is excluded from risk policies via What-If
- [ ] Performed manual risk dismissal for `lab-user01`