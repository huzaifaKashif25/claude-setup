# Project — Next.js + NestJS Monorepo

## Stack
- **Frontend:** Next.js 15 (App Router), TypeScript, Tailwind CSS — `client/`
- **Backend:** NestJS, TypeScript, REST API — `server/`
- **Language:** TypeScript strict mode throughout

## Project Layout
```
client/
  app/              # Next.js App Router (pages, layouts, loading, error)
  components/       # Reusable UI components
    ui/             # Generic: Button, Input, Modal, Card
    features/       # Feature-specific: UserCard, ProductGrid
    layouts/        # Wrappers: DashboardLayout, AuthLayout
  lib/              # API client, custom hooks, utilities
  types/            # Frontend-specific TypeScript types
server/
  src/
    modules/        # Feature modules (each: module, controller, service, dto/, entities/)
    common/         # Guards, pipes, filters, decorators, interceptors
    config/         # Configuration modules
    main.ts         # Entry point
```

## Dev Commands
```bash
# All apps in parallel (from repo root)
npm run dev                        # client :3000 + server :3001

# Individual workspaces
cd client && npm run dev           # http://localhost:3000
cd server && npm run dev           # http://localhost:3001

# Tests
npm test                           # All workspaces
npm run test:e2e                   # E2E only
cd server && npm run test:e2e      # NestJS E2E only
```

## Key Architecture Rules
- All API routes prefixed with `/api` on the NestJS server
- Frontend reads API URL from `process.env.NEXT_PUBLIC_API_URL`
- Auth: JWT in httpOnly cookies, validated via `JwtAuthGuard`
- Every NestJS endpoint has a DTO with `class-validator` decorators
- Server Components by default in Next.js — Client Components only when browser APIs/interactivity needed
- No business logic in controllers (NestJS) or page components (Next.js) — services and hooks only
- Global `ValidationPipe` enabled with `{ whitelist: true, transform: true }` in `main.ts`

## Agents
| Task | Agent |
|------|-------|
| Plan a feature before coding | `planner` |
| Review code quality | `code-reviewer` |
| Check auth/API security | `security-reviewer` |

## Non-Negotiable Rules
- `"strict": true` in all tsconfigs — no exceptions
- No `any` type — use `unknown` + type guards or proper generics
- All NestJS incoming data goes through DTO + `ValidationPipe`
- 80%+ test coverage on service layer
- Conventional commits: `feat:`, `fix:`, `chore:`, `refactor:`, `test:`
- No `console.log` left in production code
