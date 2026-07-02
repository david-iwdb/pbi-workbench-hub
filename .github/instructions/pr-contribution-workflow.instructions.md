# PR Contribution Workflow — Share & Publish to the Hub

## Overview

Pull request workflow for contributing components, styles, workflows, and patterns to the hub.

**Path:** `private/` → develop & test → `public/` → open PR → automated checks → human review → merge → published

---

## Step 1: Develop in Private

### 1.1 Create in Private Folder

```
hub/[collection]/private/[your-item-name]/
```

Examples:
- `hub/components/private/my-component/`
- `hub/styles/private/my-theme.yaml`
- `hub/best-practices/private/report/my-pattern.yaml`

### 1.2 Document Locally

Write README, YAML, or markdown with:
- Description
- Use cases
- Field expectations (for components)
- Example output (for components)

### 1.3 Test in PBIP Project

Use `pbip-projects/[your-project]/` to validate:

```python
from pbi_workbench.component_renderer import render_component

result = render_component(
    component_name="my-component",
    role_mappings={...}
)

# Paste into Desktop, verify visuals render correctly
```

---

## Step 2: Move to Public

When satisfied (all tests passed, documentation complete):

```bash
# Move from private/ to public/
mv hub/[collection]/private/[your-item-name] hub/[collection]/public/[your-item-name]

# Or for files:
cp hub/[collection]/private/[filename] hub/[collection]/public/[filename]
```

---

## Step 3: Verify Git Status

Check what's new:

```bash
git status

# Should show:
# New files: hub/[collection]/public/[your-item-name]/...
# NOT: hub/[collection]/private/... (should be ignored)
```

---

## Step 4: Create Pull Request

### 4.1 Commit Your Work

```bash
git add hub/[collection]/public/[your-item-name]
git commit -m "Add [component|style|pattern]: [your-item-name]"
```

### 4.2 Push to GitHub

```bash
git push origin [branch-name]
```

### 4.3 Open PR on GitHub

**Title:**
```
Add [component|style|pattern|workflow]: [your-item-name]
```

**Description Template:**

```markdown
## What's in this contribution?

[Brief description of what you're contributing]

## Type
- [ ] Component (multi-visual blueprint)
- [ ] Style (theme preset)
- [ ] Pattern (report design)
- [ ] Workflow (composition recipe)

## For Components:
- **Field roles:** [List the parameterized fields]
- **Number of visuals:** [2+]
- **Use cases:** [When would someone use this?]
- **Example:** See example-render.json

## For Styles:
- **Color palette:** [Primary, Secondary, Accent colors]
- **Typography:** [Font family, sizes]
- **Tested on visual types:** card, lineChart, columnChart, slicer, [others]

## For Patterns:
- **Layout:** [Description of sections and arrangement]
- **Components required:** [List recommended components]
- **Field expectations:** [What tables/columns are needed]

## For Workflows:
- **Purpose:** [What does this workflow accomplish?]
- **Steps:** [How many composition steps?]
- **Components used:** [Which components does it compose?]

## Testing
- [ ] Tested in Power BI Desktop
- [ ] Verified with own PBIP project
- [ ] Documentation complete
- [ ] No syntax errors (YAML/JSON)
- [ ] Naming conventions followed (kebab-case)

## Checklist
- [ ] Files moved from private/ to public/
- [ ] Naming is kebab-case, descriptive
- [ ] YAML/JSON is valid
- [ ] README or inline documentation included
- [ ] Example provided (for components)
- [ ] No conflicts with existing items
```

---

## Step 5: Automated Checks (Hub Automation)

PR triggers automated validation:

### 5.1 Syntax Validation
- [ ] YAML syntax valid (no parsing errors)
- [ ] JSON syntax valid (if applicable)
- [ ] Markdown formatting correct

### 5.2 Naming Validation
- [ ] File/folder name is kebab-case
- [ ] Name matches content (descriptive)
- [ ] No duplicate names

### 5.3 Structure Validation
- **For components:**
  - [ ] component.yaml exists and is valid
  - [ ] example-render.json exists and is valid
  - [ ] README.md exists
  - [ ] 2+ visuals defined

- **For styles:**
  - [ ] YAML syntax valid
  - [ ] Theme properties recognized (card, chart types, etc.)

