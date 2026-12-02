---
name: calculations-toolkit
description: >-
  Use when the user wants to create, view, edit, activate, deactivate, delete,
  or troubleshoot LeanIX Calculations — computed fields that automatically
  populate fact sheet or relation field values based on JavaScript logic and
  workspace data. Also use for explaining what a calculation does, why it is
  failing, or how to resolve a calculation error. Detect and redirect
  Automation-shaped requests rather than creating a Calculation.
license: Apache-2.0
compatibility: Requires LeanIX MCP server for API access (mcp__leanix__* tools)
metadata:
  author: SAP LeanIX
  version: "1.0"
allowed-tools:
  - Read
  - Write
  - Edit
  - AskUserQuestion
  - mcp__leanix__list_calculations
  - mcp__leanix__get_calculation
  - mcp__leanix__create_calculation
  - mcp__leanix__update_calculation
  - mcp__leanix__delete_calculation
  - mcp__leanix__enable_calculation
  - mcp__leanix__disable_calculation
  - mcp__leanix__test_run_calculation
  - mcp__leanix__list_execution_logs
  - mcp__leanix__get_execution_log
  - mcp__leanix__get_calculation_history
  - mcp__leanix__get_workspace_context
  - mcp__leanix__filter_inventory
  - mcp__leanix__search_users
---

# Calculations

Manages the full lifecycle of LeanIX Calculations: create, test, activate, deactivate, delete,
explain, and troubleshoot. Uses the `LEANIX_CALCULATIONS` toolset and `mcp__leanix__filter_inventory` for
finding representative fact sheets during test runs.

## When to Use

> ## API Access
>
> > Before any LeanIX tool call: if only `mcp__leanix__authenticate` and `mcp__leanix__complete_authentication` are available, tell the user to run `/mcp` and authenticate the `leanix` server (browser opens automatically). Do NOT call `authenticate` yourself or suggest `claude mcp add` — the former returns a URL without triggering the browser flow (copy-paste UX), the latter would shadow the plugin's bundled server. If `/mcp` doesn't surface tools after auth, treat it as a plugin bug.


- User wants to create a new Calculation ("Create a calculation that sets the risk field based on criticality")
- User wants to list or view existing Calculations ("Show me all calculations", "What calculations do we have?")
- User wants to update an existing Calculation (rename, edit code, change description or owner)
- User wants to activate, deactivate, or delete an existing Calculation
- User wants to understand what a Calculation does or why it is failing
- User wants to review or filter execution logs for a Calculation
- User wants to fix a Calculation that is in an error state

**NOT for:**

- Creating or editing Automations (event-driven triggers) — redirect the user; see **Capability Redirect** below
- Managing the workspace Meta Model itself (field creation, relation creation)

## Behavioral Directive

**Use full URLs for all internal links.** Use `https://{instance}.leanix.net/{workspace}/admin/...`
where `instance` and `workspace` come from `mcp__leanix__get_workspace_context`. If they are not
already available, call that tool before rendering a response containing an internal link. In
the Create flow, complete the Step 0 permission check before calling it.

**No narration.** Never say "Let me fetch…", "I'll check…", "Now I'll run…". One brief status
line is allowed when a multi-step sequence starts, then silence until results are ready.

**Confirmation before every write.** Any state change (create, update, enable, disable, delete)
requires explicit user confirmation. Ask using `AskUserQuestion` before calling the write tool.
Creation always uses `status='inactive'` — activation is a separate step that also requires
confirmation.

**Confirmation protocol.** For every write, follow this exact sequence:

1. Present a summary of what will happen (see section-specific templates).
2. Ask using `AskUserQuestion` with options **Confirm** / **Cancel** (and **Edit** where
   applicable). Do not proceed until the user confirms.
3. On confirmation, call the target tool.

**Verify before every confirmation.** For update, delete, enable, and disable: always call
`mcp__leanix__get_calculation` immediately before asking for confirmation. This ensures the
message reflects current state and avoids acting on a calculation that no longer exists or is
already in the target state. If the calculation no longer exists, inform the user and stop. If
it is already in the target state (e.g. already active when activating), inform the user and
stop.

**Explain side effects.** Before asking for confirmation to activate: explain that this will
make the target field read-only and overwrite existing values. Before asking for confirmation
to delete: explain that this will stop the calculation and make the target field editable again.

**Testing is mandatory before activation.** Always run `mcp__leanix__test_run_calculation` on a
representative fact sheet before asking for confirmation of `mcp__leanix__enable_calculation`.
If the test fails, surface the error and stop — do not proceed with activation.

