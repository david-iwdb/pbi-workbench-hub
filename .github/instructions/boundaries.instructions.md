# Boundaries — Hub Structure & Organization

## Hub Layout

```
pbi-workbench-hub/
├── hub/
│   ├── best-practices/
│   │   ├── private/              ← Sandbox (git-ignored)
│   │   │   ├── report/           ← Report pattern specs (YAML)
│   │   │   └── model/            ← TMDL/BIM examples
│   │   └── public/               ← Published (git-tracked)
│   │       ├── report/           ← Patterns available to community
│   │       └── model/
│   │
│   ├── components/
│   │   ├── private/              ← User sandbox
│   │   │   └── [component-name]/ ← Component template
│   │   └── public/               ← Published components
│   │       └── [component-name]/
│   │
│   ├── styles/
│   │   ├── private/              ← User theme experiments
│   │   │   └── [style-name].yaml
│   │   └── public/               ← Published themes
│   │       └── [style-name].yaml
│   │
│   └── workflows/
│       ├── private/              ← User recipes
│       │   └── [workflow-name].instructions.md
│       └── public/               ← Published recipes
│           └── [workflow-name].instructions.md
│
├── pbip-projects/               ← User's local PBIP development (git-ignored)
│   └── [your-project-name]/    ← Active Power BI development
│       ├── .pbip
│       ├── .Report/
│       └── .SemanticModel/
│
└── .github/
    └── instructions/            ← Hub agent guidance (you are here)
```

---

## What Goes Where

### hub/best-practices/
**Purpose:** Report design patterns and layouts

**Report Patterns** (in `report/`):
- Filenames: kebab-case, descriptive (e.g., `kpi-dashboard.yaml`, `trend-analysis.yaml`)
- Format: YAML spec OR reference to pbip-projects example
- Content: Visual arrangement, field expectations, theme recommendations
- Example: "KPI Dashboard with 4 cards + trend line + slicer"

**Model Patterns** (in `model/`):
- Filenames: kebab-case (e.g., `field-parameters-for-measure-selection.tmdl`)
- Format: TMDL code
- Content: Common semantic model patterns (field parameters, measures, calculation groups)
- Example: "Measure selector field parameter"

### hub/components/
**Purpose:** Reusable multi-visual blueprints

**Component Structure** (in `[component-name]/`):
```
[component-name]/
├── component.yaml          ← Component definition (fields, layout, metadata)
├── example-render.json     ← Sample rendered output (for reference)
└── README.md               ← Documentation (use case, field roles, customization)
```

**Naming:** kebab-case, descriptive (e.g., `slicer-chart-row`, `kpi-card-grid`)

**Scope:** Visual-level only. A component is a template with:
- 2+ visuals (why "multi-visual")
- Parameterized field roles (explicit dependencies)
- Fixed positioning rules
- Theme binding hints

### hub/styles/
**Purpose:** Reusable theme presets and color palettes

**Files:**
- Filenames: kebab-case (e.g., `corporate-blue.yaml`, `vibrant-pastels.yaml`)
- Format: YAML (Power BI theme structure)
- Content: Colors, fonts, effects
- Usage: Extract from a visual → Save here → Reuse on other visuals

### hub/workflows/
**Purpose:** Agent-executable composition recipes

**Files:**
- Filenames: kebab-case, descriptive (e.g., `build-kpi-dashboard.instructions.md`)
- Format: Markdown with step-by-step workflow
- Content: "How to compose 3 components + apply theme + normalize layout"
- Audience: Agents & users following the recipe

---

## Private vs Public

### Private (git-ignored)
- Location: `hub/{best-practices,components,styles,workflows}/private/`
- Visibility: Local only
- Purpose: Experimentation, drafts, personal work
- Git policy: Never committed
- When to use: Testing a new component before sharing

### Public (git-tracked)
- Location: `hub/{best-practices,components,styles,workflows}/public/`
- Visibility: Available to community
- Purpose: Curated, reviewed content
- Git policy: Committed via PR review
- When to use: After testing in private/ and approval

