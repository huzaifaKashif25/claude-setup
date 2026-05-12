# Usage Guide — Next.js + NestJS Monorepo with Claude Code

## How Claude Reads Your Project

Every Claude Code session automatically reads:
- `CLAUDE.md` — project overview, architecture rules, agent table
- `.claude/rules/` — coding standards for TypeScript, Next.js, NestJS
- `.claude/agents/` — specialized agents available as tools
- `.claude/commands/` — slash commands you can invoke

You never need to explain the stack or repeat rules in your prompts — Claude already knows them.

---

## Quick Reference

| Scenario | What to use |
|----------|-------------|
| Fix a bug in a specific file | Direct prompt with file path |
| New UI component (no API) | Direct prompt with component spec |
| New API endpoint only | `/plan` then describe it |
| Full feature: UI + endpoint | `/feature <description>` |
| Investigate a bug | Direct prompt with error + file path |
| Review before committing | `/review` |
| Large or unclear feature | `/plan <description>` |
| Test-first implementation | `/tdd <what to build>` |

---

## Scenario 1: Quick Fix in a Specific File

**When:** You know exactly what's wrong and where.

**Prompt pattern:**
```
Fix [the specific issue] in [file path].
[One sentence of context about expected behavior.]
```

**Examples:**

```
Fix the email validation in server/src/modules/auth/dto/register.dto.ts —
it currently allows emails without a domain extension.
```

```
The loading spinner in client/components/ui/Button.tsx disappears too early.
It should stay visible until the async action resolves, not just when the click fires.
```

**Tips:**
- Always include the file path — Claude reads it immediately without you pasting code
- Describe what it *should* do, not just "it's broken"
- No need for `/plan` on changes under ~20 lines

---

## Scenario 2: New UI Component (Frontend Only)

**When:** You need a new component or page with no backend changes.

**Prompt pattern:**
```
Create a [ComponentName] component in client/components/[ui|features|layouts]/.

It should:
- [behavior or visual requirement]
- [behavior or visual requirement]

[Server Component or Client Component — state which one if you know]
[Reference an existing component if there's a similar one to follow]
```

**Example:**

```
Create a UserAvatarDropdown component in client/components/ui/.

It should:
- Display the user's avatar image (or their initials in a colored circle if no image)
- Show a dropdown on click with: Profile, Settings, Sign Out links
- Call the logout Server Action on Sign Out click

This is a Client Component (has click state). Use it in the top nav bar
inside client/components/layouts/DashboardLayout.tsx.
```

**Tips:**
- Say whether it needs state/events (Client Component) or is display-only (Server Component)
- Reference an existing similar component if one exists
- Mention Tailwind preferences (dark mode support, responsive breakpoints, etc.)

---

## Scenario 3: New API Endpoint (Backend Only)

**When:** You need a new NestJS endpoint with no frontend changes yet.

**Best approach — use `/plan` first:**

```
/plan

Add a [METHOD] /api/[path] endpoint to the [module] module.

Request: [describe input — URL params, body fields, query params]
Response: [describe the return shape]
Auth: [public | requires JWT | admin only]
Business logic: [what it does, what tables it touches]
Include DTO, service method, controller route, and unit tests.
```

**Example:**

```
/plan

Add a GET /api/users/:id/orders endpoint to the users module.

Request: URL param `id` (user UUID), query params `page` (default 1) and `limit` (default 20)
Response: { data: OrderSummary[], total: number, page: number }
Auth: Requires JWT — user can only fetch their own orders
Business logic: Returns paginated orders from the orders table for the given user,
sorted by createdAt descending.
Include OrderSummaryDto, service method, controller route, and unit tests.
```

**Why `/plan` first?** Claude will define the DTO shapes and service contract before writing code, so you can adjust before anything is built.

---

## Scenario 4: Full Feature (UI + API Endpoint)

**The most powerful pattern.** Use the `/feature` command for anything end-to-end.

**Prompt pattern:**
```
/feature

[Feature name]: [one-line summary]

User story: As a [user type], I want to [action] so that [benefit].

Backend:
- [METHOD] /api/[path] — [purpose]
- [METHOD] /api/[path] — [purpose]

Frontend:
- [route path]: [what the page shows]
- [key interactions]: [what the user can do]

Data: [key entities or data shapes involved]
Auth: [who can access this]
Edge cases: [any known tricky scenarios]
```

**Example:**

```
/feature

Product Reviews: Allow users to leave star ratings and written reviews on products.

User story: As a buyer, I want to leave a review on a product so other users
can make informed purchase decisions.

Backend:
- POST /api/products/:id/reviews — create a review (auth required)
- GET /api/products/:id/reviews — list reviews with pagination (public)
- DELETE /api/reviews/:id — delete own review (auth required)

Frontend:
- /products/[id] page: add ReviewList component below product details
- Add ReviewForm component (1–5 star picker + textarea) for logged-in users only
- Show average rating in the product header

Data: Review { rating: 1-5, comment: string }, ReviewResponse (includes author name/avatar)
Auth: Viewing is public, creating/deleting requires JWT
Edge cases: User can only submit one review per product, can delete their own
```

