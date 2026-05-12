# Coding Style

## TypeScript
- Always `"strict": true` — never disable strictness to fix errors, fix the types
- Never use `any` — use `unknown` + type guards, or proper generics
- Prefer `interface` for object shapes, `type` for unions/intersections
- Use `readonly` for properties that should not change after construction
- Use `as const` for literal arrays and objects used as constants

## Naming
- Files: `kebab-case.ts` / `kebab-case.tsx`
- Classes, Interfaces, Types, Enums: `PascalCase`
- Functions, methods, variables: `camelCase`
- Constants: `SCREAMING_SNAKE_CASE`
- React components: `PascalCase` filename and function name

## Functions
- Pure functions wherever possible — same input, same output
- Max 3 parameters; use an options object beyond that
- One responsibility per function
- No boolean flag parameters — use separate functions or an enum

## Immutability
- Never mutate function parameters
- Create new objects with spread: `{ ...existing, key: newValue }`
- Use `Array.map/filter/reduce` — avoid `push/splice/sort` on the original

## Exports
- Named exports everywhere except Next.js pages, layouts, and error boundaries
- No default exports from utility or component files

## Error Handling
- Never swallow errors silently — `catch (e) {}` is forbidden
- Log the error and either re-throw or return a typed error result
- Use discriminated unions for expected failures:
  `{ success: true; data: T } | { success: false; error: string; code: number }`
