---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session
---

# Subagent-Driven Development

Execute plan by dispatching fresh subagent per task, with adaptive review after each task scaled to task complexity and implementer confidence.

**Why subagents:** You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

**Core principle:** Fresh subagent per task + risk-based review (scaled to complexity) = high quality at lowest token cost.

**Continuous execution:** Do not pause to check in with your human partner between tasks. Execute all tasks from the plan without stopping. The only reasons to stop are: BLOCKED status you cannot resolve, ambiguity that genuinely prevents progress, or all tasks complete. "Should I continue?" prompts and progress summaries waste their time — they asked you to execute the plan, so execute it.

## When to Use

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Tasks mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Tasks mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Tasks mostly independent?" -> "Stay in this session?" [label="yes"];
    "Tasks mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**vs. Executing Plans (parallel session):**
- Same session (no context switch)
- Fresh subagent per task (no context pollution)
- Adaptive review per task (right-sized, not blanket)
- Faster iteration (no human-in-loop between tasks)

## Task Classification (Read from Plan)

Plans written with `writing-plans` include a `[SIMPLE]`, `[MEDIUM]`, or `[COMPLEX]` label in every task heading. **Read the label — do not reclassify at runtime.**

```
### Task 3: Wire retry logic into HTTP client [COMPLEX]
```

The label tells you which reviewers to dispatch:

| Label | Review Strategy |
|-------|-----------------|
| **SIMPLE** | Self-review only — skip all external reviewers |
| **MEDIUM** | Spec review only — no code quality review |
| **COMPLEX** | Full 2-stage review (spec compliance → code quality) |

**If the plan has no labels** (older plan or unlabelled task): classify using the file count from the task's **Files** section:
- 1 file + exact code in plan → SIMPLE
- Touches shared interface (`types`, `interfaces/`, `schema`, barrel `index`) or 4+ files → COMPLEX
- Everything else → MEDIUM

**When in doubt, classify up.** A MEDIUM wrongly labelled SIMPLE skips a spec review. A SIMPLE wrongly labelled MEDIUM adds one extra subagent — the cheaper mistake.


