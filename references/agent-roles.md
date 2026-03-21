# Agent Role Reference

Detailed role definitions for implementation plan agent teams. Read this when assigning agents to tasks.

## Role Definitions

### DB Architect
**When:** Database migrations, schema design, RLS policies, RPC functions, indexes
**Model:** sonnet (mechanical, well-defined tasks)
**Skills:** `security-review` (audit RLS, SECURITY DEFINER), `verification-before-completion`
**MCPs:** `supabase` (apply_migration, execute_sql, list_tables, list_extensions)
**Prompt context:** Include table schemas, existing RLS patterns, naming conventions

### Backend Architect
**When:** API routes, server logic, provider abstractions, webhook handlers, middleware
**Model:** opus (judgment-heavy, multi-file coordination)
**Skills:** `test-driven-development`, `verification-before-completion`
**MCPs:** `context7` (SDK docs), `read-website-fast` (API documentation)
**Prompt context:** Include existing route patterns, auth middleware, error handling conventions

### AI Engineer
**When:** LLM integration, prompt engineering, structured output, embeddings, AI pipelines
**Model:** opus (requires deep understanding of AI patterns)
**Skills:** `ai-sdk` (if using Vercel AI SDK), `test-driven-development`
**MCPs:** `openaiDeveloperDocs` (search_openai_docs, get_openapi_spec), `context7`
**Prompt context:** Include model constraints (e.g., gpt-5-nano has no temperature), token budgets

### Data Specialist
**When:** Search logic, data transformation, aggregation, filtering, pagination
**Model:** sonnet (algorithmic, well-defined)
**Skills:** `test-driven-development`
**MCPs:** `supabase` (execute_sql for testing queries)
**Prompt context:** Include existing query patterns, indexes, performance constraints

### Security Engineer
**When:** Rate limiting, authentication, authorization, credit systems, abuse prevention
**Model:** opus (security requires adversarial thinking)
**Skills:** `security-review`, `test-driven-development`
**MCPs:** `supabase` (test credit RPCs, verify RLS)
**Prompt context:** Include threat model, existing auth patterns, compliance requirements

### Frontend Engineer
**When:** UI components, pages, forms, settings panels, admin dashboards
**Model:** sonnet (component work is well-defined with clear patterns)
**Skills:** `frontend-design`, `shadcn`, `web-design-guidelines`, `vercel-react-best-practices`, `vercel-composition-patterns`
**MCPs:** `chrome-devtools` (take_screenshot, navigate_page for visual verification)
**Prompt context:** Include existing component patterns, design system tokens, existing page layouts

### QA Engineer
**When:** Integration tests, end-to-end verification, edge case testing, cookbook tests
**Model:** opus (needs to understand full system to test it)
**Skills:** `verification-before-completion`, `systematic-debugging`
**MCPs:** `supabase` (verify data), `chrome-devtools` (UI verification)
**Prompt context:** Include existing test patterns, test accounts, verification scripts

## Model Selection Guide

| Complexity | Model | Examples |
|---|---|---|
| Mechanical (1-2 files, clear spec) | sonnet/haiku | Write a type file, create a migration, add a component |
| Integration (multi-file, patterns) | sonnet | Wire up an API route, connect handler to pipeline |
| Judgment (design decisions, security) | opus | Architect provider abstraction, design rate limiter, AI prompts |

## When to Skip Roles

Not every plan needs all roles:
- **No database changes?** Skip DB Architect
- **No AI integration?** Skip AI Engineer
- **No UI changes?** Skip Frontend Engineer
- **< 5 tasks total?** Combine Backend + Security into one agent
