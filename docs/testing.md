# Testing

`app/test/setup.ts` exports `createTestDb`, which builds a fresh in-memory SQLite database and applies the real migrations from `drizzle/`, keeping test and production schemas in sync. `seedBaseData` inserts a user, instructor, category, and course to build on.

Services import the shared `db` singleton, so tests mock the module with a **getter** — the binding stays live across `beforeEach` — and import the module under test **after** the mock:

```ts
let testDb: ReturnType<typeof createTestDb>;

vi.mock("~/db", () => ({
  get db() {
    return testDb;
  },
}));

import { getCourseById } from "~/services/courseService";

beforeEach(() => {
  testDb = createTestDb();
});
```

Move that import above the mock and the service captures the real database silently.

Vitest runs with `globals: true` and `vite-tsconfig-paths`: `describe`/`it`/`expect` need no import, and `~/*` resolves.
