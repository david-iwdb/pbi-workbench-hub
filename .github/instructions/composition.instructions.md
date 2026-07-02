# Composition Workflow — Building Dashboards from Hub Collections

## When to Use This

You want to compose a complete dashboard using workflow functions from the hub.

**See also:** [pbi-transform-language.instructions.md](../../../pbi-workbench/.github/instructions/pbir-transform-language.instructions.md) in pbi-workbench — defines the core workflow pattern and schema validation architecture.

---

## Core Pattern: Workflows as Pure Python Functions

Hub provides **reusable workflow functions** in `pbip-projects/workflows/`.

All hub workflows follow the **pbi-workbench pattern**:
- Pure Python functions (no side effects)
- Take schema-validated parameters
- Compose primitives from `pbi_workbench` package
- Patch JSON snippets within primitives
- Validate at each step (deterministic feedback)
- Lock to schema versions at build time
- Return modified page/report state

**Reference:** See [pbir-transform-language.instructions.md](../../../pbi-workbench/.github/instructions/pbir-transform-language.instructions.md) for the full pattern rationale.

---

## How Hub Workflows Call pbi-workbench Primitives

Each workflow in the hub **imports and uses pbi-workbench primitives**:

```python
# pbip-projects/workflows/private/kpi_dashboard.py

from pbi_workbench.primitives import Page, Visual  # ← From pbi-workbench
from pbi_workbench.pbir_requirements.patterns.bookmarks.test_bookmark_creation import (
    verify_bookmark_created  # ← Validation harness from pbi-workbench
)

SCHEMA_VERSIONS = {
    "visualContainer": "2.7.0",
    "page": "2.1.0",
}

def kpi_dashboard(pbir_state: dict, kpi_1_measure: str, ...) -> dict:
    """Compose KPI dashboard with bookmarks."""
    
    # 1. Create and validate each visual using pbi-workbench primitives
    visual = Visual({
        "name": "KPI Card 1",
        "config": {"position": {"x": 20, "y": 120, "width": 440, "height": 160}},
        "dataRoles": [{"name": "Values", "querySources": [kpi_1_measure]}]
    })
    visual.validate()  # ← Schema oracle from pbi-workbench
    pbir_state["visuals"]["kpi_card_1"] = visual.state
    
    # 2. Call validation harness to verify requirements
    result = verify_bookmark_created(pbir_state, "Sales Dashboard")
    if not result["success"]:
        raise ValueError(f"Bookmark validation failed: {result['missing']}")
    
    # 3. Validate entire page
    Page(pbir_state).validate()  # ← Final schema check
    
    return pbir_state
```

**Key integration points:**
- `pbi_workbench.primitives` — Visual, Page, Report classes
- `pbi_workbench.pbir_requirements.patterns` — Validation harnesses (callable functions)
- All validation uses pbi-workbench's schema oracle

---

## Step 1: Find a Workflow

Look in `pbip-projects/workflows/public/` or `pbip-projects/workflows/private/`:

```bash
pbip-projects/workflows/public/
├── kpi_dashboard.py
├── trend_analysis.py
├── financial_summary.py
└── sales_funnel.py
```

Each workflow is a pure Python function with:
- `SCHEMA_VERSIONS = {...}` — locked to specific schema versions
- Function signature with field parameters
- Docstring with `Raises: ValidationError`

---

## Step 2: Call the Workflow

Import and call with your field mappings:

```python
import json
from pathlib import Path
from pbip_projects.workflows.private.kpi_dashboard import kpi_dashboard

# Load your page state
with open("pbip-projects/my-project/Report/definition.pbir.json") as f:
    pbir_state = json.load(f)
    page = pbir_state["sections"][0]

# Call workflow
modified_page = kpi_dashboard(
    pbir_state=page,
    kpi_1_measure="sales.Total Revenue",
    kpi_2_measure="sales.Total Profit",
    trend_measure="sales.Revenue Trend",
    filter_field="geography.Region"
)

# Page is now validated and ready to copy
```

