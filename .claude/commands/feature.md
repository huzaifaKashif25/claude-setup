---
description: Full end-to-end feature implementation — plan, backend, frontend, tests, and review.
argument-hint: "<feature description>"
---

Complete feature implementation workflow for the Next.js + NestJS monorepo:

**Phase 1 — Plan**
- Invoke `planner` agent with the feature description
- Present the plan to the user
- Wait for confirmation before writing any code

**Phase 2 — Shared Types**
- Define TypeScript interfaces for the API request/response shapes
- These mirror the NestJS DTOs and live in `client/types/`

**Phase 3 — Backend (`server/`)**
- Create NestJS module (if new feature domain)
- Create DTOs with `class-validator` decorators
- Implement service with business logic
- Implement controller (thin — delegates to service)
- Write service unit tests
- Verify: `cd server && npm test` passes

**Phase 4 — Frontend (`client/`)**
- Add typed API client function(s) in `client/lib/api.ts`
- Create page component(s) in `client/app/`
- Create supporting UI components in `client/components/`
- Add loading states (`loading.tsx`) and error states (`error.tsx`)
- Verify: `cd client && npm test` passes (if tests apply)

**Phase 5 — Review**
- Invoke `code-reviewer` on all new and changed files
- Invoke `security-reviewer` if the feature touches auth or user data
- Fix any CRITICAL findings before reporting completion

Report progress and surface blockers between phases.
