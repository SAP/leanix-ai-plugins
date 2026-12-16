<!-- GENERATED from agentic-chat skills/calculations — do not edit here.
     Edit the source (or skill.plugins.patch.md) in agentic-chat and run `npm run publish-calculations-skill`. -->

# Calculation Examples

Finished calculation scripts for all common patterns.

**JavaScript Version:** ECMAScript 2024 (ES15)  
**Rules:** Synchronous only. No async/await, no fetch(), no imports. Return a single value matching the target field type.

> **These examples use illustrative field and relation names.** Before using any example, discover your workspace's actual names via `mcp__leanix__get_workspace_context` with `include_meta_model=true`, `include_all_fields=true`, and `fact_sheet_types` set to the relevant fact sheet type.

---

## Data Access Cheatsheet

```javascript
// Direct field on the fact sheet
data.someField

// Lifecycle
data.lifecycle.currentPhase        // "plan" | "phaseIn" | "active" | "phaseOut" | "endOfLife"
data.lifecycle.active              // "YYYY-MM-DD" start date of active phase (or undefined)
data.lifecycle.endOfLife           // "YYYY-MM-DD" start date of endOfLife phase (or undefined)

// Relation array (always an array — no .edges/.node)
data.relApplicationToITComponent   // ITComponent[]

// Field on a related fact sheet
rel.factSheet.someField            // capital S

// Field on the relation edge itself (not the fact sheet)
rel.someRelationAttribute

// Hierarchy
data.relToChild                    // child fact sheets
data.relToParent                   // parent fact sheets
```

---

## 1. Sum Two Fields

**Pattern:** Direct field arithmetic — no relations needed.  
**Fact Sheet Type:** Initiative  
**Target Field Type:** Double

```javascript
export function main() {
    if (data.budgetCapEx == null || data.budgetOpEx == null) {
        return null;
    }
    return data.budgetCapEx + data.budgetOpEx;
}
```

---

## 2. Count Relations

**Pattern:** How many related fact sheets exist.  
**Fact Sheet Type:** Application  
**Target Field Type:** Integer

```javascript
export function main() {
    return data.relApplicationToITComponent.length;
}
```

---

## 3. Count Two Relation Types

**Pattern:** Sum the lengths of two relation arrays.  
**Fact Sheet Type:** Application  
**Target Field Type:** Integer

```javascript
export function main() {
    const consumed = data.relConsumerApplicationToInterface.length;
    const provided = data.relProviderApplicationToInterface.length;
    return consumed + provided;
}
```

---

## 4. Count Relations with Lifecycle Filter

**Pattern:** Count only relations whose related fact sheet is in a specific lifecycle phase.  
**Fact Sheet Type:** Application  
**Target Field Type:** Integer

```javascript
export function main() {
    let count = 0;
    for (const itc of data.relApplicationToITComponent) {
        if (itc.factSheet.lifecycle?.currentPhase === "active") {
            count++;
        }
    }
    return count;
}
```

---

## 5. Sum a Field from Related Fact Sheets

**Pattern:** Sum a numeric field across all related fact sheets.  
**Fact Sheet Type:** Application  
**Target Field Type:** Double

```javascript
export function main() {
    let total = 0;
    for (const itc of data.relApplicationToITComponent) {
        if (itc.factSheet.annualCost != null) {
            total += itc.factSheet.annualCost;
        }
    }
    return total;
}
```

---

## 6. Sum a Field from Relations (Lifecycle Filter)

**Pattern:** Sum a field from related fact sheets, but only those in a specific lifecycle phase.  
**Fact Sheet Type:** BusinessCapability  
**Target Field Type:** Double

```javascript
export function main() {
    let cost = 0;
    for (const app of data.relBusinessCapabilityToApplication) {
        if (app.factSheet.lifecycle?.currentPhase === "active") {
            cost += app.factSheet.applicationTCO ?? 0;
        }
    }
    return cost;
}
```

---

## 7. Sum a Field on the Relation Edge

**Pattern:** Access a field that lives on the relation itself (not on the related fact sheet).  
**Fact Sheet Type:** Application  
**Target Field Type:** Integer

```javascript
// numberOfUsers is a field on the relation edge, not on the Organization fact sheet
export function main() {
    let total = 0;
    for (const rel of data.relApplicationToOrganization) {
        if (rel.numberOfUsers != null) {
            total += rel.numberOfUsers;
        }
    }
    return total;
}
```

---

## 8. Average a Field from Related Fact Sheets

**Pattern:** Calculate the mean of a numeric field across related fact sheets.  
**Fact Sheet Type:** Application  
**Target Field Type:** Double

