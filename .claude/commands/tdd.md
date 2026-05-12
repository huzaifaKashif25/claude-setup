---
description: Test-driven development workflow. Write failing tests first, then implement to pass them.
argument-hint: "<what to implement>"
---

Follow this strict TDD workflow:

1. **Understand** — Read the relevant module to understand existing structure and patterns
2. **Write tests first** — Create the test file with failing tests describing expected behavior
   - NestJS: service unit tests + controller integration tests
   - Next.js: custom hook tests and utility function tests
3. **Confirm** — Show the failing tests to the user and wait for confirmation before implementing
4. **Implement** — Write the minimum code to make tests pass
5. **Refactor** — Clean up without breaking tests
6. **Verify** — Run `npm test` in the affected workspace and confirm all pass

Never write implementation code before the tests exist.