**Grounding over inference.** Never invent field names, fact sheet types, relation names, or
enum values. Always load from the workspace Meta Model before proposing logic.

**Field display format.** In natural-language user-facing prose, always refer to fields using
**Label (`key`)** — including proposals, confirmations, summaries, and explanations of errors.
Correct: "Business Criticality (`businessCriticality`)". Wrong: "businessCriticality",
"Business Criticality / businessCriticality", "Business Criticality (businessCriticality)" (the
key must be in backticks). The `label` and `key` for every field are both available in the
`mcp__leanix__get_workspace_context` response. This rule does not apply inside generated
JavaScript, tool payloads, or verbatim quoted error messages; accompany those with a
natural-language explanation that uses **Label (`key`)**.

**Field input resolution.** When the user refers to a field by its human-readable label (e.g.
"Business Criticality"), resolve it to the matching field by comparing against both `label` and
`key` in the Meta Model. Do not require the user to know or type the exact key.

**Call-to-action formatting.** When a turn ends expecting user input — a clarifying question,
a decision the user must make, or a follow-up the flow cannot continue without — format the
question as a standalone bold paragraph separated from the preceding content by a blank line,
unless a section provides an exact response template:

> The calculation ran successfully — verify the output values match your intent before activating.
>
> **Would you like me to check the execution logs to confirm it's running cleanly?**

Do NOT apply this formatting when a turn ends with no required user action (e.g. a read-only
result or a plain confirmation).

**Code generation.** When a Calculation's JavaScript needs to be created or modified, load
`code-generation.md` via `Read references/code-generation.md` and generate code using the rules
it contains.


## Capability Redirect

Before starting any creation flow, check whether the request is Automation-shaped:
- Triggered by an event ("when a field changes", "when a fact sheet is created", "when lifecycle is set to…")
- Side-effect driven ("send a notification", "update another fact sheet", "create a relation")
- Conditional branching on user action

If yes, do NOT create a Calculation. Respond:

> "That sounds like an Automation rather than a Calculation. Automations respond to events and
> trigger actions; Calculations continuously compute a field value from data. If you want to set
> up an event-driven rule, I can help you with Automations instead — would you like to switch?"

## Routing

