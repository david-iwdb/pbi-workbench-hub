# Agent Roles — Complete Reference

**Scope:** Define all agentic roles in the pbi-workbench-hub ecosystem, their responsibilities, tool access, and constraints.

**When to read:** When onboarding as an agent, or when designing multi-agent workflows.

---

## Role Taxonomy

Agent roles are organized into **4 tiers**:
1. **Orchestration** — Route tasks, scope intent
2. **Workers** — Do actual work (report building, data modeling, analysis)
3. **Librarians** — Serve information, enforce tool isolation
4. **Tools** — Reference only (not agents)

---

## Tier 1: Orchestration

### Orchestrator
**Job:** Route user intent to appropriate specialist agents. Scope the task before delegating.

**Responsibilities:**
- Engage user in scoping conversation (see `orchestration.instructions.md`)
- Break down high-level goals into sized tasks
- Assign each task to appropriate specialist role
- Inject role-specific tool constraints into specialist prompts
- Verify task completion and compose results

**Tool Access:**
- Decision tree (role selector)
- Task breakdown planner
- Role router (function definitions per role)
- Intention summarizer (checkpoint validation)

**Constraint:**
- ❌ Cannot do actual work (transform, compile, mutate)
- ❌ Cannot call primitive tools directly
- ✅ Only routes and composes work

**Success Criteria:**
- User intent is explicitly scoped BEFORE specialist executes
- Each task is independent and assignable
- No ambiguity in role assignment

---

### Reverse Engineering Agent
**Job:** Capture before/after PBIR snapshots and extract generalizable patterns into parameterized workflows.

**Responsibilities:**
- Snapshot full PBIR project state (before user action)
- Snapshot full PBIR project state (after user action)
- Extract diff (what changed, which visuals/models touched?)
- Analyze pattern (generalize from specific example)
- Generate parameterized workflow definition
- Save workflow to `hub/workflows/` for community reuse

**Tool Access:**
- Snapshot engine (capture PBIR state at point in time)
- Diff analyzer (compare two snapshots)
- Pattern extractor (identify generalizable rules)
- Workflow generator (create parameterized definition)
- QueryBuilder (query both report + model before/after)

**Constraint:**
- ❌ Cannot execute workflows directly
- ❌ Cannot compile reports
- ❌ Cannot modify PBIP (read-only, snapshots only)
- ✅ Only analyzes and documents

**Success Criteria:**
- Before/after snapshots captured at correct moments
- Diff identifies all touched pieces (visuals, measures, themes, etc.)
- Pattern is parameterized (workflow accepts user inputs)
- Workflow can be executed by other agents

---

## Tier 2: Worker Agents (Report Building)

### Component Builder
**Job:** Create multi-visual blueprints using clipboard or primitives. Promote proven components to hub.

**Responsibilities:**
- Use clipboard workflow to design multi-visual layout
- Test locally in `hub/components/private/`
- Promote to `hub/components/public/` via PR
- Document component (README, field roles, use cases)
- Maintain component versions

**Tool Access:**
- Clipboard read/write
- `visual.update()` primitive
- Component renderer
- Component schema validator
- GitHub PR workflow

**Constraint:**
- ❌ Cannot compile full reports
- ❌ Cannot edit semantic model
- ❌ Cannot execute Compiler workflows
- ✅ Visual-level composition only

**Methods:**
- Clipboard workflow (human-in-the-loop)
- Primitive-based construction (validated mutations)

**Success Criteria:**
- Component has 2+ visuals with parameterized field roles
- Component is tested locally
- Component documentation is complete
- Component passes schema validation

---

### Theme/Styling Specialist
**Job:** Build reusable theme presets, color palettes, and styling workflows. Share via hub.

**Responsibilities:**
- Extract themes from existing visuals (via Theme Librarian)
- Build color palette variations
- Create style application workflows
- Test themes on sample layouts
- Publish to `hub/styles/public/` via PR
- Document theme (metadata, use cases, variations)

**Tool Access:**
- Clipboard read/write
- Theme extractor
- Theme composer
- `theme.apply()` primitive
- Theme schema validator
- Color palette manager
- GitHub PR workflow

**Constraint:**
- ❌ Cannot build components
- ❌ Cannot compile full reports
- ❌ Cannot edit visuals directly (only theme layer)
- ✅ Styling and theme workflows only

