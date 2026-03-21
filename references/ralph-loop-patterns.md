# Ralph Loop Patterns Reference

Ralph Loop runs a command at regular intervals during development to catch issues early. This reference covers common patterns for different development phases.

## Core Patterns

### TypeScript Type Checking (Most Common)
```bash
/ralph-loop 5m cd <project-dir> && npx tsc --noEmit
```
**When:** Any TypeScript backend or fullstack development
**Interval:** 5 minutes (fast enough to catch errors, slow enough to not spam)
**What it catches:** Type mismatches, missing imports, interface violations, broken generics

### Build Verification
```bash
/ralph-loop 10m cd <project-dir> && npm run build 2>&1 | tail -30
```
**When:** Frontend development, especially when adding new components or pages
**Interval:** 10 minutes (builds are slower, don't want to overwhelm)
**What it catches:** Build errors, missing dependencies, SSR issues, CSS purging problems

### Test Suite
```bash
/ralph-loop 5m cd <project-dir> && npm test -- --watchAll=false 2>&1 | tail -20
```
**When:** During test-driven development phases or when modifying tested code
**Interval:** 5 minutes
**What it catches:** Test regressions, broken assertions, integration failures

### Dev Server Health
```bash
/ralph-loop 5m curl -sf http://localhost:3000/api/health || echo "SERVER DOWN"
```
**When:** During API development when a dev server is running
**Interval:** 5 minutes
**What it catches:** Server crashes, port conflicts, middleware failures

### Lint Check
```bash
/ralph-loop 10m cd <project-dir> && npx eslint src/ --quiet 2>&1 | tail -10
```
**When:** During large refactoring or when multiple agents edit files in parallel
**Interval:** 10 minutes
**What it catches:** Style violations, unused imports, potential bugs

## Phase-Based Assignment

| Development Phase | Primary Check | Secondary Check | Interval |
|---|---|---|---|
| Database/migrations | N/A (run manually) | N/A | — |
| Backend API routes | `tsc --noEmit` | `curl health` | 5m |
| AI/LLM integration | `tsc --noEmit` | — | 5m |
| Search/data handlers | `tsc --noEmit` | `npm test` | 5m |
| Frontend components | `npm run build` | `tsc --noEmit` | 10m |
| Integration testing | `npm test` | `tsc --noEmit` | 3m |
| Final verification | `tsc && build && test` | — | 3m |

## Lifecycle

1. **Start** Ralph Loop at the beginning of the first backend phase
2. **Adjust** the command and interval when switching between backend and frontend
3. **Increase frequency** (3m) during final integration testing
4. **Cancel** before the final commit: `/cancel-ralph`

## Troubleshooting

**Ralph Loop reports errors but agent hasn't committed yet:**
Expected — the agent is mid-edit. Wait for the next cycle.

**Ralph Loop keeps failing on the same error:**
The current agent may be stuck. Check their progress and provide guidance.

**Ralph Loop is too noisy:**
Increase interval or switch to a quieter check (e.g., `tsc` instead of full `build`).
