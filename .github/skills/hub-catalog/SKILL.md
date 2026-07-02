---
scope: "hub-end-user"
skill_type: "domain_knowledge"
triggers:
  - "browse components"
  - "show available styles"
  - "what workflows exist"
  - "find a pattern"
  - "search the hub"
  - "what can i use"
  - "list components"
---

# hub-catalog SKILL — Browse & Search Hub Collections

**Purpose:** Explore what's available in pbi-workbench-hub and understand what you can compose.

**Use this when:** User wants to discover, browse, or search available components, styles, patterns, or workflows.

---

## Quick Access

### Available Collections

```
hub/
├── best-practices/public/        ← Report design patterns
├── components/public/            ← Reusable multi-visual blueprints
├── styles/public/                ← Theme presets & color palettes
└── workflows/public/             ← Composition recipes
```

---

## Command 1: List All Components

**Query:** "What components are available?"

**Action:**
```bash
ls -la c:\Projects\pbi-workbench-hub\hub\components\public\
```

**Typical output:**
```
├── kpi-card-grid/
├── trend-line/
├── slicer-chart-row/
├── country-slicer/
└── [more components...]
```

**Then show metadata:**
```python
import json

components = {
    "kpi-card-grid": {
        "visuals": 4,
        "field_roles": ["Values", "Values2", "Values3", "Values4"],
        "use_case": "Display 4 KPIs side-by-side",
        "author": "[contributor name]"
    },
    "trend-line": {
        "visuals": 2,
        "field_roles": ["Category", "Values"],
        "use_case": "Time series with optional comparison",
        "author": "[contributor name]"
    },
    # ... more components
}

for name, meta in components.items():
    print(f"{name}: {meta['use_case']}")
```

---

## Command 2: List All Styles

**Query:** "What themes are available?"

**Action:**
```bash
ls -la c:\Projects\pbi-workbench-hub\hub\styles\public\
```

**Typical output:**
```
├── corporate-blue.yaml
├── vibrant-pastels.yaml
├── monochrome-print.yaml
└── [more styles...]
```

**Then show summary:**
```python
import yaml

styles = {
    "corporate-blue": {
        "palette": ["#003366", "#E8F0F7", "#0055CC"],
        "typography": "Segoe UI, professional",
        "use_case": "Business dashboards, executive reports",
        "author": "[contributor name]"
    },
    "vibrant-pastels": {
        "palette": ["#FF6B6B", "#FFD93D", "#6BCB77"],
        "typography": "Modern sans-serif",
        "use_case": "Marketing dashboards, creative projects",
        "author": "[contributor name]"
    },
    # ... more styles
}

for name, meta in styles.items():
    print(f"{name}: {meta['use_case']}")
```

---

## Command 3: List All Patterns

**Query:** "What report patterns exist?"

**Action:**
```bash
ls -la c:\Projects\pbi-workbench-hub\hub\best-practices\public\report\
```

**Typical output:**
```
├── kpi-dashboard.yaml
├── trend-analysis.yaml
├── financial-summary.yaml
├── sales-funnel.yaml
└── [more patterns...]
```

**Then show purpose:**
```python
import yaml

patterns = {}
for pattern_file in ["kpi-dashboard.yaml", "trend-analysis.yaml", ...]:
    with open(f"hub/best-practices/public/report/{pattern_file}") as f:
        pattern = yaml.safe_load(f)
        patterns[pattern["name"]] = {
            "description": pattern["description"],
            "use_cases": pattern["use_cases"],
            "components": pattern["layout"]["sections"],
            "recommended_style": pattern.get("recommended_style")
        }

for name, meta in patterns.items():
    print(f"{name}: {meta['description']}")
    print(f"  Use cases: {meta['use_cases']}")
```

---

## Command 4: List Workflows

**Query:** "What workflows are available?"

**Action:**
```bash
ls -la c:\Projects\pbi-workbench-hub\hub\workflows\public\
```

**Typical output:**
```
├── build-kpi-dashboard.instructions.md
├── apply-theme-to-layout.instructions.md
├── migrate-fields.instructions.md
└── [more workflows...]
```

---

## Command 5: Search by Name

**Query:** "Find components with 'chart' in the name"

**Action:**
```bash
ls c:\Projects\pbi-workbench-hub\hub\components\public\ | grep -i "chart"
```

**Result:**
```
├── trend-line/
├── slicer-chart-row/
└── [more chart-related components]
```

---

## Command 6: Search by Use Case

**Query:** "What can I use to display KPIs?"

**Action:**
```python
import json

# Search all components for "KPI" in description
components = {
    "kpi-card-grid": "Display 4 KPIs side-by-side",
    "trend-line": "Time series with comparison",
    "slicer-chart-row": "Slicer + chart layout",
    # ... more
}

matching = [name for name, desc in components.items() if "KPI" in desc.upper()]
print(f"Found {len(matching)} components:")
for name in matching:
    print(f"  - {name}")
```