**What Claude does:**
1. Invokes `planner` — shows you every file it will touch
2. You confirm (or adjust the plan)
3. Builds backend: DTO → service → controller → tests
4. Builds frontend: types → API client → components → page
5. Runs `code-reviewer` on everything
6. Runs `security-reviewer` if auth is involved

---

## Scenario 5: Bug Investigation

**When:** Something is broken and you don't know why.

**Prompt pattern:**
```
[What's happening] vs [what should happen].

Steps to reproduce:
1. [step]
2. [step]

Relevant files: [any files you suspect]

Error:
[paste error message or stack trace]
```

**Example:**

```
Users get a 401 Unauthorized error when calling GET /api/users/me immediately
after a successful login, even though the login response includes a valid JWT.

Steps to reproduce:
1. POST /api/auth/login with valid credentials — get 200 + token
2. Immediately GET /api/users/me with Authorization: Bearer <token>
3. Get 401 {"statusCode":401,"message":"Unauthorized"}

Relevant files: server/src/modules/auth/, server/src/common/guards/jwt-auth.guard.ts

Error:
JsonWebTokenError: invalid signature
  at /server/node_modules/jsonwebtoken/verify.js:89
```

**Tips:**
- Always paste the stack trace — it cuts investigation time in half
- Mention what you've already tried
- Don't paste large code blocks yourself — just give the path and Claude reads it

---

## Scenario 6: Refactoring

**When:** Cleaning up, extracting shared logic, or restructuring without changing behavior.

**Prompt pattern:**
```
Refactor [what] in [file path] to [goal].

Constraints:
- Don't change external/public behavior
- All existing tests must keep passing
- [any other constraints]
```

**Example:**

```
Refactor server/src/modules/auth/auth.service.ts.

The validateUser() and login() methods are too large (80+ lines each).
Extract token generation into a private createTokenPair(userId: string) method
and credential checking into a private validateCredentials(email, password) method.

Constraints:
- Public API of AuthService must not change
- All existing auth tests must pass after the refactor
```

---

## Scenario 7: Pre-Commit Review

**Before every PR, run:**

```
/review
```

Claude will:
1. Diff all staged/changed files
2. Run the `code-reviewer` agent (TypeScript, patterns, logic)
3. Auto-run `security-reviewer` if auth or user data is touched
4. Report findings as `[CRITICAL]`, `[WARNING]`, `[SUGGESTION]`

Fix all `[CRITICAL]` items before committing. `[WARNING]` is your call. `[SUGGESTION]` is optional.

---

## Prompting Tips

**Be specific about file paths.**
`client/components/ui/Button.tsx` is better than "the button component".

**Include the why.**
"This endpoint needs pagination because the table will have 100k+ rows" helps Claude make better implementation choices automatically.

**Describe behavior, not implementation.**
"Users should only see their own orders" is better than "add a userId filter to the query" — let Claude figure out the implementation details.

**Write a mini-spec for full features.**
The more detail in your `/feature` prompt, the less back-and-forth you'll need. Include: auth requirements, edge cases, and the user story.

**Use `/plan` when scope is unclear.**
If you're not sure how many files will change or where logic should live, run `/plan` first. It's fast and prevents wasted work.

**Let Claude read files — don't paste them.**
Just mention the path. Claude will read it. Pasting code wastes your context window.

---

## Available Slash Commands

| Command | Purpose |
|---------|---------|
| `/plan <description>` | Generate implementation plan — no code until you confirm |
| `/feature <description>` | Full end-to-end feature: plan → backend → frontend → review |
| `/tdd <what to build>` | Write failing tests first, then implement |
| `/review` | Code quality + security review of current git diff |

---

## MCP Servers (Auto-activated)

| MCP | What it does | When Claude uses it |
|-----|-------------|-------------------|
| **Context7** | Pulls live Next.js, NestJS, Tailwind, TypeScript docs | When you ask about a framework API or feature |
| **Playwright** | Browser automation | When testing UI or running E2E flows |

---

## Initializing the Actual Projects

When you're ready to scaffold, run these from the project root:

```bash
# Frontend — Next.js 15 with App Router
cd client
npx create-next-app@latest . --typescript --tailwind --app --src-dir --import-alias "@/*"

# Backend — NestJS
cd ../server
npx @nestjs/cli new . --package-manager npm
```

After init, update `CLAUDE.md` with the real package scripts (they may differ from the defaults in this file).

---

## Project Structure After Init

```
my-app/
  client/              # Next.js 15 — npm run dev → :3000
  server/              # NestJS    — npm run start:dev → :3001
  CLAUDE.md            # Claude reads this on every session
  usage-guide.md       # This file
  .mcp.json            # MCP server config (Context7, Playwright)
  .gitignore
  .claude/
    settings.json      # Permissions for Claude's tool use
    agents/            # planner, code-reviewer, security-reviewer
    commands/          # /plan, /feature, /tdd, /review
    rules/
      common/          # coding-style, workflow, testing, git
      typescript/      # TypeScript patterns
      nextjs/          # App Router patterns
      nestjs/          # Module, DTO, service patterns
```
