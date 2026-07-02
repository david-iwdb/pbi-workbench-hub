# Component Curation — Creating & Sharing Reusable Multi-Visual Components

## What is a Component?

A **component** is a reusable multi-visual blueprint:
- **Multi-visual:** 2 or more visuals (why "component", not just a template)
- **Parameterized:** Field roles are explicit placeholders (not hardcoded)
- **Composable:** Can be rendered standalone or combined with other components
- **Shareable:** Lives in hub/components/ for community to use

**Examples:**
- Slicer + Chart (user selects, chart updates)
- KPI Card Grid (4 cards in a row with metrics)
- Trend Line + Comparison Table
- Dashboard Section (header + 2 charts + instructions)

**Reference:** Full component mechanics are in `pbi-workbench/.github/instructions/component.instructions.md`

---

## Component Structure

```
hub/components/public/[component-name]/
├── component.yaml              ← Component definition
├── example-render.json         ← Sample rendered output (for reference)
└── README.md                   ← Documentation
```

### component.yaml

Defines the component structure, field roles, and layout:

```yaml
name: slicer-chart-row
version: "1.0"
description: "Slicer control + chart side-by-side"

# Field roles that users will map to their fields
field_roles:
  - name: "SlicerValues"
    description: "Field to slice by (e.g., Country, Region)"
    required: true
    
  - name: "Category"
    description: "X-axis field (e.g., Date, Product)"
    required: true
    
  - name: "MainValue"
    description: "Primary measure (e.g., Sales, Revenue)"
    required: true

# Visuals in this component
visuals:
  - id: "slicer_1"
    type: "slicer"
    position: { x: 20, y: 20, width: 150, height: 400 }
    field_role: "SlicerValues"
    
  - id: "chart_1"
    type: "columnChart"
    position: { x: 190, y: 20, width: 1710, height: 400 }
    field_roles: ["Category", "MainValue"]

# Styling hints (optional)
theme_hints:
  - slicer: "use-light-background"
  - chart: "emphasize-primary-colors"
```

### README.md

Describes the component, its use cases, and customization:

```markdown
# Slicer-Chart Row

Side-by-side layout: slicer control (left) + chart (right).

## Use Cases
- Users select a country, chart shows sales for that country
- Users pick a region, chart shows region details
- Any "filter + detail" scenario

## Field Roles
- **SlicerValues:** Field to filter by
- **Category:** X-axis data
- **MainValue:** Y-axis data

## Customization
- Change slicer width (currently 150px) if needed
- Chart can be line, area, or column
- Add secondary measure as second Y-axis

## Example Render
See `example-render.json` for sample output.
```

### example-render.json

A sample rendered output showing what the component produces:

```json
{
  "visuals": [
    {
      "name": "slicer_1",
      "visualType": "slicer",
      "x": 20, "y": 20, "width": 150, "height": 400,
      "prototypeQuery": { /* slicer query */ },
      "formatting": { /* slicer styling */ }
    },
    {
      "name": "chart_1",
      "visualType": "columnChart",
      "x": 190, "y": 20, "width": 1710, "height": 400,
      "prototypeQuery": { /* chart query */ },
      "formatting": { /* chart styling */ }
    }
  ]
}
```

---

## Workflow: Create & Share a Component

### Phase 1: Develop in Private

**1. Create the folder**

```
hub/components/private/[your-component-name]/
├── component.yaml
├── example-render.json
└── README.md
```

**2. Write component.yaml**

Define field roles, visuals, and layout:

```yaml
name: my-component
version: "1.0"
description: "..."

field_roles: [...]
visuals: [...]
```

**3. Test locally**

Use `pbi_workbench.component_renderer`:

```python
from pbi_workbench.component_renderer import render_component

result = render_component(
    component_name="my-component",
    parent_x=0, parent_y=0,
    parent_width=1920, parent_height=1080,
    role_mappings={
        "SlicerValues": "geography.Country",
        "Category": "date.Date",
        "MainValue": "sales.Total Revenue",
    }
)

# Paste result into Power BI Desktop, verify it looks right
```

**4. Create example-render.json**

Save a sample rendered output to the component folder.

**5. Write README.md**

Document what the component is, how to use it, customization tips.

### Phase 2: Move to Public

When satisfied:

```
# Move component from private/ to public/
cp -r hub/components/private/[your-component-name] hub/components/public/[your-component-name]
```

### Phase 3: Open PR

Create a pull request with:

**Title:** `Add component: [your-component-name]`

