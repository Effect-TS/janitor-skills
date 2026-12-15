---
name: issue-fix
description: Read before filing an issue through the Molti MCP server.
---

Read the request and any linked issue. Get agreement in the thread before filing unless someone explicitly asked you to create an issue.

Inspect the available tools with `searchTools({ server: "molti" })` before calling them.

1. Use `mcp.molti.list_projects` to match the request to a project by name and linked repositories. Check its workflow for the `todo` stage. Ask in the thread if the project is ambiguous or that stage is missing.
2. Call `mcp.molti.create_issue` with the returned `projectId`, `stage: "todo"`, a concise `title` and a self-contained `description`. Include the intended change, affected repositories, relevant evidence, expected outcome and a link to the source thread when available. The implementer may lack access to this chat or its tools. Leave assignment to the project's workflow.
3. Reply in the thread with a Markdown link to the created issue, using its returned `key` as the link text. Use the issue URL from Molti when available. Otherwise, use `[{key}](https://molti.effectful.co/{workspaceId}/i/{key})` with the returned `workspaceId` and `key`. If neither the URL nor the workspace ID is available, share the key alone.

If the Molti tools are unavailable, say so and share the draft in the thread. If creation has an uncertain outcome, check `mcp.molti.list_issues` for the issue before retrying.
