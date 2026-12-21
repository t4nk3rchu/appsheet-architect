# AppSheet Actions: Runtime Behavior & Application Patterns

How each action type actually behaves at runtime, the rules that break apps when ignored, and proven patterns for wiring actions into an app (approval flows, capturing input into another table, reusable child actions). The settings catalog (Position, icons, system actions, view events) lives in `build-reference.md` §3; this file is about behavior and design.

**Source tags**
- **[official]**: AppSheet Help (page ids as in `build-reference.md` §3: 10107706 essentials, 13779963 inputs, 10107372 bulk, 10108214 view events).
- **[field-verified]**: confirmed by a practitioner on live apps (2026-12). Not stated in official docs; re-test if AppSheet changes behavior.
- **[community]**: widely reported, not verified here.
- **[design]**: recommendation from this skill, not a platform rule.

---

## 1. What each action type does at runtime

| Type | Touches | Inputs (`[_INPUT]`) | Inside a Grouped action, on cancel or error | Notes |
|---|---|---|---|---|
| Data: set the values of some columns in this row | Current row only | ✅ The only type that can prompt [official] | Chain **stops**; later steps do not run [field-verified] | Cannot write key, App formula, ChangeCounter/Location/Timestamp columns [official]. Cannot write columns whose static `Editable?` toggle is unchecked [field-verified] (use `Editable_If = FALSE` to lock UI while allowing actions/bots [official: 10107954]) |
| Data: add a new row to another table using values from this row | Inserts one row in the target table | ❌ No prompt | Chain stops [field-verified] | Target table must allow Adds. Columns not assigned get Initial values. Fires the target table's Adds bots on sync (each grouped step queues its own change) [official: 11432969]. On desktop/new mobile, specifying an existing Row ID updates that row [official: 10107706] |
| Data: delete this row | Current row | ❌ | Chain stops (stops **even on success** because row context is destroyed — put last [community]) | Table must allow Deletes |
| Data: execute an action on a set of rows | Runs a referenced action on each row in Referenced Rows (list of keys) | Referenced action may have Inputs; values bound by expression, or prompted [official: "Referenced Action: binding expression"; prompt behavior field-verified] | **Never stops the chain**: the group always runs from first to last step, even if the referenced action is cancelled or fails [field-verified] | Empty key list means a no-op. Each listed row runs the referenced action, so a list with N rows runs it N times |
| Grouped: execute a sequence of actions | Runs child actions top to bottom | Children may have Inputs | See per-type column | Only one navigation/external action runs, and it ends the group [official]. Validation rules apply at each step [official] |
| App: go to another view (`LINKTOVIEW`, `LINKTOFORM`, `LINKTOROW`) | Navigation, client only | ❌ | Ends the group [official] | Always put it **last** in a group |
| External: website, file, email, call, text | Device only | ❌ | Ends the group | "Start an email" opens the mail app, it does not send |

### Core runtime rules

1. **Assignments in one set-values action run top to bottom in listed order; later lines see earlier lines' writes** [field-verified, 2026-12]. Put counter/increment lines (e.g. `count = [count] + 1`) **last**, so earlier lines read the pre-increment value and compute `[count] + 1` where needed (pattern correct under either evaluation model).
2. **App formula columns recompute every time the row is saved**, including saves made by an action [official]. Any column derivable from data already on the row needs no action; give it an App formula (see §2).
3. **Static `Editable?` unchecked blocks actions and bots, not only users** [field-verified]. To block users in Forms and Quick Edit while still allowing actions and bots, keep `Editable?` checked and set **`Editable_If = FALSE`** (flask icon) [official: 10107954] (fallback if a Bot/API ever hits a strict check: `CONTEXT("Host") = "Server"` [community]). Use `Show_If: CONTEXT("ViewType") <> "Form"` only if you also want the field hidden from forms (alone, it leaves Quick Edit editable):
   ```
   Editable_If: FALSE
   Show_If: CONTEXT("ViewType") <> "Form"
   ```
   A column with an App formula is already read-only in forms, so it needs nothing extra.
4. **Table permissions apply to actions** [design: verify per app]. If a table is `ADDS_ONLY`, edit and delete actions on it fail. Design patterns around the permission you want (§3B).
5. **`[_INPUT].[name]` must be assigned bare.** Wrapping it, as in `[Amount] + [_INPUT].[Amount]` or `IF(..., [_INPUT].[x])`, suppresses the prompt [official]. Each input needs a matching entry under Advanced > Inputs. Leaving an input's `Initial value` empty does **not** make the runtime user-prompt dialog required — users can still save blank [field-verified] (despite `answer/10107706#advanced` stating empty Initial value makes the input required, which applies to caller binding in Bots/Referenced Actions). To block blank user input, enforce `Require?` / `Required_If` or `Valid_If` on the target column (scope `Required_If` on B1 temp columns so normal form saves aren't blocked).
6. **Only if is UI only.** It hides the button but does not protect data; use Security Filters and table permissions for that (`security-and-access.md`).
7. **Order inside a Grouped action is the contract.** A step reads what earlier steps wrote. Navigation goes last.
8. **Regenerate Schema converts a virtual column into a physical one** when the sheet gains a header with the same name. No need to delete the virtual column first [field-verified]. Afterwards, check that the converted column has no leftover App formula if actions must write to it.

