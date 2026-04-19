# Week 9 Labs – Monitoring, Logs & Basic KQL

**Tenant domain:** `secdrivor.com`

**Prerequisites:** Week 1–8 labs complete. CA policies CA001–CA007 active. At least one test user has MFA registered and has signed in at least once per week across previous labs.

> **Log Analytics note:** Labs 1–6 work entirely within the Entra portal and Graph PowerShell. Labs 7–10 cover sending logs to a Log Analytics workspace and running KQL queries. If you don't have an Azure subscription, Labs 7–10 can be completed as conceptual walkthroughs.

---

## Lab 1: Understand the Three Log Types

Concept-first lab — understand what each log captures before filtering anything.

| Log | What it captures | Retention (free) | Key use case |
|---|---|---|---|
| **Sign-in logs** | Every authentication attempt — success, failure, MFA prompt, CA policy result. | 30 days | Investigating failed sign-ins, verifying CA policy application. |
| **Audit logs** | Every admin action — user created, role assigned, policy changed. | 30 days | Compliance evidence, change tracking. |
| **Provisioning logs** | Sync activity between Entra and connected apps or on-prem AD. | 30 days | Troubleshooting sync errors, HR system provisioning. |

---

## Lab 2: Explore Sign-In Logs

Sign-in logs are the most frequently used log in day-to-day identity administration.

**Portal:** Entra ID → Monitoring & Health → Sign-in logs

1. **Filter by user:** Click **Add filters** → User → type the name of a test user in your tenant → Apply. Explore the **Authentication details** and **Conditional Access** tabs.
2. **Filter by status:** Add filter → Status → Failure → Apply. Note common error codes: `50126` (Invalid password) or `53003` (Blocked by CA).

**PowerShell:**
~~~powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"
$sevenDaysAgo = (Get-Date).AddDays(-7).ToString("yyyy-MM-ddT00:00:00Z")

# Find all failed sign-ins in the last 7 days
Get-MgAuditLogSignIn `
    -Filter "status/errorCode ne 0 and createdDateTime ge $sevenDaysAgo" `
    -Top 20 |
    Select-Object CreatedDateTime, UserDisplayName, AppDisplayName,
        @{N="ErrorCode"; E={$_.Status.ErrorCode}},
        @{N="Reason";    E={$_.Status.FailureReason}} |
    Sort-Object CreatedDateTime -Descending |
    Format-Table -AutoSize
~~~

---

## Lab 3: Explore Audit Logs

Audit logs capture every admin and user action that changes state in your tenant.

**Portal:** Entra ID → Monitoring & Health → Audit logs

1. **Filter by category:** Explore `UserManagement`, `GroupManagement`, and `PolicyManagement`.
2. **Filter by actor:** Find all changes made by your admin account today.

**PowerShell:**
~~~powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"
$sevenDaysAgo = (Get-Date).AddDays(-7).ToString("yyyy-MM-ddT00:00:00Z")

# Find all Conditional Access policy changes
Get-MgAuditLogDirectoryAudit `
    -Filter "category eq 'Policy' and activityDateTime ge $sevenDaysAgo" `
    -Top 20 |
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
~~~

---

## Lab 4: Explore Provisioning Logs

Provisioning logs capture sync activity between Entra and connected systems.

**Portal:** Entra ID → Monitoring & Health → Provisioning logs

Review entries showing Create, Update, or Delete actions. Note common errors like `DuplicateTargetEntries`.

**PowerShell:**
~~~powershell
Connect-MgGraph -Scopes "AuditLog.Read.All"
$sevenDaysAgo = (Get-Date).AddDays(-7).ToString("yyyy-MM-ddT00:00:00Z")

Get-MgAuditLogProvisioning `
    -Filter "activityDateTime ge $sevenDaysAgo" `
    -Top 20 |
    Select-Object ActivityDateTime, ActivityDisplayName,
        @{N="Status";   E={$_.StatusInfo.Status}},
        @{N="Action";   E={$_.ProvisioningAction}},
        SourceIdentity, TargetIdentity |
    Format-Table -AutoSize