---

## pbip-projects/ — Your Development Workspace

**Purpose:** Manage your local Power BI projects for testing and iteration

**Location:** `pbip-projects/` (git-ignored)

**What's here:**
- Your active `.pbip` projects
- All your `.Report/` and `.SemanticModel/` folders
- Where agents can see your TMDL/BIM definitions

**Workflow:**
1. Create or clone a PBIP project into `pbip-projects/[project-name]/`
2. Agents load schema from that project: `load_schema("c:/pbi-workbench-hub/pbip-projects/[project-name]/.pbip")`
3. You develop locally, test components in isolation
4. When ready, move to `hub/*/public/` and submit PR

**Git Policy:** Entire folder is in `.gitignore`. Your local work stays local.

---

## Decision Tree: "Where Should I Put This?"

```
User says: "I built something and want to share it"
    ↓
Is it a visual template (2+ visuals with field roles)?
    YES → hub/components/
    NO  → Next question
    
Is it a color palette or theme preset?
    YES → hub/styles/
    NO  → Next question
    
Is it a report design pattern or layout?
    YES → hub/best-practices/
    NO  → Next question
    
Is it instructions for composing multiple pieces?
    YES → hub/workflows/
    NO  → Ask: "What is this?" (might be new category)

---

Once decided:
    1. Create in private/ subfolder
    2. Test locally in pbip-projects/
    3. Move to public/ when proven
    4. Open PR for review
```

---

## Naming Conventions

### Components
- Format: `[noun]-[descriptor]` (kebab-case)
- Examples: `slicer-chart-row`, `kpi-card-grid`, `sales-funnel`
- NOT: `MyComponent`, `component_1`, `my-chart-layout-v2`

### Styles
- Format: `[color-or-theme]-[descriptor]` (kebab-case)
- Examples: `corporate-blue`, `vibrant-pastels`, `monochrome-print`
- NOT: `Theme1`, `style_dark`, `colors`

### Best Practices
- Format: `[pattern-type]` (kebab-case)
- Examples: `kpi-dashboard`, `trend-analysis`, `financial-summary`
- NOT: `Dashboard`, `report_template`, `Layout1`

### Workflows
- Format: `[verb]-[noun]` (kebab-case)
- Examples: `build-kpi-dashboard`, `apply-theme-to-layout`, `migrate-fields`
- NOT: `Recipe1`, `how-to`, `instruction`

---

## What We DON'T Do

❌ **Page-level edits.** No multi-page flows, navigation buttons, bookmarks.  
❌ **Report-level edits.** No drill-through, cross-filtering, interactions.  
❌ **Advanced orchestration.** No automation, scheduling, permissions.  
❌ **Custom visuals.** No R/Python/custom visuals.  

These belong to **dashboard-service** (forward compilation layer).

---

## Common Mistakes

**Mistake 1:** "I created a component with 1 visual"
→ Components are multi-visual by definition. If it's a single chart template, consider putting it in a workflow or best-practice instead.

**Mistake 2:** "I want to add page-level interactions"
→ Out of scope. Hub is visual-level only. Interactions belong to dashboard-service.

**Mistake 3:** "I want to commit my pbip-projects/ folder"
→ It's in `.gitignore`. Don't try to commit it. Keep development local.

**Mistake 4:** "I'll test this directly in public/"
→ Always develop in `private/` first, then move to `public/` after testing.

**Mistake 5:** "I'm creating a new category"
→ Check with the community first. New categories should be discussed in a PR comment or issue.

---

## Your Workflow

1. **Develop** — Create something new in `hub/*/private/` or `pbip-projects/`
2. **Test** — Use your PBIP project to validate it works
3. **Move** — Transfer to `hub/*/public/` when satisfied
4. **Contribute** — Open PR with description, checklist, and examples
5. **Review** — Automated checks run, human moderator reviews
6. **Publish** — Merged content is available to community
