# Salesforce Certified Administrator — Automation Notes
### Exam Weight: 15% | ~9 questions out of 60

> **2026 Important Update:** Workflow Rules and Process Builder **officially ended support on December 31, 2025**. No new ones can be created. Existing ones still run but are unsupported. All new automation must be built in **Flow Builder**. The exam reflects this — automation now almost exclusively means Flow Builder.

---

## Objective 1: Identify the Appropriate Automation Solution Based on Capabilities of the Tool

### The Core Question the Exam Asks
*"Given a scenario, which automation tool should be used?"*

When you see this type of question, you need to identify:
- Does it require **user interaction**? → Screen Flow
- Does it trigger **automatically when a record changes**? → Record-Triggered Flow
- Does it run **in the background** on a schedule? → Scheduled Flow
- Does it need to be **called by another flow or process**? → Autolaunched Flow (No Trigger)
- Does it require **human approval at one or more steps**? → Approval Process

---

### Flow Types — Know When to Use Each

| Flow Type | Triggered By | Key Characteristic | Exam Signal Words |
|---|---|---|---|
| **Screen Flow** | User interaction | Has screens, requires user input | *"guided process", "user fills out", "wizard", "step-by-step"* |
| **Record-Triggered Flow** | Record created/updated/deleted | Runs automatically, no user action | *"when a record is saved", "automatically when", "upon creation"* |
| **Scheduled Flow** | Date/time | Runs on a schedule, batch processing | *"nightly", "every Monday", "on a specific date", "batch"* |
| **Autolaunched Flow (No Trigger)** | Called by another flow, process, or API | Reusable logic, no UI | *"reusable", "called by other flows", "operation", "background logic"* |
| **Screen Flow in Experience Cloud** | User on a community/site | Runs in context of site user | *"Experience Cloud", "community site", "portal users"* |

> 🎯 **Exam Tip:** When the question mentions *"reusable across multiple flows"* or *"other flows may also need this logic"* → always think **Autolaunched Flow called via Subflow element.**

---

### Approval Process — Know When It Applies
Use an **Approval Process** when:
- A record needs **human review and sign-off** before proceeding
- There are **multiple approval steps** or **multiple approvers**
- Different actions need to happen on **approval vs. rejection vs. recall**

Key components you must know:
- **Entry Criteria** — conditions a record must meet to enter the process
- **Approval Steps** — who approves, in what order
- **Actions** — what happens on Submit / Approve / Reject / Recall (field updates, email alerts, outbound messages, tasks)
- **Initial Submitters** — who can submit a record for approval

> 🎯 **Exam Tip:** If the scenario mentions *"manager must approve"*, *"multi-step sign-off"*, or *"rejected records should be returned"* → **Approval Process**, not Flow.

---

## Objective 2: Describe the Capabilities and Use Cases for Flow

### Flow Builder Elements — The Big Four

#### 1. Get Records
- Retrieves one or more records from Salesforce
- **How to Store Record Data** options:
  - **Automatically store all fields** → stores in a record variable, fastest, no manual mapping — use when you need many fields (e.g., cloning a record)
  - **Choose fields and assign variables manually** → more control, but slower to configure
- **How Many Records** options: *Only the First Record* vs. *All Records*

> 🎯 **Exam Tip:** *"Quickest way"* or *"clone a record"* → **Automatically store all fields**

#### 2. Create Records
- Creates one or more new records in Salesforce
- **Automatically outputs the ID** of the newly created record — no extra variable needed
- That output ID can be referenced in any subsequent element

> 🎯 **Exam Tip:** For **parent-child record creation** in a single flow (e.g., Order + Order Products), use the **automatically generated ID output** from the first Create Records element to relate child records to the parent.

#### 3. Update Records
- Updates existing records that meet specified conditions
- Can update the **record that triggered the flow** or **related records**

#### 4. Delete Records
- Deletes records meeting specified conditions
- Use cautiously — irreversible without a rollback

---

### Flow Resources — Know the Difference

| Resource | Holds Single Value | Holds Multiple Values | Use Case |
|---|---|---|---|
| **Variable** | ✅ | ❌ (unless Collection checkbox enabled) | Store a single text, number, boolean, record, etc. |
| **Collection Variable** | ❌ | ✅ | Store a list of records or values — used with loops |
| **Constant** | ✅ | ❌ | Fixed value that never changes during the flow |
| **Formula** | ✅ | ❌ | Calculated value using flow resources |
| **Text Template** | ✅ | ❌ | Dynamic text/email body content |

> 🎯 **Exam Tip:** A **Variable** by default holds **one value**. Checking the **"Allow Multiple Values (Collection)"** checkbox makes it a **Collection Variable**. Collections are required when working with **loops** or **multi-record elements**.

---

### Flow Logic Elements

#### Decision Element
- Creates **branching paths** based on conditions (like an if/else)
- Each path = an **Outcome** with its own conditions
- One path is always the **Default Outcome** (when no conditions are met)

#### Loop Element
- Iterates through every item in a **Collection Variable**
- Two exit paths: **For Each Item** (processes each) and **After Last Item** (continues flow)
- Use with **Get Records** (set to *All Records*) to process multiple records

