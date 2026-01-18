# Task Management Templates

Templates for tracking tasks in the faq-app project.

---

## Task Format

```markdown
## [TASK-XXX] Task Title

- **Status**: [Todo/In Progress/Done]
- **Priority**: [High/Medium/Low]
- **Agent**: [Agent name if applicable]
- **Dependencies**: [TASK-XXX]
- **Description**:
  - [ ] Subtask 1
  - [ ] Subtask 2
  - [ ] Subtask 3
- **Files Modified**:
  - path/to/file.js
  - path/to/another.js
```

---

## Status Definitions

| Status | Description |
|--------|-------------|
| **Todo** | Not started |
| **In Progress** | Currently being worked on |
| **Done** | Completed and verified |
| **Blocked** | Waiting on dependency |

---

## Priority Definitions

| Priority | Description |
|----------|-------------|
| **High** | Critical path, blocks other work |
| **Medium** | Important but not blocking |
| **Low** | Nice to have, can be deferred |

---

## Example Tasks

### [TASK-001] Set up Claude Code configuration

- **Status**: Done
- **Priority**: High
- **Dependencies**: None
- **Description**:
  - [x] Create CLAUDE.md
  - [x] Create AGENTS.md
  - [x] Set up .claude folder structure
  - [x] Create documentation hub
- **Files Modified**:
  - /CLAUDE.md
  - /AGENTS.md
  - /.claude/settings.local.json
  - /.claude/commands/start.md

### [TASK-002] Add shadcn/ui components

- **Status**: Todo
- **Priority**: High
- **Dependencies**: None
- **Description**:
  - [ ] Initialize shadcn/ui
  - [ ] Add Button component
  - [ ] Add Dialog component
  - [ ] Add Form components
- **Files Modified**:
  - /components.json
  - /src/components/ui/

---

## Task Tracking Guidelines

1. **Create tasks before starting work** - Plan first
2. **Update status regularly** - Keep it current
3. **List all files modified** - For audit trail
4. **Link dependencies** - Show task relationships
5. **Mark subtasks as complete** - Track progress
