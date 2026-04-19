# 10‑Week Microsoft Identity & Security Content + Study Plan

This plan helps you learn Microsoft identity and security in a reusable way, tailored to an **Entra ID Premium P1** tenant. You will create YouTube videos and blogs that teach identity and security concepts broadly — content is not tied to any single exam. Once your library is built, you can organise exam-specific playlists (SC-300, SC-900, AZ-500, AZ-104, SC-100, SC-200) by grouping relevant videos together, taking advantage of the heavy overlap across Microsoft certification syllabuses.

---

## Week 0: Prep & Toolkit
**Goal:** Set up your lab environment and creator tools so Day 1 is purely focused on learning.

- **Tenant Setup:** Ensure your Entra ID Premium P1 developer/lab tenant is active.
- **PowerShell Modules:** Install the `Microsoft.Graph` PowerShell module. Microsoft is actively retiring the legacy AzureAD module, and the Graph module is the direction all exams are moving toward.
- **Creator Stack:** Set up your screen recorder (e.g., OBS) and ensure you have a clean browser profile specifically for lab work to avoid exposing personal data on screen.

---

## Weekly Workflow Template
Use this consistent 4-day pattern every week to maintain momentum:

- **Day 1 (Learn):** Skim relevant Microsoft Learn modules and documentation (60–90 mins). Note key concepts and where they appear across different exam syllabuses.
- **Day 2 (Lab):** Implement a focused lab in your Entra ID P1 tenant (60–90 mins). Always do each task **three ways**: via the Entra admin portal, via the Azure portal, and via Graph PowerShell. This mirrors how exams test the same concept from different angles.
- **Day 3 (Video):** Record a 10–15 minute screen‑share (intro → concept → lab demo → recap). Keep content conceptual and practical — avoid exam-specific framing so the video stays evergreen.
- **Day 4 (Blog):** Turn notes into an 800–1200 word blog with headings, diagrams, and a link to the video. Add a **"Relevant Exams"** section at the bottom listing which certifications this topic appears in (without framing the content as exam prep).

---

## Week 1 – Cloud Identity & Zero Trust Fundamentals
**Goal:** Understand cloud identity basics and Zero Trust principles.

- **Learn:** Microsoft Entra ID vs on-prem AD; core identity concepts (tenant, users, groups, roles, SSO); the Zero Trust model (verify explicitly, least privilege, assume breach).
- **Lab:** Create your lab tenant. Create a few users and groups via the portal and using `New-MgUser` in Graph PowerShell. Walk through a basic sign-in flow.
- **Content:**
  - Video: *"Cloud Identity 101 – How Microsoft Entra ID Works"*
  - Blog: *"Zero Trust and Identity: The Foundation of Modern Security"*
  - Relevant exams: SC-900, SC-300, AZ-500, AZ-104

---

## Week 2 – Users, Groups, Roles & Administrative Units
**Goal:** Master identity objects, RBAC, and delegated administration.

- **Learn:** Security groups vs Microsoft 365 groups; dynamic group membership; RBAC in Entra ID; **Administrative Units (AUs)** for regional or departmental delegation.
- **Lab:** Create dynamic groups using attributes (e.g., `jobTitle`). Create an Administrative Unit, add a subset of users, and assign a scoped *Helpdesk Administrator* role to a user within that AU only. Repeat using Graph PowerShell.
- **Content:**
  - Video: *"Users, Groups, and Administrative Units in Microsoft Entra – A Practical Guide"*
  - Blog: *"RBAC and Delegation in Entra ID: How to Scope Admin Permissions Properly"*
  - Relevant exams: SC-300, AZ-104, AZ-500

---

## Week 3 – Authentication Methods, MFA & Authentication Strengths
**Goal:** Configure modern authentication, SSPR, and understand authentication strengths.

- **Learn:** Password vs passwordless; what MFA protects against; **Authentication Strengths** (a P1 feature allowing you to require specific MFA methods per Conditional Access policy).
- **Lab:** Configure MFA for a pilot group and register Microsoft Authenticator. Configure SSPR. Create a custom Authentication Strength requiring phishing-resistant MFA (FIDO2).
- **Content:**
  - Video: *"MFA, SSPR, and Authentication Strengths in Microsoft Entra"*
  - Blog: *"Password vs MFA vs Passwordless: Choosing the Right Authentication Method"*
  - Relevant exams: SC-900, SC-300, AZ-500

