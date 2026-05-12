# Testing

## Coverage Requirements
- Service layer (NestJS): 80%+ — business logic lives here
- Controllers: test happy path + validation errors
- Utilities/helpers: 100% — pure functions, easy to test

## Test Types
- **Unit:** Service methods, utility functions, custom React hooks
- **Integration:** NestJS controllers with real service instances (mock only external deps: DB, APIs)
- **E2E:** Critical user flows only — login, core actions, payment

## What to Test
- Happy path
- Validation errors (missing/invalid input)
- Auth errors (unauthorized, forbidden)
- Edge cases mentioned in requirements

## What Not to Test
- Framework internals (NestJS guards themselves, Next.js routing)
- Simple getters/setters with no logic
- Generated or third-party code

## NestJS Pattern
```typescript
// Mock only external deps (DB, external APIs) — use real internal services
const module = await Test.createTestingModule({
  providers: [UserService, { provide: UserRepository, useValue: mockRepo }],
}).compile()
```

## Next.js Pattern
- Test custom hooks with `@testing-library/react`
- Test Server Components by calling them as async functions
- Mock `fetch` for API calls in component tests
