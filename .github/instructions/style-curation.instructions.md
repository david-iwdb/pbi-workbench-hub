# Style Curation — Creating & Sharing Theme Presets

## What is a Style?

A **style** is a reusable theme preset — a collection of Power BI visual properties (colors, fonts, effects) organized by visual type.

**Contains:**
- Color palettes
- Typography (fonts, sizes, weights)
- Effects (shadows, borders, backgrounds)
- Formatting rules (data labels, axes, legends)

**Examples:**
- `corporate-blue.yaml` — Professional blue theme
- `vibrant-pastels.yaml` — Bright, modern colors
- `monochrome-print.yaml` — Grayscale for printing

**Reference:** Full theme mechanics are in `pbi-workbench/.github/instructions/decomposed-schema.instructions.md`

---

## Style File Structure

```
hub/styles/public/[style-name].yaml
```

Single YAML file containing theme definition for all visual types:

```yaml
name: corporate-blue
version: "1.0"
description: "Professional corporate blue theme for dashboards"

# Card styling
card:
  backgroundColor: "#F5F5F5"
  borderColor: "#CCCCCC"
  dataLabels:
    color: "#003366"
    fontSize: 14
    fontWeight: "bold"

# Chart styling (applies to line, column, area, etc.)
lineChart:
  primaryColor: "#003366"
  gridlineColor: "#EEEEEE"
  dataLabels:
    color: "#333333"
    fontSize: 11

columnChart:
  primaryColor: "#0055CC"
  dataLabels:
    color: "#FFFFFF"
    fontSize: 10

# Slicer styling
slicer:
  backgroundColor: "#FFFFFF"
  selectedColor: "#003366"
  border: "1px solid #CCCCCC"
```

---

## Workflow: Create & Share a Style

### Phase 1: Extract from a Visual

**1. Create a test visual in Power BI Desktop**

Build a chart and apply custom formatting (colors, fonts, sizing).

**2. Copy visual JSON to chat**

User copies the visual from Power BI Desktop.

**3. Extract styling**

Use pbi-workbench helper:

```python
from pbi_workbench.helpers import extract_visual_formatting

visual_json = json.loads(clipboard_content)
formatting = extract_visual_formatting(visual_json)

# Returns: dict of all styling properties
print(formatting)
```

### Phase 2: Document the Style

**1. Create the YAML file**

```yaml
name: my-corporate-theme
version: "1.0"
description: "Company branding colors and typography"

card:
  backgroundColor: "#E8F0F7"
  borderColor: "#4472C4"
  dataLabels:
    color: "#002060"
    fontSize: 14

lineChart:
  primaryColor: "#4472C4"
  gridlineColor: "#E8E8E8"
  # ... more properties
```

**2. Create in private/ first**

```
hub/styles/private/[style-name].yaml
```

**3. Test on multiple visuals**

Apply the style to different visual types:

```python
from pbi_workbench.helpers import apply_theme_preset_to_all_visuals
import yaml

# Load theme
with open("hub/styles/private/my-corporate-theme.yaml") as f:
    theme = yaml.safe_load(f)

# Apply to test visuals
for visual in test_visuals:
    styled = apply_theme_preset_to_all_visuals(visual, theme)
    # Paste into Desktop, verify appearance
```

### Phase 3: Move to Public

When satisfied:

```bash
cp hub/styles/private/[style-name].yaml hub/styles/public/[style-name].yaml
```

### Phase 4: Open PR

Create a pull request with:

**Title:** `Add style: [style-name]`

**Description:**
```
## What's in this style?
[Description of colors, fonts, use case]

## Color Palette
- Primary: #XXXX
- Secondary: #XXXX
- Accent: #XXXX

## Typography
- Headers: Font, size, weight
- Data labels: Font, size, weight

## Use Cases
- [Where this theme works well]

## Testing
Tested on: card, lineChart, columnChart, slicer
Screenshot: [optional]
```

**Checklist:**
- [ ] YAML syntax valid
- [ ] File naming (kebab-case)
- [ ] All visual types covered
- [ ] Tested on multiple visual types
- [ ] Description includes color palette

### Phase 5: Automated Checks

Hub automation validates:
- [ ] YAML syntax valid
- [ ] File naming (kebab-case)
- [ ] Theme properties recognized
- [ ] No duplicate theme names

If checks pass → Auto-approved ✓

If checks fail → Human moderator reviews

### Phase 6: Merge & Share

Once approved, your style is available:

```python
import yaml

with open("hub/styles/public/[style-name].yaml") as f:
    theme = yaml.safe_load(f)

# Apply to any visual composition
styled_visuals = apply_theme_preset_to_all_visuals(composed_page, theme)
```

