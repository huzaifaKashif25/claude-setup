---
description: Plan a feature or change before writing any code. Produces a structured implementation plan and waits for confirmation.
argument-hint: "<feature description>"
---

Invoke the `planner` agent with the provided description.

The planner will:
1. Explore the codebase to understand existing patterns
2. Define the API contract between client and server
3. List every file to create or modify with its purpose
4. Identify risks and open questions

Do not write any code until the user confirms the plan.
