# pbi-workbench-hub — Agent Instructions for Composition & Curation

**Scope:** Instructions for agents working with the pbi-workbench-hub to compose dashboards, manage components, curate styles, and share community contributions.

This hub is a **curator and composer** of reusable Power BI Workbench patterns. It depends on the pbi-workbench Python package for all primitive operations.

---

## What is pbi-workbench-hub?

A local hub repository that organizes **reusable snippets, components, styles, and workflows** for building Power BI reports using the clipboard strategy (human-in-the-loop).

**Three purposes:**
1. **Organize** — Collections of components, styles, workflows, and best-practice patterns
2. **Compose** — Combine multiple collections into complete reports
3. **Contribute** — Share new components, styles, and workflows via pull request

---

## Two-Tier Architecture

### Tier 2: pbi-workbench (Python Agentic Library)
- Location: `c:\Projects\pbi-workbench`
- Installed as: Python package (imported as `from pbi_workbench import ...`)
- Owns: All primitive operations (visual rendering, TMDL generation, layout, themes, scaffolding)
- Instructions: `.github/instructions/` (DO NOT duplicate here)

### Tier 3: pbi-workbench-hub (This Repo)
- Location: `c:\Projects\pbi-workbench-hub`
- Role: Curator of pbi-workbench primitives + composition recipes
- Collections: `hub/{best-practices,components,styles,workflows}/{private,public}/`
- User workspace: `pbip-projects/` (git-ignored, local development)
- Instructions: `.github/instructions/` (teach composition, not primitives)

---

## The Clipboard Strategy

All hub workflows use the **clipboard strategy** for human-in-the-loop editing:

```
User (Power BI Desktop)
    ↓ (Copy visual JSON)
Chat (Agent + User Request)
    ↓
Agent uses pbi-workbench helpers to:
  1. Render a component from hub/components/
  2. Compose it with other components/workflows
  3. Apply a theme from hub/styles/
  4. Normalize layout from hub/best-practices/
    ↓
Result: Modified visual JSON
    ↓
Clipboard (ready to paste)
    ↓
User (Power BI Desktop)
    ↓ (Paste & see changes instantly)
```

**Scope:** Visual-level edits only (charts, KPIs, slicers, styling). No page-level or report-level modifications.

**Semantic Model:** Agents can also generate or modify TMDL measures alongside visual changes.

---

## Instruction Loading (Hierarchical Entry Point)

**Every agent working with pbi-workbench-hub follows this sequence:**

1. **Read this file** (`copilot-instructions.md`) — You're reading it now ✓
2. **Read `.github/instructions/README.md`** (hierarchical index) — Understand the instruction tree
3. **Read `.github/instructions/REGISTRY.yaml`** (machine-readable registry) — Determine which instruction files to load based on user's task
4. **Load prerequisite core files + relevant workflow file** — Only load what the task requires

**Result:** Selective instruction loading reduces tokens per session by 40-50%.

---

## Quick Start — Three Common Flows

### Flow 1: "I want to build a KPI dashboard"
1. Agent reads `.github/instructions/best-practice-patterns.instructions.md`
2. Agent finds "KPI Dashboard" pattern in `hub/best-practices/public/report/`
3. Agent loads the pattern spec + required components from `hub/components/public/`
4. Agent uses pbi-workbench helpers to render components (see `composition.instructions.md`)
5. Agent applies style from `hub/styles/public/`
6. Agent copies result to clipboard
7. User pastes into Power BI Desktop

### Flow 2: "I created a cool chart layout, want to share it"
1. Agent reads `.github/instructions/component-curation.instructions.md`
2. Agent helps user develop component in `hub/components/private/` (sandbox)
3. User tests locally in their PBIP project (`pbip-projects/`)
4. Agent moves it to `hub/components/public/`
5. Agent opens PR with checklist
6. Automated checks run (syntax, naming, validation)
7. Human moderator reviews (or auto-approves if checks pass)
8. Component is merged and available to community

### Flow 3: "I extracted a theme, want to share it"
1. Agent reads `.github/instructions/style-curation.instructions.md`
2. Agent documents the theme (YAML format, naming convention)
3. Agent moves it to `hub/styles/public/`
4. Agent opens PR
5. Automated checks validate theme structure
6. Human moderator reviews
7. Theme is merged and available

---

## Hub Structure

### Collections (What's Inside)

| Folder | Contains | Examples |
|--------|----------|----------|
| `hub/best-practices/{private,public}/` | Report patterns & layouts | KPI Dashboard, Trend Analysis, Financial Summary |
| `hub/components/{private,public}/` | Multi-visual blueprints | Slicer-Chart Row, KPI Card Grid, Sales Funnel |
| `hub/styles/{private,public}/` | Theme presets & color palettes | Corporate Blue, Vibrant, Monochrome |
| `hub/workflows/{private,public}/` | Composition recipes | "Build a dashboard with 3 components", "Apply theme + normalize layout" |
| `pbip-projects/` | User's local PBIP development (git-ignored) | Your active Power BI projects |