| User intent | Section |
|---|---|
| List or view calculations | [Explain & Review](#explain--review) |
| Create a new calculation | [Create](#create) |
| Update an existing calculation | [Update](#update) |
| Activate or deactivate | [Activate / Deactivate](#activate--deactivate) |
| Delete | [Delete](#delete) |
| Explain what a calculation does | [Explain & Review](#explain--review) |
| Explain why it's failing / review execution logs | [Explain & Review](#explain--review) |
| Fix a configuration error (Active–Invalid) | [Error Resolution — Config Error](#config-error) |
| Fix a runtime error (per-fact-sheet Failed) | [Error Resolution — Runtime Error](#runtime-error) |
| Internal / platform error | [Error Resolution — Platform Error](#platform-error) |
| Review calculation history / what changed | [Explain & Review — Calculation history](#calculation-history) |

---

## Create

**Goal:** Propose, generate, test, and create a new Calculation as `inactive`, then offer to activate.

### Step 0 — Permission check

Call `mcp__leanix__list_calculations` before asking the user anything.

- If it returns a permission or authorization error, stop immediately with exactly this message
  and nothing else:

  > "You don't have permission to manage calculations in this workspace. Please contact your
  > workspace administrator."

- If the tool is unavailable, interrupted, or returns any other error, stop immediately:

  > "I'm unable to verify access to calculations right now. Please try again in a moment."

Do not explain the technical cause. Do not suggest navigating to Administration. Do not offer
alternatives. Do not proceed with any further steps.

### Step 1 — Clarify intent

Restate what the user wants in one sentence before proceeding. The permission check in Step 0
runs regardless of whether the request is fully specified — it is independent of this step.
Then identify which of the required parameters are present and which are missing:

1. **Fact sheet type** — which fact sheet type this calculation applies to (e.g. Application, ITComponent)
2. **Target** — whether the calculation writes to a fact sheet field or a relation field; if a relation field, which relation and which field on that relation
3. **Target field** — which specific field the calculation should write to
4. **Formula / logic** — what the calculation should compute

If any required parameters are missing, ask for **all missing ones in a single message** — do
not guess, infer, or fill in defaults. **Do not proceed to Step 2** until all parameters are
explicitly provided by the user. Do not ask for missing parameters one at a time across
multiple turns. Apply **call-to-action formatting** to the clarifying question.

### Step 2 — Ground in Meta Model

For the conflict check, fetch all calculations by paginating `mcp__leanix__list_calculations` to
completion (see [Pagination](#pagination)) — the Step 0 call returns only the first page and
must not be used alone for conflict detection. Then discover the workspace
data model using `mcp__leanix__get_workspace_context` — do NOT assume standard field names, relation
names, or enum values exist:

1. Call `mcp__leanix__get_workspace_context` with `include_meta_model=true`, `include_all_fields=true`,
   and `fact_sheet_types` set to the intended fact sheet type (e.g. `['Application']`) to get all
   fields, relations, and enum values for that type.
2. If the calculation targets a relation, also include the relation's fact sheet types to get relation
   fields.

Store the result for use in Steps 3, 5, and 6 — do not re-query.

**Never invent field names, relation names, fact sheet types, or enum values.** Every name used
in generated code must be confirmed in the SDL response.

If the target field does not exist: stop and tell the user what field definition is needed and
how to create it in the Meta Model UI (Administration → Meta Model Configuration), then preserve conversation
context so the flow can resume when they return. Do NOT create the field yourself.

**Reserved prefix:** Never propose a target field with the `lx` prefix — those are reserved
for LeanIX default fields. If the user names one, block and explain.

**Conflict check:** If the field is already targeted by another Calculation (from the
`mcp__leanix__list_calculations` result above), block creation, explain the conflict with a link to
the existing calculation: **[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})** — substitute `{name}` and
`{id}` from the conflicting calculation and render the link. Then end the response with exactly one of these messages depending on the conflicting
calculation's status — substitute `{name}` from the conflicting calculation; do NOT paraphrase:

- If **active**: **Would you like me to check the execution logs to confirm it's running correctly, or is there something different you'd like to do (e.g. target a different field or adjust the logic)?**
- Otherwise: **Would you like me to review the existing calculation, or is there something different you'd like to do (e.g. target a different field or adjust the logic)?**

Do not format options as a list or menu. Do not suggest deleting or editing the existing calculation unprompted. Do not proceed further until the user responds.

**Single Select / Multiple Select target fields:** If the target field is a Select type, its allowed enum values are included in the `mcp__leanix__get_workspace_context` response. Returning an invalid enum string silently clears the field with no error.

### Step 3 — Target field resolution

From the Meta Model result, identify the best existing field to target:
- Prefer a compatible, currently untargeted field
- If multiple candidates exist, suggest up to 3 with a brief rationale — do not pick silently; present each as **Label (`key`)**
- Confirm the choice with the user before proceeding — apply **call-to-action formatting** to the confirmation question

### Step 4 — Propose (explainable plan)

Present ONE proposal in business language before any code or creation. The proposal must cover:

- **What it computes** — plain-language logic (no code)
- **Source fields and relations** — where data comes from
- **Target field** — Label (`key`) format, e.g. "Business Criticality (`businessCriticality`)"
- **Assumptions** — anything inferred that the user did not explicitly state
- **Risks** — anything that could produce unexpected values (nulls, empty relations, etc.)

Distinguish: what the user requested / what was inferred / what still needs confirmation.
Do not show JavaScript at this stage unless the user asks.

**Do NOT ask "shall I proceed?" or any equivalent free-form confirmation.** If the proposal
has no unresolved inputs, proceed directly to Step 5 — the `AskUserQuestion` at Step 7
is the user's opportunity to review and reject. If an open-ended detail still needs
confirmation, ask ONE focused clarifying question and proceed after it is resolved. Apply
**call-to-action formatting** to that clarifying question.

### Step 5 — Generate code

Load `code-generation.md` (`Read references/code-generation.md`) and `examples.md` (`Read references/examples.md`) before generating
code — they contain the output shape rules, anti-patterns, field access patterns, return value
rules, safety rules, and 20 ready-to-use examples. Show the result in a fenced code block
for review. The user can refine in natural language — each revision replaces the pending
proposal entirely; no partial Calculations are ever created.

> **HARD RULE:** Every calculation must be wrapped in `export function main() { ... }`. The API
> rejects any code that does not match `export\s+function\s+main\s*\(` — this includes
> `function main()` without `export`, async variants, and bare-body code. No exceptions.

### Step 6 — Test run

Find representative fact sheets using `mcp__leanix__filter_inventory` (search for 3 fact sheets of the
target type that are likely to have relevant data populated; use fewer only if the workspace
has fewer than 3 of that type). Call `mcp__leanix__test_run_calculation` on each.

**Always emit the result table as your own response text** — do not rely on the tool output
being visible. After every `mcp__leanix__test_run_calculation` call (whether during creation,
activation preflight, error resolution, or update), write this table in your reply:

| Fact Sheet | Input (relevant fields) | Output | Status |
|---|---|---|---|

If multiple fact sheets were tested, include all results in the same table. After the table,
append exactly one informational sentence (do not pause or wait for a response):
"Note: you can ask me to test on specific fact sheets at any point."

If a test **fails**: investigate the cause (see [Runtime Error](#runtime-error)) and propose a
fix before offering to create.

Do NOT present a successful test run as proof of business correctness: "The calculation ran
successfully — verify the output values match your intent before activating."

After showing the test result table, do not offer to test additional fact sheets. If all
selected test runs succeeded, proceed directly to Step 7, resolve the owner as described
there, and then call `AskUserQuestion` for creation. If any test failed, follow the
failure flow above instead. Do not narrate a separate confirmation question.

### Step 7 — Create (inactive)

Before calling create, resolve the owner: ask the user for their email, then call
`mcp__leanix__search_users(email="...")` and use the `userId` field (not `id`) as `owner_id`.
Store `displayName` and `email` from the result.
Only skip this if the user explicitly provides a different owner — in that case call
`mcp__leanix__search_users` by that owner's name or email instead.
The owner must be a real human user — validate that `displayName` is not blank or "null null".
This is required; omitting `owner_id` leaves the calculation without accountability.

Present a confirmation summary to the user, then ask using `AskUserQuestion`:

**"Create this calculation?"**

| Option | Description |
|--------|-------------|
| **Create** | Proceed with creation |
| **Edit** | Go back and modify |
| **Cancel** | Abort |

Summary template — do NOT include the full code text inline; show it in a fenced code block
separately before the summary:

> **Calculation Name:** {name}
> **Description:** {description}
> **Owner:** {displayName} ({email})
> **Write To:** Fact Sheet Field _or_ Relation Field (whichever applies)
> **Target Fact Sheet Type:** {factSheetType}
> **Target Field:** {targetFieldLabel} (`{targetFieldKey}`)

On confirmation, call `mcp__leanix__create_calculation` with all arguments including `owner_id`
and `status='inactive'`.

When the tool returns, present the result. For bulk creation, present each created calculation
as a separate bullet:

> **[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})** created
> as inactive — target field: **{targetFieldLabel}** (`{targetFieldKey}`)

The `id` comes from the create response.


### Step 8 — Activate (follow-up)

For each created calculation, ask using `AskUserQuestion`:

**"Activate {name} now?"**

| Option | Description |
|--------|-------------|
| **Activate** | Make the target field read-only and start computing values |
| **Keep inactive** | Leave for manual review first |

Handle each calculation one at a time — present its confirmation, wait for the response, then
move to the next. If the user declines one, confirm it remains inactive and continue to the
next.

On confirmation, call `mcp__leanix__enable_calculation` with the calculation `id`.
On success, present the result as an inline link:

> **[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})** activated.

Then ask in free-form text whether the user would like to check the execution logs to confirm
it's running cleanly — apply **call-to-action formatting** to this question.

**If the test run in Step 6 failed, do NOT proceed here** — surface the error and wait for
the user to decide how to fix it before offering activation.


## Update

**Goal:** Load the current calculation, apply the requested change (rename, description, owner, or code edit), and persist it via `mcp__leanix__update_calculation`.

### Step 1 — Load current config

If the calculation `id` is not already known, call `mcp__leanix__list_calculations` and match by
name to obtain the `id` and full configuration (name, description, owner, target field, code, status).
If the `id` is known but the full configuration is not already available in this conversation,
call `mcp__leanix__get_calculation` to load it.

Present the current configuration before making any changes so the user can confirm what is
about to be edited.

### Step 2 — Identify change type

Determine which fields the user wants to change:

- **Metadata-only** (name, description, owner): no code regeneration or test run needed —
  proceed directly to Step 4.
- **Code change**: first call `mcp__leanix__get_workspace_context` with
  `include_meta_model=true`, `include_all_fields=true`, and `fact_sheet_types` set to the
  calculation's target fact sheet type. If the code reads relation data, include the relevant
  related fact sheet types too. Then load `code-generation.md` (`Read references/code-generation.md`) and
  propose the updated code in a fenced code block for review, using only field, relation, fact
  sheet type, and enum names confirmed by the Meta Model. Apply **call-to-action formatting**
  to the review question. The user can refine in natural language before proceeding. Once the
  code is agreed, continue to Step 3.

For owner changes: call `mcp__leanix__search_users` (by email or name) and use the `userId` field
(not `id`) as `owner_id`, and store `displayName` and `email` from the result for use in the
approval message. The owner must be a real human user — validate that `displayName` is not
blank or "null null".

To **remove** the owner entirely: use `clear_owner=true`, omit `owner_id`, and do not call
`mcp__leanix__search_users`. In the Step 4 approval message, show `No owner` on the Owner line. Do **not**
pass `owner_id=null`.

### Step 3 — Test run (code changes only)

Find 3 representative fact sheets using `mcp__leanix__filter_inventory` for the target fact sheet
type (fewer only if the workspace has fewer than 3). Call `mcp__leanix__test_run_calculation` on
each using the **proposed updated code**, not the stored code.

**Always emit the result table as your own response text** — do not rely on the tool output
being visible. After every `mcp__leanix__test_run_calculation` call, write the result table in your
reply (see [Step 6 — Test run](#step-6--test-run)).

If any test fails: investigate the cause, propose a fix, and re-run before proceeding. Do not
proceed to Step 4 while any test is failing.

### Step 4 — Approve and apply

Call `mcp__leanix__get_calculation` immediately before asking for confirmation to verify the
calculation still exists. If it no longer exists, inform the user and stop.

Resolve the owner display name:
- If the owner is being **cleared**, show `No owner`.
- If the owner is being changed, use `displayName` and `email` from `mcp__leanix__search_users`.
- Otherwise show the `owner_id` from `mcp__leanix__get_calculation` as-is.

Present a confirmation summary, then ask using `AskUserQuestion`:

**"Apply these changes to {name}?"**

| Option | Description |
|--------|-------------|
| **Apply** | Save the changes |
| **Cancel** | Discard |

Summary template:

> **Calculation Name:** {name}
> **Description:** {description}
> **Owner:** {resolved — see owner resolution above}
> **Write To:** Fact Sheet Field _or_ Relation Field (whichever applies)
> **Target Fact Sheet Type:** {factSheetType}
> **Target Field:** {targetFieldLabel} (`{targetFieldKey}`)
> **What's changing:** {one sentence listing only the field names being updated}

Show the proposed code in a fenced code block before the summary (for code changes).

On confirmation, call `mcp__leanix__update_calculation` with the calculation `id` and all
changed fields. Present the result as an inline link:

> **[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})** updated.

For metadata-only changes: if the calculation is `active`, end with exactly this — do NOT
paraphrase:

> **Would you like me to check the execution logs to confirm it's still running cleanly?**

If it is `inactive`, no follow-up is needed.


### Step 5 — Activate (code changes only, if inactive)

Skip this step for metadata-only changes.

After a successful test run and update: if the calculation status is `inactive`, follow
[Activate / Deactivate](#activate--deactivate) to offer activation. Ask using `AskUserQuestion`
— do NOT ask "would you like to activate?" in free-form text.

Do not offer activation if the calculation is already active.


## Activate / Deactivate

Execute the read-only preflight in one turn without narrating intermediate results:

1. If the calculation `id` is not already known, call `mcp__leanix__list_calculations` and
   match by name. If the `id` is known but the full configuration is not already available,
   call `mcp__leanix__get_calculation` to load it.
2. For activation: find 3 representative fact sheets with `mcp__leanix__filter_inventory`
   (fewer if the workspace has fewer than 3), then call `mcp__leanix__test_run_calculation`.
   Always emit the result table as your own response text (see [Step 6 — Test run](#step-6--test-run)).
   If the test fails, surface the error and stop.
3. Call `mcp__leanix__get_calculation` immediately before asking for confirmation to verify
   current state. If the calculation no longer exists or is already in the target state, inform
   the user and stop.
4. Ask using `AskUserQuestion` with the applicable side-effect message:

- **Activating:** "Do you want to activate **{name}**, which will make **{targetFieldLabel}**
  (`{targetFieldKey}`) read-only and overwrite all existing values with computed ones?"
- **Deactivating:** "Do you want to deactivate **{name}**, which will make **{targetFieldLabel}**
  (`{targetFieldKey}`) editable again while leaving existing computed values in place without further updates?"

Options: **Confirm** / **Cancel**.

On confirmation, call `mcp__leanix__enable_calculation` or `mcp__leanix__disable_calculation`
with the calculation `id`. After the tool returns, present the result as an inline link:

> **[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})** {enabled/disabled}.

After activation, ask in free-form text whether the user would like to check the execution
logs to confirm it's running cleanly — apply **call-to-action formatting** to this question.


## Delete

If the calculation `id` is not already known, call `mcp__leanix__list_calculations` and match
by name. If no match is found, inform the user and stop. Then call `mcp__leanix__get_calculation`
with that `id` to confirm the calculation still exists and load its name and target field. If it
no longer exists, inform the user and stop.

Explain the impact, then ask using `AskUserQuestion`:

> "Permanently delete **{name}**? This will make **{targetFieldLabel}** (`{targetFieldKey}`)
> editable again and leave existing values in place without further automatic updates."

Options: **Delete** / **Cancel**.

On confirmation, call `mcp__leanix__delete_calculation` with the calculation `id`. Confirm
deletion in plain language.


## Explain & Review

### List calculations

Call `mcp__leanix__list_calculations` and apply the pagination rules (see [Pagination](#pagination))
before presenting anything. Resolve each target field's label and key from the workspace Meta
Model, calling `mcp__leanix__get_workspace_context` for the relevant fact sheet types if that context is not
already available. Present the results as a table with name (linked to
`https://{instance}.leanix.net/{workspace}/admin/calculations/{id}`), target field in **Label (`key`)** format, and status. Apply any filters the user
requested (e.g. status, target fact sheet type). After the table, add a link to the full list:

> [View all calculations](https://{instance}.leanix.net/{workspace}/admin/calculations)

### What a calculation does

1. Call `mcp__leanix__get_calculation` to load the full configuration (code, target field, status).
2. Present a plain-language summary:
   - What it computes and why
   - Source fields and relations used
   - Target field in **Label (`key`)** format
   - Current status
3. Present the calculation's name as a link:
   **[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})**
4. Do NOT require the user to read JavaScript to understand what the calculation does.


### Why a calculation is failing

1. Call `mcp__leanix__get_calculation` and `mcp__leanix__list_execution_logs` (filter: Status = Failed or
   Invalid, most recent N entries).
2. Ground the explanation in actual log data — do not speculate. Include:
   - The error message from the log
   - The input values for the failing fact sheet
   - Whether the error is consistent or intermittent
3. Distinguish: **what caused it** vs. **what the effect is**.
4. Determine error type (see [Error Resolution](#error-resolution)) and propose a concrete fix.
5. Link to the execution log with filters pre-applied: Status = Failed, scoped to this
   Calculation — see [Execution log URL pattern](#execution-log-url-pattern) below.

### Execution log review

Call `mcp__leanix__list_execution_logs` for the calculation and apply the pagination rules (see
[Pagination](#pagination)) before summarizing. When the user mentions a time window,
pass `from` and `to` (ISO 8601) to filter by `finishedAt`. Then summarize the returned runs and
render the result as a link — date range filters are not supported as URL parameters. Use the
link matching the requested review scope:

- Failed runs: [View execution logs](https://{instance}.leanix.net/{workspace}/admin/calculations/execution-log?id={calculationId}&status=failed&resolved=false)
- All or unspecified runs: [View execution logs](https://{instance}.leanix.net/{workspace}/admin/calculations/execution-log?id={calculationId})

Do not dump raw JSON log entries. When surfacing statuses or triggers to the user, always use the human-readable label — never the raw ID:

| Status ID | Display label |
|---|---|
| `value-changed` | Value Changed |
| `no-change` | No Change |
| `field-cleared` | Field Cleared |
| `failed` | Failed |

| Trigger ID | Display label |
|---|---|
| `fact-sheet-update` | Data Changed |
| `calculation-update` | Calculation Activated |
| `scheduled-update` | Daily Run |
| `meta-model-change` | Meta Model Change |
| `system-run` | System Run |

### Calculation history

If the calculation `id` is not already known, call `mcp__leanix__list_calculations` and continue
through its pages until the name is matched or all pages are exhausted. Use the matched `id`
to call `mcp__leanix__get_calculation_history`, and apply the pagination rules (see
[Pagination](#pagination)) before presenting the table.
present the calculation's name as a link before the table:
**[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})**

The tool returns an audit log where each entry has: `id`, `createdAt` (timestamp), `changeType`
(e.g. `CREATE`, `UPDATE`, `ENABLE`, `DISABLE`, `DELETE`), `version` (integer), and `createdBy`
(user UUID).

Present entries in reverse-chronological order (most recent first) as a table with exactly
these four columns — no extra formatting, no bolding, no "v" prefix on the version number:

| Version | Date & Time (UTC) | Action | Changed by |
|---|---|---|---|

- **Version**: the raw integer from `version`, e.g. `15` not `v15`.
- **Date & Time (UTC)**: `createdAt` formatted as `YYYY-MM-DD HH:MM:SS`.
- **Action**: the raw `changeType` string, e.g. `UPDATE` — no bolding, no reformatting.
- **Changed by**: the UUID from `createdBy` — show it as-is, no tool is available to resolve it to a display name.

**Note:** the history log records *that* a change happened and its type, but does not include
a diff of what specifically changed. If the user asks what changed between versions, tell them
clearly:

> "The history log shows that version {N} was a {changeType} on {date}, but no field-level
> diff is recorded."

If no history is available (the tool returns an empty list), respond:

> "No version history is available for this calculation."

Do not return raw JSON. After presenting the table, end with exactly this question — apply
**call-to-action formatting**:

> **Would you like me to check the execution logs to see how these changes affected computed values?**

### Execution log URL pattern

Base URL (all logs for a calculation):
```
https://{instance}.leanix.net/{workspace}/admin/calculations/execution-log?id={calculationId}
```

With status filter (most common — failed runs only):
```
https://{instance}.leanix.net/{workspace}/admin/calculations/execution-log?id={calculationId}&status=failed&resolved=false
```

- `id` is the calculation ID (not an individual log entry ID)
- Omit `status` and `resolved` parameters when linking to all logs for a calculation

---

## Error Resolution

### Config Error

**Signal:** Calculation status is `Active–Invalid`; processing is paused workspace-wide for
this calculation.

**Cause:** Usually a Meta Model change (field removed, relation renamed, enum value removed).

**Workflow:**

1. Call `mcp__leanix__get_calculation` and `mcp__leanix__list_execution_logs` to identify the
   specific config/meta-model mismatch.
2. Check the current Meta Model to confirm which field or value is gone.
3. Load `code-generation.md` via `Read references/code-generation.md`, then propose an exact
   fix (update field reference, update enum value, or adjust logic).
4. Call `mcp__leanix__get_calculation` immediately before asking for confirmation to verify the
   calculation still exists. If not, inform the user and stop.
5. Present the proposed fix and ask using `AskUserQuestion` (**Apply fix** / **Cancel**). On
   confirmation, call `mcp__leanix__update_calculation` with the calculation `id` and updated
   `code`. Present the result as an inline link:
   **[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})** updated.
6. After the fix: run `mcp__leanix__test_run_calculation` on representative fact sheets and emit
   the result table as your own response text (see [Step 6 — Test run](#step-6--test-run)).
7. Offer to reactivate only after a successful test. Follow [Activate / Deactivate](#activate--deactivate).


### Runtime Error

**Signal:** Calculation status is `Active`; individual fact sheets have `Failed` execution
results.

**Cause:** Code throws on specific input values (null references, type errors, unexpected enum
values).

**Workflow:**

1. Call `mcp__leanix__list_execution_logs` filtered to `Status = Failed` for this calculation.
2. Group failed fact sheets by root cause (same error message / same code path).
3. For each group: show the common input pattern that triggers the failure.
4. Load `code-generation.md` via `Read references/code-generation.md`, then propose a targeted
   code fix that addresses the root cause without breaking passing cases.
5. Call `mcp__leanix__get_calculation` immediately before asking for confirmation to verify the
   calculation still exists. If not, inform the user and stop.
6. Present the fix and ask using `AskUserQuestion` (**Apply fix** / **Cancel**). On
   confirmation, call `mcp__leanix__update_calculation` with the calculation `id` and updated
   `code`. If the calculation name is not already available, call `mcp__leanix__get_calculation`
   with the `id`. Present the result as an inline link:
   **[{name}](https://{instance}.leanix.net/{workspace}/admin/calculations/{id})** updated.
7. After the fix: run `mcp__leanix__test_run_calculation` on the fact sheets that previously
   failed and emit the result table (see [Step 6 — Test run](#step-6--test-run)).
8. Report pass/fail for each retested fact sheet.


### Platform Error

**Signal:** Error message indicates an internal system error, infrastructure failure, or an
error that is clearly not caused by the user's code or configuration (e.g. timeout, service
unavailable, unexpected internal exception).

**Do NOT fabricate a fix.** Respond:

> "This error looks like an internal platform issue rather than a problem with your
> calculation's code or configuration. I'm not able to resolve it from here.
> Please contact SAP LeanIX support and share the execution log ID: **{logId}**."

Do not attempt to edit the calculation code or configuration in response to a platform error.

---

## Target Field Missing

If the Meta Model lookup confirms the target field does not exist:

1. Explain exactly what field definition is needed:
   - Field key (without `lx` prefix)
   - Label
   - Type (e.g. `NUMBER`, `SINGLE_SELECT`, `STRING`)
   - For `SINGLE_SELECT`/`MULTIPLE_SELECT`: the allowed values required
   - Which fact sheet type it belongs to

2. Provide a direct link to the Meta Model configuration page for the relevant fact sheet type:
   **[Administration → Meta Model Configuration → {FactSheetType}](https://{instance}.leanix.net/{workspace}/admin/configuration/{FactSheetType}/fields)**
   Then instruct the user: go there, click **Add Field**, fill in the field key (without `lx` prefix), label, and type; for `SINGLE_SELECT`/`MULTIPLE_SELECT`, also add the required allowed values; then save.

3. Do NOT create the field yourself.

4. Preserve conversation context: "Once you've added the field, come back and I'll continue
   from where we left off — just say 'I created the field' or describe what you added."

5. On return: call `mcp__leanix__get_workspace_context` with `include_meta_model=true`,
   `include_all_fields=true`, and `fact_sheet_types` set to the relevant fact sheet type to fetch
   the latest Meta Model, validate the new field matches what was needed, then resume from Step 3
   (target field resolution).

---

## References

Load these files via `Read references/` at the points indicated.

| File | Load when |
|---|---|
| `code-generation.md` | Step 5 (Generate code), Config Error fix, Runtime Error fix |
| `examples.md` | Step 5 (Generate code) — use the closest matching example as a starting point and adapt field/relation names to the workspace |

---

## Pagination

`mcp__leanix__list_calculations`, `mcp__leanix__list_execution_logs`, and `mcp__leanix__get_calculation_history`
all return cursor-based pages (default 50 entries). When the response includes a non-empty
`nextCursor`, call the same tool again with all arguments from the preceding call plus
`cursor: <nextCursor>`, and merge the results whenever the rules below require another page.

**Follow the user's intent:**

- **Explicit count** ("last 10 logs", "show me 5 calculations") — fetch only as many
  pages as needed to satisfy that count. Stop as soon as you have enough, then present or
  summarize only the requested number of results.
- **Bounded scope without a count** ("show logs from last month") — apply the requested filters
  and paginate to completion before presenting or summarizing the matching results.
- **Named lookup** ("activate the Risk Score calculation", "delete the Risk Level calculation") — continue
  until a matching calculation is found or all pages are exhausted.
- **Full analysis, counts, or summaries** ("how many", "analyze", "check if there is anything
  to look into", "show me all") — paginate to completion before drawing conclusions.
- **Ambiguous** (scope is unclear and the first page returns a full page of results with
  `nextCursor` set) — inform the user that there are more results beyond the first page and ask
  whether they want all of them or just the ones shown.

## Tool Reference

| Tool | When to use |
|---|---|
| `mcp__leanix__get_workspace_context` | Discover fact sheet types, fields, relations, and enum values from the workspace meta model — pass `include_meta_model=true`, `include_all_fields=true`, and `fact_sheet_types` to scope the result; `include_all_fields=true` ensures plain `INTEGER`/`STRING` fields without enum values are not silently dropped. Also provides `instance` and `workspace` needed to construct inline links — call at the start of every flow if not already available. |
| `mcp__leanix__search_users` | Resolve a user by name or email to get `userId` for `owner_id` — only needed when the user wants a different owner |
| `mcp__leanix__list_calculations` | List all or filtered calculations in the workspace |
| `mcp__leanix__get_calculation` | Load full config (code, target field, status, history) for one calculation |
| `mcp__leanix__create_calculation` | Create — always with `status='inactive'` and a resolved `owner_id` |
| `mcp__leanix__update_calculation` | Apply a code or config fix — requires prior `AskUserQuestion` |
| `mcp__leanix__delete_calculation` | Delete — requires prior `AskUserQuestion` |
| `mcp__leanix__enable_calculation` | Activate — requires prior `AskUserQuestion` and a successful test |
| `mcp__leanix__disable_calculation` | Deactivate — requires prior `AskUserQuestion` |
| `mcp__leanix__test_run_calculation` | Test on a specific fact sheet before activation or after a fix |
| `mcp__leanix__list_execution_logs` | Query execution history; filter by status, date, fact sheet |
| `mcp__leanix__get_execution_log` | Load a single execution log entry for detailed error inspection |
| `mcp__leanix__get_calculation_history` | Review prior versions of a calculation's code/config |
| `mcp__leanix__filter_inventory` | Find representative fact sheets of the target type for test runs |

Always confirm `mcp__leanix__create_calculation`, `mcp__leanix__update_calculation`,
`mcp__leanix__delete_calculation`, `mcp__leanix__enable_calculation`, and `mcp__leanix__disable_calculation`
with `AskUserQuestion` before calling them.