---

## 2. Action or App formula?

| The column's value… | Use | Example |
|---|---|---|
| Can be computed from data currently on the row or in config tables | **App formula** on a physical column (or a virtual column if cheap) | Current approver = person in `[approvers]` whose title matches `[current_step].[approver_title]`; total steps = `COUNT([steps])` |
| Records that an event happened (a click, a decision, a counter) | **Action** writes it | Approval count `+1` when Approve is tapped; timestamp of submission |
| Needs user input at click time | **Action with Inputs** | Approval note |

Prefer App formula: fewer moving parts, and no button can forget to include a "recalculate" step. A column cannot be both: actions cannot write App formula columns.

Anti-pattern: a hidden action like `FIND CURRENT APPROVER` appended to every button. Replace it with an App formula on the approver column that returns `""` when the record is not in an active state:

```
IF(OR(ISBLANK([current_step]), NOT(IN([status], LIST("Pending", "In Review")))), "",
  ANY(SELECT(Employees[email], AND(
    IN([email], [_THISROW].[approvers]),
    [title] = [_THISROW].[current_step].[approver_title]))))
```

Rejecting then only sets `[status]`, and the approver clears itself.

---

## 3. Patterns

### A. State machine with reusable hidden actions (approval flow)

Build small hidden actions (Position: Do not display), then compose visible buttons as Grouped actions. Each button gets its own name, Only if and confirmation, while child actions keep one shared formula.

| Hidden child | Type | Writes |
|---|---|---|
| START PROCESS | set values | `status = "Pending"`, `count = 0`, `total = COUNT([steps])`, `current_step = INDEX([steps], 1)` |
| CAPTURE NOTE | set values + Input `note` | `temp_note = [_INPUT].[note]` |
| LOG APPROVE / LOG REJECT / LOG RESUBMIT | add row to History | `record = [id]`, `by = USEREMAIL()`, `decision = "..."`, `note = [temp_note]`, `at = NOW()` |
| NEXT STEP | set values | `current_step = IF([count] + 1 < [total], INDEX([steps], [count] + 2), "")`; `status = IF([count] + 1 >= [total], "Approved", "In Review")`; `count = [count] + 1` |
| SET REJECTED | set values | `status = IF([count] + 1 >= [total], "Rejected", "Needs Info")` |
| GO TO INBOX | navigate | `LINKTOVIEW("My Inbox")` |

| Visible button (Grouped, Prominent) | Children in order | Only if |
|---|---|---|
| Submit | START PROCESS | creator, status New, no warnings |
| Approve | CAPTURE NOTE, LOG APPROVE, NEXT STEP, GO TO INBOX | `[current_approver] = USEREMAIL()` and active status |
| Reject (Needs confirmation) | CAPTURE NOTE, LOG REJECT, SET REJECTED | same as Approve |
| Resubmit | CAPTURE NOTE, LOG RESUBMIT, START PROCESS | creator, status Needs Info, no warnings |

`current_approver` is an App formula (§2), so no button needs a "find approver" step. A one-child Grouped button (Submit) is fine: it lets Submit and Resubmit share START PROCESS while each keeps its own label and condition.

Cancel behavior: CAPTURE NOTE is a set-values action placed first, so cancelling the prompt stops the whole button and nothing is written.

### B. Capturing user input into another table

Inputs cannot prompt from an add-row action, so input destined for another table needs a workaround. Two proven patterns:

**B1. Temp column on the source row**
1. Set values on the source row: `temp_note = [_INPUT].[note]`.
2. Add row to the target: `note = [temp_note]`.
3. Optional: clear `temp_note = ""` to avoid stale text — **fold this assignment into the final `Set values` action on the same row** (e.g. `NEXT STEP` / `SET REJECTED`) instead of adding a separate `Edit row` step [design]. Cuts foreground sync round-trips when Delayed Sync is OFF and avoids a trailing `Edit row` snapshot causing Last-Write-Wins rollbacks.

**B2. Add blank row, input through a reference action, clean up** (practitioner workflow)
1. Add row to the target with the required fields (`record`, `by`, `at`, …).
2. Execute an action on a set of rows: Referenced Rows selects the row just created; the referenced action on the target table has the Inputs and writes them.
3. Delete action (often via another execute-on-set-of-rows) removes the row if it is fully blank, or blank in the fields only step 2 fills.

Because step 2 is an execute-on-set-of-rows step, the group always reaches step 3, even when the user cancels the prompt [field-verified], so blank rows are cleaned up.

