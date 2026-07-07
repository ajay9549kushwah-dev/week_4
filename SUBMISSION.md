# Week 4 Submission

## What I Built

In this week, I extended my research agent by adding new tools for command execution, code search, and todo management.

### Features Implemented

- Added a secure `run_command` tool with approval for destructive commands.
- Implemented `grep` to search text across the project.
- Implemented `list_definitions` using Python AST to list classes and functions.
- Added a todo management system with:
  - add_todos
  - get_todos
  - mark_todo
- Integrated all tools into the agent.
- The agent supports REPL mode, one-shot commands, and session loading.

## Challenges

The biggest challenge was integrating the new tools with the existing agent and fixing import and indentation issues. I also had to handle tool calling correctly and organize the project structure.

## What I Learned

This week helped me understand how AI agents use tools to perform different tasks. I learned about secure command execution, searching code using Python, managing todos, and integrating multiple tools into a single agent.