**Description:**
```
## What's in this component?
[Brief description]

## Field roles
- SlicerValues: [what it filters]
- Category: [what it shows on X-axis]
- MainValue: [what it shows on Y-axis]

## Use cases
- [Scenario 1]
- [Scenario 2]

## Testing
Tested with: [your PBIP project name]
Example render included: ✓
```

**Checklist:**
- [ ] component.yaml is valid YAML
- [ ] Field roles are descriptive and required
- [ ] Visuals are 2 or more
- [ ] example-render.json is provided
- [ ] README.md documents the component
- [ ] Component tested in Power BI Desktop

### Phase 4: Automated Checks

Hub PR automation validates:
- [ ] YAML syntax valid
- [ ] File naming (kebab-case)
- [ ] Field roles documented
- [ ] example-render.json valid JSON
- [ ] No duplicate components

If checks pass → Auto-approved ✓

If checks fail → Human moderator reviews

### Phase 5: Merge & Share

Once approved and merged, your component is available at:

```
hub/components/public/[your-component-name]/
```

Agents can now:
```python
render_component(
    component_name="your-component-name",
    role_mappings={...}
)
```

---

## Component Best Practices

✅ **Multi-visual always** — 2+ visuals, not 1

✅ **Parameterized fields** — Use field_roles, not hardcoded references

✅ **Clear naming** — kebab-case, descriptive (e.g., `slicer-chart-row`, not `comp_1`)

✅ **Example included** — example-render.json shows what users will get

✅ **Well documented** — README explains use cases and customization

✅ **Tested in Desktop** — Verify it actually renders and looks good

❌ **Single visual** — Put that in a workflow or best-practice instead

❌ **Hardcoded fields** — Always use field_roles for flexibility

❌ **Complex interactions** — If you need cross-filtering, belongs in dashboard-service

❌ **Page-level edits** — Components are visual-level only

---

## Example: Building a KPI Card Grid

### Step 1: Design

Sketch 4 KPI cards in a row:
```
+--------+--------+--------+--------+
| Card 1 | Card 2 | Card 3 | Card 4 |
+--------+--------+--------+--------+
```

### Step 2: Write component.yaml

```yaml
name: kpi-card-grid
version: "1.0"
description: "4 KPI cards in a single row"

field_roles:
  - name: "Values"
    description: "First KPI measure"
    required: true
  - name: "Values2"
    description: "Second KPI measure"
    required: true
  - name: "Values3"
    description: "Third KPI measure"
    required: true
  - name: "Values4"
    description: "Fourth KPI measure"
    required: true

visuals:
  - id: "card_1"
    type: "card"
    position: { x: 20, y: 20, width: 450, height: 150 }
    field_role: "Values"
  
  - id: "card_2"
    type: "card"
    position: { x: 490, y: 20, width: 450, height: 150 }
    field_role: "Values2"
  
  - id: "card_3"
    type: "card"
    position: { x: 960, y: 20, width: 450, height: 150 }
    field_role: "Values3"
  
  - id: "card_4"
    type: "card"
    position: { x: 1430, y: 20, width: 450, height: 150 }
    field_role: "Values4"
```

### Step 3: Test

```python
render_component(
    component_name="kpi-card-grid",
    role_mappings={
        "Values": "sales.Total Revenue",
        "Values2": "sales.Total Profit",
        "Values3": "sales.Order Count",
        "Values4": "sales.Avg Order Value",
    }
)
```

### Step 4: Document (README.md)

```
# KPI Card Grid

Display 4 key metrics side-by-side.

## Use Cases
- Sales dashboard: Revenue, Profit, Orders, Avg Order Value
- Financial dashboard: Total Income, Total Expense, Net Profit, ROI
- Marketing dashboard: Website Visits, Leads, Conversions, Cost per Lead

## Field Roles
- Values: First KPI (top-left)
- Values2: Second KPI (top-mid-left)
- Values3: Third KPI (top-mid-right)
- Values4: Fourth KPI (top-right)

## Customization
- Change card width: Currently 450px (4 cards fit in 1920px width)
- Format as currency: Add format_string in TMDL
- Add comparison values: Extend with Values5, Values6...

## Example Render
See example-render.json
```

### Step 5: Move to Public & Open PR

Done! Your component is shared.

---

## Troubleshooting

**"component.yaml doesn't render"**
→ Check YAML syntax (indentation, quotes)

**"Field references are invalid"**
→ Ensure field_roles match your test schema

**"Visuals overlap on paste"**
→ Check position X, Y, width, height in component.yaml

**"Component isn't composable"**
→ Make sure it's truly multi-visual (2+ visuals)
