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
- **Task**: The specific action executed (Email, Notification, SMS, Webhook, Create a file, Call a script, Chat message). Data actions run as a process step.

---

## 2. Event Types & Configurations

### 2.1 Data Change Events
Triggers when records in a specified table are modified:
Select any combination of **Adds**, **Updates**, and **Deletes** (exact option labels may vary by editor version):
- Adds: runs when a new row is created.
- Updates: runs when an existing row is edited.
- Deletes: runs when a row is removed.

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

---

## 3. Automation Task Types

### 3.1 Send an Email
- **To / CC / BCC**: Dynamic expressions using `USEREMAIL()`, `[CustomerEmail]`, or `SELECT()`.
- **Subject**: String or formula: `CONCATENATE("Order #", [OrderID], " Confirmation")`.
- **Email Body**: Pre-defined template or custom Google Doc / HTML template.
- **Attachment**: Attach generated PDF, CSV, or ICS calendar files.

### 3.2 Call a Webhook
- **URL**: Target REST endpoint URL.
- **HTTP Method**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- **HTTP Headers**: e.g. `Authorization: Bearer {token}`, `Content-Type: application/json`.
- **JSON Body Template**: Custom JSON payload embedding AppSheet fields.

### 3.3 Create a File (PDF / Excel / CSV / HTML)
- **Output Folder**: Google Drive / Cloud Storage folder path.
- **File Name Prefix**: Formula: `CONCATENATE("Invoice_", [InvoiceID], "_", TEXT(TODAY(), "YYYYMMDD"))`.
- **File Format**: `PDF`, `XLSX`, `CSV`, `HTML`, `JSON`, `XML`, `ICS_Calendar`.
- **Page Settings**: Portrait/Landscape, Page Size (Letter, A4), Margins.

### 3.4 Run a Data Action
- Executes actions such as updating values in another table, adding new rows to a related table, or setting a timestamp.

### 3.5 Call Google Apps Script
- Uses the Apps Script connector: the task calls a script function with arguments given as expressions.
- Passes typed arguments and receives return values to update the active record.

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
Iterates over rows of a related child list:
```markdown
| Item | Unit Price | Qty | Subtotal |
| :--- | :--- | :--- | :--- |
<<Start: [Related InvoiceDetails]>>
| <<[ItemDescription]>> | <<TEXT([UnitPrice])>> | <<[Quantity]>> | <<TEXT([Subtotal])>> |
<<End>>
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

1. **Audit History Log**:
   - Access via *Manage > Monitor > Audit History* (retention 7 days; 53 on Enterprise Plus).
   - Filtering options are unverified; use it to inspect step-by-step execution payloads, error codes, and variable values.
2. **Test Button**:
   - Use the **Test** button in the Bot editor to run simulated executions against selected sample rows.
3. **Bypass Rules**:
   - Verify that condition expressions return `TRUE` for tested rows.