#### Assignment Element
- Sets or changes the value of a variable or collection
- Operators: **Equals, Add, Subtract, Add Item** (for collections), **Remove Item**, etc.

#### Subflow Element
- Calls another flow from within the current flow
- The called flow must be an **Autolaunched Flow** or **Screen Flow**
- Used for **reusable logic** — build once, call from anywhere

> 🎯 **Exam Tip:** *"Reusable step across multiple flows"* → **Subflow element** calling an **Autolaunched Flow (No Trigger)**

---

### Flow Run Context — Critical for Sharing/Security Questions

| Run Mode | Respects Sharing Rules? | When to Use |
|---|---|---|
| **User Context** | ✅ Yes — sees only what the running user can see | Default; most flows |
| **System Context — With Sharing** | ✅ Yes — runs as system but still enforces sharing | When you want system-level logic but still respect OWD |
| **System Context — Without Sharing** | ❌ No — bypasses all sharing rules, sees all records | When flow needs access to records **across all users** regardless of OWD/role |

> 🎯 **Exam Tip:** If a flow **cannot retrieve all records** due to OWD (e.g., Private) or role hierarchy → set flow to **System Context — Without Sharing**. This is the answer, not "Grant Access Using Hierarchies."

---

### Debugging Flows

- **Debug mode** is accessed directly in **Flow Builder**
- When debugging, you can set a **Run As** user to simulate different user contexts
- **Roll Back Records** option:
  - Flow **executes fully** including all record changes
  - All changes are **automatically rolled back** after the debug run
  - Org stays clean — no test data left behind
  - Use this when you want to test logic **without committing records**

> 🎯 **Exam Tip:** *"Delete test records created during debug"* or *"test without cluttering the org"* → enable **Roll Back Records** in Debug options. Do NOT add a Delete Records element to the flow.

---

### Record-Triggered Flow — Trigger Options

| Trigger | When It Fires |
|---|---|
| **A record is created** | Only on insert |
| **A record is created or updated** | On insert and every save |
| **A record is updated** | Only on subsequent saves (not initial creation) |
| **A record is deleted** | When a record is deleted |

**Run the flow:** options include:
- **Fast field update** (Before Save) — updates the triggering record only, most efficient
- **Actions and related records** (After Save) — can update other records, call actions

> 🎯 **Exam Tip:** *"Most efficient way to update a field on the same record"* → **Before-Save (Fast Field Update)** Record-Triggered Flow. No need for a separate Update Records element.

---

## Objective 3: Describe the Capabilities and Use Cases for the Approval Process

### When to Use an Approval Process
- A record must be **reviewed and approved by one or more people** before an action takes place
- Common use cases: expense approvals, discount approvals, contract sign-offs, job requisitions

### Key Components

**Initial Submission Actions**
- What happens when a user **submits** the record for approval
- Examples: lock the record, send an email alert, update a field to "Pending Approval"

**Approval Steps**
- Each step defines **who approves** (specific user, user's manager, queue, or related user field)
- Can require **unanimous approval** (all approvers must approve) or **first response** (any one approver is enough)
- Steps execute in **sequence**

**Approval Actions** (when approved)
- Field updates, email alerts, tasks, outbound messages

**Rejection Actions** (when rejected)
- Same types as above — commonly used to **unlock the record** and notify the submitter

**Recall Actions** (when recalled/withdrawn)
- What happens if the submitter recalls the approval request before it's approved

**Final Approval / Final Rejection Actions**
- Actions that fire when the **entire process** is fully approved or fully rejected (after all steps)

---

### Approval Process — Record Locking
- By default, records are **locked** when submitted for approval (cannot be edited)
- Admins and users with the *"Modify All"* permission can still edit locked records
- Records are **unlocked** after the process completes (approved, rejected, or recalled)

---

### Delegated Approver
- Approvers can designate a **delegated approver** who can approve on their behalf
- Useful for vacations or absences

---

### Approval History Related List
- Shows the full history of an approval process on a record
- Displays each step, who acted, what the decision was, and any comments

---

## Quick Reference — Exam Signal Words Cheat Sheet

| If the question says... | Think... |
|---|---|
| *"quickest way to store record fields"* | Automatically store all fields (Get Records) |
| *"reference ID of a newly created record"* | Automatically generated ID output (Create Records) |
| *"reusable across multiple flows"* | Autolaunched Flow + Subflow element |
| *"user fills out information step by step"* | Screen Flow |
| *"runs automatically when opportunity is Closed Won"* | Record-Triggered Flow |
| *"runs every night / on a schedule"* | Scheduled Flow |
| *"flow can't retrieve all records / OWD is Private"* | System Context — Without Sharing |
| *"test without creating real records / clean up debug data"* | Roll Back Records in Debug |
| *"manager must approve before proceeding"* | Approval Process |
| *"update a field on the triggering record efficiently"* | Before-Save Record-Triggered Flow |
| *"multiple steps, approve or reject"* | Approval Process |
| *"loop through related records"* | Loop element + Collection Variable |

---

*Notes based on the 2026 Salesforce Certified Administrator Exam Blueprint (effective December 15, 2025). Automation = 15% of exam (~9 questions).*
