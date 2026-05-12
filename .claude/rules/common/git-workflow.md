# Git Workflow

## Commit Format (Conventional Commits)
```
feat: add user profile endpoint
fix: correct JWT expiry calculation
chore: update NestJS to v11
refactor: extract auth logic into AuthService
test: add coverage for ProductService
docs: update API endpoint documentation
```

## Rules
- One logical change per commit
- Never commit: `.env`, `node_modules/`, build artifacts, secrets
- Commit message body explains WHY — the diff already shows what
- Never force-push to `main` or `develop`
- Squash fixup commits before merging

## Before Every Commit
1. `npm test` passes in the changed workspace
2. No TypeScript errors — `npm run build` succeeds
3. No `console.log` left in production code
4. Lint passes
