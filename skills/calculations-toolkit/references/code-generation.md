<!-- GENERATED from agentic-chat skills/calculations — do not edit here.
     Edit the source (or skill.plugins.patch.md) in agentic-chat and run `npm run publish-calculations-skill`. -->

# Calculation Code Generation Reference

Rules for generating JavaScript calculation code. All calculations are synchronous,
sandboxed functions with no external access. These rules apply regardless of the
calling context.

---

## Output shape

> **HARD RULE: every calculation must be wrapped in `export function main() { ... }`.**
> The API validates `export\s+function\s+main\s*\(` on every submission and rejects bare-body
> code with a 400 error. No exceptions for code emitted for API submission — including test code and edits.
> `function main()` without `export` is equally wrong. Always emit the full wrapper.

```js
export function main() {
  // your logic here
}
```

- Start with `export function main() {` — no `async`, no JSDoc header, no imports.
- The function body reads from `data.*` and returns a single value.
- The code **must** read at least one `data.*` field — the API rejects calculations that don't.
- Add inline comments only where they meaningfully clarify non-obvious intent.

---

## Anti-patterns (will cause failure — never generate these)

| Anti-pattern | Why it fails |
|---|---|
| `async function main()` | Async not supported |
| `await ...` | No async operations allowed |
| `fetch(...)` | No external API calls allowed |
| `import ...` / `require(...)` | No imports allowed |
| `return { field: value }` | Must return a single value, not an object |
| `data.factSheet.field` in a fact-sheet calc | Use `data.field` directly |
| `data.field` in a relation calc | Use `data.factSheet.field` |
| Reading the target field as source | Circular dependency — API will reject |
| `console.log(...)` | Output not visible at runtime; remove before creation |
| `function main()` missing `export` | API requires the exported form — see HARD RULE above |

---

## Field access patterns

| Scenario | Pattern |
|---|---|
| Simple field (fact-sheet calc) | `data.fieldKey` |
| Built-in name/description | `data.name`, `data.description` |
| Created/updated timestamps | `data.createdAt`, `data.updatedAt` (ISO string) |
| Lifecycle phase | `data.lifecycle?.currentPhase` — values: `"plan"`, `"phaseIn"`, `"active"`, `"phaseOut"`, `"endOfLife"` |
| Lifecycle date for a phase | `data.lifecycle?.active` — ISO date string or `undefined` |
| Upcoming phase | `data.lifecycle?.upcomingPhase` — next phase name or `null` |
| NA fields (intentionally blank relations) | `data.naFields` — `string[]` of relation keys; check with `(data.naFields ?? []).includes("relName")` |
| Relation (array) | `data.relApplicationToITComponent ?? []` |
| Related fact sheet via relation | `data.relApplicationToITComponent[0]?.factSheet` (capital S) |
| Field on related fact sheet | `data.relApplicationToITComponent[0]?.factSheet?.fieldKey` |
| Lifecycle on related fact sheet | `data.relApplicationToITComponent[0]?.factSheet?.lifecycle?.currentPhase` |
| Relation attribute | `data.relApplicationToITComponent[0]?.usageType` |
| Relation calc — target fact sheet | `data.factSheet.fieldKey` (uppercase `factSheet`) |
| Relation calc — source fact sheet | `data.fromFactSheet.fieldKey` |
| Relation calc — NA fields | `data.factSheet.naFields` |

### Common relation attributes

Some relations carry their own fields directly on the edge object (not on `factSheet`):

| Relation | Attribute | Access |
|---|---|---|
| Application → ITComponent | `obsolescenceRiskStatus` | `rel[i].obsolescenceRiskStatus` |
| Application → ITComponent | `riskTargetDate` | `rel[i].riskTargetDate` |
| Application → ITComponent | `usageType` | `rel[i].usageType` |
| Interface relations | `dataFlowDirection` | `rel[i].dataFlowDirection` |

```js
// Example: count by relation attribute
const relations = data.relApplicationToITComponent ?? [];
const usedCount = relations.filter(r => r.usageType === "used").length;
```

---

## Return value rules

Match the target field's type confirmed from the workspace meta model:

| Target field type | JavaScript return |
|---|---|
| `Double` / `Integer` | `number` (or `null`) |
| `String` / `External ID` | `string` (or `null`) |
| `Single Select` | one exact allowed technical key, or `null` |
| `Multiple Select` | `string[]` of allowed technical keys, `[]`, or `null` |

