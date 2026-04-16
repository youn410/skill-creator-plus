---
name: skill-creator-plus
description: Create, test, and iterate on Claude Code skills following Anthropic's official guide combined with a full eval/benchmark workflow. Use whenever the user wants to create a new skill from scratch, improve an existing skill, run evals, optimize skill triggering, or benchmark skill performance. Prefer this over skill-creator or skill-with-guide when both official best practices and rigorous testing are needed.
---

# Skill Creator Plus

Combines two sources of knowledge:
1. **Anthropic's Official Guide** — naming rules, YAML frontmatter, description formula, testing patterns (`references/guide.md`)
2. **skill-creator eval workflow** — draft → test → benchmark → iterate → optimize description

When creating or improving a skill, always consult `references/guide.md` before writing the SKILL.md draft.

---

## Official Guide: Critical Rules (Summary)

Read `references/guide.md` for the full guide. Key sections and what's covered:

| Section | What's covered |
|---------|----------------|
| Chapter 1: Fundamentals | Skill structure, progressive disclosure, 3-level loading system, composability |
| Chapter 2: Planning and Design | Use cases, YAML frontmatter rules, description formula, writing instructions |
| Chapter 3: Testing and Iteration | Triggering tests, functional tests, performance comparison, iteration signals |
| Chapter 4: Distribution and Sharing | GitHub hosting, installation, positioning |
| Chapter 5: Patterns and Troubleshooting | 5 common patterns, error reference table |
| Reference A: Quick Checklist | Before/during/after development checklist |
| Reference B: YAML Frontmatter | All fields with examples |

### Non-Negotiable Naming Rules
- Folder: `kebab-case` only — no spaces, no capitals, no underscores
- Main file: exactly `SKILL.md` (case-sensitive — SKILL.MD or skill.md will fail)
- No `README.md` inside the skill folder

### YAML Frontmatter
```yaml
---
name: your-skill-name          # kebab-case, matches folder name
description: What it does AND when to trigger. Include specific user phrases.
---
```
- `description` must include **what** + **when** (trigger conditions)
- Under 1024 chars, no XML tags (`< >`), no "claude"/"anthropic" in name

### Description Formula
```
[What it does] + [When to use it (trigger phrases)] + [Key capabilities]
```
Make descriptions slightly "pushy" — Claude tends to undertrigger. Add: "Make sure to use this skill whenever the user mentions X, even if they don't explicitly ask."

---

## Skill Anatomy

```
skill-name/
├── SKILL.md          (required)
│   ├── YAML frontmatter
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/      Executable code for deterministic/repetitive tasks
    ├── references/   Docs loaded into context as needed
    └── assets/       Files used in output (templates, icons, fonts)
```

**Progressive disclosure — 3 levels:**
1. **Metadata** (name + description) — always in context (~100 words)
2. **SKILL.md body** — loaded when skill triggers (<500 lines ideal)
3. **Bundled resources** — loaded as needed (unlimited)

---

## Creating a Skill

### Step 1: Capture Intent

