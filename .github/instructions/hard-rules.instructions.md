# Hard Rules — Non-Negotiable Constraints

**Scope:** Critical rules that prevent hallucination, maintain system integrity, and enforce role isolation.

**Enforcement:** These rules are checked at code review, in linters, and in agent validation gates.

---

## Rule 1: Role-Based Tool Isolation

**Statement:** Agents can only use tools assigned to their role. Tools for other roles must be hidden from prompt context.

**Why:** Prevents agents from drifting into wrong domains. A Clipboard Agent that can see the Compiler starts inventing reasons to use it.

**Enforcement:**

At runtime, inject role-specific tool definitions:

```python
# ✅ CORRECT: Inject role-specific function definitions
orchestrator.assign_role(
    role="ComponentBuilder",
    allowed_tools=[
        "clipboard_read",
        "clipboard_write", 
        "visual.update()",
        "component_renderer"
    ]
)

# ❌ WRONG: Give agent access to all tools
agent.load_all_tools()  # FORBIDDEN
```

**Validator:** Code review gate checks function definitions in agent prompts.

---

## Rule 2: No Direct JSON File Editing

**Statement:** Agents must route ALL mutations through validated primitives. No direct file edits.

**Exception:** Visual Tweaker can edit clipboard JSON directly (low overhead, human-in-loop).

**Why:** Direct edits bypass schema validation, corrupt PBIX files silently, break compilation.

**Enforcement:**

```python
# ✅ CORRECT: Use primitives with validation
visual = Visual(clipboard_json)
visual.update({"config": {"position": {"x": 500}}})
visual.validate()  # ← Schema oracle
clipboard.write(visual.state)

# ❌ WRONG: Direct JSON mutation
import json
json_dict = json.loads(clipboard_content)
json_dict["visuals"][0]["config"]["position"]["x"] = 500
clipboard.write(json.dumps(json_dict))  # FORBIDDEN (no validation)

# ⚠️ EXCEPTION (Visual Tweaker only): Lightweight edits allowed
# "Swap field reference in card measure"
json_dict["dataRoles"][0]["querySources"][0] = "new_field"  # OK in clipboard context
```

**Validator:** Linter rule checks for `json.loads()` / `json.dumps()` outside approved contexts.

---

## Rule 3: All Changes Route Through Schema-Validated Primitives

**Statement:** Every mutation (visual, theme, measure, bookmark) must use a primitive class that validates against schema.

**Why:** Schema is the oracle. Validation errors tell agents what's wrong immediately.

**Enforcement:**

```python
# ✅ CORRECT: Primitive with validation
from pbi_workbench.primitives import Visual, Page, Theme

visual = Visual(state)
visual.update({"config": {...}})
result = visual.validate()  # Returns schema error if invalid
if not result["success"]:
    raise ValueError(f"Schema violation: {result['errors']}")

# ❌ WRONG: Bypass primitives, mutate dict directly
page_dict["visuals"].append(new_visual_dict)  # FORBIDDEN

# ✅ CORRECT: Use Page primitive
page = Page(page_dict)
page.add_visual(new_visual)  # Validates
```

**Validator:** Type checking enforces that mutations go through `*.update()` methods.

---

## Rule 4: Validation Checkpoints Before Commitment

**Statement:** Before any agent commits to clipboard or saves to file, it must:
1. Provide a **1-sentence Intention Summary**
2. Wait for human approval
3. Execute only after approval

**Why:** Keeps human in the loop, circuit-breaker if agent drifted.

**Enforcement:**

```python
# ✅ CORRECT: Validation checkpoint
def clipboard_workflow(user_request):
    visual = Visual(clipboard_read())
    visual.update(transform_dict)
    
    # CHECKPOINT: Intention summary
    intention = f"I am {describe_change}. Shall I proceed?"
    approval = wait_for_user_approval(intention)
    
    if not approval:
        return None
    
    # Only then execute
    result = visual.validate()
    clipboard_write(result.state)
    
    return {"status": "done", "changes": describe_changes(result)}

# ❌ WRONG: No checkpoint
def clipboard_workflow(user_request):
    visual = Visual(clipboard_read())
    visual.update(transform_dict)
    clipboard_write(visual.state)  # FORBIDDEN (no approval)
```

**Validator:** Code review checks for `wait_for_user_approval()` before all clipboard writes.

---

## Rule 5: Precondition Validation (Workflow Gates)

**Statement:** Workflows can only execute if preconditions are met. Use Best Practice Analyzer to gate execution.

**Why:** Prevents workflows from running in invalid states (e.g., measure missing description gate, visual missing format gate).

**Enforcement:**

```python
# ✅ CORRECT: Workflow with precondition gate
def kpi_dashboard_workflow(pbir_state, measures):
    # GATE 1: Validate that all measures exist and are formatted
    validator = BestPracticeAnalyzer()
    gate_result = validator.check_precondition(
        pbir_state,
        "all_measures_have_format_string"
    )
    if not gate_result["passed"]:
        raise WorkflowPreconditionFailed(gate_result["missing"])
    
    # Now safe to proceed
    # ... build visuals, etc ...

# ❌ WRONG: No precondition validation
def kpi_dashboard_workflow(pbir_state, measures):
    # Just assume everything is fine
    # ... build visuals ... (might fail silently)
```

**Validator:** Workflow definitions must declare `PRECONDITIONS` array and check them.

---

## Rule 6: Librarians as Information Gatekeepers