| Concern | B1 temp column | B2 add, input, cleanup |
|---|---|---|
| User cancels the prompt | Chain stops at step 1, nothing written | Chain continues, step 3 deletes the blank row |
| Target table is `ADDS_ONLY` (audit log) | ✅ Works | ❌ Steps 2 and 3 need Updates and Deletes, which weakens the audit log |
| Bot on target **Adds** | Fires once with complete data | Fires at step 1 with input fields still empty, and fires even for rows step 3 later deletes. Trigger on Updates with a "completed" condition instead |
| Writes per click | 1 add (+1 source edit) | 1 add + 1 edit (+1 delete) |
| Input field is optional | No issue | Cleanup cannot tell "left blank on purpose" from "cancelled". Base the delete condition on a field only step 2 sets (e.g. `decision`), not on the optional field |
| Finding the new row in step 2 | Not needed | Referenced Rows must isolate it, e.g. `SELECT(History[id], AND([record] = [_THISROW].[id], [by] = USEREMAIL(), ISBLANK([decision])))`. Leftover blank rows or double taps can match several rows |
| Many input fields, or many source tables writing to one target | One temp column per field per source table, gets cluttered | ✅ Scales: inputs live on the target table only |
| Source row gets extra columns | Yes (hidden, Show off) | No |

**Choose B1** when the target is an append-only log, has Adds-triggered bots, or captures one or two fields.
**Choose B2** when the target allows edits and deletes, collects many typed fields, or is fed from several source tables, and no bot triggers on its Adds.

### C. Navigation after an action

Add a navigate action as the **last** child (`LINKTOVIEW("Inbox")`) so the user lands back on their list. Anything placed after a navigation step never runs.

### D. Confirmation and Bulk

- Turn on **Needs confirmation** for hard-to-undo buttons (Reject, Delete). The dialog appears before any child runs.
- **Bulk** applies any row-level action valid for all selected rows in table, deck, or gallery views (there is no per-action Bulk toggle) [official: 10107372]. With `[_INPUT]`, bulk select prompts **once** and writes that same value to every selected row — fine for a shared reason/status, but if per-row notes aren't wanted, build a separate button without Inputs (or hide the `[_INPUT]` button in list views).

### E. System actions

Tighten the Only if of the auto-generated Edit and Delete actions (e.g. creator only, status New), otherwise every user sees them on every row. Enforce the same rule in table permissions for real protection.

---

## 4. Bots + Input Actions & `Valid_If` Scope

### Bot calling a Grouped Action that contains an Input-prompt step

When a Bot's **Run a data action** step invokes a **Grouped action** whose final step prompts for user input (`[_INPUT].[name]` or legacy `INPUT()`):

- **Runtime behavior [field-verified, 2026-12]:** All preceding headless data-change steps still execute and commit normally. Only the final input-prompt step fails and logs a red error in **Automation Monitor** (because the server cannot render a client dialog).
- **Avoid false-positive Monitor errors [design]:** Choose one of two patterns so the Bot finishes green:
  1. **Guard the prompt step with `CONTEXT("Host") <> "Server"` (single shared Grouped Action):** Put the guard in the child input-prompt action's **Only if this condition is true**:
     ```appsheet
     AND(
       CONTEXT("Host") <> "Server",
       -- optional: only prompt when user intervention is actually needed
       ISNOTBLANK([warning_missing_approver])
     )
     ```
     On `Browser` / `Device`, the dialog opens right after the preceding steps; on `Server` (Bot), the step is skipped cleanly with no error.
  2. **Point the Bot directly to the headless child action:** Keep the Grouped Action (`[Headless Update]` → `[Prompt User]`) for UI buttons only, and configure the Bot to call `[Headless Update]` directly.

### `Valid_If` execution scope (Form / Input vs. Actions / Bots)

- **Enforced (blocks save) [official]:**
  - Form views (Add / Edit)
  - Input dialogs (`[_INPUT]` / `INPUT()`) — behaves like a mini Form for the targeted column(s)
  - Quick Edit in Detail / Table views
  - AppSheet REST API writes
- **Not enforced [field-verified, 2026-12]:**
  - Read-only views (Detail, Table, Deck)
  - Silent `Data: set the values of some columns in this row` actions or Bot steps updating *other* columns on the same row.
- **Design implication [design]:**
  - Do not rely on `Valid_If` to surface data integrity warnings on Detail views after a background Bot/Sync updates a row — pair it with a lightweight virtual warning column (e.g., `[warning_missing_approver]`) shown in Detail view.
  - For closed/terminal rows (e.g., `Approved`, `Rejected`), bypassing `Valid_If` on historical lookup columns is only needed if admins can still open Edit Form or Quick Edit on those rows after referenced master data changes.

---

## 5. Checklist before shipping actions

- [ ] Every action-written column: static `Editable?` **on**, lock user edits with `Editable_If = FALSE` (plus `Show_If` if hidden from forms), no App formula.
- [ ] Every derivable column uses an App formula, not a "recalculate" action.
- [ ] Counter/increment lines in a set-values action are placed **last**; earlier lines read the pre-increment value (`[x] + 1`).
- [ ] Grouped order: input first, then writes, navigation last.
- [ ] Cancel path tested: where does the chain stop, and does it leave a partial write?
- [ ] Target table permissions allow every operation the action performs.
- [ ] Bots on the target table won't fire on half-built rows.
- [ ] Only if on every visible button; data protected separately with permissions and Security Filters.
