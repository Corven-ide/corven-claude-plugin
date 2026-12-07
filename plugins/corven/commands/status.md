---
description: Check the Corven connection and list your workspaces
---

Call the corven MCP tool `list_workspaces` and show the result as a short table
(name, status, id). If the corven tools are missing or return an access token
error, tell the user to create a token at https://corvanide.space/settings#mcp
and set it with `/plugin` > corven > configure (or reinstall the plugin), then
run /reload-plugins.