**Statement:** Agents access external information (schemas, themes, patterns) ONLY through Librarian agents. No direct file reads outside assigned tools.

**Why:** Prevents hallucination. Agent can't make up a schema version if it has to ask Librarian for it.

**Enforcement:**

```python
# ✅ CORRECT: Ask Librarian for schema
schema = schema_librarian.get_schema("visualContainer", version="2.7.0")

# ✅ CORRECT: Ask Librarian for theme
theme = theme_librarian.get_theme("corporate_blue")

# ❌ WRONG: Read file directly (hallucination risk)
schema = json.load(open("schemas/visualContainer.json"))  # FORBIDDEN
theme_yaml = open("hub/styles/corporate_blue.yaml").read()  # FORBIDDEN
```

**Validator:** Linter checks for `open()` / `json.load()` / `yaml.load()` outside Librarian context.

---

## Rule 7: No Speculative Execution

**Statement:** Agents cannot execute workflows, make decisions, or commit changes based on assumptions about state. All state must be queried explicitly.

**Why:** Prevents silent corruption. Agent must verify current state, not guess.

**Enforcement:**

```python
# ✅ CORRECT: Query state first
state = best_practice_analyzer.query("all visuals formatted?")
if state["all_formatted"]:
    # Now safe to proceed with theme application

# ❌ WRONG: Assume state
# "I'll apply theme to all visuals" (assumes all are formatted)
```

**Validator:** Code review checks for assumptions in agent reasoning.

---

## Rule 8: No Agent-to-Agent Tool Calling (Except Orchestrator)

**Statement:** Only the Orchestrator can call other agents. Workers call Librarians, not each other.

**Why:** Prevents circular dependencies and confusion about responsibility.

**Enforcement:**

```python
# ✅ CORRECT: Worker calls Librarian
theme = theme_librarian.get_theme("corporate")

# ✅ CORRECT: Orchestrator routes to next agent
orchestrator.call_agent(ComponentBuilder, scoped_task)

# ❌ WRONG: Worker calls other worker
component_builder.call(theme_specialist)  # FORBIDDEN
```

**Validator:** Type checking enforces that only Orchestrator has `.call_agent()` method.

---

## Rule 9: Version Everything (Schemas, Workflows, Components)

**Statement:** All artifacts (schemas, workflows, components, themes) must declare their version and schema requirements at creation time.

**Why:** Enables fallback validation and prevents breaking changes.

**Enforcement:**

```python
# ✅ CORRECT: Workflow declares schema versions
@agentic_workflow
class KPIDashboard:
    SCHEMA_VERSIONS = {
        "visualContainer": "2.7.0",
        "page": "2.1.0",
    }
    
    def execute(self, ...):
        # ... build workflow ...

# ❌ WRONG: No version tracking
@agentic_workflow
class KPIDashboard:
    def execute(self, ...):
        # ... build workflow, but what schema versions? Unknown ...
```

**Validator:** YAML/code review checks for `SCHEMA_VERSIONS` or `version:` field.

---

## Rule 10: Hard Constraint — Primitives Can Only Be Called With Primitives

**Statement:** Primitive classes (Visual, Page, Report, Theme, etc.) can ONLY be instantiated and mutated through their designed APIs. You cannot hand-craft their internals.

**Why:** Schemas validate the entire state machine. Hand-crafted state bypasses that validation.

**Enforcement:**

```python
# ✅ CORRECT: Use primitive API
visual = Visual(initial_state)
visual.update({"config": {...}})
visual.validate()

# ❌ WRONG: Hand-craft internal state
visual = Visual()
visual.state["config"]["visuals"][0]["properties"]["dataRoles"] = [...]  # FORBIDDEN
visual.validate()  # Too late, state is already corrupted
```

**Validator:** Type checking prevents access to `.state` internals outside primitive methods.

---

## Summary Table

| Rule | Enforcement | Validator |
|------|-----------|-----------|
| 1. Role-Based Tool Isolation | Inject tool definitions per role | Code review (prompt analysis) |
| 2. No Direct JSON Editing | Use primitives only | Linter (json module check) |
| 3. Schema-Validated Primitives | .update().validate() pattern | Type checking + Code review |
| 4. Validation Checkpoints | wait_for_user_approval() before commits | Code review (clipboard writes) |
| 5. Precondition Gates | QueryBuilder checks before workflows | YAML (PRECONDITIONS field) |
| 6. Librarians as Gatekeepers | Ask Librarian, don't read files | Linter (file I/O check) |
| 7. No Speculative Execution | Query state before acting | Code review (assumptions check) |
| 8. No Agent-to-Agent Calls | Only Orchestrator routes | Type checking (.call_agent() method) |
| 9. Version Everything | SCHEMA_VERSIONS / version field | YAML/Code review (version field) |
| 10. Primitives Only via API | No hand-crafted state | Type checking (.state access) |

---

## Violation Consequences

**Code Review Failure:**
- PR blocked, must fix before merge
- Explanation required in comment

**Runtime Violation:**
- Agent throws `ConstraintViolationError`
- Stops execution, reports to Orchestrator
- Human intervention required

**Silent Corruption:**
- If caught post-execution: rollback + incident report
- Root cause: agent violated hard rule (audit logs)

---

## Related Documentation

- `agent-roles.instructions.md` — Role definitions and tool access matrix
- `orchestration.instructions.md` — How Orchestrator enforces constraints
- `pbi-workbench/.github/instructions/pbir-transform-language.instructions.md` — Primitive API details