- **For patterns:**
  - [ ] YAML syntax valid
  - [ ] Use cases documented
  - [ ] Field expectations specified

### 5.4 Reference Validation
- [ ] Component field roles match schema (if applicable)
- [ ] Referenced components exist in hub/components/public/
- [ ] Referenced styles exist in hub/styles/public/

### 5.5 Uniqueness Check
- [ ] No duplicate component/style/pattern name
- [ ] No overwriting existing items

---

## Step 6: Automated Approval (80% Case)

If **all checks pass** → **Auto-approve & merge** ✓

Bot will:
1. Add "approved" label
2. Merge PR automatically
3. Delete your feature branch
4. Your contribution is now published!

**Time to merge:** < 30 seconds

---

## Step 7: Human Review (20% Case — Escalation)

If **any check fails** → **Human moderator reviews**

Moderator will:
1. Review the failing check
2. Comment on PR with feedback
3. Request changes OR approve manually
4. You respond with fixes
5. Moderator re-runs checks or merges manually

**Common escalations:**
- Naming inconsistent with existing items
- Documentation incomplete
- Component lacks examples
- Theme references invalid properties
- Potential for confusion or conflict

**Moderator checklist:**
- [ ] Contribution is high-quality
- [ ] Follows naming conventions
- [ ] Documentation is clear
- [ ] No conflicts or duplicates
- [ ] Approved for community use

---

## Step 8: Post-Merge

Once merged, your contribution is:
- ✓ Available in hub/[collection]/public/
- ✓ Visible to all agents
- ✓ Can be rendered/used in compositions
- ✓ Published (if repo publishes releases)

### Celebrate! 🎉

Your contribution is now part of the pbi-workbench-hub community!

---

## Troubleshooting

### "Syntax validation failed"

**Problem:** YAML has indentation errors or invalid characters

**Solution:**
1. Fix the YAML in your local repo
2. Run `yaml linter` locally to validate
3. Commit fix
4. Push
5. Checks re-run automatically

### "Naming validation failed"

**Problem:** Your filename isn't kebab-case or is unclear

**Solution:**
1. Rename file to kebab-case (e.g., `my-component` not `MyComponent`)
2. Ensure name describes the item
3. Commit rename
4. Push
5. Checks re-run

### "Duplicate name detected"

**Problem:** Another component/style/pattern with same name exists

**Solution:**
1. Check `hub/[collection]/public/` for existing items
2. If similar exists, consider:
   - Merging your work into existing item (new variant)
   - Renaming with version or variant suffix
   - Picking a different name entirely
3. Update your PR title and files
4. Push
5. Checks re-run

### "Reference validation failed"

**Problem:** Your component references a style or other component that doesn't exist

**Solution:**
1. Verify the reference exists in hub (check exact name, spelling)
2. If it doesn't exist yet, wait for that to be merged first
3. Update your component YAML with correct references
4. Commit
5. Push
6. Checks re-run

### "Moderator requested changes"

**What to do:**
1. Read the comment carefully
2. Make the requested changes in your local repo
3. Commit with message: "Address feedback: [description]"
4. Push
5. Moderator will re-review or re-run checks
6. Once satisfied, they'll merge

---

## PR Etiquette

✅ **DO:**
- Write clear, descriptive PR titles
- Include examples or screenshots
- Respond to feedback quickly
- Follow naming conventions
- Test thoroughly before submitting

❌ **DON'T:**
- Submit incomplete work
- Ignore failing checks
- Argue with moderator feedback
- Create duplicate items
- Commit private/ folders by accident

---

## Merge Notification

Once your PR is merged, you'll see:

```
✓ Pull request successfully merged and closed
Your branch has been deleted
```

Your contribution is now live! 🚀

---

## Community Recognition

Contributors are recognized in:
- `CONTRIBUTORS.md` (maintained by hub maintainers)
- Component/style/pattern metadata (author field)
- Release notes (when hub releases new versions)

---

## Questions?

If checks don't make sense or you need clarification:

1. Comment on the PR with `@hub-moderators [question]`
2. Moderator will respond within 24 hours
3. Get help unblocking your PR

**Goal:** Make contribution easy and rewarding for everyone! 🎯
