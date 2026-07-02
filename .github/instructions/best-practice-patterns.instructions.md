# Best-Practice Patterns — Common Report Scenarios

## What is a Pattern?

A **pattern** is a reusable, schema-validated workflow function that solves a common reporting scenario.

**Pattern = Pure Python Function** stored in `pbip-projects/workflows/{public,private}/`

Patterns follow the architecture defined in [pbir-transform-language.instructions.md](../../../pbi-workbench/.github/instructions/pbir-transform-language.instructions.md) and use primitives from pbi-workbench.

**Examples:**
- `kpi_dashboard.py` — KPI cards + trend lines + slicer + bookmarks
- `trend_analysis.py` — Time-series comparison with date range filter
- `financial_summary.py` — Income statement layout with measures
- `sales_funnel.py` — Multi-stage funnel + conversion tracking

---

## Pattern Structure

Each pattern file contains:

```python
# pbip-projects/workflows/private/[pattern_name].py

SCHEMA_VERSIONS = {
    "visualContainer": "2.7.0",
    "page": "2.1.0",
}

def pattern_function(
    pbir_state: dict,
    param1: str,
    param2: str,
    ...
) -> dict:
    """
    [Description of what this pattern does]
    
    Parameters:
      pbir_state: Page-level PBIR dict
      param1, param2, ...: Field references from semantic model
    
    Returns:
      Modified pbir_state (validated against schema)
    
    Raises:
      ValidationError: If page fails schema validation
    """
    # Implementation patches JSON snippets using pbi-workbench primitives
    # and validates at each step
```

**Key properties:**
- Pure function (deterministic, no side effects)
- Imports from `pbi_workbench.primitives` (Visual, Page, etc.)
- Patches JSON snippets within visuals (position, dataRoles, etc.)
- Validates using pbi-workbench schema validation
- Schema-locked (`SCHEMA_VERSIONS`)
- Parameterized for field flexibility

**See:** [pbi-transform-language.instructions.md](../../../pbi-workbench/.github/instructions/pbir-transform-language.instructions.md) for the detailed pattern rationale and implementation guide.

---

## How to Use a Pattern

### Step 1: Find Your Scenario

Browse `pbip-projects/workflows/public/` for patterns matching your use case:

```
kpi_dashboard.py           — Executive summary (KPI cards + trend + slicer)
trend_analysis.py          — Time-series comparison
financial_summary.py       — Income statement layout
sales_funnel.py            — Conversion tracking
```

### Step 2: Call the Workflow

See [composition.instructions.md](composition.instructions.md) for full details. Briefly:

```python
from pbip_projects.workflows.public.kpi_dashboard import kpi_dashboard

# Workflow is a pure function that takes parameters and returns modified page state
modified_page = kpi_dashboard(
    pbir_state=page,
    kpi_1_measure="sales.Total Revenue",
    # ... other parameters
)
```

### Step 3: Copy & Paste

Copy the modified page to clipboard and paste into Power BI Desktop (Ctrl+V).

---

## Available Hub Patterns (Examples)

| Pattern | File | Use Case |
|---------|------|----------|
| KPI Dashboard | `pbip-projects/workflows/public/kpi_dashboard.py` | Executive summary with perspective bookmarks |
| Trend Analysis | `pbip-projects/workflows/public/trend_analysis.py` | Time-series with comparison and date range filter |
| Financial Summary | `pbip-projects/workflows/public/financial_summary.py` | P&L / Income statement view |
| Sales Funnel | `pbip-projects/workflows/public/sales_funnel.py` | Conversion tracking across stages |
| Customer Dashboard
- **File:** `pbip-projects/workflows/public/customer_dashboard.py`
- **Use case:** Customer acquisition + retention + lifetime value
- **Takes:** Customer ID, acquisition date, churn date, LTV measure
- **Creates:** Customer count card + acquisition trend + churn rate + cohort table

---

## Creating a New Pattern

### Step 1: Reverse Engineer from User Edits (Reverse Compiler)

See `pbi-workbench/.github/instructions/pbir-transform-language.instructions.md`

1. User creates a reference page in Power BI Desktop
2. User exports `before.pbir` and `after.pbir` snapshots
3. RE Agent diffs snapshots
4. RE Agent extracts atomic operations
5. RE Agent generates YAML test specs
6. Developer implements C# transforms
7. Agent wraps C# in Python workflow function

### Step 2: Extract to Python Workflow

Once transforms are validated:

```python
# pbip-projects/workflows/private/my_new_pattern.py

from pbi_workbench.primitives import Page, Visual

SCHEMA_VERSIONS = {
    "visualContainer": "2.7.0",
    "page": "2.1.0",
}

def my_new_pattern(pbir_state: dict, **params) -> dict:
    \"\"\"Pattern discovered from user's Desktop edits.\"\"\"
    
    # Create visuals by patching JSON snippets
    for visual_id, config in build_visuals(**params):
        pbir_state["visuals"][visual_id] = config
        Visual(pbir_state["visuals"][visual_id]).validate()
    
    # Create bookmarks/interactions
    pbir_state["bookmarks"] = build_bookmarks(**params)
    
    # Validate entire page
    Page(pbir_state).validate()
    
    return pbir_state
```

### Step 3: Test Against Schema

All steps must validate:
- ✅ Each visual against visualContainer schema
- ✅ Each bookmark against bookmarks schema
- ✅ Entire page against page schema

### Step 4: Publish to Hub

Move from `private/` → `public/` when ready to share:

```bash
git mv pbip-projects/workflows/private/my_new_pattern.py \
        pbip-projects/workflows/public/my_new_pattern.py

# Add PR description explaining:
# - Use case
# - Parameters accepted
# - Schema versions locked
# - Ground-truth reference (if available)
```

Build an example PBIP file in `pbip-projects/` showing the pattern in action.

### Step 4: Document

Create `[pattern-name].README.md` explaining:
- When to use this pattern
- What fields are required
- Customization options
- Examples

### Step 5: Move to Public & Open PR

```
cp hub/best-practices/private/report/[pattern].yaml hub/best-practices/public/report/[pattern].yaml
```

Open PR, get approved, merged!

---

## Best Practices

✅ **Clear naming** — `kpi_dashboard`, `trend_analysis`, not `report_1`

✅ **Field expectations** — Document required measures/dimensions in docstring

✅ **Schema versions** — Always lock to specific versions with `SCHEMA_VERSIONS = {...}`

✅ **Validation at every step** — Call `.validate()` on visuals and page

✅ **Pure functions** — No side effects, deterministic outputs

---

## Integration with pbi-workbench

Hub patterns rely on pbi-workbench for:

| Component | From pbi-workbench | Used in Hub |
|-----------|-------------------|-------------|
| **Primitives** | `pbi_workbench.primitives` (Visual, Page, Report) | Pattern implementations import and use these |
| **Validation** | `pbi_workbench.pbir_requirements.patterns.test_*` | Validation harnesses called during pattern execution |
| **Schema Validation** | `pbi_workbench.schemas` | `.validate()` method on primitives |
| **Field Mapping** | `pbi_workbench.decomposed_schema` | Pattern parameters reference table.field |

Patterns **never** define primitives or validation logic—they **compose** pbi-workbench components.

See [composition.instructions.md](composition.instructions.md) for integration details.