---

## Step 3: Copy & Paste

Copy the modified page to clipboard and paste into Power BI Desktop:

```powershell
# Use clipboard-helper skill
.\scripts\copy-to-clipboard.ps1 -JsonObject $page
```

Workflow succeeds because:
- ✅ All visuals validated against pbi-workbench schemas
- ✅ All field bindings valid
- ✅ All positions calculated
- ✅ Bookmarks and filters ready

**See also:** [clipboard-helper](../../../pbi-workbench/.github/skills/clipboard-helper/SKILL.md) skill for PowerShell utilities.

---

## Tips & Best Practices

### Validate Before Copying

Always check the workflow output before pasting:

```python
from pbi_workbench.primitives import Page

# Validate before copying
try:
    Page(modified_page).validate()
    print("✓ Page is valid. Safe to copy.")
except Exception as e:
    print(f"✗ Validation failed: {e}")
```

### Create Custom Workflows

If you need a workflow that doesn't exist:

```python
# pbip-projects/workflows/private/my_custom_pattern.py

from pbi_workbench.primitives import Page, Visual

SCHEMA_VERSIONS = {
    "visualContainer": "2.7.0",
    "page": "2.1.0",
}

def my_custom_pattern(pbir_state: dict, **params) -> dict:
    \"\"\"Custom workflow with your specific layout and logic.\"\"\"
    
    # Create visuals by patching JSON
    for visual_id, config in create_my_visuals(**params):
        pbir_state["visuals"][visual_id] = config
        Visual(pbir_state["visuals"][visual_id]).validate()
    
    # Validate entire page
    Page(pbir_state).validate()
    
    return pbir_state
```

Then import and use:

```python
from pbip_projects.workflows.private.my_custom_pattern import my_custom_pattern

modified_page = my_custom_pattern(page_state, **your_params)
```

---

## Troubleshooting

**"Visuals didn't appear when I pasted"**
- Check that workflow returned valid PBIR JSON
- Verify all visual positions are numeric
- Verify visualType matches canonical Power BI names

**"Fields show as errors after pasting"**
- Confirm field references use correct table.column format
- Check that semantic model has those fields
- Verify querySources in dataRoles match exactly

**"Bookmarks don't work"**
- Ensure bookmarks reference existing visual IDs
- Verify slicer_state uses exact visual names
- Check that bookmark structure matches PBIR schema

### Workflow 3: Add Measures to Model
```
1. Load schema from pbip-projects/my-project/
2. Read TMDL spec from hub/best-practices/public/model/
3. Generate additional measures with pbi-workbench helpers
4. Copy TMDL to clipboard
5. User pastes into Power BI Desktop Model view
```

---

## Error Handling

**"Component not found"**
→ Check `hub/components/public/` — component might be in `private/` (not yet shared)

**"Field reference invalid"**
→ Check schema: `load_schema()` should list available tables/columns

**"Visuals didn't paste"**
→ Check JSON structure, validate against PBIR format

**"Style didn't apply"**
→ Check theme file exists in `hub/styles/public/` and is valid YAML

---

## Tips

✅ **Always test components in isolation first** — render one, apply style, validate before composing multiple.

✅ **Load schema early** — verify field references before rendering, saves iteration time.

✅ **Use PBIP projects for ground truth** — compare your composed output against a reference PBIP you built in Desktop.

✅ **Name your composed JSON files** — e.g., `kpi-dashboard-final.json`, helps track what you're working on.

✅ **Keep a log of successful compositions** — document which component + style combinations work well, reuse them.

❌ **Don't compose without rendering** — always use pbi-workbench helpers, not manual JSON editing.

❌ **Don't use private/ components** — public/ only (private/ is for development).

❌ **Don't forget validation** — check field references against schema before pasting.