---

## Style Best Practices

✅ **Consistent naming** — kebab-case (e.g., `corporate-blue`, `vibrant-pastels`)

✅ **Covers major visual types** — card, lineChart, columnChart, areaChart, slicer minimum

✅ **Well-documented colors** — Include hex codes and names

✅ **Tested on visuals** — Verify appearance in actual Power BI before sharing

✅ **Semantic property names** — Use standard Power BI property paths

✅ **Screenshot or example** — Show what the theme looks like applied

❌ **Unclear naming** — Avoid `theme1`, `colors_v2`, `MyStyle`

❌ **Single visual type only** — Themes apply broadly, not to one chart type

❌ **Hardcoded values without meaning** — Explain why you chose those colors

❌ **Complex cascading rules** — Keep it simple and composable

---

## Common Styles to Create

### 1. Corporate Theme
- Professional colors (blues, grays, whites)
- Clean sans-serif fonts
- Minimal decoration
- Use case: Business dashboards, exec reports

### 2. Vibrant Theme
- Bright, saturated colors
- Modern fonts
- Bold data labels
- Use case: Marketing dashboards, customer-facing reports

### 3. Monochrome Theme
- Black, white, grays only
- Simple fonts
- No color variation
- Use case: Printing, PDFs, accessibility

### 4. High-Contrast Theme
- Bold colors, high saturation
- Large fonts
- Strong borders
- Use case: Accessibility, presentations

### 5. Minimal Theme
- Few colors, mostly white space
- Small fonts
- No borders
- Use case: Clean, modern designs

---

## Style Properties Reference

**Common properties across visual types:**

```yaml
# Colors
backgroundColor: "#FFFFFF"
borderColor: "#CCCCCC"
dataLabelsFill: "#333333"

# Typography
fontSize: 12
fontFamily: "Segoe UI"
fontWeight: "bold"  # "normal", "bold", "lighter"

# Data Labels
dataLabels:
  color: "#FFFFFF"
  fontSize: 11
  backgroundColor: "#333333"
  alignment: "center"  # "left", "center", "right"
  format: "$#,0.0"

# Gridlines
gridlineColor: "#EEEEEE"
gridlineType: "solid"  # "solid", "dashed", "dotted"

# Axes
axisTitleColor: "#333333"
axisLabelColor: "#333333"
```

**Full reference:** See `pbi-workbench/.github/instructions/decomposed-schema.instructions.md` for complete property paths per visual type.

---

## Example: Creating a Corporate Blue Theme

### Step 1: Design

Sketch out your color palette:
- Primary: Dark blue (#003366)
- Secondary: Light blue (#E8F0F7)
- Accent: Bright blue (#0055CC)
- Text: Dark gray (#333333)

### Step 2: Create YAML

```yaml
name: corporate-blue
version: "1.0"
description: "Professional blue theme for enterprise dashboards"

# Define palette
palette:
  primary: "#003366"
  secondary: "#E8F0F7"
  accent: "#0055CC"
  text: "#333333"
  border: "#CCCCCC"

# Card visual
card:
  backgroundColor: "{{ palette.secondary }}"
  borderColor: "{{ palette.border }}"
  dataLabels:
    color: "{{ palette.primary }}"
    fontSize: 14
    fontWeight: "bold"

# Line chart
lineChart:
  primaryColor: "{{ palette.primary }}"
  gridlineColor: "#EEEEEE"
  dataLabels:
    color: "{{ palette.text }}"
    fontSize: 11

# Column chart
columnChart:
  primaryColor: "{{ palette.accent }}"
  dataLabels:
    color: "{{ palette.text }}"
    fontSize: 10

# Area chart
areaChart:
  primaryColor: "{{ palette.primary }}"
  transparency: 0.5
  gridlineColor: "#EEEEEE"

# Slicer
slicer:
  backgroundColor: "#FFFFFF"
  selectedColor: "{{ palette.primary }}"
  border: "1px solid {{ palette.border }}"
```

### Step 3: Test

Apply to sample visuals, paste into Desktop, verify appearance.

### Step 4: Document

Create README explaining the palette and use cases.

### Step 5: Share

Move to `hub/styles/public/`, open PR, get approved, merged!

---

## Troubleshooting

**"Theme didn't apply"**
→ Check YAML syntax (indentation, color format)

**"Color looks different than expected"**
→ Verify hex code (case-sensitive), test in actual Power BI

**"Some visuals are styled, others aren't"**
→ Check that theme includes property for that visual type

**"Theme file is too long"**
→ Extract common properties into a palette section (see example above)