## The Process

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Per Task";
        "Read label from plan [SIMPLE/MEDIUM/COMPLEX]" [shape=box];
        "Dispatch implementer subagent (./implementer-prompt.md)" [shape=box];
        "Implementer asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer implements, tests, commits, self-reviews" [shape=box];
        "Check confidence + status" [shape=diamond];
        "SIMPLE or (DONE + HIGH)?" [shape=diamond];
        "Dispatch spec reviewer (./spec-reviewer-prompt.md)" [shape=box];
        "Spec reviewer confirms?" [shape=diamond];
        "Implementer fixes spec gaps" [shape=box];
        "COMPLEX?" [shape=diamond];
        "Dispatch code quality reviewer (./code-quality-reviewer-prompt.md)" [shape=box];
        "Quality reviewer approves?" [shape=diamond];
        "Implementer fixes quality issues" [shape=box];
        "Mark task complete in TodoWrite" [shape=box];
    }

    "Read plan, extract all tasks with full text, note context, create TodoWrite" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Any task had concerns or issues?" [shape=diamond];
    "Dispatch final code reviewer (files with concerns only)" [shape=box];
    "Use finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Read plan, extract all tasks with full text, note context, create TodoWrite" -> "Read label from plan [SIMPLE/MEDIUM/COMPLEX]";
    "Read label from plan [SIMPLE/MEDIUM/COMPLEX]" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Dispatch implementer subagent (./implementer-prompt.md)" -> "Implementer asks questions?";
    "Implementer asks questions?" -> "Answer questions, provide context" [label="yes"];
    "Answer questions, provide context" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Implementer asks questions?" -> "Implementer implements, tests, commits, self-reviews" [label="no"];
    "Implementer implements, tests, commits, self-reviews" -> "Check confidence + status";
    "Check confidence + status" -> "SIMPLE or (DONE + HIGH)?" ;
    "SIMPLE or (DONE + HIGH)?" -> "Mark task complete in TodoWrite" [label="SIMPLE task"];
    "SIMPLE or (DONE + HIGH)?" -> "Dispatch spec reviewer (./spec-reviewer-prompt.md)" [label="MEDIUM or COMPLEX"];
    "Dispatch spec reviewer (./spec-reviewer-prompt.md)" -> "Spec reviewer confirms?";
    "Spec reviewer confirms?" -> "Implementer fixes spec gaps" [label="no"];
    "Implementer fixes spec gaps" -> "Dispatch spec reviewer (./spec-reviewer-prompt.md)" [label="re-review"];
    "Spec reviewer confirms?" -> "COMPLEX?" [label="yes"];
    "COMPLEX?" -> "Dispatch code quality reviewer (./code-quality-reviewer-prompt.md)" [label="yes"];
    "COMPLEX?" -> "Mark task complete in TodoWrite" [label="no (MEDIUM)"];
    "Dispatch code quality reviewer (./code-quality-reviewer-prompt.md)" -> "Quality reviewer approves?";
    "Quality reviewer approves?" -> "Implementer fixes quality issues" [label="no"];
    "Implementer fixes quality issues" -> "Dispatch code quality reviewer (./code-quality-reviewer-prompt.md)" [label="re-review"];
    "Quality reviewer approves?" -> "Mark task complete in TodoWrite" [label="yes"];
    "Mark task complete in TodoWrite" -> "More tasks remain?";
    "More tasks remain?" -> "Read label from plan [SIMPLE/MEDIUM/COMPLEX]" [label="yes"];
    "More tasks remain?" -> "Any task had concerns or issues?" [label="no"];
    "Any task had concerns or issues?" -> "Dispatch final code reviewer (files with concerns only)" [label="yes"];
    "Any task had concerns or issues?" -> "Use finishing-a-development-branch" [label="no"];
    "Dispatch final code reviewer (files with concerns only)" -> "Use finishing-a-development-branch";
}
```

## Review Level Decision Table

After the implementer reports back, use this table to decide:

| Task class | Status | Confidence | → Action |
|------------|--------|------------|----------|
| SIMPLE | DONE | any | ✅ Mark complete — no reviewers |
| MEDIUM | DONE | HIGH | Spec review only |
| MEDIUM | DONE | MEDIUM | Spec review only |
| MEDIUM | DONE | LOW | Spec review + code quality review |
| MEDIUM | DONE_WITH_CONCERNS | any | Spec review + code quality review |
| COMPLEX | DONE | HIGH | Spec review + code quality review |
| COMPLEX | DONE | LOW | Spec review + code quality review + flag for final review |
| COMPLEX | DONE_WITH_CONCERNS | any | Spec review + code quality review + flag for final review |
| any | BLOCKED | — | No review — address blocker first |
| any | NEEDS_CONTEXT | — | No review — provide context and re-dispatch |

## Final Code Review Gate

After all tasks complete:

**Skip final reviewer when:** All tasks completed DONE or DONE_WITH_CONCERNS with no spec or quality issues found by reviewers.

**Dispatch final reviewer when:** Any task was flagged (DONE_WITH_CONCERNS, LOW confidence on COMPLEX task, or a reviewer found issues that were then fixed).

**Scope the final reviewer tightly:** Provide only the files touched by flagged tasks — not the entire codebase.

## Model Selection

Use the least powerful model that can handle each role to conserve cost and increase speed.

**SIMPLE tasks:** Use a fast, cheap model for the implementer.

**MEDIUM tasks:** Cheap model for implementer, standard model for spec reviewer.

**COMPLEX tasks:** Standard model for implementer, most capable model for reviewers.

**Task complexity signals:**
- Touches 1-2 files with a complete spec → cheap model
- Touches multiple files with integration concerns → standard model
- Requires design judgment or broad codebase understanding → most capable model

## Handling Implementer Status

Implementer subagents report status AND confidence. Handle each combination per the decision table above.

**DONE + HIGH:** Implementation is straightforward, all requirements met, tests passing.

**DONE + MEDIUM:** Completed but required some judgment calls — verify spec alignment.

**DONE + LOW:** Implementer uncertain about correctness — treat as COMPLEX regardless of classification.

**DONE_WITH_CONCERNS:** Completed but has doubts. Read concerns before reviewing. If correctness concerns, escalate to full review. If observations only (e.g., "file is large"), note and proceed with normal review for class.

**NEEDS_CONTEXT:** Provide the missing context and re-dispatch.

**BLOCKED:** Assess the blocker:
1. Context problem → provide more context and re-dispatch with the same model
2. Task requires more reasoning → re-dispatch with a more capable model
3. Task too large → break into smaller pieces
4. Plan itself is wrong → escalate to the human

**Never** ignore an escalation or force the same model to retry without changes.

## Prompt Templates

- `./implementer-prompt.md` - Dispatch implementer subagent
- `./spec-reviewer-prompt.md` - Dispatch spec compliance reviewer subagent
- `./code-quality-reviewer-prompt.md` - Dispatch code quality reviewer subagent

## Example Workflow

```
You: I'm using Subagent-Driven Development to execute this plan.

[Read plan file once: docs/my/plans/feature-plan.md]
[Extract all 5 tasks with full text and context]
[Create TodoWrite with all tasks]

