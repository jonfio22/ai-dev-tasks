# Generate Task List from PRD

## Goal

Create a detailed, actionable task list from a PRD that breaks down implementation into manageable steps.

## Process

1. Read and analyze the PRD (functional requirements, user stories, goals)
2. Review the existing codebase for relevant patterns, components, and architectural conventions
3. Generate parent tasks (typically 5-7 high-level tasks)
4. Break down each parent task into specific sub-tasks
5. Identify files that will be created or modified
6. Save as `/tasks/tasks-[prd-file-name].md`

## Output Format

```markdown
## Relevant Files

- `path/to/file.ts` - Brief description
- `path/to/file.test.ts` - Tests for file.ts

### Notes

- Include test files alongside implementation files
- Specify test command if not standard

## Tasks

- [ ] 1.0 Parent Task Title
  - [ ] 1.1 Sub-task description
  - [ ] 1.2 Sub-task description
- [ ] 2.0 Parent Task Title
  - [ ] 2.1 Sub-task description
```

## Output

- **Format:** Markdown
- **Location:** `/tasks/`
- **Filename:** `tasks-[prd-file-name].md`

Create granular, actionable sub-tasks that follow from the parent tasks. Consider existing codebase patterns but don't be constrained by them.
