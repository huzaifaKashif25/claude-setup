# Next.js Patterns (App Router)

## Server vs Client Components
- Default to Server Components — faster, no bundle cost
- Add `'use client'` only when you need:
  - `useState`, `useReducer`, `useEffect`
  - Browser APIs (`localStorage`, `window`, etc.)
  - Event handlers requiring interactivity
  - Third-party client-only libraries

## Data Fetching (Server Components)
```typescript
// Fetch directly in async Server Components — no useEffect needed
export default async function ProductsPage() {
  const products = await getProducts() // server-side, runs at request time
  return <ProductList products={products} />
}
```

## Server Actions (Mutations)
```typescript
// client/app/actions/user.ts
'use server'
import { revalidatePath } from 'next/cache'

export async function updateProfile(formData: FormData) {
  // 1. Validate session
  // 2. Call backend API
  await apiClient('/users/me', { method: 'PATCH', body: JSON.stringify(data) })
  // 3. Revalidate cached data
  revalidatePath('/profile')
}
```

## Route Structure
```
app/
  (auth)/             # Route group — shared auth layout, no URL segment
    login/page.tsx
    register/page.tsx
  (app)/              # Route group — authenticated pages
    dashboard/page.tsx
    profile/page.tsx
  layout.tsx          # Root layout
  page.tsx            # Home page
```

## Component Rules
- `next/image` for all images — never raw `<img>`
- `next/link` for all internal navigation — never raw `<a>`
- Loading states via `loading.tsx`, error boundaries via `error.tsx`
- Metadata via `export const metadata` or `generateMetadata()`

## Environment Variables
- `NEXT_PUBLIC_*` — accessible on client (never put secrets here)
- All others — server-only, safe for secrets and API keys
