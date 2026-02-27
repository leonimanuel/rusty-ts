# Spec and build

## Configuration
- **Artifacts Path**: {@artifacts_path} → `.zenflow/tasks/{task_id}`

---

## Agent Instructions

Ask the user questions when anything is unclear or needs their input. This includes:
- Ambiguous or incomplete requirements
- Technical decisions that affect architecture or user experience
- Trade-offs that require business context

Do not make assumptions on important decisions — get clarification first.

If you are blocked and need user clarification, mark the current step with `[!]` in plan.md before stopping.

---

## Workflow Steps

### [x] Step: Technical Specification
<!-- chat-id: 913e1456-9d6e-48e2-8679-2c3c1365dd58 -->

Assess the task's difficulty, as underestimating it leads to poor outcomes.
- easy: Straightforward implementation, trivial bug fix or feature
- medium: Moderate complexity, some edge cases or caveats to consider
- hard: Complex logic, many caveats, architectural considerations, or high-risk changes

Create a technical specification for the task that is appropriate for the complexity level:
- Review the existing codebase architecture and identify reusable components.
- Define the implementation approach based on established patterns in the project.
- Identify all source code files that will be created or modified.
- Define any necessary data model, API, or interface changes.
- Describe verification steps using the project's test and lint commands.

Save the output to `{@artifacts_path}/spec.md` with:
- Technical context (language, dependencies)
- Implementation approach
- Source code structure changes
- Data model / API / interface changes
- Verification approach

If the task is complex enough, create a detailed implementation plan based on `{@artifacts_path}/spec.md`:
- Break down the work into concrete tasks (incrementable, testable milestones)
- Each task should reference relevant contracts and include verification steps
- Replace the Implementation step below with the planned tasks

Rule of thumb for step size: each step should represent a coherent unit of work (e.g., implement a component, add an API endpoint, write tests for a module). Avoid steps that are too granular (single function).

Important: unit tests must be part of each implementation task, not separate tasks. Each task should implement the code and its tests together, if relevant.

Save to `{@artifacts_path}/plan.md`. If the feature is trivial and doesn't warrant this breakdown, keep the Implementation step below as is.

---

### [ ] Step: Database migration and types

Create Supabase migration and TypeScript model types for streaks feature.
- Write `supabase/migrations/005_streaks.sql` with `lesson_completions` and `user_streaks` tables, RLS policies, updated_at triggers
- Add `src/types/models/lesson-completion.ts` and `src/types/models/user-streak.ts`
- Update `src/types/models/index.ts` to export new models
- Update `src/types/database.types.ts` to include new tables
- Verify: `pnpm run build` passes

---

### [ ] Step: Streak controller and routes

Implement streak business logic, controller, routes, and unit tests.
- Add `complete:lesson` permission to all roles in `src/utils/permissions.ts`
- Implement `src/api/controllers/streak-controller.ts` with:
  - `completeLesson` — upsert completion record (idempotent per user+lesson+day), upsert `user_streaks` with streak recalculation logic
  - `getMyStreak` — fetch current user's streak for a company
  - `getLessonCompletions` — list completions for a lesson (admin)
- Implement `src/api/routes/streak-routes.ts` with the three routes
- Mount routes in `src/api/app.ts`
- Write unit tests for streak calculation logic (pure helper function) in `streak-controller.test.ts`
- Verify: `pnpm run test`, `pnpm run lint`, `pnpm run build`
