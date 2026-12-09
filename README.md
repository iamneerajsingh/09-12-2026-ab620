# AB-620 ABSLI Lab Pack: Developer Documentation

Lab content for the **AB-620 customised delivery for the Aditya Birla Financial Shared Services (ABFSSL) AI COE** (delivery 114008, 9 and 10 December 2026). Learners build a production-style policy servicing solution for Aditya Birla Sun Life Insurance (ABSLI) in the **Copilot Studio new experience (Microsoft Copilot harness)** and take it through integration, governance, ALM, evaluation, FinOps and support handover.

> **Learners:** start with [STUDENT_LAB_GUIDE.md](STUDENT_LAB_GUIDE.md). This README is for maintainers and trainers who update or run the labs.

![Lab journey](images/lab-journey.png)

## Repository layout

```text
.
├── README.md                     Developer documentation (this file)
├── STUDENT_LAB_GUIDE.md          Learner guide: 8 labs, steps and expected results
├── images/
│   └── lab-journey.png           Lab journey diagram used by both documents
└── lab-files/                    Everything learners download
    ├── ABSLI Premium Payment FAQ (Training).docx
    ├── ABSLI Nominee Change Procedure (Training).docx
    ├── ABSLI Policy Revival Guide (Training).docx
    ├── Copy-Paste Pack.txt
    ├── PolicyData.json
    ├── Lab5_Evaluation_TestSet.csv
    ├── Lab5_Evaluation_TestSet_Alternate.csv
    ├── AB-620 Custom Lab Workbook - Aditya Birla AI COE.xlsx
    └── ABSLI Agent Support Runbook Template (Lab 8).docx
```

