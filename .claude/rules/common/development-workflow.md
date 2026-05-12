# Development Workflow

## Before Writing Code
- For anything beyond a 1-line fix: run `/plan` first and wait for confirmation
- Identify which files will change before touching anything
- If the change spans both `client/` and `server/`: plan the API contract (types, endpoint shape) first

## Branch Strategy
- `main` — production-ready only
- `develop` — integration branch
- Feature branches: `feat/user-auth`, `fix/login-redirect`, `chore/update-deps`
- One feature per branch

## PR Guidelines
- Max ~400 lines changed per PR — split larger features
- Every PR needs at least one test change
- PR title follows conventional commit format: `feat: add user profile page`

## When to Stop and Ask
- Implementation requires changing more than 3 unrelated files
- Uncertain about the data contract between client and server
- Change touches authentication, authorization, or payment logic
- Existing tests break and the fix isn't obvious