**Result:**
```
Found 1 component:
  - kpi-card-grid
```

---

## Command 7: Show Component Details

**Query:** "Tell me about the slicer-chart-row component"

**Action:**
```bash
cat c:\Projects\pbi-workbench-hub\hub\components\public\slicer-chart-row\README.md
```

**Shows:**
```
# Slicer-Chart Row
Slicer control + chart side-by-side.

## Use Cases
- User selects country, chart updates
- User picks region, chart shows details
- Any "filter + detail" scenario

## Field Roles
- SlicerValues: Field to filter by
- Category: X-axis data
- MainValue: Y-axis data

## Customization
- Change slicer width (currently 150px)
- Chart can be line, area, or column
- Add secondary measure as second Y-axis
```

---

## Command 8: Show Style Details

**Query:** "Show me the corporate-blue theme colors"

**Action:**
```bash
cat c:\Projects\pbi-workbench-hub\hub\styles\public\corporate-blue.yaml | head -20
```

**Shows:**
```yaml
name: corporate-blue
version: "1.0"
description: "Professional blue theme for dashboards"

palette:
  primary: "#003366"
  secondary: "#E8F0F7"
  accent: "#0055CC"
  text: "#333333"
  border: "#CCCCCC"

# Card visual
card:
  backgroundColor: "#E8F0F7"
  borderColor: "#CCCCCC"
  # ... more properties
```

---

## Command 9: Show Pattern Details

**Query:** "What does the KPI Dashboard pattern look like?"

**Action:**
```bash
cat c:\Projects\pbi-workbench-hub\hub\best-practices\public\report\kpi-dashboard.yaml
```

**Shows:**
```yaml
name: kpi-dashboard
version: "1.0"
description: "Dashboard showing key performance indicators with trend analysis"

use_cases:
  - "Executive summary of sales performance"
  - "Daily/weekly KPI review"

layout:
  sections:
    - name: "KPI Cards"
      recommended_component: "kpi-card-grid"
    - name: "Trends"
      recommended_component: "trend-line"
    - name: "Filter"
      recommended_component: "country-slicer"

field_expectations:
  - name: "KPI 1"
    description: "Total Revenue"
  # ... more
```

---

## Command 10: Find What Matches Your Scenario

**Query:** "I want to build a sales dashboard"

**Action:**

1. **Search patterns for "sales":**
   ```bash
   ls c:\Projects\pbi-workbench-hub\hub\best-practices\public\report\ | grep -i "sales"
   ```
   Result: `sales-funnel.yaml`

2. **Read the pattern:**
   ```bash
   cat c:\Projects\pbi-workbench-hub\hub\best-practices\public\report\sales-funnel.yaml
   ```
   Shows: Use funnel chart + conversion cards + source slicer

3. **Find required components:**
   ```bash
   # Pattern says: "funnel-chart", "conversion-cards", "source-slicer"
   ls c:\Projects\pbi-workbench-hub\hub\components\public\ | grep -i "funnel|conversion|slicer"
   ```
   Result: Available components for the pattern

4. **Choose a theme:**
   ```bash
   # Pattern recommends "vibrant"
   cat c:\Projects\pbi-workbench-hub\hub\styles\public\vibrant.yaml
   ```
   Shows: Bright, modern colors

5. **Build the dashboard:**
   Follow `composition.instructions.md` with the components, pattern, and theme you found.

---

## Quick Reference Table

| I want to... | Command | File(s) |
|---|---|---|
| See all components | `ls hub/components/public/` | README in each folder |
| See all styles | `ls hub/styles/public/` | `.yaml` files |
| See all patterns | `ls hub/best-practices/public/report/` | `.yaml` files |
| Find component by name | `grep "name" hub/components/public/*/README.md` | README files |
| Find pattern by use case | `grep -i "use_case" hub/best-practices/public/report/*.yaml` | YAML files |
| Find theme by color | `grep "palette" hub/styles/public/*.yaml` | YAML files |
| Show component example | `cat hub/components/public/[name]/example-render.json` | JSON files |
| Build a dashboard | Read `composition.instructions.md` + pattern + components | All |

---

## Tips

✅ **Start with patterns** — Find a report scenario that matches your need

✅ **Then pick components** — Patterns recommend which components to use

✅ **Then choose a theme** — Apply a style that fits your brand

✅ **Compose with Python** — Use pbi-workbench helpers to render & combine

✅ **Test in Desktop** — Paste and verify visuals look right

❌ **Don't reinvent** — Check if a pattern already exists before building from scratch

❌ **Don't hardcode fields** — Always use parameterized components

❌ **Don't use private/** — Only use public/ collections for shared work

---

## Further Reading

- **composition.instructions.md** — How to render & combine components
- **component-curation.instructions.md** — How to create new components
- **style-curation.instructions.md** — How to create new themes
- **best-practice-patterns.instructions.md** — How to create new patterns
- **pr-contribution-workflow.instructions.md** — How to share your work