### Private vs Public

- **`private/`** — Sandbox for experimentation. Git-ignored, not published.
- **`public/`** — Community contributions. Git-tracked, published via PR.

---

## Key APIs for Agents

All operations use **pbi-workbench helpers**. Hub instructions teach composition, not mechanics.

### Rendering Components
```python
from pbi_workbench.component_renderer import render_component
import json

# Render a component with field mappings
pbir_visuals = render_component(
    component_name="slicer-chart-layout",
    parent_x=0, parent_y=0, parent_width=600, parent_height=800,
    role_mappings={
        "Category": "financials.Date",
        "MainValue": "financials.Total Revenue",
        "SlicerValues": "financials.Country",
    }
)

# Result: Complete visual JSON ready to paste
print(json.dumps(pbir_visuals, indent=2))
```

For details, see: `pbi-workbench/.github/instructions/component.instructions.md`

### Loading & Querying Schema
```python
from pbi_workbench.helpers import load_schema

# Load from PBIP project (TMDL or BIM)
schema = load_schema(pbip_path)

# Iterate tables & fields
for table in schema.tables:
    print(f"{table.name}: {[m.name for m in table.measures]}")
```

For details, see: `pbi-workbench/.github/instructions/index.instructions.md`

### Generating TMDL
```python
from pbi_workbench.helpers import generate_field_parameter_tmdl

# Create field parameter for dynamic measure selection
tmdl = generate_field_parameter_tmdl(
    table_name="MeasureSelector",
    items=[...],
    custom_columns=[...]
)
```

For details, see: `pbi-workbench/.github/instructions/tmdl.instructions.md`

---

## Core Instruction Files

Always available in `.github/instructions/`:

| File | Purpose | Read When |
|------|---------|-----------|
| [README.md](.github/instructions/README.md) | Hierarchical index | Starting fresh |
| [REGISTRY.yaml](.github/instructions/REGISTRY.yaml) | Machine-readable routing | Agent determining which files to load |
| [boundaries.instructions.md](.github/instructions/boundaries.instructions.md) | Hub structure & organization | Understanding folder layout |
| [composition.instructions.md](.github/instructions/composition.instructions.md) | How to use pbi-workbench primitives to compose | Building a dashboard from components |
| [component-curation.instructions.md](.github/instructions/component-curation.instructions.md) | Creating & sharing components | Contributing a component |
| [style-curation.instructions.md](.github/instructions/style-curation.instructions.md) | Creating & sharing styles | Contributing a theme preset |
| [best-practice-patterns.instructions.md](.github/instructions/best-practice-patterns.instructions.md) | Common report scenarios | Looking for "KPI Dashboard" examples |
| [pr-contribution-workflow.instructions.md](.github/instructions/pr-contribution-workflow.instructions.md) | How to submit & approve PRs | Contributing new content |

---

## Non-Negotiable Rules

1. **Never duplicate pbi-workbench definitions.** If a concept is defined in pbi-workbench/.github/instructions/, link to it instead of redefining.

2. **Composition, not primitives.** Hub instructions teach you how to combine pbi-workbench primitives, not how to use each primitive in isolation.

3. **Clipboard strategy always.** All workflows assume human-in-the-loop: copy → modify → paste.

4. **Visual-level scope.** No page-level or report-level edits. Visuals only.

5. **Test locally first.** Develop components/styles in `private/`, test in your PBIP project (`pbip-projects/`), move to `public/` only when proven.

6. **Private stays local.** Never commit `private/` folders or `pbip-projects/`. They're in `.gitignore`.

7. **PR workflow for public contributions.** Changes to `public/` must go through PR review (automated + human moderator).

---

## Hub-Specific Skills

### hub-catalog SKILL
Browse available components, styles, workflows, and patterns in the hub.
- Search by name, keyword, or type
- Show metadata (fields, dependencies, author, version)
- Suggest compositions based on what's available

Location: `.github/skills/hub-catalog/SKILL.md`

---

## Feedback & Iteration

After each session, agents can suggest improvements to hub content:
- "This component could use a variant with X fields"
- "I found a bug in this workflow"
- "Here's a new pattern we could add"

All feedback is tracked for community review.

---

## Next Steps

1. **Load REGISTRY.yaml** to understand task-to-instruction mapping
2. **Read the instruction files** most relevant to your task
3. **Compose, iterate, and contribute**
4. **Share via PR when ready**
