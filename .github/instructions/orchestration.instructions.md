# Orchestration — Scoping Intent & Role Assignment

**Scope:** How the Orchestrator agent guides users/agents through structured scoping to assign the right specialist role.

**When to read:** At the start of any multi-role task, or when designing agentic workflows.

---

## Core Principle: Scope Before Executing

**Hard Rule:** No specialist agent does work until the Orchestrator has:
1. ✅ Asked clarifying questions
2. ✅ Narrowed scope explicitly
3. ✅ Assigned the correct role
4. ✅ Injected role-specific tool constraints

**Why:** Prevents agents from "getting lost in breadth" — each specialist only sees the tools it needs for its narrow task.

---

## Decision Tree — Role Selection

Use this tree to guide users/agents to the correct role. Each node is a **boolean question**.

```
START: User has a goal
  │
  ├─ Q1: "What are you working on?"
  │
  ├─→ OPTION A: Data Model (measures, fields, relationships, field parameters)
  │     │
  │     └─ Q2a: "Do you want to:"
  │          ├─→ "Build/modify measures or field parameters"
  │          │    └─ ROLE: Data Model Specialist
  │          │       ASK: "Do you want to pre-validate before applying changes?"
  │          │       ANSWER: Yes → Route through Best Practice Analyzer first
  │          │
  │          └─→ "Learn about a specific measure or pattern"
  │               └─ ROLE: DAX Librarian (serve, not execute)
  │
  ├─→ OPTION B: Report (visuals, layouts, themes)
  │     │
  │     └─ Q2b: "What do you want to do?"
  │          │
  │          ├─→ "Quick tweak (swap field, adjust color, reposition)"
  │          │    └─ Q3b1: "Also applying a theme?"
  │          │         ├─→ Yes → ROLE: Theme Specialist (if complex) OR Visual Tweaker + Theme Specialist
  │          │         └─→ No → ROLE: Visual Tweaker
  │          │
  │          ├─→ "Build a multi-visual component or layout"
  │          │    └─ Q3b2: "Do you want to:"
  │          │         ├─→ "Build and share to hub"
  │          │         │    └─ ROLE: Component Builder
  │          │         │       ASK: "Do you want human-in-the-loop (clipboard) or full automation (primitives)?"
  │          │         │
  │          │         └─→ "Just build locally, not sharing"
  │          │              └─ ROLE: Component Builder (private mode)
  │          │
  │          ├─→ "Create/apply a theme or styling"
  │          │    └─ Q3b3: "Do you want to:"
  │          │         ├─→ "Extract a theme from existing visuals"
  │          │         │    └─ ROLE: Theme Specialist
  │          │         │
  │          │         ├─→ "Apply an existing theme"
  │          │         │    └─ ROLE: Visual Tweaker + Theme Specialist
  │          │         │
  │          │         └─→ "Build a new theme from scratch"
  │          │              └─ ROLE: Theme Specialist
  │          │
  │          └─→ "Compile a full report from workflows or components"
  │               └─ Q3b4: "Do you want to:"
  │                    ├─→ "Forward-compile and create thin report"
  │                    │    └─ ROLE: Report Architect
  │                    │       ASK: "Do you have workflows ready, or should I build them?"
  │                    │
  │                    └─→ "Compose existing workflows"
  │                         └─ ROLE: Report Architect + Workflow Librarian
  │
  ├─→ OPTION C: Analysis & Validation
  │     │
  │     └─ Q2c: "Do you want to:"
  │          ├─→ "Check state of report or model"
  │          │    └─ ROLE: Best Practice Analyzer (query only)
  │          │       EXAMPLES: "Are all cards formatted?", "Which measures have no description?"
  │          │
  │          └─→ "Define a validation pattern for workflow gates"
  │               └─ ROLE: Best Practice Analyzer + Query Pattern Librarian
  │
  └─→ OPTION D: Learning & Discovery
       │
       └─ Q2d: "Do you want to:"
            ├─→ "Understand what changed in a before/after example"
            │    └─ ROLE: Reverse Engineering Agent
            │       ASK: "Can you show me the before state and the after state?"
            │       RESULT: Parameterized workflow for reuse
            │
            └─→ "Browse available patterns/components/themes"
                 └─ ROLE: [Appropriate Librarian]
                    EXAMPLES: Component Librarian, Workflow Librarian, Theme Librarian
```

