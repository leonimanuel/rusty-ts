# Triple Plan & Merge

## Configuration
- **Artifacts Path**: {@artifacts_path} → `.zenflow/tasks/{task_id}`
- **Model**: opus (for all planning and merge steps)

---

## Agent Instructions

This workflow generates three independent implementation plans for a task, then merges them into a comprehensive unified plan before execution. Each planning step approaches the task from a different perspective to ensure thorough coverage.

### Workflow Overview

1. **Planning Phase**: Three sequential planning steps, each using Opus to create an independent implementation plan
2. **Merge Phase**: A synthesis step that combines the three plans into one unified plan
3. **Execution Phase**: Implementation based on the merged plan

All planning artifacts are saved to `{@artifacts_path}/` for review and reference.

---

## Workflow Steps

### [ ] Step: Planning Perspective 1 - Architecture & Structure

**Model: opus**

Create the first implementation plan focusing on **architecture and code structure**.

Analyze the task and create a detailed plan considering:
1. Overall system architecture and how this change fits
2. File and directory structure changes needed
3. Module organization and dependencies
4. Interface and API design decisions
5. Data flow and state management

Save the plan to `{@artifacts_path}/plan-1-architecture.md` with:
- Clear section headers for each major decision
- Rationale for architectural choices
- List of files to create/modify
- Potential risks or concerns

---

### [ ] Step: Planning Perspective 2 - Implementation Details

**Model: opus**

Create the second implementation plan focusing on **detailed implementation and logic**.

Analyze the task and create a detailed plan considering:
1. Specific algorithms and logic to implement
2. Edge cases and error handling
3. Input validation and sanitization
4. Performance considerations
5. Code patterns and best practices to follow

Save the plan to `{@artifacts_path}/plan-2-implementation.md` with:
- Pseudocode or code sketches for complex logic
- List of edge cases to handle
- Error handling strategy
- Performance optimization notes

---

### [ ] Step: Planning Perspective 3 - Testing & Quality

**Model: opus**

Create the third implementation plan focusing on **testing and quality assurance**.

Analyze the task and create a detailed plan considering:
1. Unit tests needed and their structure
2. Integration tests if applicable
3. Test data and fixtures required
4. Documentation requirements
5. Code review checklist items

Save the plan to `{@artifacts_path}/plan-3-testing.md` with:
- Test case descriptions
- Expected behavior specifications
- Documentation outline
- Quality checklist

---

### [ ] Step: Merge Plans

**Model: opus**

Read and synthesize the three planning perspectives into one unified implementation plan.

1. Read all three plan files:
   - `{@artifacts_path}/plan-1-architecture.md`
   - `{@artifacts_path}/plan-2-implementation.md`
   - `{@artifacts_path}/plan-3-testing.md`

2. Create a merged plan that:
   - Combines architectural decisions with implementation details
   - Integrates testing strategy into the implementation order
   - Resolves any conflicts between perspectives
   - Establishes a clear execution order
   - Identifies dependencies between tasks

3. Save the unified plan to `{@artifacts_path}/merged-plan.md` with:
   - Executive summary of the approach
   - Ordered list of implementation steps
   - Clear acceptance criteria for each step
   - Risk mitigation strategies

---

### [ ] Step: Execute Merged Plan

Implement the task following the merged plan.

1. Read the merged plan from `{@artifacts_path}/merged-plan.md`
2. Execute each step in order, following the specified approach
3. Run tests as defined in the testing section
4. Verify against the acceptance criteria

Save a summary of what was done to `{@artifacts_path}/report.md` including:
- Changes made (files created/modified)
- Tests added and their results
- Any deviations from the plan and why
- Remaining items or follow-up tasks if any
