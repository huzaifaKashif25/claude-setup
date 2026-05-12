# Claude Setup — Next.js + NestJS Monorepo

A full-stack TypeScript monorepo with a **Next.js 15** frontend and a **NestJS** backend, pre-configured with Claude Code agents, coding rules, and MCP integrations for an AI-assisted development workflow.

---

## Tech Stack

| Layer      | Technology                                        |
| ---------- | ------------------------------------------------- |
| Frontend   | Next.js 16 (App Router), TypeScript, Tailwind CSS |
| Backend    | NestJS, TypeScript, REST API                      |
| Auth       | JWT via httpOnly cookies + `JwtAuthGuard`         |
| Testing    | Jest (unit), Playwright (E2E)                     |
| AI Tooling | Claude Code agents, Context7 MCP, Playwright MCP  |

---

## Project Structure

```
my-app/
├── client/                   # Next.js 16 frontend
│   ├── app/                  # App Router — pages, layouts, loading, error
│   ├── components/
│   │   ├── ui/               # Generic: Button, Input, Modal, Card
│   │   ├── features/         # Feature-specific: UserCard, ProductGrid
│   │   └── layouts/          # Wrappers: DashboardLayout, AuthLayout
│   ├── lib/                  # API client, custom hooks, utilities
│   └── types/                # Frontend TypeScript types
├── server/                   # NestJS backend
│   └── src/
│       ├── modules/          # Feature modules (module, controller, service, dto, entities)
│       ├── common/           # Guards, pipes, filters, decorators, interceptors
│       ├── config/           # Configuration modules
│       └── main.ts           # Entry point
├── .claude/
│   ├── agents/               # planner, code-reviewer, security-reviewer
│   ├── commands/             # /plan, /feature, /tdd, /review
│   └── rules/                # TypeScript, Next.js, NestJS, common coding standards
├── CLAUDE.md                 # Project context for Claude Code
├── usage-guide.md            # Detailed Claude Code usage patterns
└── .mcp.json                 # MCP server config (Context7, Playwright)
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm 10+

### 1. Install dependencies

```bash
npm install
```

### 2. Scaffold the workspace packages

```bash
# Frontend — Next.js 15
cd client
npx create-next-app@latest . --typescript --tailwind --app --import-alias "@/*"

# Backend — NestJS
cd ../server
npx @nestjs/cli new . --package-manager npm --skip-install
```

Then re-run `npm install` from the root to hoist all dependencies.

### 3. Configure environment

```bash
# client/.env.local
NEXT_PUBLIC_API_URL=http://localhost:3001
```

### 4. Run in development

```bash
# Both apps in parallel (Turborepo)
npm run dev

# Or individually
cd client && npm run dev   # http://localhost:3000
cd server && npm run dev   # http://localhost:3001
```

---

## Running Tests

```bash
# All workspaces
npm test

# E2E only
npm run test:e2e

# Single workspace
cd client && npm test
cd server && npm test
```

---

## Architecture Decisions

- All API routes are prefixed with `/api` on the NestJS server
- Next.js components are Server Components by default — Client Components only when browser APIs or interactivity are needed
- No business logic in controllers or page components — services and hooks only
- Every NestJS endpoint has a DTO validated with `class-validator`
- Global `ValidationPipe` is enabled with `{ whitelist: true, transform: true }`
- `"strict": true` is enforced in all `tsconfig.json` files — no `any` types

---

## Claude Code Integration

This project is pre-configured for [Claude Code](https://claude.ai/code) with specialized agents and slash commands.

### Slash Commands

| Command                  | Purpose                                                             |
| ------------------------ | ------------------------------------------------------------------- |
| `/plan <description>`    | Generate an implementation plan before writing any code             |
| `/feature <description>` | Build a full end-to-end feature: plan → backend → frontend → review |
| `/tdd <what to build>`   | Write failing tests first, then implement                           |
| `/review`                | Code quality + security review of the current git diff              |

### Agents

| Agent               | When to use                                              |
| ------------------- | -------------------------------------------------------- |
| `planner`           | Before building any non-trivial feature                  |
| `code-reviewer`     | Before committing — checks TypeScript patterns and logic |
| `security-reviewer` | When auth or user data is involved                       |

### MCP Servers

| MCP            | Purpose                                                   |
| -------------- | --------------------------------------------------------- |
| **Context7**   | Pulls live docs for Next.js, NestJS, Tailwind, TypeScript |
| **Playwright** | Browser automation for E2E testing and UI verification    |

> See [`usage-guide.md`](./usage-guide.md) for detailed prompting patterns and examples.

---

## Code Standards

- Conventional commits: `feat:`, `fix:`, `chore:`, `refactor:`, `test:`
- No `console.log` in production code
- 80%+ test coverage on the service layer
- No `any` type — use `unknown` + type guards or proper generics