Links in `STUDENT_LAB_GUIDE.md` are relative and URL-encoded (spaces as `%20`). If you rename or move a file, update its links (see [Validating changes](#validating-changes)).

> [!CAUTION]
> Keep the **Trainer Guide** and the presentation deck **out of this repository** if it is public. They contain answer keys and delivery notes. Share them with trainers through OneDrive or Teams.

## Solution architecture

```mermaid
flowchart LR
    U[User] --> O[ABSLI Service Orchestrator]
    O -->|connected agent| S[Servicing Procedures Agent]
    S --> K[(Knowledge: 3 training .docx)]
    S -->|workflow tool| R[Request Revival Callback]
    R --> AP[Approvals: Start and wait]
    AP --> EM[Office 365 Outlook: Send an email V2]
    O -->|workflow tool| G[Get Policy Status]
    G --> PD[(Compose: PolicyData.json)]
    O -->|instruction rule| H[Escalation message 1800-000-0000]
```

| Component | Type | Lives on | Purpose |
|---|---|---|---|
| ABSLI Service Orchestrator | Agent (Microsoft Copilot harness) | Dev, then Test | Front door; routes by instructions and descriptions |
| Servicing Procedures Agent | Agent, published, **Allow other agents to connect** on | Dev, then Test | Answers procedures from 3 knowledge documents |
| Get Policy Status | Workflow tool (When an agent calls the flow → Compose → Filter array → Respond to the agent) | Orchestrator | Mock policy administration lookup |
| Request Revival Callback | Workflow tool (trigger → Respond to the agent → approval → email) | Servicing Procedures Agent | Human-in-the-loop callback |
| ABSLI Callback Approver | Environment variable (Text) | Solution | Per-environment approver |
| ABSLI Policy Servicing XX | Solution, publisher prefix `absli` | Dev (unmanaged), Test (managed) | ALM unit |

### Design decisions for the new experience

The new experience has **no Topics, no child agents, no manual authentication and no orchestration or ungrounded-answer toggles**. The labs are designed around that:

| Classic pattern | Replacement used in these labs |
|---|---|
| Escalate to Human topic | Exact escalation message in the orchestrator's instructions |
| Child agent | Connected agent (one level of delegation only) |
| Topic calling a flow | Workflow tool with **When an agent calls the flow** |
| Manual (Entra ID) authentication | **Authenticate with Microsoft** under Settings > Safety & access |
| Analytics tab | **Monitor** tab |
| Test set in classic analytics | **Evaluate** tab with a CSV |

Hard platform constraints the steps depend on:

- The solution must be set in **Settings > Agent details before the first save**; it is read-only afterwards.
- A connected agent must be **published**, in the **same environment**, with **Allow other agents to connect** on.
- A workflow tool must respond within **100 seconds**, with **Asynchronous response off**. That is why the approval sits **after** Respond to the agent.
- Changes to the connected agent reach the orchestrator only after the connected agent is **published again**.
- File knowledge needs **Dataverse search** on in the environment. Dataverse for Teams environments are not supported.

## Lab files and data contracts

### PolicyData.json

An array of 12 fictitious policies, pasted into the Compose action of Get Policy Status. All values are strings.

| Field | Example | Notes |
|---|---|---|
| `PolicyNumber` | `ABS1000232` | `ABS` + 7 digits; the Filter array key |
| `Product` | `ULIP` | |
| `Status` | `Grace period` | `In force`, `Grace period` or `Lapsed` |
| `PremiumDue` | `48000` | Plain digits; the agent formats it as Rs 48,000 |
| `DueDate` | `20 Dec 2026` | Display string |
| `PaymentMode` | `Annual` | Not returned by the tool |

Answer key used by the guide (do not change these records without updating the guide and the evaluation set):

| Policy | Status | Premium due | Due date |
|---|---|---|---|
| ABS1000231 | In force | Rs 12,500 | 15 Jan 2027 |
| ABS1000232 | Grace period | Rs 48,000 | 20 Dec 2026 |
| ABS1000233 | Lapsed | Rs 22,000 | 01 Oct 2026 |
| ABS1000236 | In force | Rs 60,000 | 28 Feb 2027 |
| ABS1000240 | Lapsed | Rs 36,000 | 30 Aug 2026 |
| ABS9999999 | Not in the data (Found = No) | | |

### Workflow expressions

The expressions assume the default action name **Filter array** (`Filter_array` in code). They are duplicated in three places that must stay identical: `STUDENT_LAB_GUIDE.md`, `lab-files/Copy-Paste Pack.txt` and the Trainer Guide.

```text
Filter array left value:  item()?['PolicyNumber']
Found:                    if(empty(body('Filter_array')),'No','Yes')
Status:                   coalesce(first(body('Filter_array'))?['Status'],'')
Product / PremiumDue / DueDate: same pattern as Status
```

### Evaluation sets

| File | Header | Rows | Use |
|---|---|---|---|
| `Lab5_Evaluation_TestSet.csv` | `conversationNumber,question,response` | 20 | Primary; Evaluate tab accepts at most 20 conversations |
| `Lab5_Evaluation_TestSet_Alternate.csv` | `Question,Expected response` | 20 | Fallback if the primary format is rejected |

Save as UTF-8 CSV. Quote any field that contains a comma.

### Workbook

`AB-620 Custom Lab Workbook - Aditya Birla AI COE.xlsx` sheets: README, Lab1 Design Canvas, Lab3 Environment Model, Lab3 Red Team Log, Lab5 Test Tracker, Lab6 Cost Estimator, Lab7 Readiness. Blue cells are inputs; black cells are formulas. Lab6 defaults (20,000 conversations a month) must produce **190,400 credits, 8 packs, USD 1,600 a month**; if you change the billing rates, update the expected result in Task 6.1.

## Prerequisites for running the labs

| Requirement | Detail |
|---|---|
| Tenant | Microsoft 365 tenant with Copilot Studio new experience enabled |
| Licences | Copilot Studio (trial or paid capacity) per learner; Power Automate use rights for the workflows |
| Environments | One Dev environment per learner (`ABSLI-Dev-XX`) with Dataverse; learners create `ABSLI-Test-XX` (Developer type) in Lab 0, or the trainer pre-creates it |
| Region | India |
| Dataverse search | On in every Dev and Test environment (needed for file knowledge) |
| Connectors | Approvals and Office 365 Outlook allowed, in the same data policy group |
| Roles | Environment Maker in Dev and Test; System Administrator for solution import |
| Pairs | Learners work in pairs for the approval in Lab 2 and red-teaming in Lab 3 |

## Validating changes

Run this checklist before every delivery or after any edit:

1. **Smoke test in a clean environment (about 25 minutes).** Run Labs 0 to 2 end to end with one learner account and confirm every "Expected result" in Task 1.4 and Task 2.2.
2. **Text parity.** Every code block in `STUDENT_LAB_GUIDE.md` must match `lab-files/Copy-Paste Pack.txt` character for character (straight quotes only).
3. **Data parity.** The answer key above matches `PolicyData.json`, the Task 2.2 table and the evaluation CSV.
4. **JSON and CSV.** `PolicyData.json` parses; each CSV has 21 lines including the header.
5. **Links.** Every relative link in both Markdown files resolves on GitHub (spaces encoded as `%20`).
6. **UI labels.** Copilot Studio labels change often. Recheck click paths against Microsoft Learn and update the guide where they differ.

Quick local checks:

```bash
python -c "import json;print(len(json.load(open('lab-files/PolicyData.json'))),'policies')"
wc -l lab-files/Lab5_Evaluation_TestSet*.csv
grep -o '](lab-files/[^)]*)' STUDENT_LAB_GUIDE.md | sort -u
```

## Editing conventions

- Write for learners: one action per step, **bold** for UI labels, *italics* for prompts, an **Expected result** block after every task.
- Put anything learners paste in a fenced `text` code block so GitHub shows a copy button.
- Use GitHub alerts (`> [!TIP]`, `> [!IMPORTANT]`) for troubleshooting and checkpoints.
- Keep `XX` as the initials placeholder in every name.
- All data stays fictitious; never commit real ABSLI customer data, policy numbers, phone numbers or credentials. The service desk number 1800-000-0000 is a training number.

## Topic coverage

| Customer topic | Labs |
|---|---|
| Multi-agent architecture | 1 |
| Enterprise integrations and APIs | 2 |
| Environment strategy | 0, 3, 4 |
| Governance, security and controls | 3 |
| ALM, deployment and DevOps | 4 |
| Testing, monitoring and evaluation | 5 |
| Licensing, FinOps and transition to Microsoft Foundry | 6 |
| Production operations and support | 7 |

## Known limitations

- The steps were written from current Microsoft Learn documentation for the new experience; button names and locations may differ slightly in a given tenant.
- The exact location of the web search toggle and of Application Insights settings in the new experience may vary.
- Monitor shows little data until an agent is published and used.

## Ownership

Maintainer: Neeraj Kumar, Sr Technical Trainer, Microsoft. Raise an issue for any step that does not match the product.

*Training use only. All policy data and knowledge documents are fictitious and are not official ABSLI policy.*