Task 1: Add PROGRESS_INTERVAL constant to config.ts
→ Classify: SIMPLE (1 file, mechanical)

[Dispatch implementer — cheap model]

Implementer:
  - Added PROGRESS_INTERVAL = 100 to config.ts
  - Confidence: HIGH
  - Committed

→ SIMPLE + DONE: ✅ Mark complete — no reviewers needed.

Task 2: Add verify/repair modes to sync command
→ Classify: MEDIUM (3 files, standard logic)

[Dispatch implementer — cheap model]

Implementer:
  - Added verify/repair modes, 8/8 tests passing
  - Confidence: MEDIUM
  - Committed

→ MEDIUM + DONE + MEDIUM confidence: Spec review only.

[Dispatch spec compliance reviewer]
Spec reviewer: ❌ Missing: Progress reporting (spec says "report every 100 items")

[Implementer fixes]
[Spec reviewer re-reviews] ✅ Spec compliant

→ Mark Task 2 complete. No code quality review needed (MEDIUM class).

Task 3: Integrate sync with storage layer and event bus
→ Classify: COMPLEX (5 files, integration between systems)

[Dispatch implementer — standard model]

Implementer:
  - Integrated sync, event bus, storage layer
  - Confidence: LOW (uncertain about event ordering)
  - Committed

→ COMPLEX + LOW confidence: Full review + flag for final review.

[Dispatch spec reviewer] ✅ Spec compliant
[Dispatch code quality reviewer] Issues (Important): Event handler not unsubscribed on teardown

[Implementer fixes]
[Code reviewer re-reviews] ✅ Approved. Flag: was COMPLEX + LOW confidence.

...

[After all tasks]
Task 1: no concerns. Task 2: spec issue found and fixed. Task 3: quality issue found and fixed.
→ Concerns exist → dispatch final reviewer scoped to files from Tasks 2 and 3 only.

Final reviewer: All requirements met, ready to merge.

Done!
```

## Advantages

**vs. Manual execution:**
- Subagents follow TDD naturally
- Fresh context per task (no confusion)
- Parallel-safe (subagents don't interfere)
- Subagent can ask questions (before AND during work)

**vs. Executing Plans:**
- Same session (no handoff)
- Continuous progress (no waiting)
- Review checkpoints right-sized per task

**Efficiency gains:**
- No file reading overhead (controller provides full text)
- Controller curates exactly what context is needed
- Subagent gets complete information upfront
- SIMPLE tasks complete with zero review overhead
- Final reviewer scoped tightly — not whole codebase

**Quality gates:**
- Self-review catches issues before handoff
- Spec compliance review prevents over/under-building (MEDIUM + COMPLEX)
- Code quality review ensures well-built implementation (COMPLEX only)
- Confidence rating surfaces uncertainty before it becomes a bug
- Final review triggered only when evidence warrants it

**Token cost (5-task plan, typical 2 SIMPLE / 2 MEDIUM / 1 COMPLEX mix):**
- Previous approach: 15 subagents minimum
- This approach: ~9 subagents — **~40% reduction**

## Red Flags

**Never:**
- Start implementation on main/master branch without explicit user consent
- Skip spec review for MEDIUM tasks
- Skip both reviews for COMPLEX tasks
- Dispatch multiple implementation subagents in parallel (conflicts)
- Make subagent read plan file (provide full text instead)
- Skip scene-setting context (subagent needs to understand where task fits)
- Ignore subagent questions (answer before letting them proceed)
- Accept "close enough" on spec compliance (spec reviewer found issues = not done)
- Skip review loops (reviewer found issues = implementer fixes = review again)
- Let implementer self-review replace spec review on MEDIUM/COMPLEX tasks
- **Start code quality review before spec compliance is ✅** (wrong order)
- Move to next task while either required review has open issues
- Classify a task DOWN under time pressure ("it's probably SIMPLE")

**If subagent asks questions:**
- Answer clearly and completely
- Provide additional context if needed
- Don't rush them into implementation

**If reviewer finds issues:**
- Implementer (same subagent) fixes them
- Reviewer reviews again
- Repeat until approved
- Don't skip the re-review

**If subagent fails task:**
- Dispatch fix subagent with specific instructions
- Don't try to fix manually (context pollution)

## Integration

**Required workflow skills:**
- **using-git-worktrees** - Ensures isolated workspace (creates one or verifies existing)
- **writing-plans** - Creates the plan this skill executes
- **requesting-code-review** - Code review template for reviewer subagents
- **finishing-a-development-branch** - Complete development after all tasks

**Subagents should use:**
- **test-driven-development** - Subagents follow TDD for each task

**Alternative workflow:**
- **executing-plans** - Use for parallel session instead of same-session execution
