# The Complete Guide to Building Skills for Claude
*Source: Anthropic official guide (embedded for offline reference)*

---

## Table of Contents
1. [Introduction](#introduction)
2. [Chapter 1: Fundamentals](#chapter-1-fundamentals)
3. [Chapter 2: Planning and Design](#chapter-2-planning-and-design)
4. [Chapter 3: Testing and Iteration](#chapter-3-testing-and-iteration)
5. [Chapter 4: Distribution and Sharing](#chapter-4-distribution-and-sharing)
6. [Chapter 5: Patterns and Troubleshooting](#chapter-5-patterns-and-troubleshooting)
7. [Reference A: Quick Checklist](#reference-a-quick-checklist)
8. [Reference B: YAML Frontmatter](#reference-b-yaml-frontmatter)

---

## Introduction

A **skill** is a set of instructions — packaged as a simple folder — that teaches Claude how to handle specific tasks or workflows. Skills are one of the most powerful ways to customize Claude for your specific needs. Instead of re-explaining preferences and processes in every conversation, skills let you teach Claude once and benefit every time.

Skills are powerful for repeatable workflows: generating frontend designs from specs, conducting research with consistent methodology, creating documents that follow your team's style guide, or orchestrating multi-step processes.

**Two paths:**
- Building standalone skills? Focus on Fundamentals, Planning and Design
- Enhancing an MCP integration? The "Skills + MCP" section applies too

---

## Chapter 1: Fundamentals

### What is a skill?

A skill is a folder containing:
- `SKILL.md` (required): Instructions in Markdown with YAML frontmatter
- `scripts/` (optional): Executable code (Python, Bash, etc.)
- `references/` (optional): Documentation loaded as needed
- `assets/` (optional): Templates, fonts, icons used in output

### Core Design Principles

#### Progressive Disclosure
Skills use a three-level loading system:
1. **YAML frontmatter** — Always in Claude's system prompt. Provides just enough info for Claude to know when to use the skill (~100 words)
2. **SKILL.md body** — Loaded when the skill is relevant. Full instructions (<500 lines ideal)
3. **Linked files** — Additional files discovered only as needed (unlimited)

This minimizes token usage while maintaining specialized expertise.

#### Composability
Claude can load multiple skills simultaneously. Skills should work well alongside others.

#### Portability
Skills work identically across Claude.ai, Claude Code, and API — create once, use everywhere.

### For MCP Builders: Skills + Connectors

| MCP (Connectivity) | Skills (Knowledge) |
|---|---|
| Connects Claude to your service | Teaches Claude how to use your service effectively |
| Provides real-time data access | Captures workflows and best practices |
| What Claude *can* do | How Claude *should* do it |

**Without skills:** Users connect MCP but don't know what to do. Each conversation starts from scratch. Inconsistent results.

**With skills:** Pre-built workflows activate automatically. Consistent, reliable tool usage. Lower learning curve.

---

## Chapter 2: Planning and Design

### Start with Use Cases

Before writing any code, identify 2–3 concrete use cases. Ask yourself:
- What does a user want to accomplish?
- What multi-step workflows does this require?
- Which tools are needed (built-in or MCP)?
- What domain knowledge or best practices should be embedded?

**Good use case definition example:**
```
Use Case: Project Sprint Planning
Trigger: User says "help me plan this sprint" or "create sprint tasks"
Steps:
  1. Fetch current project status from Linear (via MCP)
  2. Analyze team velocity and capacity
  3. Suggest task prioritization
  4. Create tasks in Linear with proper labels and estimates
Result: Fully planned sprint with tasks created
```

### Common Skill Categories

**Category 1: Document & Asset Creation**
Used for: Creating consistent, high-quality output (documents, presentations, apps, designs, code)
Key techniques: Embedded style guides, template structures, quality checklists, no external tools required

**Category 2: Workflow Automation**
Used for: Multi-step processes with consistent methodology
Key techniques: Step-by-step workflow with validation gates, templates, built-in review, iterative refinement loops

**Category 3: MCP Enhancement**
Used for: Workflow guidance to enhance MCP tool access
Key techniques: Coordinates multiple MCP calls in sequence, embeds domain expertise, error handling

### Define Success Criteria

**Quantitative metrics:**
- Skill triggers on 90% of relevant queries
- Completes workflow in X tool calls
- 0 failed API calls per workflow

**Qualitative metrics:**
- Users don't need to prompt Claude about next steps
- Workflows complete without user correction
- Consistent results across sessions

### Technical Requirements

#### File Structure
```
your-skill-name/
├── SKILL.md              # Required - main skill file
├── scripts/              # Optional - executable code
│   ├── process_data.py
│   └── validate.sh
├── references/           # Optional - documentation
│   ├── api-guide.md
│   └── examples/
└── assets/               # Optional - templates, etc.
    └── report-template.md
```

#### Critical Rules

**SKILL.md naming:**
- Must be exactly `SKILL.md` (case-sensitive)
- No variations accepted (SKILL.MD, skill.md, etc.)

**Skill folder naming:**
- ✅ Use kebab-case: `notion-project-setup`
- ❌ No spaces: `Notion Project Setup`
- ❌ No underscores: `notion_project_setup`
- ❌ No capitals: `NotionProjectSetup`

**No README.md inside skill folder** — all documentation goes in SKILL.md or references/

### YAML Frontmatter: The Most Important Part

**Minimal required format:**
```yaml
---
name: your-skill-name
description: What it does. Use when user asks to [specific phrases].
---
```

**Field requirements:**

`name` (required):
- kebab-case only
- No spaces or capitals
- Should match folder name

`description` (required):
- MUST include BOTH: what the skill does AND when to use it (trigger conditions)
- Under 1024 characters
- No XML tags (`<` or `>`)
- Include specific tasks users might say
- Mention file types if relevant

`license` (optional): e.g., MIT, Apache-2.0

`compatibility` (optional, 1–500 chars): Environment requirements

`metadata` (optional): Custom key-value pairs
```yaml
metadata:
  author: YourName
  version: 1.0.0
  mcp-server: servername
```

**Security restrictions — forbidden in frontmatter:**
- XML angle brackets (`< >`)
- Skills with "claude" or "anthropic" in name (reserved)

### Writing Effective Skills

#### Description Formula
```
[What it does] + [When to use it] + [Key capabilities]
```

**Good descriptions:**
```yaml
# Specific and actionable
description: Analyzes Figma design files and generates developer handoff documentation.
Use when user uploads .fig files, asks for "design specs", "component documentation",
or "design-to-code handoff".

# Includes trigger phrases
description: Manages Linear project workflows including sprint planning, task creation,
and status tracking. Use when user mentions "sprint", "Linear tasks", "project planning",
or asks to "create tickets".
```

**Bad descriptions:**
```yaml
# Too vague
description: Helps with projects.

# Missing triggers
description: Creates sophisticated multi-page documentation systems.

# Too technical, no user triggers
description: Implements the Project entity model with hierarchical relationships.
```

#### Writing the Main Instructions

Recommended SKILL.md body structure:
```markdown
# Your Skill Name

## Instructions

### Step 1: [First Major Step]
Clear explanation of what happens.

Example:
python scripts/fetch_data.py --project-id PROJECT_ID
Expected output: [describe what success looks like]

## Examples

### Example 1: [common scenario]
User says: "Set up a new marketing campaign"
Actions:
1. Fetch existing campaigns via MCP
2. Create new campaign with provided parameters
Result: Campaign created with confirmation link

## Troubleshooting

### Error: [Common error message]
Cause: [Why it happens]
Solution: [How to fix]
```

#### Best Practices for Instructions

- **Be specific and actionable**: Show exact commands, not vague directions
- **Include error handling**: Common issues with concrete solutions
- **Reference bundled resources clearly**: `Before writing queries, consult references/api-patterns.md`
- **Use progressive disclosure**: Keep SKILL.md focused; move detailed docs to `references/`
- **Explain the why**: LLMs understand reasoning — don't just give commands, explain the purpose

---

## Chapter 3: Testing and Iteration

### Testing Levels
- **Manual testing in Claude.ai** — Fast iteration, no setup
- **Scripted testing in Claude Code** — Automate test cases for repeatable validation
- **Programmatic testing via skills API** — Build evaluation suites

**Pro Tip:** Iterate on a single challenging task until Claude succeeds, then extract the winning approach into a skill.

### Recommended Testing Approach

#### 1. Triggering Tests
Goal: Ensure your skill loads at the right times.

```
Should trigger:
- "Help me set up a new ProjectHub workspace"
- "I need to create a project in ProjectHub"
- "Initialize a ProjectHub project for Q4 planning"

Should NOT trigger:
- "What's the weather in San Francisco?"
- "Help me write Python code"
- "Create a spreadsheet" (unless skill handles sheets)
```

#### 2. Functional Tests
Goal: Verify the skill produces correct outputs.

```
Test: Create project with 5 tasks
Given: Project name "Q4 Planning", 5 task descriptions
When: Skill executes workflow
Then:
  - Project created
  - 5 tasks created with correct properties
  - All tasks linked to project
  - No API errors
```

#### 3. Performance Comparison

```
Without skill:
- User provides instructions each time
- 15 back-and-forth messages
- 3 failed API calls requiring retry
- 12,000 tokens consumed

With skill:
- Automatic workflow execution
- 2 clarifying questions only
- 0 failed API calls
- 6,000 tokens consumed
```

### Iteration Based on Feedback

**Undertriggering signals** (skill doesn't load when it should):
- Solution: Add more detail and specific keywords to the description

**Overtriggering signals** (skill loads for irrelevant queries):
- Solution: Add negative triggers, be more specific

**Execution issues** (inconsistent results, API failures):
- Solution: Improve instructions, add error handling

---

## Chapter 4: Distribution and Sharing

### How to Install Skills

**Individual users:**
1. Download the skill folder
2. Zip the folder (if needed)
3. Upload to Claude.ai via Settings > Capabilities > Skills
4. Or place in Claude Code skills directory

**Organization-level:** Admins can deploy skills workspace-wide (centralized management, automatic updates)

### Recommended Distribution Approach

1. **Host on GitHub** — Public repo, clear README (separate from the skill folder itself), example usage with screenshots
2. **Document in your MCP Repo** — Link to skills, explain the value of using both together
3. **Create an Installation Guide** — Step-by-step instructions for end users

### Positioning Your Skill

**Focus on outcomes, not features:**
```
✅ Good:
"The ProjectHub skill enables teams to set up complete project workspaces in seconds
— instead of spending 30 minutes on manual setup."

❌ Bad:
"The ProjectHub skill is a folder containing YAML frontmatter and Markdown instructions."
```

---

## Chapter 5: Patterns and Troubleshooting

### Choosing Your Approach

**Problem-first:** "I need to set up a project workspace" → Skill orchestrates the right MCP calls. Users describe outcomes; skill handles tools.

**Tool-first:** "I have Notion MCP connected" → Skill teaches Claude optimal workflows. Users have access; skill provides expertise.

### Pattern 1: Sequential Workflow Orchestration
Use when: Users need multi-step processes in a specific order.
Key techniques: Explicit step ordering, dependencies between steps, validation at each stage, rollback instructions.

### Pattern 2: Multi-MCP Coordination
Use when: Workflows span multiple services.
Key techniques: Clear phase separation, data passing between MCPs, validation before moving to next phase, centralized error handling.

### Pattern 3: Iterative Refinement
Use when: Output quality improves with iteration.
Key techniques: Explicit quality criteria, iterative improvement loop, validation scripts, know when to stop.

### Pattern 4: Context-Aware Tool Selection
Use when: Same outcome, different tools depending on context.
Key techniques: Clear decision criteria, fallback options, transparency about choices.

### Pattern 5: Domain-Specific Intelligence
Use when: Skill adds specialized knowledge beyond tool access.
Key techniques: Domain expertise embedded in logic, compliance before action, comprehensive documentation.

### Troubleshooting Reference

| Problem | Cause | Solution |
|---------|-------|----------|
| "Could not find SKILL.md" | File not named exactly SKILL.md | Rename to `SKILL.md` (case-sensitive) |
| "Invalid frontmatter" | YAML formatting issue | Add `---` delimiters, check for unclosed quotes |
| "Invalid skill name" | Name has spaces or capitals | Use kebab-case: `my-skill-name` |
| Skill never loads | Description too generic or missing trigger phrases | Revise description with specific user phrases |
| Skill loads for unrelated queries | Triggers too broad | Add negative triggers, clarify scope |
| MCP calls fail | Authentication or connection issue | Verify MCP server connected, check API keys |
| Instructions not followed | Too verbose, ambiguous language | Use concise bullet points, put critical info at top |
| Slow or degraded responses | SKILL.md too large | Move details to `references/`, keep SKILL.md under 5,000 words |

---

## Reference A: Quick Checklist

### Before You Start
- [ ] Identified 2–3 concrete use cases
- [ ] Tools identified (built-in or MCP)
- [ ] Planned folder structure

### During Development
- [ ] Folder named in kebab-case
- [ ] SKILL.md file exists (exact spelling)
- [ ] YAML frontmatter has `---` delimiters
- [ ] `name` field: kebab-case, no spaces, no capitals
- [ ] `description` includes WHAT and WHEN
- [ ] No XML tags (`< >`) anywhere
- [ ] Instructions are clear and actionable
- [ ] Error handling included
- [ ] Examples provided
- [ ] References clearly linked

### Before Upload
- [ ] Tested triggering on obvious tasks
- [ ] Tested triggering on paraphrased requests
- [ ] Verified doesn't trigger on unrelated topics
- [ ] Functional tests pass
- [ ] Tool integration works (if applicable)

### After Upload
- [ ] Test in real conversations
- [ ] Monitor for under/over-triggering
- [ ] Collect user feedback
- [ ] Iterate on description and instructions

---

## Reference B: YAML Frontmatter

### Required Fields
```yaml
---
name: skill-name-in-kebab-case
description: What it does and when to use it. Include specific trigger phrases.
---
```

### All Optional Fields
```yaml
name: skill-name
description: required description
license: MIT
allowed-tools: "Bash(python:*) Bash(npm:*) WebFetch"
metadata:
  author: Company Name
  version: 1.0.0
  mcp-server: server-name
  category: productivity
  tags: [project-management, automation]
```

### Security Notes
- **Allowed:** Standard YAML types, custom metadata, long descriptions (up to 1024 chars)
- **Forbidden:** XML angle brackets (`< >`), skills named with "claude" or "anthropic" prefix