- `return null` — clears the field value (use when the intent is to explicitly reset it)
- `return undefined` — valid for every target field type; leaves the field unchanged, so use it when there is no meaningful value to write
- For `Single Select`/`Multiple Select`: never invent values outside the confirmed enum. If no
  allowed value reasonably represents the computed result, return `undefined` to leave the field
  unchanged, or `null` to explicitly clear it. For `Multiple Select`, `[]` and `null` both clear
  the field — both are valid.
- If the user requests a return format incompatible with the target field type, explain the
  mismatch and ask them to choose a compatible field or adjust the format.

### Cannot target

These field categories cannot be targeted by calculations:

- Base fields (`id`, `name`, `type`, `rev`, etc.) — read-only
- `lifecycle` — managed separately
- Tags — use Automations for tag changes
- Relations — cannot be modified via calculations
- Subscriptions — cannot be modified via calculations
- Fields with the `lx` prefix — reserved for LeanIX default fields

Only one calculation can target each field. A second calculation targeting the same
`(factSheetType, fieldKey)` fails with a 409 Conflict.

---

## Safety rules

- Use `?.` optional chaining on all nested property access
- Use `?? defaultValue` (nullish coalescing) rather than `|| defaultValue` when `0` and `""` are valid values
- Guard relation arrays before iterating: `const rels = data.relName ?? [];`
- Guard against division by zero when dividing by a relation count or array length
- Do not throw intentionally — return `undefined` (leave unchanged) or `null` (clear) instead
- Filter nulls before aggregating: `.filter(v => v != null)`

### Safe null handling patterns

```js
// Guard relation array
const relations = data.relName ?? [];

// Nullish coalescing for fields where 0 is valid
const cost = data.annualCost ?? 0;

// Optional chaining for nested access
const phase = data.lifecycle?.currentPhase;
const relatedField = relations[0]?.factSheet?.fieldKey;

// Filter nulls before reduce
const values = relations.map(r => r.factSheet?.score).filter(v => v != null);
const total = values.reduce((a, b) => a + b, 0);
```

---

## Naming convention

Follow the `[Category] Descriptive Name` pattern:

| Category | Use for | Example |
|---|---|---|
| `[Count]` | Counting relations | `[Count] Active IT Components` |
| `[Sum]` | Summing numeric values | `[Sum] Annual Costs` |
| `[Avg]` | Averaging values | `[Avg] Risk Score` |
| `[MinMax]` | Finding extremes | `[MinMax] Earliest EOL` |
| `[Status]` | Status derivation | `[Status] Risk Level` |
| `[Score]` | Scoring calculations | `[Score] Data Completeness` |
| `[Date]` | Date calculations | `[Date] Days to EOL` |
| `[Text]` | String operations | `[Text] Display Label` |
| `[Collect]` | Multi-select collection | `[Collect] Provider Types` |
| `[Flag]` | Boolean/flag derivation | `[Flag] Needs Review` |
| `[Default]` | Default value logic | `[Default] Effective Criticality` |

### Description format

When setting a description on the calculation, use this structure:

```
Calculates: {what the field represents}

Sources: {fields and relations used}

Logic: {brief explanation of the calculation}
```

Example:
```
Calculates: Number of linked IT Components in active lifecycle

Sources: relApplicationToITComponent, lifecycle.currentPhase on related ITCs

Logic: Counts relations where the related ITC lifecycle phase is 'active'
```

### Field naming alignment

Calculation names should reflect their target field:

| Target field | Calculation name |
|---|---|
| `itcCount` | `[Count] Linked IT Components` |
| `totalITCCost` | `[Sum] Total IT Component Costs` |
| `techDebtScore` | `[Score] Technical Debt Index` |
| `daysToEOL` | `[Date] Days Until EOL` |
| `providerTypes` | `[Collect] Provider Types` |

---

## Common aggregation patterns

```js
// Count with filter
const relations = data.relApplicationToITComponent ?? [];
const activeCount = relations.filter(
  r => r.factSheet?.lifecycle?.currentPhase === "active"
).length;

// Sum with default
const totalCost = relations
  .map(r => r.factSheet?.annualCost ?? 0)
  .reduce((sum, cost) => sum + cost, 0);

// Average (guard empty)
const values = relations.map(r => r.factSheet?.score).filter(v => v != null);
const avg = values.length > 0 ? values.reduce((a, b) => a + b, 0) / values.length : null;

// Collect unique values
const categories = [...new Set(
  relations.map(r => r.factSheet?.category).filter(Boolean)
)];

// Worst-case from ordered priority list
const PRIORITY = ["critical", "high", "medium", "low"];
const statuses = relations.map(r => r.factSheet?.status).filter(Boolean);
const worst = PRIORITY.find(p => statuses.includes(p)) ?? null;
```

---

## Related references

- `examples.md` — 20 finished examples covering all common patterns
