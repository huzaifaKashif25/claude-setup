# TypeScript Patterns

## Generics
- Constrain generics: `<T extends object>` not `<T>`
- Name generic params descriptively in complex types: `TEntity`, `TResponse`
- Use default generics to reduce boilerplate: `function wrap<T = unknown>(val: T)`

## Utility Types (use before writing custom types)
- `Partial<T>` — all fields optional (great for PATCH DTOs)
- `Required<T>` — all fields required
- `Pick<T, 'a' | 'b'>` — select specific fields
- `Omit<T, 'password'>` — exclude sensitive fields
- `ReturnType<typeof fn>` — infer return types
- `Awaited<T>` — unwrap Promise types

## Discriminated Unions for Results
```typescript
type Result<T> =
  | { success: true; data: T }
  | { success: false; error: string; code: number }

// TypeScript narrows automatically in if/switch
if (result.success) {
  console.log(result.data) // typed
}
```

## Zod for Runtime Validation (Frontend)
```typescript
import { z } from 'zod'

const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  name: z.string().min(1),
})

type User = z.infer<typeof UserSchema> // derive type from schema
```

## Typed API Client Pattern
```typescript
// client/lib/api.ts
async function apiClient<T>(path: string, options?: RequestInit): Promise<T> {
  const res = await fetch(`${process.env.NEXT_PUBLIC_API_URL}${path}`, {
    ...options,
    headers: { 'Content-Type': 'application/json', ...options?.headers },
  })
  if (!res.ok) throw new ApiError(res.status, await res.json())
  return res.json() as Promise<T>
}
```
