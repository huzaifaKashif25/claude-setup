---
description: Review current changes for code quality, TypeScript correctness, and security issues.
---

1. Run `git diff` to identify all changed files
2. Invoke `code-reviewer` agent on all modified files
3. If any changed file touches auth, JWT, guards, permissions, or user data — also invoke `security-reviewer`
4. Report all findings grouped by severity: CRITICAL → WARNING → SUGGESTION
5. Fix all CRITICAL issues immediately
6. Present WARNING and SUGGESTION items to the user to decide on