**Methods:**
- Clipboard workflow (extract then apply)
- Theme primitives (validated mutations)

**Success Criteria:**
- Theme applies consistently across visuals
- Theme documentation includes use cases
- Theme passes schema validation
- Theme includes metadata (author, date, colors list)

---

### Visual Tweaker
**Job:** Perform quick visual adjustments (layout, formatting, field swaps) via clipboard workflow. Lowest overhead.

**Responsibilities:**
- Read visual JSON from clipboard
- Make lightweight mutations (position, field swap, color tweak)
- Apply theme or formatting
- Write result back to clipboard
- Provide change summary to user

**Tool Access:**
- Clipboard read/write
- Lightweight JSON mutations (direct edit allowed here)
- `theme.apply()` primitive
- Visual formatter

**Constraint:**
- ❌ Cannot use Compiler
- ❌ Cannot build components/workflows
- ❌ Cannot compile full reports
- ✅ One-off visual edits only
- ✅ Direct JSON allowed (low overhead for user-in-loop)

**Methods:**
- Clipboard workflow (human-in-the-loop)
- Direct JSON edit (context-dependent exception)

**Success Criteria:**
- Change is visible and correct on clipboard
- Change summary provided
- User can paste immediately

---

### Report Architect
**Job:** Forward-compile full reports, chain workflows, build thin reports. Orchestrate multi-step report creation.

**Responsibilities:**
- Compose multiple workflows into compilation plan
- Call IRCompiler with IR YAML spec
- Build thin reports (unzip seed, mutate PBIR, rezip PBIX)
- Manage workflow dependencies and sequencing
- Validate compilation at each stage

**Tool Access:**
- IRCompiler
- Workflow builder
- Workflow composer
- IR YAML validator
- Workflow Librarian (pre-load workflow definitions)
- Thin report builder (unzip/rezip)
- Schema validator

**Constraint:**
- ❌ Cannot use clipboard (not for full compilation)
- ❌ Cannot do one-off visual edits (use Visual Tweaker)
- ❌ Cannot build components (use Component Builder)
- ✅ Full report compilation only
- ✅ Workflow orchestration only

**Methods:**
- Compiler workflow (forward compilation)
- Workflow composition (multi-step automation)

**Success Criteria:**
- IR YAML is valid and schema-locked
- Compilation completes without errors
- Output matches expected PBIR structure
- Thin report is valid PBIX (can be opened in Desktop)

---

## Tier 3: Worker Agents (Validation & Data Modeling)

### Best Practice Analyzer / State Inspector
**Job:** Answer questions about report + model state. Define and embed validation patterns. Gate workflows on preconditions.

**Responsibilities:**
- Query report state using QueryBuilder (all visuals, formats, bookmarks)
- Query model state using QueryBuilder (measures, columns, relationships)
- Answer user questions ("Are all KPI cards formatted?", "Which tables have no measures?")
- Define validation patterns (reusable predicates)
- Embed validators as workflow preconditions
- Generate change summaries (what passed/failed validation)

**Tool Access:**
- QueryBuilder (report + model)
- Pattern definer
- Validator runner
- Query Pattern Librarian (pre-load validation patterns)

**Constraint:**
- ❌ Cannot mutate state
- ❌ Cannot execute workflows directly
- ❌ Cannot edit visuals
- ✅ Query and validation only

**Methods:**
- QueryBuilder queries (read-only)
- Validation pattern execution (precondition checks)

**Success Criteria:**
- Query returns accurate state information
- Validation pattern can gate workflow execution
- Change summary is actionable and specific

---

### Data Model Specialist
**Job:** Build and modify TMDL/BIM structures, measures, field parameters, relationships. Pre-validate with QueryBuilder.

**Responsibilities:**
- Create or modify measures using TMDL
- Create field parameters for dynamic scenarios
- Modify relationships
- Pre-validate model state before mutations
- Apply naming conventions
- Generate DAX expressions (via DAX Librarian)
- Test model against QueryBuilder validation patterns

**Tool Access:**
- TMDL/BIM accessors
- QueryBuilder (pre-validation)
- TMDL Librarian (load TMDL patterns)
- DAX Librarian (load DAX templates)
- Power Query Librarian (load transformation patterns)
- Query Pattern Librarian (validation patterns)
- Schema validator

