# Technical Specification: Streaks for Lesson Progression

## Complexity Assessment: **Medium**
Moderate complexity — involves a new DB schema, streak calculation logic, a new controller/routes, and type definitions, following established patterns. Main caveat: timezone-aware day comparison for streak continuity.

---

## Technical Context

- **Language**: TypeScript (ESM)
- **Runtime**: Node.js 22
- **Framework**: Express 4
- **Database**: Supabase (PostgreSQL) with Row Level Security
- **Auth**: Supabase JWT auth, permission middleware via `requirePermission`
- **Testing**: Vitest
- **Linting**: ESLint + Prettier (`npm run lint`, `npm run test`)

---

## Implementation Approach

### Streak Definition
A **streak** is the count of consecutive calendar days (UTC) on which a user completed at least one lesson. Key rules:
- Completing a lesson records a `lesson_completions` row (idempotent per user+lesson+day).
- On each completion, recalculate the user's streak:
  - If `last_activity_date` was **yesterday** → increment `current_streak`.
  - If `last_activity_date` was **today** → no change (already counted).
  - If `last_activity_date` was **earlier or null** → reset `current_streak` to 1.
- `longest_streak` is updated whenever `current_streak` exceeds it.

### Route Design
All routes are scoped under an existing company context (matching auth middleware pattern):

```
POST   /api/companies/:companyId/lessons/:lessonId/complete   → mark lesson complete, update streak
GET    /api/companies/:companyId/streaks/me                   → get current user's streak info
GET    /api/companies/:companyId/lessons/:lessonId/completions → list completions for a lesson (admin)
```

---

## Source Code Structure Changes

### New Files
| File | Purpose |
|------|---------|
| `src/types/models/lesson-completion.ts` | `LessonCompletion` model type |
| `src/types/models/user-streak.ts` | `UserStreak` model type |
| `src/api/controllers/streak-controller.ts` | Controller: complete lesson, get streak |
| `src/api/routes/streak-routes.ts` | Express routes for streak endpoints |
| `supabase/migrations/005_streaks.sql` | DB migration: new tables + RLS |

### Modified Files
| File | Change |
|------|--------|
| `src/types/database.types.ts` | Add `lesson_completions` and `user_streaks` table types |
| `src/types/models/index.ts` | Export new models |
| `src/api/app.ts` | Mount streak routes |
| `src/utils/permissions.ts` | Add `complete:lesson` permission for students |

---

## Data Model Changes

### `lesson_completions` table
```sql
CREATE TABLE lesson_completions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    lesson_id UUID NOT NULL REFERENCES lessons(id) ON DELETE CASCADE,
    completed_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, lesson_id, (completed_at::date))
);
```

### `user_streaks` table
```sql
CREATE TABLE user_streaks (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    company_id UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    current_streak INTEGER NOT NULL DEFAULT 0,
    longest_streak INTEGER NOT NULL DEFAULT 0,
    last_activity_date DATE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, company_id)
);
```

### TypeScript Models

**`LessonCompletion`**:
```ts
interface LessonCompletion extends BaseModel {
  user_id: string
  lesson_id: string
  completed_at: string
}
```

**`UserStreak`**:
```ts
interface UserStreak extends BaseModel {
  user_id: string
  company_id: string
  current_streak: number
  longest_streak: number
  last_activity_date: string | null
}
```

---

## API / Interface Changes

### `POST /api/companies/:companyId/lessons/:lessonId/complete`
- **Auth**: `requirePermission('complete:lesson')` (students + above)
- **Body**: none required
- **Response 200**:
  ```json
  {
    "completion": { "id": "...", "lesson_id": "...", "completed_at": "..." },
    "streak": { "current_streak": 5, "longest_streak": 12, "last_activity_date": "2026-02-26" }
  }
  ```

### `GET /api/companies/:companyId/streaks/me`
- **Auth**: `requirePermission('view:lesson')` (all authenticated members)
- **Response 200**:
  ```json
  { "current_streak": 5, "longest_streak": 12, "last_activity_date": "2026-02-26" }
  ```

### `GET /api/companies/:companyId/lessons/:lessonId/completions`
- **Auth**: `requirePermission('view:analytics')`
- **Response 200**: array of completion records

---

## Permissions Change

Add `complete:lesson` to `permissions.ts`:
- `admin`, `company_admin`, `content_creator`, `student` → all have `complete:lesson`

---

## Verification Approach

1. **Unit tests** (`vitest`) for streak calculation logic (pure function):
   - First completion → streak = 1
   - Completion on same day → streak unchanged
   - Completion on consecutive day → streak + 1
   - Completion after gap → streak = 1
   - `longest_streak` updates correctly

2. **Lint**: `pnpm run lint`
3. **Type check**: `pnpm run build` (tsc)
4. **Manual**: Call completion endpoint via curl/Postman, verify streak values in DB