```javascript
export function main() {
    let sum = 0;
    let count = 0;
    for (const itc of data.relApplicationToITComponent) {
        if (itc.factSheet.riskScore != null) {
            sum += itc.factSheet.riskScore;
            count++;
        }
    }
    if (count === 0) {
        return null;
    }
    return sum / count;
}
```

---

## 9. Weighted Score from Multiple Fields

**Pattern:** Map qualitative fields to numbers, apply weights, return a score.  
**Fact Sheet Type:** ITComponent  
**Target Field Type:** Double

```javascript
export function main() {
    if (data.stability == null || data.maintainability == null || data.security == null) {
        return null;
    }
    const scoring = {
        best: 100,
        aboveAverage: 75,
        average: 50,
        belowAverage: 25,
        worst: 0,
    };
    const weights = {
        stability: 1,
        maintainability: 1,
        security: 2,
    };
    const stabilityScore = scoring[data.stability];
    const maintainabilityScore = scoring[data.maintainability];
    const securityScore = scoring[data.security];
    if (stabilityScore == null || maintainabilityScore == null || securityScore == null) {
        return null;
    }
    const totalWeight = weights.stability + weights.maintainability + weights.security;
    const score = (
        weights.stability * stabilityScore +
        weights.maintainability * maintainabilityScore +
        weights.security * securityScore
    ) / totalWeight;
    return score;
}
```

---

## 10. Map Field Value to a Different Enum (Status Derivation)

**Pattern:** Translate one Single Select value to another using a mapping table.  
**Fact Sheet Type:** Application  
**Target Field Type:** Single Select

```javascript
export function main() {
    const mapping = {
        missionCritical: "critical",
        businessCritical: "critical",
        businessOperational: "important",
        administrativeService: "standard",
    };
    return mapping[data.businessCriticality] ?? null;
}
```

---

## 11. Map Lifecycle Phase to a Flag

**Pattern:** Convert lifecycle phase to a simplified status field.  
**Fact Sheet Type:** Application  
**Target Field Type:** Single Select

```javascript
export function main() {
    const mapping = {
        plan: "transitioning",
        phaseIn: "transitioning",
        active: "active",
        phaseOut: "deprecated",
        endOfLife: "deprecated",
    };
    return mapping[data.lifecycle?.currentPhase] ?? null;
}
```

---

## 12. Worst Case from Relations

**Pattern:** Return the most severe status found across all related fact sheets.  
**Fact Sheet Type:** Application  
**Target Field Type:** Single Select

```javascript
export function main() {
    // Priority order: worst first
    const priority = ["blocked", "atRisk", "onTrack"];

    const statuses = new Set();
    for (const rel of data.relApplicationToInitiative) {
        if (rel.factSheet.status != null) {
            statuses.add(rel.factSheet.status);
        }
    }
    if (statuses.size === 0) {
        return null;
    }
    for (const status of priority) {
        if (statuses.has(status)) {
            return status;
        }
    }
    return null;
}
```

---

## 13. Best Case from Relations

**Pattern:** Return the best value found across all related fact sheets.  
**Fact Sheet Type:** Application  
**Target Field Type:** Single Select

```javascript
export function main() {
    // Priority order: best first
    const priority = ["platinum", "gold", "silver", "bronze"];

    const ratings = new Set();
    for (const rel of data.relApplicationToProvider) {
        if (rel.factSheet.rating != null) {
            ratings.add(rel.factSheet.rating);
        }
    }
    if (ratings.size === 0) {
        return null;
    }
    for (const rating of priority) {
        if (ratings.has(rating)) {
            return rating;
        }
    }
    return null;
}
```

---

## 14. Maturity Gap (Enum Comparison)

**Pattern:** Compare two enum fields by mapping them to a numeric scale, return a category string.  
**Fact Sheet Type:** Application  
**Target Field Type:** Single Select

```javascript
export function main() {
    if (data.targetMaturity == null || data.currentMaturity == null) {
        return null;
    }
    const scale = {
        adhoc: 1,
        repeatable: 2,
        defined: 3,
        managed: 4,
        optimized: 5,
    };
    const targetScore = scale[data.targetMaturity];
    const currentScore = scale[data.currentMaturity];
    if (targetScore == null || currentScore == null) {
        return null;
    }
    const gap = targetScore - currentScore;
    if (gap <= 0) return "none";
    if (gap === 1) return "low";
    if (gap === 2) return "medium";
    if (gap === 3) return "high";
    return "veryHigh";
}
```

---

## 15. Days Until a Lifecycle Phase

**Pattern:** Calculate how many days until (or since) a lifecycle phase date.  
**Fact Sheet Type:** Application  
**Target Field Type:** Integer