---

## Orchestrator Interaction Pattern

### Step 1: Engage User (Scoping Conversation)
**Orchestrator asks:**
```
"Hello! I can help you build Power BI reports and dashboards using the pbi-workbench system.

To get started, what are you trying to accomplish today? Pick one:

  A) Work with data model (measures, fields, field parameters)
  B) Work with report visuals (build components, apply themes, tweak layouts)
  C) Check state or validate best practices
  D) Learn from examples or discover patterns
  E) Something else (describe it)

What's your pick?"
```

**User answers:** (e.g., "B - I want to build a component")

### Step 2: Narrow Scope (Follow the Tree)
**Orchestrator asks:**
```
"Got it, you want to build a component. A few questions to narrow it down:

  1. Do you want to share this component with the community (hub), or keep it private for now?
  2. Do you want to use the clipboard method (copy/paste visuals, iterate with me live) 
     or should I build it using automated workflows?
  3. How many visuals should this component have? (e.g., 2-3, or more?)
```

**User answers:**
```
"Public, clipboard method, and about 3 visuals (slicer + 2 charts)."
```

### Step 3: Assign Role & Constraints
**Orchestrator declares:**
```
"Perfect! I'm assigning the Component Builder role. Here's what that means:

ROLE: Component Builder
WHAT I CAN DO:
  ✅ Use clipboard to work with your visuals
  ✅ Use component renderer to compose layouts
  ✅ Help you document and share to hub

WHAT I CANNOT DO:
  ❌ Compile full reports (that's Report Architect)
  ❌ Modify your data model (that's Data Model Specialist)
  ❌ Edit visuals outside clipboard (except validated primitives)

YOUR NEXT STEPS:
  1. In Power BI Desktop, copy a sample 3-visual layout to your clipboard
  2. Tell me what you copied and what you want to adjust
  3. I'll show you variations, and we iterate until it's perfect
  4. Then we'll document it and open a PR to the hub

Ready?"
```

### Step 4: Execute (Specialist Takes Over)
Once role is assigned, the specialist agent:
- ✅ Receives scoped task definition
- ✅ Gets list of allowed tools only
- ✅ Operates within constraints
- ✅ Reports back to Orchestrator when done

---

## Multi-Role Orchestration (Complex Tasks)

Some tasks require multiple specialists working in sequence. Example:

**User Goal:** "Build a full KPI dashboard with data bindings and custom theme"

**Orchestrator breaks down:**
```
PHASE 1: Data Preparation
  → Data Model Specialist (create measures if needed)
  → Best Practice Analyzer (validate measures are formatted)

PHASE 2: Component Building
  → Component Builder (layout KPI cards + charts)
  → Validate with clipboard

PHASE 3: Theming
  → Theme Specialist (apply custom colors)
  → Visual Tweaker (final adjustments)

PHASE 4: Documentation
  → Component Builder (document and share to hub)

PHASE 5: Full Compilation (optional)
  → Report Architect (forward-compile to thin report)
```

**Orchestrator manages:**
- Task sequencing
- Data handoff between roles
- Precondition validation (did Phase 1 succeed before Phase 2?)
- Checkpoint verification at each boundary

---

## Validation Checkpoints

Before each specialist executes, **Orchestrator asks:**