If the conversation already contains a workflow to capture, extract it from history first. Otherwise ask:
1. What should this skill enable Claude to do?
2. When should it trigger? (what user phrases/contexts)
3. What's the expected output format?
4. Should we set up test cases? (skills with verifiable outputs benefit from them; subjective skills often don't)

### Step 2: Interview and Research

Ask about edge cases, input/output formats, example files, success criteria, dependencies. Check available MCPs if useful for research.

### Step 3: Write the SKILL.md

**Before writing:** Read `references/guide.md` — especially Chapter 2 (Planning and Design) and Reference B (YAML Frontmatter).

Fill in:
- **name**: skill identifier (kebab-case)
- **description**: when to trigger + what it does (use formula above)
- **compatibility**: required tools/dependencies (optional, rarely needed)
- **body**: instructions, examples, error handling

Writing style guidelines:
- Use imperative form
- Explain the *why* behind instructions, not just the *what*
- Put critical instructions at top
- Move detailed docs to `references/`
- Avoid heavy-handed MUST/NEVER — explain reasoning instead
- Keep SKILL.md under 500 lines; add hierarchy + pointers if approaching limit

### Step 4: Test Cases

Come up with 2–3 realistic test prompts. Save to `evals/evals.json`:

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

---

## Running and Evaluating Test Cases

This is one continuous sequence — don't stop partway. Put results in `<skill-name>-workspace/` as a sibling to the skill directory, organized by iteration (`iteration-1/`, `iteration-2/`) and test case (`eval-0/`, `eval-1/`).

### Step 1: Spawn all runs in the same turn

For each test case, spawn two subagents simultaneously — one with the skill, one without:

**With-skill run:**
```
Execute this task:
- Skill path: <path-to-skill>
- Task: <eval prompt>
- Input files: <eval files if any>
- Save outputs to: <workspace>/iteration-<N>/eval-<ID>/with_skill/outputs/
```

**Baseline run** (same prompt, no skill path, save to `without_skill/outputs/`).

Write `eval_metadata.json` for each test case:
```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "The user's task prompt",
  "assertions": []
}
```

### Step 2: Draft assertions while runs are in progress

Good assertions are objectively verifiable with descriptive names. Subjective skills need human judgment — don't force assertions. Update `eval_metadata.json` and `evals/evals.json` with drafted assertions.

### Step 3: Capture timing data

When each subagent completes, save to `timing.json` in the run directory:
```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

### Step 4: Grade, aggregate, launch viewer

skill-creator scripts path:
```
/Users/nomu/.claude/plugins/marketplaces/claude-plugins-official/plugins/skill-creator/skills/skill-creator/scripts/
```

1. **Grade** — spawn grader using `agents/grader.md` from skill-creator. Save `grading.json` with fields `text`, `passed`, `evidence`.

2. **Aggregate:**
   ```bash
   python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>
   ```
   Run from the skill-creator directory.

3. **Analyst pass** — read `agents/analyzer.md` from skill-creator for what patterns to surface.

4. **Launch viewer:**
   ```bash
   nohup python /Users/nomu/.claude/plugins/marketplaces/claude-plugins-official/plugins/skill-creator/skills/skill-creator/eval-viewer/generate_review.py \
     <workspace>/iteration-N \
     --skill-name "my-skill" \
     --benchmark <workspace>/iteration-N/benchmark.json \
     > /dev/null 2>&1 &
   VIEWER_PID=$!
   ```
   For iteration 2+, add `--previous-workspace <workspace>/iteration-<N-1>`.

   **Headless/cowork:** Use `--static <output_path>` instead.

   **IMPORTANT:** Always generate the eval viewer BEFORE evaluating inputs yourself. Get outputs in front of the human first.

5. Tell the user: "I've opened the results in your browser. Two tabs — 'Outputs' to review and leave feedback, 'Benchmark' for quantitative comparison. Come back when done."

### Step 5: Read feedback

When user is done, read `feedback.json`:
```json
{
  "reviews": [
    {"run_id": "eval-0-with_skill", "feedback": "...", "timestamp": "..."}
  ],
  "status": "complete"
}
```
Empty feedback = user thought it was fine. Focus improvements on cases with specific complaints.

Kill viewer when done: `kill $VIEWER_PID 2>/dev/null`

---

## Improving the Skill

After feedback, before rewriting:
1. **Generalize** — don't overfit to test examples; think about the skill running a million times
2. **Keep it lean** — remove instructions that aren't pulling their weight
3. **Explain the why** — if you're using ALWAYS/NEVER in caps, reframe with reasoning instead
4. **Bundle repeated work** — if all test cases wrote the same helper script, put it in `scripts/`

After improving: rerun all test cases into `iteration-<N+1>/`, launch viewer with `--previous-workspace`. Repeat until user is happy or no meaningful progress.

---

## Triggering Test (Before/After Improvement)

From Chapter 3 of the guide — verify your skill triggers correctly:

**Should trigger:** relevant queries with specific phrasing, paraphrased requests, uncommon use cases
**Should NOT trigger:** adjacent domains, queries that share keywords but need something different

Signals:
- **Undertriggering** → add more specific keywords to description
- **Overtriggering** → add negative triggers, be more specific

---

## Description Optimization

After skill is stable, optimize the description for better triggering:

### Step 1: Generate 20 trigger eval queries (mix of should/should-not trigger)

Good queries are realistic, specific, detailed — personal context, file names, company names. Bad queries are abstract ("Format this data").

### Step 2: Review with user via HTML template

```python
# Read assets/eval_review.html from skill-creator, replace placeholders, open
open /tmp/eval_review_<skill-name>.html
```

User edits queries, toggles should-trigger, exports `feedback.json`.

### Step 3: Run optimization loop

```bash
python -m scripts.run_loop \
  --eval-set <path-to-trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id-powering-this-session> \
  --max-iterations 5 \
  --verbose
```

Run from skill-creator scripts directory. Use current session's model ID.

### Step 4: Apply best description

Take `best_description` from output, update SKILL.md frontmatter, show before/after + scores.

---

## Checklist (from Official Guide)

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

### Before Upload
- [ ] Tested triggering on obvious tasks
- [ ] Tested on paraphrased requests
- [ ] Verified doesn't trigger on unrelated topics
- [ ] Functional tests pass

---

## Reference Files

- `references/guide.md` — Full Anthropic official guide (read when you need depth on any chapter)
- skill-creator agents (read when spawning the relevant subagent):
  - `agents/grader.md` — Evaluate assertions against outputs
  - `agents/comparator.md` — Blind A/B comparison between two outputs
  - `agents/analyzer.md` — Analyze why one version beat another

skill-creator agents path:
```
~/.claude/plugins/marketplaces/claude-plugins-official/plugins/skill-creator/skills/skill-creator/agents/
```