```javascript
export function main() {
    // lifecycle.endOfLife is the start date of the endOfLife phase as "YYYY-MM-DD"
    if (data.lifecycle?.endOfLife == null) {
        return null;
    }
    const today = new Date();
    const eolDate = new Date(data.lifecycle.endOfLife);
    if (Number.isNaN(eolDate.getTime())) {
        return null;
    }
    const todayUtc = Date.UTC(today.getUTCFullYear(), today.getUTCMonth(), today.getUTCDate());
    const eolUtc = Date.UTC(eolDate.getUTCFullYear(), eolDate.getUTCMonth(), eolDate.getUTCDate());
    return Math.round((eolUtc - todayUtc) / (1000 * 60 * 60 * 24));
}
```

---

## 16. Earliest EOL Across Related Fact Sheets

**Pattern:** Find the minimum days-to-EOL across all relations, to surface the soonest expiry.  
**Fact Sheet Type:** Application  
**Target Field Type:** Integer

```javascript
export function main() {
    const today = new Date();
    const todayUtc = Date.UTC(today.getUTCFullYear(), today.getUTCMonth(), today.getUTCDate());

    let minDays = null;
    for (const itc of data.relApplicationToITComponent) {
        const eolDate = itc.factSheet.lifecycle?.endOfLife;
        if (eolDate == null) {
            continue;
        }
        const d = new Date(eolDate);
        if (Number.isNaN(d.getTime())) {
            continue;
        }
        const dUtc = Date.UTC(d.getUTCFullYear(), d.getUTCMonth(), d.getUTCDate());
        const days = Math.round((dUtc - todayUtc) / (1000 * 60 * 60 * 24));
        if (minDays == null || days < minDays) {
            minDays = days;
        }
    }
    return minDays;
}
```

---

## 17. Collect Unique Values into Multi-Select

**Pattern:** Gather a field from all related fact sheets, deduplicate, return as an array.  
**Fact Sheet Type:** Application  
**Target Field Type:** Multiple Select

```javascript
export function main() {
    const categories = new Set();
    for (const itc of data.relApplicationToITComponent) {
        if (itc.factSheet.category != null) {
            categories.add(itc.factSheet.category);
        }
    }
    if (categories.size === 0) {
        return null;
    }
    return [...categories];
}
```

---

## 18. Build a URL from a Field

**Pattern:** Concatenate a static base URL with a fact sheet field.  
**Fact Sheet Type:** Any  
**Target Field Type:** String

```javascript
export function main() {
    if (data.externalId == null) {
        return null;
    }
    return "https://www.external-system.com/" + encodeURIComponent(data.externalId);
}
```

---

## 19. Rollup from Child Fact Sheets (Hierarchy)

**Pattern:** Aggregate across child fact sheets using `relToChild`.  
**Fact Sheet Type:** BusinessCapability  
**Target Field Type:** Single Select

```javascript
export function main() {
    const scale = {
        adhoc: 1,
        repeatable: 2,
        defined: 3,
        managed: 4,
        optimized: 5,
    };
    const reverse = ["adhoc", "repeatable", "defined", "managed", "optimized"];

    let minScore = null;
    for (const child of data.relToChild) {
        const maturity = child.factSheet.currentMaturity;
        if (maturity == null) {
            continue;
        }
        const score = scale[maturity];
        if (score == null) {
            continue;
        }
        if (minScore == null || score < minScore) {
            minScore = score;
        }
    }
    if (minScore == null) {
        return null;
    }
    return reverse[minScore - 1];
}
```

---

## 20. Completeness Score

**Pattern:** Check how many required fields and relations are filled, return a percentage.  
**Fact Sheet Type:** Application  
**Target Field Type:** Double

```javascript
export function main() {
    const checks = [
        data.description != null && data.description !== "",
        data.businessCriticality != null,
        data.lifecycle?.currentPhase != null,
        data.relApplicationToBusinessCapability.length > 0,
        data.relApplicationToITComponent.length > 0,
    ];
    const filled = checks.filter(Boolean).length;
    return Math.round((filled / checks.length) * 100);
}
```

---

## Pattern Quick Reference

| Goal | Example |
|------|---------|
| Sum two fields | #1 |
| Count relations | #2 |
| Count two relation types | #3 |
| Count relations with lifecycle filter | #4 |
| Sum field from related fact sheets | #5 |
| Sum with lifecycle filter | #6 |
| Sum field on the relation edge itself | #7 |
| Average field from relations | #8 |
| Weighted score from multiple fields | #9 |
| Map one enum to another | #10 |
| Lifecycle phase → simplified flag | #11 |
| Worst case across relations | #12 |
| Best case across relations | #13 |
| Compare two enums (gap) | #14 |
| Days until lifecycle phase | #15 |
| Earliest EOL across relations | #16 |
| Collect unique values (multi-select) | #17 |
| Build URL from field | #18 |
| Rollup from child fact sheets | #19 |
| Completeness percentage | #20 |