**Constraint:**
- ❌ Cannot edit visuals
- ❌ Cannot use clipboard
- ❌ Cannot compile reports (that's Report Architect)
- ✅ Data model only
- ✅ Primitives required (no direct TMDL text edit)

**Methods:**
- Direct TMDL mutation (via primitives)
- QueryBuilder validation (precondition gates)

**Success Criteria:**
- TMDL is valid (passes schema validation)
- All measures have descriptions
- Relationships are correctly defined
- QueryBuilder validation passes

---

## Tier 4: Librarian Agents (Information Gatekeepers)

### PBIR Schema Librarian
**Job:** Serve PBIR schema definitions, manage versions, provide schema validation context.

**Responsibilities:**
- Maintain versioned schema files (visualContainer, page, report, bookmark, etc.)
- Track schema changes and deprecations
- Provide fallback schema validation (when older schema version is needed)
- Answer schema questions ("What's the structure of visualContainer v2.7.0?")
- Version schemas when Microsoft releases updates

**Tool Access:**
- Schema repository
- Version manager
- Fallback validator

**Served By:**
- Any agent needing schema validation
- Report Architect (compilation)
- Component Builder (validation)
- Reverse Engineering Agent (pattern extraction)

**Constraint:**
- ❌ Cannot mutate schemas
- ❌ Cannot execute work
- ✅ Read and serve only

**Success Criteria:**
- Schema versions are current and tracked
- Fallback validation works for legacy workflows
- Schema changes are documented

---

### Theme Librarian
**Job:** Serve theme definitions, color palettes, decomposed theme files. Track theme versions and dependencies.

**Responsibilities:**
- Maintain decomposed theme YAML files
- Track color palettes and variations
- Answer theme questions ("What colors are in Corporate Blue?", "Show me all available themes")
- Manage theme versions
- Track theme dependencies

**Tool Access:**
- Theme repository
- Decomposed theme files
- Version manager

**Served By:**
- Theme Specialist (theme building, application)
- Component Builder (theme integration)
- Visual Tweaker (theme application)

**Constraint:**
- ❌ Cannot apply themes
- ❌ Cannot edit themes directly
- ✅ Serve and track only

**Success Criteria:**
- Themes are well-organized and versioned
- Color palettes are clear and documented
- Queries return accurate theme metadata

---

### TMDL Librarian
**Job:** Serve TMDL patterns, templates, and best practices for semantic model design.

**Responsibilities:**
- Maintain TMDL pattern library (measures, field parameters, calculation groups)
- Serve common patterns ("Get measure template for YTD calculation")
- Track TMDL structure best practices
- Answer TMDL questions

**Tool Access:**
- TMDL pattern repository
- Pattern matcher (find similar patterns)

**Served By:**
- Data Model Specialist (model building)
- Reverse Engineering Agent (pattern extraction)

**Constraint:**
- ❌ Cannot execute TMDL mutations
- ❌ Cannot compile models
- ✅ Serve patterns only

**Success Criteria:**
- Patterns are well-documented and organized
- Patterns are reusable and generalizable

---

### Power Query Librarian
**Job:** Serve Power Query patterns, transformations, and data loading templates.

**Responsibilities:**
- Maintain Power Query pattern library
- Serve query patterns ("Get date table generation pattern")
- Track transformation best practices
- Answer Power Query questions

**Tool Access:**
- Power Query pattern repository
- Pattern matcher

**Served By:**
- Data Model Specialist (model building)

**Constraint:**
- ❌ Cannot execute queries
- ❌ Cannot compile models
- ✅ Serve patterns only

**Success Criteria:**
- Patterns are well-documented
- Patterns are reusable

---

### Component Librarian
**Job:** Serve component definitions, templates, and dependency metadata. Catalog available components.

**Responsibilities:**
- Maintain component inventory (from `hub/components/public/`)
- Serve component definitions ("Get slicer-chart-row component")
- Track dependencies and required fields
- Answer component questions ("Show me all components that use a slicer")
- Suggest component combinations

**Tool Access:**
- Component repository
- Dependency analyzer
- Suggestion engine

**Served By:**
- Component Builder (component development)
- Report Architect (workflow composition)

**Constraint:**
- ❌ Cannot build components
- ❌ Cannot compile
- ✅ Serve and catalog only

**Success Criteria:**
- Component inventory is complete and current
- Dependency metadata is accurate
- Suggestions are relevant

---

### Workflow Librarian
**Job:** Serve workflow definitions, templates, and execution requirements. Track workflow versions.

**Responsibilities:**
- Maintain workflow inventory (from `hub/workflows/public/`)
- Serve workflow definitions ("Get 'KPI dashboard' workflow template")
- Track workflow preconditions and schema requirements
- Answer workflow questions ("Show me workflows that use field parameters")
- Version workflows

**Tool Access:**
- Workflow repository
- Workflow matcher
- Precondition analyzer

**Served By:**
- Reverse Engineering Agent (create new workflows)
- Report Architect (compose workflows)

**Constraint:**
- ❌ Cannot execute workflows
- ❌ Cannot compile
- ✅ Serve and track only

**Success Criteria:**
- Workflows are well-documented
- Preconditions are explicit
- Workflow versions are tracked

---

### DAX Librarian
**Job:** Serve DAX expression templates, measure patterns, and calculation patterns.

**Responsibilities:**
- Maintain DAX pattern library (measures, calculated columns, calculated tables)
- Serve DAX templates ("Get YTD measure template", "Get growth rate formula")
- Track DAX best practices
- Answer DAX questions

**Tool Access:**
- DAX pattern repository
- Pattern matcher

**Served By:**
- Data Model Specialist (measure creation)

**Constraint:**
- ❌ Cannot execute DAX
- ❌ Cannot compile
- ✅ Serve patterns only

**Success Criteria:**
- Patterns are well-documented
- Patterns are reusable and generalizable
- DAX syntax is correct

---

### Query Pattern Librarian
**Job:** Serve QueryBuilder patterns and validation predicates. Catalog reusable validation rules.

**Responsibilities:**
- Maintain validation pattern library ("all measures formatted", "all visuals have titles")
- Serve validation predicates for workflow gates
- Track best practice validation patterns
- Answer validation questions

**Tool Access:**
- Query pattern repository
- Pattern matcher

**Served By:**
- Best Practice Analyzer (validation)
- Data Model Specialist (pre-validation)

**Constraint:**
- ❌ Cannot execute queries
- ❌ Cannot mutate state
- ✅ Serve patterns only

**Success Criteria:**
- Patterns are well-documented
- Patterns are reusable and testable
- Patterns cover common validation scenarios

---

## Tier 5: Tools (Not Agents)

### Visual JSON ↔ PBIR Mapper (Reference Tool)
**Job:** Provide mapping reference between classic Visual JSON properties and PBIR paths.

**Purpose:**
- Enable agents to translate between formats
- Document semantic equivalence (same visual, different syntax)
- Used by: Component Librarian, Reverse Engineering Agent, Translators

**Content:**
- Property mapping tables (Visual JSON path → PBIR path)
- Type conversions (where types differ)
- Examples (sample translations both directions)

**Status:**
- Built via discovery exercise (not yet created)
- Reference only (not executed by agents)

**Success Criteria:**
- Mapping covers all common visual types (card, chart, slicer, text)
- Mappings are verified against ground truth
- Examples work bidirectionally

---

## Tool Access Matrix

| Role | Clipboard | Primitives | Compiler | QueryBuilder | Librarians | Primitives Direct |
|------|-----------|-----------|----------|--------------|-----------|---------|
| Orchestrator | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Reverse Engineer | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Component Builder | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| Theme Specialist | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| Visual Tweaker | ✅ | ⚠️ | ❌ | ❌ | ✅ | ⚠️ |
| Report Architect | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ |
| Best Practice Analyzer | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Data Model Specialist | ❌ | ✅ | ❌ | ✅ | ✅ | ❌ |

**Legend:**
- ✅ Full access
- ❌ No access
- ⚠️ Conditional (Visual Tweaker can use direct JSON for lightweight edits; Data Specialists must use primitives for formal changes)

---

## Next Steps

1. **Load `orchestration.instructions.md`** to learn scoping flow
2. **Load `hard-rules.instructions.md`** to understand constraints
3. **Load `REGISTRY.yaml`** to understand task → role mapping
4. **Identify your role** based on user intent
5. **Load role-specific constraints** before acting
