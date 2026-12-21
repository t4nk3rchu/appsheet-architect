# AppSheet Automation & Bot Patterns

Comprehensive reference for building event-driven workflows, data change bots, scheduled jobs, document generation, and external integrations in Google AppSheet.

---

## 1. Automation Architecture Overview

AppSheet automations follow an event-driven pattern:
```
[ Event Trigger ] ──> ( Filter Condition ) ──> [ Process ] ──> [ Step / Task 1 ]
                                                            ──> [ Step / Task 2 ]
```

- **Bot**: The top-level automation container linking an Event to a Process.
- **Event**: Defines *when* the automation runs (App data change, Scheduled, AppSheet database, Google Chat, Google Forms, or Gmail). "Webhook" is a task, not an event type.
- **Process**: Defines the sequence of steps and conditional logic.
- **Step types (inside a Process)**: `Run a task`, `Run a data action`, `Branch on a condition` (if/else), `Wait` (for a condition or period of time; up to 5-min resume delay, max 30 days), `Call a process` (required to switch tables or reuse a process), and `Return values`.
- **Task**: The specific action executed (`AI task` [Enterprise Plus], `Send an email`, `Send a notification`, `Send an SMS message`, `Call a webhook`, `Create and save a file`, `Call a script`, `Send a chat message`). Data actions run as a process step, not a task type.

---

## 2. Event Types & Configurations

### 2.1 Data Change Events
Triggers when records in a specified table are modified:
Select any combination of **Adds**, **Updates**, and **Deletes** (exact option labels may vary by editor version):
- Adds: runs when a new row is created.
- Updates: runs when an existing row is edited.
- Deletes: runs when a row is removed.
- **`Bypass Security Filters?`**: Enable on the event so the bot evaluates and acts on rows even if the triggering user's security filter would exclude them.
- **External data changes**: Direct edits in Google Sheets or Salesforce only trigger bots if the external **AppSheet Events add-on** is configured (changes via the app or AppSheet API fire App events natively).

#### Change Detection Expression Patterns
To prevent bots from firing repeatedly on unrelated edits, use change comparison expressions:
```appsheet
-- Fires ONLY when Status changes to 'Approved'
AND(
  [_THISROW_BEFORE].[Status] <> [_THISROW_AFTER].[Status],
  [_THISROW_AFTER].[Status] = "Approved"
)
```

```appsheet
-- Fires when assigned user changes
[_THISROW_BEFORE].[AssignedTo] <> [_THISROW_AFTER].[AssignedTo]
```

- **Avoid empty-Condition config-sync Bots on the main transaction table [design]:** Do not attach a workflow/config-sync Bot to the main transaction table (e.g., `Requests`) with a blank `Condition` — a multi-step Grouped Action emits multiple `Edit row` writes per click and fires the Bot 3–4× unnecessarily. Attach config-sync Bots to the workflow configuration table (e.g., `WorkflowSteps`), or guard with a strict `[_THISROW_BEFORE]`/`[_THISROW_AFTER]` condition.
- **Bots calling Grouped Actions with `[_INPUT]` steps:** Earlier headless steps commit normally, while the prompt step fails in Automation Monitor. Guard the prompt step with `CONTEXT("Host") <> "Server"` or call the headless child directly — see `action-patterns.md` §4.

### 2.2 Scheduled Events
Triggers periodically based on a time schedule:
- **Schedule Cadence**: Daily, Weekly, Monthly (custom cron also reported; hourly cadence unverified).
- **Timezone**: Explicit timezone setting (e.g. `America/Los_Angeles`).
- **`For Each Row In Table` Toggle**:
  - **OFF**: Runs once per scheduled time without table data (`Run a data action` steps are disallowed; useful for summary reports or tableless webhooks).
  - **ON**: Reveals `Table` and `Filter Condition`, iterating across every matching row. *(Note: tasks with return values like Apps Script only update the last row; chain a second data-change bot for multi-row return values.)*

#### Scheduled Filter Expression Pattern
```appsheet
-- For Each Row where payment is overdue:
AND(
  [Status] = "Unpaid",
  [DueDate] < TODAY(),
  [LastReminderSent] < (TODAY() - 3)
)
```

### 2.3 Bot-to-Bot Chaining & Plan/Deployment Rules
- **`Trigger other bots`** *(Bot Options, OFF by default)*: Enable so data-change steps in this bot can trigger other bots listening on those tables.
  - **Loop guard**: A bot cannot re-trigger itself from its own data changes, and mutual bot chains cap at **5 triggers** max.
  - **`Wait for execution to complete`** *(available when `Trigger other bots` is ON)*: Instructs client sync to wait until this bot and all triggered downstream bots finish.
- **Prototype / Free plan behavior**:
  - Scheduled bots **do not run automatically** until the app is **deployed** and on a **paid plan** (you can still trigger them manually with **Run** / **Test**).
  - On free/prototype plans, bot emails are sent **only to the app owner**.

---

## 3. Automation Task Types & Process Steps

