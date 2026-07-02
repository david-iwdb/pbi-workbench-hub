# pbi-workbench-hub Instruction Hierarchy

**This is the human-readable index of instruction files.**

Agents use [REGISTRY.yaml](#registryYAML) to determine which files to load for each task.

---

## Layer 1: Entry Points (Always Read First)

### copilot-instructions.md
- **Purpose:** Top-level workspace setup & hub role
- **Read first.** Establishes hub as curator + composer of pbi-workbench primitives.
- **Contains:** Hub purpose, two-tier architecture, clipboard strategy, quick-start flows

### REGISTRY.yaml
- **Purpose:** Machine-readable instruction registry
- **Read second.** Determines selective file loading based on user task triggers.
- **Contains:** Core file list, workflow file list, triggers, decomposition rules, loading strategy

---

## Layer 2: Core Instruction Files (Context Layer)

These files establish foundational concepts. Load all 5 when beginning work on elaborate tasks.

| File | Lines | Purpose |
|------|-------|---------|
| [boundaries.instructions.md](boundaries.instructions.md) | 150 | Hub folder structure, private/public distinction |
| [composition.instructions.md](composition.instructions.md) | 200 | How to use pbi-workbench primitives to compose |
| [component-curation.instructions.md](component-curation.instructions.md) | 180 | Building & sharing reusable multi-visual components |
| [style-curation.instructions.md](style-curation.instructions.md) | 150 | Building & sharing theme presets |
| [best-practice-patterns.instructions.md](best-practice-patterns.instructions.md) | 200 | Common report scenarios & composition patterns |

**Total:** 880 lines (comprehensive context for complex work)

---

## Layer 3: Workflow Files (Task-Specific, Selective Loading)

Load based on user task triggers. These are **reference cards**, not expanded tutorials.

| Workflow | Lines | When to Load | Prerequisite |
|----------|-------|--------------|--------------|
| [pr-contribution-workflow.instructions.md](pr-contribution-workflow.instructions.md) | 150 | User asks: "share this", "contribute", "open PR" | boundaries, component-curation, style-curation |

**Total:** 150 lines (loaded on-demand per task)

---

## Layer 4: Skills (Domain-Specific Knowledge Packages)

Specialized utilities for exploration tasks.

| Skill | Lines | When to Load | Prerequisite |
|-------|-------|--------------|--------------|
| [hub-catalog](../.github/skills/hub-catalog/SKILL.md) | 120 | User asks: "show me components", "browse styles", "find a pattern" | (none) |

**Total:** 120 lines (loaded on-demand for discovery)

---

## REGISTRY.yaml

The machine-readable source of truth for instruction loading.

### What It Contains

1. **Core instruction files** — Listed with line counts & purposes
2. **Workflow files** — Listed with:
   - Task triggers (keywords that match user requests)
   - Prerequisite files (what must be loaded first)
   - Token cost estimates
3. **Decomposition rules** — Hard limits to prevent file bloat
4. **Agent loading strategy** — Step-by-step phases for selective loading
5. **Cross-reference to pbi-workbench** — Which pbi-workbench files to consult for details

### Key Insight

**pbi-workbench owns all primitive definitions.** Hub instructions reference (link to) them, not duplicate them.

Example:
- `composition.instructions.md` says "See `pbi-workbench/.github/instructions/component.instructions.md` for rendering details"
- `component-curation.instructions.md` says "See `pbi-workbench/.github/instructions/decomposed-schema.instructions.md` for schema validation"

---

## Instruction Philosophy

### What Hub Instructions Teach

✅ Hub organization (folders, structure)  
✅ How to compose from hub collections  
✅ How to create and share components  
✅ How to navigate the PR workflow  
✅ Links to pbi-workbench for primitive definitions  

### What Hub Instructions DON'T Teach

❌ Component rendering mechanics (pbi-workbench teaches this)  
❌ TMDL generation (pbi-workbench teaches this)  
❌ Layout scaffolding (pbi-workbench teaches this)  
❌ Theme schema details (pbi-workbench teaches this)  

---

## Quick Navigation

**"I want to build a KPI dashboard"**
→ Read: `best-practice-patterns.instructions.md` → Find KPI Dashboard pattern

**"I want to create a reusable component"**
→ Read: `component-curation.instructions.md` → Follow step-by-step workflow

**"I want to contribute a theme"**
→ Read: `style-curation.instructions.md` → Then read `pr-contribution-workflow.instructions.md`

**"I want to render a component"**
→ Read: `composition.instructions.md` → Links to pbi-workbench/component.instructions.md

**"Show me available components"**
→ Load skill: `hub-catalog` → Browse collections

---

## File Update Frequency

- **copilot-instructions.md:** Updated when hub architecture changes
- **REGISTRY.yaml:** Updated when new instruction files added
- **Core instruction files:** Updated as new content added to hub
- **Workflow files:** Updated as PR automation improves
- **Skills:** Updated as hub exploration features expand