```
"I'm about to start the Component Builder role. Before I proceed, 
I'll summarize what you asked for:

TASK: Build a 3-visual KPI component (slicer + card + chart)
  - Clipboard workflow (human-in-the-loop)
  - Public contribution to hub
  - Initial layout from your clipboard

CONSTRAINTS I'LL FOLLOW:
  - Visual-level edits only (no data model changes)
  - All mutations through primitives (validated)
  - Human approval at each step
  - Clipboard-first approach

NEXT ACTIONS:
  1. Copy your 3-visual layout to clipboard
  2. Send me the clipboard content
  3. I'll show you rendered variations
  4. We iterate until satisfied
  5. I document and open PR

Shall I proceed? (Yes/No/Modify scope)"
```

**User responds:** "Yes, proceeding!"

**Orchestrator then:**
1. Switches to Component Builder agent
2. Injects tool constraints
3. Hands off scoped task
4. Waits for completion

---

## Hand-Off Protocol

When transferring between roles, **Orchestrator sends:**

```json
{
  "role": "Component Builder",
  "task_id": "comp-kpi-cards-001",
  "user_intent": "Build shareable 3-visual component, public hub contribution",
  "scope": {
    "method": "clipboard",
    "visuals_count": 3,
    "visibility": "public",
    "field_requirements": "3 fields (category, value, slicer)"
  },
  "allowed_tools": [
    "clipboard_read",
    "clipboard_write",
    "visual.update()",
    "component_renderer",
    "component_schema_validator",
    "Component Librarian"
  ],
  "forbidden_tools": [
    "IRCompiler",
    "Report Architect workflows",
    "Data Model mutations",
    "Clipboard direct JSON (exceptions require approval)"
  ],
  "validation_gates": [
    "Component has 2+ visuals",
    "All visuals have parameterized field roles",
    "Component passes schema validation",
    "README documentation exists"
  ],
  "next_role": "GitHub PR workflow"
}
```

---

## Decision Tree Automation

For **code-based role selection**, use the REGISTRY.yaml:

```yaml
REGISTRY:
  intent_patterns:
    - trigger: "data model"
      role: DataModelSpecialist
      librarians: [TmdlLibrarian, DAXLibrarian, QueryPatternLibrarian]
      
    - trigger: "build component"
      role: ComponentBuilder
      librarians: [ComponentLibrarian]
      
    - trigger: "apply theme"
      role: ThemeSpecialist
      librarians: [ThemeLibrarian]
      
    - trigger: "quick tweak"
      role: VisualTweaker
      librarians: [ThemeLibrarian]
      
    - trigger: "full report"
      role: ReportArchitect
      librarians: [WorkflowLibrarian, SchemaLibrarian]
      
    - trigger: "validate"
      role: BestPracticeAnalyzer
      librarians: [QueryPatternLibrarian]
      
    - trigger: "before/after"
      role: ReverseEngineeringAgent
      librarians: [WorkflowLibrarian]
```

See: `.github/instructions/REGISTRY.yaml` for full routing

---

## Common Anti-Patterns (What NOT to Do)

### ❌ Anti-Pattern 1: Skip Scoping
```
USER: "Make me a dashboard"
ORCHESTRATOR: "Sure! *immediately calls Report Architect*"
RESULT: No clarity on what dashboard, what data, what theme → wasted effort
```
**Fix:** Ask clarifying questions first.

### ❌ Anti-Pattern 2: Wrong Role Assignment
```
USER: "I want to swap a field in this chart"
ORCHESTRATOR: "I'll assign Report Architect" (overkill!)
RESULT: Slow execution, unnecessary compilation
```
**Fix:** That's Visual Tweaker, not Report Architect.

### ❌ Anti-Pattern 3: Role Creep
```
COMPONENT BUILDER: "I'll also compile this to PBIX"
ORCHESTRATOR: (allows it)
RESULT: Component Builder has Compiler tools, agent gets confused
```
**Fix:** Enforce tool constraints. Call Report Architect for compilation.