~~~

---

## Lab 5: Usage & Insights Reports

Usage & Insights gives you adoption reports for authentication methods.

**Portal:** Entra ID → Monitoring & Health → Usage & insights

Explore the **Authentication methods activity** section to see your registration and usage breakdown for the tenant — this is your executive-level view of the Week 3 rollout.

**PowerShell:**
~~~powershell
Connect-MgGraph -Scopes "Reports.Read.All"

# View MFA registration status for users in the tenant
Get-MgReportAuthenticationMethodUserRegistrationDetail -Top 20 |
    Select-Object UserPrincipalName, IsMfaRegistered, IsMfaCapable, MethodsRegistered |
    Format-Table -AutoSize
~~~

---

## Lab 6: Configure Diagnostic Settings

Diagnostic settings is how you stream Entra logs to a Log Analytics workspace for KQL querying.

**Portal:** Entra ID → Monitoring & Health → Diagnostic settings → Add diagnostic setting

| Field | Value |
|---|---|
| Diagnostic setting name | `entra-logs-to-law` |
| Logs to send | SignInLogs, AuditLogs, RiskyUsers, UserRiskEvents |
| Destination | Send to Log Analytics workspace |

---

## Lab 7: Basic KQL — Sign-In Log Queries

KQL (Kusto Query Language) is used for high-speed log analysis.

**KQL Query:**
~~~kusto
// Count sign-ins per user in the last 7 days
SigninLogs
| where TimeGenerated > ago(7d)
| summarize SignInCount = count() by UserDisplayName
| top 20 by SignInCount desc
~~~

---

## Lab 8: Basic KQL — Audit Log Queries

**KQL Query:**
~~~kusto
// Role assignment changes in the last 7 days
AuditLogs
| where TimeGenerated > ago(7d)
| where Category == "RoleManagement"
| project TimeGenerated, OperationName,
    InitiatedBy = InitiatedBy.user.userPrincipalName,
    TargetUser = tostring(TargetResources[0].userPrincipalName),
    Result
| order by TimeGenerated desc
~~~

---

## Lab 9: Building an Identity Investigation Workflow

Scenario: Investigate if a specific admin account performed any suspicious actions during a specific window.

**KQL Query:**
~~~kusto
let SuspectUser = "admin@secdrivor.com"; // Replace with your admin's UPN
let StartTime = ago(24h);
let SignIns = SigninLogs
    | where TimeGenerated > StartTime
    | where UserPrincipalName == SuspectUser
    | project TimeGenerated, IPAddress, Location, ResultType,
        AppDisplayName, AuthenticationRequirement;
let AuditActivity = AuditLogs
    | where TimeGenerated > StartTime
    | where InitiatedBy.user.userPrincipalName == SuspectUser
    | project TimeGenerated, OperationName, Category,
        TargetResources;
SignIns
| union AuditActivity
| order by TimeGenerated asc
~~~

---

## Lab 10: Create a "Security Dashboard" Workbook

Workbooks allow you to turn KQL queries into visual dashboards.

**Portal:** Entra ID → Monitoring & Health → Workbooks
1. Click **+ New** → **Add query**.
2. Paste: `SigninLogs | summarize Count = count() by UserPrincipalName`.
3. Set **Visualization** to **Pie chart**.
4. Click **Done Editing** and **Save** as `Identity Health Dashboard`.

---

## Checklist Before Moving to Week 10

- [ ] Understood the three log types — sign-in, audit, provisioning
- [ ] Sign-in logs filtered by user, application, and status in the portal
- [ ] Sign-in error codes reviewed — 53003, 50126, 0 understood
- [ ] Audit logs filtered by category and actor in the portal
- [ ] Diagnostic settings explored and log streaming documented
- [ ] KQL queries run for sign-ins, role changes, and policy modifications
- [ ] Investigation workflow completed for a specific admin user
- [ ] Created a basic Pie Chart visualization in a Workbook