# Plan Document Template

Copy and adapt this template when writing implementation plans.

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** RECOMMENDED SUB-SKILL: Use superpowers:subagent-driven-development
> or superpowers:executing-plans to implement this plan task-by-task. If unavailable,
> execute steps manually in order. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence — what does this build?]

**Architecture:** [2-3 sentences about the approach]

**Tech Stack:** [Key technologies and libraries]

**Spec:** `[path to spec document]`

---

## Agent Team Roster

| Agent Role | ID | Skills | MCPs | Phases | Model |
|---|---|---|---|---|---|
| **[Role Name]** | `role-id` | `skill-1`, `skill-2` | `mcp-1` (specific_tool), `mcp-2` | N, M | sonnet/opus |

### Skill/MCP Rationale

- **[Role]** uses `[skill]` because [why]. Uses `[mcp]` (tool_name) to [what for].

## Ralph Loop Integration

| Phase | Ralph Command | Interval | Purpose |
|---|---|---|---|
| N-M (Backend) | `cd <dir> && npx tsc --noEmit` | 5m | Catch type errors |
| X-Y (Frontend) | `cd <dir> && npm run build 2>&1 \| tail -30` | 10m | Catch build errors |

## Multi-Agent Bus

Bus file: `.claude/agent-bus.json`

[Describe which phases run in parallel and which are sequential]

---

## Phase N: [Phase Name]

**Agent:** `role-id` ([Role Name])
**Skills:** @skill-1, @skill-2
**MCPs:** `mcp-name` (specific tools used)
**Bus dependency:** [What must complete first]

### Task N.M: [Task Name]

**Files:**
- Create: `exact/path/to/new/file.ts`
- Modify: `exact/path/to/existing/file.ts`
- Test: `tests/path/to/test.ts`

**Context for agent:** [What the agent needs to read/understand before starting.
Include specific file paths, existing patterns to follow, constraints.]

- [ ] **Step 1: [Action]**

[Exact code, command, or instruction]

- [ ] **Step 2: [Action]**

[Exact code, command, or instruction]

- [ ] **Step 3: Verify**

```bash
[verification command with expected output]
```

- [ ] **Step 4: Commit**

```bash
git add [specific files]
git commit -m "feat([scope]): [description]"
```

---

## Execution Summary

| Phase | Agent | Parallel? | Ralph Loop | Tasks |
|---|---|---|---|---|
| 1. [Name] | `role-id` | No | — | N |
| 2. [Name] | `role-id` | No | `tsc` @ 5m | N |
| 3a. [Name] | `role-id` | **Yes (with 3b)** | `tsc` @ 5m | N |
| 3b. [Name] | `role-id` | **Yes (with 3a)** | `tsc` @ 5m | N |
| **Total** | | | | **N tasks** |

## Ralph Loop Commands Reference

```bash
# Start for backend phases:
/ralph-loop 5m [command]

# Switch for frontend phases:
/ralph-loop 10m [command]

# Cancel before final commit:
/cancel-ralph
```
```