### ❌ Anti-Pattern 4: No Validation Checkpoints
```
ORCHESTRATOR: *assigns role without confirming scope*
SPECIALIST: *works for 1 hour*
RESULT: "This isn't what the user wanted"
```
**Fix:** Validate scope with user before specialist executes.

---

## Conference Mode — Multi-Agent Collaboration

**When to use:** Complex tasks requiring multiple perspectives (e.g., "Build a KPI component with theming and validation").

**Architecture:**
```
Orchestrator determines: "This needs multiple agents"
    ↓
Orchestrator asks user: "How do you want to watch this?"
    ├─→ "Fast mode" (agents reason at machine speed, show results only)
    ├─→ "Reasoning mode" (pause after each agent's turn, human reads)
    └─→ "Interactive mode" (pause after each turn, human can jump in)
    ↓
Agents enter conference (bounded collaboration)
    ├─ Each agent gets 5 "turns" max (5 responses)
    ├─ Max 15 total responses across all agents
    ├─ EARLY EXIT: If consensus/solution apparent → break immediately
    ├─ Human input during pause → Does NOT count as a turn
    ├─ Human input may RESET turn counter (if new reasoning needed)
    └─ Pause points after each turn (reasoning/interactive modes only)
    ↓
Agents reach consensus OR hit limit OR hit early exit
    ↓
Back to user (result + reasoning trail)
```

### Conference Mode: Speed Settings

**Fast Mode (Machine Speed)**
```
Orchestrator: "Agents are reasoning at full speed. Check back when done."

[Agents converse in rapid rounds, no pauses]
[Each response appears in log but human can't read]

Result: Fast, but human can't intervene or observe reasoning
When to use: Simple multi-agent tasks with clear scope
```

**Reasoning Mode (Human Speed)**
```
Orchestrator: "I'm playing agent reasoning at human speed."

[Agent A speaks]
[PAUSE] ← Human reads Agent A's response
[Agent B speaks]
[PAUSE] ← Human reads Agent B's response
[etc.]

Result: Human can observe and read reasoning flow
When to use: Complex tasks where human wants visibility
```

**Interactive Mode (Human Speed + Interrupts)**
```
Orchestrator: "Agents reasoning at human speed. You can jump in anytime."

[Agent A speaks]
[PAUSE] ← "You can respond now. Hit Enter when ready to continue."
  ↓
  Human types: "Wait, that assumes X. But actually Y is the case."
  ↓
  All agents acknowledge human input (does NOT count as turn)
  ↓
  Turn counter may reset if human uncovered new reasoning
[Agent B responds to human feedback + Agent A]
[PAUSE] ← Human can respond again or continue
[etc.]

Result: True collaborative reasoning with human in the loop
When to use: When human wants to guide reasoning or has critical context
```

### Iteration Limits

**Hard Limits:**
- 5 turns per agent (5 responses each)
- 15 total responses across all agents
- Example: If 3 agents, worst case is 5+5+5=15 total responses

**Turn Counter:**
- Counts each agent response
- Does NOT count human input (interruptions are free)
- Resets if human input uncovers new reasoning axis (e.g., "I forgot to mention: we also need X")

**Early Exit (CRITICAL):**
```
Conference continues UNTIL one of:
  1. Agent A: "I agree with Agent B, let's do this approach"
     Agent B: "Yes, consensus"
     → STOP, don't wait for more turns
  
  2. Turn limit hit (15 total responses)
     → STOP, hand results back
  
  3. Solution is apparent
     Agent C: "Given what A and B said, the answer is clearly X"
     Other agents: "Yes, X is right"
     → STOP immediately, don't burn remaining turns
  
  4. Stalemate (agents repeating same points)
     Orchestrator: "You're going in circles. Let me ask the human."
     → Hand to human for decision
```

### Example: Conference Mode in Action

**Scenario:** Build a KPI card component with validation and theming.