---

## Week 4 – Conditional Access & The What-If Tool
**Goal:** Build core Conditional Access skills and test policies safely.

- **Learn:** CA policy anatomy — conditions (users, apps, locations, risk) and controls (grant, session). The critical importance of **break-glass (emergency access) accounts** and why every CA policy must exclude them.
- **Lab:** Create policies to block legacy authentication and require MFA for administrators. Exclude a dedicated break-glass account from all policies. Use the **Conditional Access What-If tool** to validate why a policy applied (or didn't) for a specific user and app combination.
- **Content:**
  - Video: *"Conditional Access Deep Dive: Policies, Break-Glass Accounts, and the What-If Tool"*
  - Blog: *"Designing Conditional Access Policies That Won't Lock You Out"*
  - Relevant exams: SC-300, AZ-500, SC-100

---

## Week 5 – Hybrid Identity: Entra Connect & Cloud Sync
**Goal:** Understand how on-premises Active Directory integrates with Entra ID.

- **Learn:** The three sync options — **Password Hash Sync (PHS)**, **Pass-Through Authentication (PTA)**, and **Federation**. How **Entra Cloud Sync** differs from Entra Connect. Seamless SSO. Why hybrid identity matters even in cloud-first organisations.
- **Lab:** If a local VM is available, install Entra Connect in express mode against a test AD. If not, walk through the configuration wizard in the portal and document each decision point. Use Graph PowerShell to inspect synced objects.
- **Content:**
  - Video: *"Hybrid Identity Explained: Entra Connect, Cloud Sync, and When to Use Each"*
  - Blog: *"Connecting On-Prem AD to Microsoft Entra: PHS vs PTA vs Federation"*
  - Relevant exams: SC-300, AZ-104, AZ-500

---

## Week 6 – External Identities & B2B Collaboration
**Goal:** Understand guest user governance and cross-tenant access settings.

- **Learn:** B2B collaboration and the guest invitation flow; governance considerations for long-term guest access; **Cross-Tenant Access Settings** for trusting MFA and device compliance claims from partner tenants.
- **Lab:** Invite a guest user. Configure collaboration settings (who can invite guests). Set up a Cross-Tenant Access policy to trust MFA claims from a specific external tenant. Review and adjust the default inbound and outbound settings.
- **Content:**
  - Video: *"B2B Collaboration in Entra ID: Guest Users, Governance, and Cross-Tenant Access"*
  - Blog: *"Securing External Collaboration – Don't Let Your Guests Stay Forever"*
  - Relevant exams: SC-900, SC-300, AZ-500

---

## Week 7 – App Registrations, Enterprise Apps & Consent
**Goal:** Understand application integration, API permissions, and user consent strategies.

- **Learn:** App Registrations vs Enterprise Applications; Service Principals; Delegated vs Application API permissions; the risks of unconstrained user consent.
- **Lab:** Register a test app in Entra and assign Microsoft Graph API permissions (both delegated and application). Configure the **Admin Consent Workflow** so that users must request admin approval before granting consent to unverified third-party apps.
- **Content:**
  - Video: *"App Registrations, Enterprise Apps, and Controlling User Consent in Entra"*
  - Blog: *"Workload Identities: How Apps Authenticate to Your Microsoft Tenant"*
  - Relevant exams: SC-300, AZ-500, SC-100

---

## Week 8 – Entra ID Protection & Risk-Based Access
**Goal:** Understand identity risk signals and how to act on them.

- **Learn:** What Entra ID Protection detects (sign-in risk, user risk); the difference between **P1** (view risk signals, use risk as a CA condition) and **P2** (automated remediation via risk policies); common attack patterns like password spray and impossible travel.
- **Lab:** Enable Entra ID Protection (available at P1 for read-only risk data). View the risky users and risky sign-ins dashboards. In Conditional Access, create a policy that requires MFA when sign-in risk is *medium or higher*.
- **Content:**
  - Video: *"Entra ID Protection: Understanding and Acting on Identity Risk"*
  - Blog: *"Sign-In Risk vs User Risk: How Entra ID Detects Identity Attacks"*
  - Relevant exams: SC-300, AZ-500, SC-200

---

## Week 9 – Monitoring, Logs & Basic KQL
**Goal:** Learn how to audit your tenant and investigate identity incidents.

- **Learn:** Sign-in logs, audit logs, and provisioning logs in Entra ID. Basic KQL syntax — filtering, projecting columns, and summarising. How logs feed into Microsoft Sentinel.
- **Lab:** Filter sign-in logs by user, application, and result in the Entra portal. If a Log Analytics workspace is available, send Entra logs there and run basic KQL queries against the `SigninLogs` and `AuditLogs` tables.
- **Content:**
  - Video: *"Investigating Identity with Entra Logs and KQL – A Practical Walkthrough"*
  - Blog: *"How to Use Entra Audit and Sign-In Logs to See Who Did What and From Where"*
  - Relevant exams: SC-300, AZ-500, SC-200

---

## Week 10 – Identity Governance: P1 vs P2 (Joiner-Mover-Leaver)
**Goal:** Understand the identity lifecycle and the P1/P2 licensing boundary.

- **Learn:** The Joiner-Mover-Leaver (JML) lifecycle; what **Access Reviews**, **Entitlement Management**, and **Privileged Identity Management (PIM)** do. Be explicit about which features require P2 — PIM is heavily tested in exams even though it requires P2. Walk through PIM conceptually so you can answer design questions confidently.
- **Lab:** Simulate a JML flow using P1 features (Dynamic Groups and manual role assignments). Document precisely what you cannot automate without P2. If you can activate a P2 trial, explore the PIM activation flow and access review creation.
- **Content:**
  - Video: *"Identity Lifecycle Management: Joiner-Mover-Leaver and the Entra P1 vs P2 Divide"*
  - Blog: *"Designing a Joiner-Mover-Leaver Process in Microsoft Entra – P1 vs P2 Compared"*
  - Relevant exams: SC-300, SC-100, AZ-500

---

## Exam Playlist Strategy (Post Week 10)

Once your content library is complete, create dedicated playlists per exam by selecting relevant videos. The table below shows a starting mapping — adjust as your content evolves.

| Week / Topic | SC-900 | SC-300 | AZ-104 | AZ-500 | SC-100 | SC-200 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| W1 – Identity & Zero Trust | ✓ | ✓ | | ✓ | | |
| W2 – Users, Groups, Roles, AUs | | ✓ | ✓ | ✓ | | |
| W3 – MFA & Auth Strengths | ✓ | ✓ | | ✓ | | |
| W4 – Conditional Access | | ✓ | | ✓ | ✓ | |
| W5 – Hybrid Identity | | ✓ | ✓ | ✓ | | |
| W6 – External Identities / B2B | ✓ | ✓ | | ✓ | | |
| W7 – App Registrations & Consent | | ✓ | | ✓ | ✓ | |
| W8 – ID Protection & Risk | | ✓ | | ✓ | | ✓ |
| W9 – Monitoring, Logs & KQL | | ✓ | | ✓ | | ✓ |
| W10 – Identity Governance & PIM | | ✓ | | ✓ | ✓ | |

When building each playlist:
- Write a playlist description explaining the target exam, the recommended viewing order, and what background knowledge is assumed.
- Optimise video titles and descriptions for searchability independently of the playlist — each video should stand alone.
- Pin a comment on each video listing which other exams it is also relevant to.

---

## Future: Closing the Remaining Gaps

After these 10 weeks, pull the official skills outlines for whichever exam you are targeting next and map your video library against each objective. Common gaps that may still need a video or two:

- **SC-300:** Specific hybrid identity troubleshooting scenarios; Entra Verified ID (decentralised identity).
- **AZ-500:** Azure Key Vault, managed identities, and defender for cloud integration.
- **SC-100:** Security architecture and design patterns at an organisational level.

Create short gap-fill videos for any uncovered objectives to achieve full coverage before sitting the exam.
