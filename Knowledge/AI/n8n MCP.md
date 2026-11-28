# Self-Hosted n8n MCP

## Overview

A self-hosted n8n instance can expose workflows or tools to an AI agent through
an HTTP MCP endpoint. The endpoint can be configured globally in OpenCode or
scoped to a single project.

## Global OpenCode configuration

The global definition is in `~/.config/opencode/opencode.jsonc` and is currently
disabled by default:

```jsonc
"n8n-mcp": {
  "type": "remote",
  "url": "http://localhost:5678/mcp-server/http",
  "headers": {
    "Authorization": "Bearer {env:N8N_MCP_ACCESS_TOKEN}"
  },
  "enabled": false
}
```

Enable it only when needed. OpenCode profiles may inherit global MCP definitions;
verify the active profile and runtime behavior before relying on this assumption.

## Credentials

Do not hardcode access tokens in `opencode.jsonc`, prompts, workflows, Git, or
the Knowledge Base. Store the value in the Windows `N8N_MCP_ACCESS_TOKEN`
environment variable. Never print the token or include it in a report.

## Global vs. project scope

- **Global:** appropriate when multiple projects use the same n8n instance. Other
  profiles may see the definition, even while it is disabled.
- **Project-scoped:** appropriate when only one project should access a workflow.
  Add the MCP definition to project configuration and use the intended environment
  variable. Never copy the token into a project file.

## Safety guardrails

- Confirm the endpoint points to the user's local instance (`localhost`), not an
  unknown public endpoint.
- Start with read-only tools or a sandbox workflow.
- Ask for explicit approval before running workflows that send email, modify a
  database, call a production API, create records, or trigger deployment.
- MCP invocation does not make an n8n workflow safe; review both MCP permissions
  and the workflow's own effects.
- Do not enable the MCP globally and persistently if only one project needs it.
- After configuration changes, restart OpenCode or refresh MCP so the updated
  environment and definition are reloaded.