**Setup:**
```
Orchestrator: "This needs 3 perspectives:
  - Component Builder (layout + structure)
  - Theme Specialist (styling + colors)
  - Best Practice Analyzer (validation gates)
  
How should we proceed?
  1. Fast (I'll reason and show results)
  2. Reasoning (I'll show you their thinking, step by step)
  3. Interactive (You can chime in anytime)
  
Pick: 2 (Reasoning)"
```

**Conference Begins:**
```
[ROUND 1 - Component Builder speaks]
"I'll structure this as a card visual with 2 data roles: Values and Category.
Position: 0,0, size 280x120. Let me render the minimal structure."

[PAUSE - Human reads]
Human: "Continue" ← Does NOT count as turn

[ROUND 1 - Theme Specialist responds]
"I see the card structure. I want to apply 'Corporate Blue' theme,
but first check: does the card support custom colors?"

[PAUSE - Human reads]
Human: "Good question. Yes, supports custom colors." ← Does NOT count as turn, may reset counter

[ROUND 2 - Best Practice Analyzer chimes in]
"Before we finalize, I need to validate: Will all measures be pre-formatted 
with currency strings? This is a gate for KPI cards."

[PAUSE - Human reads]
Human: "Yes, measures will have currency format applied." ← Reset counter? Or continue?

[ROUND 2 - Component Builder responds]
"Got it. I'll ensure the card validates that format is present
before rendering. This satisfies validation."

[ROUND 3 - Theme Specialist adds]
"Perfect. Applying Corporate Blue theme. Colors locked.
Component is ready."

[Agent consensus detected]
Orchestrator: "All agents agree. Component ready. Shall I save it?"
```

**Why Early Exit Matters:**
- Without early exit, agents keep talking for 5 rounds each = 15 total = wasted time
- With early exit: Round 3 ends → consensus → STOP → back to human in 3 rounds instead of 15

### Turn Counter Rules

| Action | Counts as Turn? | Notes |
|--------|-----------------|-------|
| Agent A speaks | ✅ Yes (1 turn) | |
| Human responds with feedback | ❌ No (0 turns) | Free input |
| Human mentions new constraint | ❌ No + ⚠️ RESET? | Depends on scope change |
| Agent clarifies previous point | ✅ Yes (1 turn) | Still counts |
| Agent agrees with another agent | ✅ Yes (1 turn) | Even if brief |
| Silent agent (doesn't speak) | ❌ No | Silence doesn't count |

**Reset Logic:**
```
IF human input introduces fundamentally new reasoning axis:
  "Oh, I also need measure validation to work with field parameters"
  → Reset turn counter (new problem space)
  
ELSE IF human input clarifies existing scope:
  "Yes, measures will be formatted"
  → Continue counter (same problem, just more info)
```

### Conference Mode Constraints

**Agents in Conference:**
- ❌ Cannot break out unilaterally (no "I'm done" solo exit)
- ✅ Can reach consensus and exit together
- ✅ Can ask Orchestrator for human input
- ✅ Must respect turn limits
- ✅ Must call out consensus when reached

**Orchestrator During Conference:**
- ✅ Monitors turn counter
- ✅ Calls early exit when consensus detected
- ✅ Prompts user for input in interactive/reasoning modes
- ✅ Can force exit if agents spiral (stalemate for 2+ turns)

**Human During Conference:**
- ✅ Can observe (reasoning/interactive modes)
- ✅ Can interrupt anytime (interactive mode)
- ✅ Can provide critical context (free input, no turns)
- ✅ Can force end ("That's enough, go with X")

---

## Next Steps

1. **Read `agent-roles.instructions.md`** for detailed role definitions
2. **Read `hard-rules.instructions.md`** for enforcement rules
3. **Load `REGISTRY.yaml`** to map intent → role programmatically
4. **Use this decision tree** at the start of every task
5. **For complex tasks, decide conference mode** (fast/reasoning/interactive) before dispatching agents
