# Appeals & Grievances (A&G) Intake & Routing Workflow (`v1.1`)

> **Tool Reference:** [ag_workflow.html](ag_workflow.html)  
> **Author:** Bhavesh Mali  
> **Purpose:** End-to-end decision tree for classifying A&G cases, verifying claims/authorizations/WOL/POS criteria, and determining **OnBase Case Setup** vs. **Queue Routing** (with standardized Route Note generation).

---

## Complete Workflow Diagram (Tree Format)

```text
Appeals & Grievances Intake Evaluation (Start)
│
└── Step 1: Select Service Classification
    │
    ├── [1] PRE-SERVICE CASE (Requested prior to service delivery)
    │   │
    │   └── Step 2: Determine Request Urgency
    │       ├── Standard Processing (Standard statutory timeline)
    │       └── Expedited Priority (72-hr turnaround; expedite in OnBase immediately)
    │           │
    │           ▼
    │       Step 3: Select Line of Business (LOB)
    │       ├── Commercial LOB
    │       │   └── Step 4: Commercial Pre-Service Category
    │       │       ├── Commercial Dental Case (PDL Review Required)
    │       │       │   └── Network Status (INN / OON)
    │       │       │       └── PDL (Provider Determination Letter) Review
    │       │       │           ├── BOTH Admin & Clinical Denial
    │       │       │           │   └── [SETUP] Dual Setup:
    │       │       │           │       • Case 1: Pre-service Appeal ("Appeal of Ur-pre service")
    │       │       │           │       • Case 2: Pre-service Grievance Non-UR ("Pre service Grivace non Ur")
    │       │       │           │       * Rule: If Expedited, set up BOTH as Expedited Appeal
    │       │       │           ├── ONLY Clinical Denial
    │       │       │           │   └── [SETUP] OnBase: "Appeal of Ur-pre service"
    │       │       │           └── ONLY Administrative Denial
    │       │       │               └── [SETUP] OnBase: "Pre service Grivace non Ur"
    │       │       │
    │       │       └── Medical / General Pre-Service ──► [Go to Common Pre-Service Pipeline *]
    │       │
    │       ├── Medicaid / SHP / CHP ───────────────────► [Go to Common Pre-Service Pipeline *]
    │       └── Medicare / Complete Care ───────────────► [Go to Common Pre-Service Pipeline *]
    │
    │       [* Common Pre-Service Pipeline]
    │       └── Existing Case Verification (Search OnBase by Member ID / Auth # / Source ID)
    │           ├── Existing Case Found (Append docs; do not duplicate)
    │           └── No Existing Case (New case setup)
    │               │
    │               ▼
    │           Authorization Channel (IP/OP auth setup begins in OnBase)
    │           ├── Delegated Vendor Authorization (Do NOT use TruCare; search by Member ID)
    │           │   ├── CCNA ───────────────────► Authorization Decision Status
    │           │   ├── OTAR ───────────────────► Authorization Decision Status
    │           │   ├── HF-1234 (Eyemade) ──────► Authorization Decision Status
    │           │   ├── Integra INT-31 ─────────► Authorization Decision Status
    │           │   └── Dental-2026 ────────────► Network Status (INN/OON) ──► PDL Review (same as Dental above)
    │           │
    │           └── Internal Authorization (TruCare / OnBase) ──► Authorization Decision Status
    │               │
    │               ▼
    │           Authorization Decision Status (Verify in Vendor Portal or TruCare / IDN)
    │           ├── Authorization Denied ───────► [SETUP] OnBase Pre-Service Appeal Setup
    │           └── Authorization Approved ─────► [SME] SME Consultation Queue (Appeal not typically warranted)
    │
    │
    └── [2] POST-SERVICE CASE (Service already delivered; Claims & Retro)
        │
        └── Step 2: Select Program Category
            │
            ├── [A] NON-MEDICARE LOB (Medicaid / SHP / CHP / Commercial)
            │   └── Step 3: Identify Member Plan (Medicaid | SHP | CHP | Commercial)
            │       └── Step 4: Claim Status ──► Step 5: Authorization Status
            │           │
            │           ├── Claim Denied
            │           │   ├── + Auth Denied
            │           │   │   ├── If Commercial ──► Step 6: Case Classification (OnBase HF Customer Case Type)
            │           │   │   │   ├── Not medically necessary / No pre-auth / OON provider (Claim)
            │           │   │   │   │   └── [SETUP] OnBase: "Appeal of UR - post service"
            │           │   │   │   ├── 1. Service not covered / 2. Benefit exhaust (Claim)
            │           │   │   │   │   └── [SETUP] OnBase: "Post service grievance non"
            │           │   │   │   └── General grievance (Grievance only)
            │           │   │   │       └── [SETUP] OnBase: "Other Grievance"
            │           │   │   │
            │           │   │   └── If Medicaid / SHP / CHP
            │           │   │       └── [SETUP] OnBase Case Setup (Post Acute)
            │           │   │           (Incident Date = Claim DOS; Denial Date & Reason = As per auth)
            │           │   │
            │           │   ├── + Auth Approved ────► [ROUTE] Claim Department
            │           │   │                         ("claim is denied and auth is approved")
            │           │   └── + No Auth on File ──► [ROUTE] Non Medicare retro review
            │           │                             ("claim is denied no auth on file")
            │           │
            │           ├── Claim Fully Paid
            │           │   ├── + Auth Denied ──────► [SETUP] OnBase Case Setup (Post Acute — NOT Pre-Service)
            │           │   │                         (Incident Date = Claim DOS; Denial Date & Reason = As per auth)
            │           │   ├── + Auth Approved ────► [ROUTE] Claim Department
            │           │   │                         ("claim is paid and auth is approved")
            │           │   └── + No Auth on File ──► [ROUTE] Claim Department
            │           │                             ("claim is fully paid no auth on file")
            │           │
            │           ├── Claim Partially Paid
            │           │   ├── + Auth Denied ──────► [SETUP] OnBase Case Setup (Post Acute — NOT Pre-Service)
            │           │   │                         (Incident Date = Claim DOS; Denial Date & Reason = As per auth)
            │           │   ├── + Auth Approved ────► [ROUTE] Claim Department
            │           │   │                         ("claim is partially paid and auth is approved")
            │           │   └── + No Auth on File ──► [ROUTE] Claim Department
            │           │                             ("claim is partially paid no auth on file")
            │           │
            │           └── No Claim on File
            │               ├── + Auth Denied ──────► [SETUP] OnBase Case Setup (Post Acute — NOT Pre-Service)
            │               │                         (Incident Date = Claim DOS; Denial Date & Reason = As per auth)
            │               ├── + Auth Approved ────► [ROUTE] Claim Department
            │               │                         ("no claim on file and auth is approved")
            │               └── + No Auth on File ──► [ROUTE] Non Medicare retro review
            │                                         ("no claim on file and no auth on file")
            │
            │
            └── [B] MEDICARE / COMPLETE CARE LOB
                └── Step 3: Identify Member Plan (Medicare Advantage | Complete Care)
                    └── Step 4: Claim Status ──► Step 5: Authorization Status
                        │
                        ├── Claim Fully Paid
                        │   ├── + No Auth on File ──► [ROUTE] Claim Department
                        │   │                         ("claim is fully paid no auth on file")
                        │   ├── + Auth Denied ──────► [SETUP] Setup — Pre-Service Appeal (Same CPT code)
                        │   └── + Auth Approved ────► [ROUTE] Claim Department
                        │                             ("claim is paid and auth is approved")
                        │
                        ├── No Claim on File
                        │   ├── + Auth Denied ──────► [SETUP] Setup — Pre-Service Appeal
                        │   ├── + Auth Approved ────► [ROUTE] Claim Department
                        │   │                         ("no claim on file and auth is approved")
                        │   └── + No Auth on File ──► [ROUTE] Claim Department
                        │                             ("no claim on file and no auth on file")
                        │
                        └── Claim Denied
                            ├── + Auth Denied ──────► [SETUP] Setup — Post-Service Case
                            ├── + Auth Approved ────► [ROUTE] Claim Department
                            │                         ("claim is denied and auth is approved")
                            └── + No Auth on File ──► Step 6: Written Order of Limitation (WOL) Verification
                                │
                                ├── [WOL ATTACHED]
                                │   └── Check 1: Special Provider? (NY Presbyterian, Montefiore New Rochelle, Care DX)
                                │       ├── YES ──► [ROUTE] Claim Department
                                │       └── NO  ──► Check 2: $0 Billed AND Missing Hold Code (JN, 02, FZ, A5, 6W, A2, 64, TX, V*)?
                                │                   ├── YES ──► [ROUTE] Claim Department
                                │                   └── NO  ──► Check 3: Approved/Partially Paid AND Missing Hold Code?
                                │                               ├── YES ──► [ROUTE] Claim Department
                                │                               └── NO  ──► Check 4: Claim Denied AND Provider OON?
                                │                                           ├── YES ──► [SETUP] Setup — Post-Service Case
                                │                                           └── NO  ──► Check 5: Anesthesia CPT Code Present?
                                │                                                       ├── YES ──► [SETUP] Setup — Anesthesia Case
                                │                                                       └── NO  ──► [Go to POS Evaluations **]
                                │
                                └── [NO WOL ATTACHED]
                                    └── Check 1: Network Status?
                                        ├── In-Network (INN) ──► Check 2: Denied Auth on File for INN Claim?
                                        │                        ├── YES ──► [SETUP] Setup — Pre-Service Appeal
                                        │                        └── NO  ──► [ROUTE] INN Medicare retro review
                                        └── Out-of-Network (OON) ──► Check 3: Anesthesia CPT Code (No WOL)?
                                                                     ├── YES ──► [ROUTE] Claim Department
                                                                     └── NO  ──► [Go to POS Evaluations **]

[** Place of Service (POS) Evaluations — Sequential Checks 1 to 7]
│
├── Condition 1: POS is Emergency (23), Ambulance (41), or ESRD (65)?
│   ├── YES ──► [ROUTE] Emergency / ESRD Queue
│   └── NO  ──► Condition 2: Special Provider? (NY Presbyterian, Montefiore New Rochelle, Care DX)
│               ├── YES ──► [ROUTE] Claim Department
│               └── NO  ──► Condition 3: Modifier 26 billed AND Technical Component (TC) already paid?
│                           ├── YES ──► [ROUTE] Claim Department
│                           └── NO  ──► Condition 4 (All LOB): Servicing Provider NPI & Tax ID is INN?
│                                       ├── YES ──► [ROUTE] Incorrectly Route to claim
│                                       └── NO  ──► Condition 5 (PDC): Referring Provider NPI is INN?
│                                                   (Excluded for POS 13, 21, 31, 32, 33, 34)
│                                                   ├── YES ──► [ROUTE] Incorrectly Route to claim
│                                                   └── NO  ──► Condition 6: Global Auth (POS 13, 21, 31, 32, 33, 34)?
│                                                               ├── All billed CPTs are E&M ──────────► [ROUTE] Claim Department
│                                                               ├── Non-E&M + Approved Auth on file ──► [ROUTE] Claim Department
│                                                               └── Not Applicable / No Approved Auth
│                                                                   └── Condition 7: Same-Day Facility/Emergency Claim?
│                                                                       • POS 22: Facility, same DOS, INN, paid/partial, provider match
│                                                                       • POS 21: Emergency, same DOS, INN/OON, paid/partial (no match req.)
│                                                                       ├── YES ──► [ROUTE] Claim Department
│                                                                       └── NO  ──► [SETUP] OnBase Case Setup (Default)
```

---

## Standardized Route Note Template

Whenever a case terminates in a **`[ROUTE]`** disposition, the tool generates the following standardized note:

```text
Subject: Route to [Target Queue] - [Member ID]
source id =[Source ID]
Member ID: [Member ID]
Claim with DOS: claim= [Claim Number]
Dos=[MM/DD/YYYY]
Auth: [Auth Number / No Auth / Auth Approved]
Reason for Routing: LOB [LOB] Provider is appealing for claim [Claim Number], [Routing Rationale] Hence Route to [Target Queue]
```

### Reference Configuration (`APP_CONFIG`)

| Parameter | Values |
| :--- | :--- |
| **Delegated Vendors** | `CCNA`, `OTAR`, `Dental-2026`, `HF-1234 (Eyemade)`, `Integra INT-31` |
| **Special Providers** | `NY Presbyterian`, `Montefiore New Rochelle`, `Care DX` |
| **A&G Hold Codes** | `JN`, `02`, `FZ`, `A5`, `6W`, `A2`, `64`, `TX`, `V*` |
