---
description: "To-dos in Knorky, tasks to tick off without time: with a title, adds one to this repository's project; alone, lists the open ones"
---

The user wants to add or see to-dos in Knorky. Use the tools of the Knorky MCP
server. The user may have typed a title after the command's name.

Follow the `time-tracking` skill for this repository's project. Then act on
what the user typed:

- **Nothing:** call `list_tasks` in the project with `task_type` `"todo"`, and
  list the open to-dos, one per line. With none, answer:
  "No open to-dos in (project)."
- **A title:** call `create_task` in the project with that title and
  `task_type` `"todo"`. Start no timer. Answer:
  "To-do added: (title) · (project)"

If no Knorky tools are available, say that Knorky is not connected,
and that the user can sign in to it from Claude Code's list of MCP servers.
