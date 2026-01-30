# Custom Flow 1 (Zencoder)

## Configuration
- **Artifacts Path**: {@artifacts_path} → `.zenflow/tasks/{task_id}`

---

## Workflow Steps

### [ ] Step: Planning 1 (Opus)
Use the Opus model to draft an initial plan for the task.

1. Capture key requirements, risks, and assumptions
2. Outline the implementation steps in order
3. Save the result to `{@artifacts_path}/plan-1.md`

### [ ] Step: Planning 2 (Opus)
Use the Opus model to draft a second, independent plan for the task.

1. Capture key requirements, risks, and assumptions
2. Outline the implementation steps in order
3. Save the result to `{@artifacts_path}/plan-2.md`

### [ ] Step: Planning 3 (Opus)
Use the Opus model to draft a third, independent plan for the task.

1. Capture key requirements, risks, and assumptions
2. Outline the implementation steps in order
3. Save the result to `{@artifacts_path}/plan-3.md`

### [ ] Step: Merge Plans (Opus)
Use the Opus model to merge the three plans into one consolidated plan.

1. Read `{@artifacts_path}/plan-1.md`, `{@artifacts_path}/plan-2.md`, and `{@artifacts_path}/plan-3.md`
2. Produce a unified, ordered plan with any conflicts resolved
3. Save the result to `{@artifacts_path}/merged-plan.md`

### [ ] Step: Execute Merged Plan
Implement the task using the merged plan as the source of truth.

1. Follow the steps in `{@artifacts_path}/merged-plan.md`
2. Implement required code changes
3. Add and run relevant tests and linters if applicable
4. Perform basic manual verification if applicable

Save a brief summary of what was done to `{@artifacts_path}/report.md` if significant changes were made.