### 3.1 Send an Email
- **Email Type**: **Custom template** (text, HTML, or Google Doc) or **Embedded app view** (dynamic interactive view inside Gmail).
- **To / CC / BCC**: Dynamic expressions using `USEREMAIL()`, `[CustomerEmail]`, or `SELECT()`.
- **Subject**: String or formula: `CONCATENATE("Order #", [OrderID], " Confirmation")`.
- **Attachment**: Generate `PDF`, `XLSX`, `CSV`, `HTML`, `JSON`, `XML`, or `ICS_Calendar`, or attach existing `File`/`Image` columns via **Other Attachments**.

### 3.2 Call a Webhook
- **URL**: Target REST endpoint URL (redirects are not supported).
- **HTTP Method**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- **HTTP Headers**: e.g. `Authorization: Bearer {token}`, `Content-Type: application/json`.
- **JSON Body Template**: Custom JSON payload embedding AppSheet fields.
- **Return Values**: Supported when `Run asynchronously?` is **OFF**; reference downstream via `[StepName].[Output]` or `[StepName].[Key]`.

### 3.3 Create a File
- **Output Folder**: Google Drive / Cloud Storage folder path (`Files` by default).
- **File Name Prefix**: Formula: `CONCATENATE("Invoice_", [InvoiceID], "_", TEXT(TODAY(), "YYYYMMDD"))` (forward slashes `/` are not supported in filenames).
- **`Disable Timestamp?`**: By default AppSheet appends `yyyyMMdd_HHmmss_fff` for uniqueness; turn **ON** if a later step needs a deterministic file path.
- **File Format**: `PDF`, `XLSX`, `CSV`, `HTML`, `JSON`, `XML`, `ICS_Calendar`.
- **Page Settings** *(PDF only)*: Orientation (`Portrait` / `Landscape`) and Page Size (standard sizes or `Custom` width/height in mm; default `A4`). Margins are configured inside the Google Doc/HTML template, not in the task.

### 3.4 Call Google Apps Script
- Uses the Apps Script connector: calls a script function with typed arguments from expressions.
- **Return Values**: Toggle **Return Value** ON, map the return type, and set `Run asynchronously?` **OFF**. Reference the result in later steps using `[StepName].[Output]` (scalar/list) or `[StepName].[Key]` (JSON object); `StepName` must be unique.

### 3.5 Process Steps (not Task types)
- **`Run a data action`**: Add new rows, Delete row, Set row values, Run actions on rows, or Grouped actions.
- **`Branch on a condition`**: If/else branching based on a Yes/No expression.
- **`Wait`**: Pause until a condition is `TRUE` (with optional timeout) or for a period of time (max 30 days; resume timing may delay up to 5 minutes).
- **`Call a process`**: Invoke a reusable process (required when switching to a different table than the event's table).
- **`Return values`**: Pass values back from a reusable process.

---

## 4. Document Templates & Tag Syntax

When generating PDFs, emails, or text documents, AppSheet uses template tags enclosed in `<< >>`.

### 4.1 Scalar Field Replacements
```markdown
Invoice ID: <<[InvoiceID]>>
Customer Name: <<[CustomerID].[Name]>>
Total Amount: <<TEXT([Total])>>
Date: <<TEXT([CreatedDate], "MM/DD/YYYY")>>
```

### 4.2 Relational Child Table Loops (`<<Start>> ... <<End>>`)
AppSheet templates are Google Docs, HTML, or Word files (not Markdown). Inside a template table, **`<<Start: ...>>` must sit inside the first cell** of the data row and **`<<End>>` inside the last cell** of that same row (no stray line breaks around the tags, or the parser throws *"Incomplete Start expression"*):
```text
| Item                                                  | Unit Price            | Qty            | Subtotal                  |
| <<Start: [Related InvoiceDetails]>><<[ItemDescription]>> | <<TEXT([UnitPrice])>> | <<[Quantity]>> | <<TEXT([Subtotal])>><<End>> |
```

### 4.3 Conditional Blocks (`<<If>> ... <<EndIf>>`)
```markdown
<<If: [Discount] > 0>>
Special Promotional Discount Applied: <<TEXT([Discount])>>
<<EndIf>>
```

### 4.4 Image and Signature Embedding
```markdown
Inspector Signature:
<<[SignatureColumn]>>

Site Photo:
<<[PhotoColumn]>>
```

---

## 5. Troubleshooting & Debugging Bots

1. **Automation Monitor** *(recommended first stop for bot runs)*:
   - Access via *Automation > Bots > Monitor* (or *Manage > Monitor > Automation Monitor*).
   - Shows **Metrics** (success/error rates), **Runs** (step-by-step execution details and pending `Wait` steps; 55-day retention), and **Document Parses**.
2. **Audit History Log**:
   - Access via *Manage > Monitor > Audit History* (retention 7 days; 53 on Enterprise Plus).
   - **Delay note**: Audit records are batched and can take **up to 5 minutes** to appear; refresh periodically. Use it to inspect payloads, error codes, and policy violations.
3. **Test / Run Button**:
   - **Test** (or **Run** for scheduled bots) actually executes tasks against sample rows (not a dry-run simulation). On free plans, emails go only to the app owner; browser pop-up blockers can prevent the Test window from opening.
4. **`Bypass Security Filters?` & Event Conditions**:
   - Verify the event condition returns `TRUE` for the tested row, and enable **`Bypass Security Filters?`** on the event if the bot must read/act on rows hidden from the triggering user.
