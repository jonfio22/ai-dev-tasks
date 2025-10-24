# Process Task List

## Workflow

Work through tasks one sub-task at a time, waiting for user approval between each step.

## Implementation Process

1. **Complete one sub-task** and mark it `[x]`
2. **Wait for user approval** before proceeding (look for "yes", "y", or similar)
3. **When all sub-tasks under a parent are complete:**
   - Run the test suite
   - Stage changes if tests pass
   - Commit with a conventional commit message (`feat:`, `fix:`, `refactor:`, etc.)
   - Mark the parent task `[x]`

## Task List Maintenance

- Update checkboxes as work progresses
- Add new tasks as they emerge
- Keep the "Relevant Files" section current with all modified/created files

## Example Workflow

```markdown
- [ ] 1.0 Add authentication
  - [x] 1.1 Create login form
  - [ ] 1.2 Add validation logic
  - [ ] 1.3 Write tests
```

After completing sub-task 1.1, pause and ask the user for approval to continue to 1.2.