# AI Agents & MCP — Practical Notes

> Practical notes on using AI coding agents (Claude Code, OpenCode, Cursor, Codex)
> and building AI-powered systems.

---

## Overview

AI coding agents are part of a regular development workflow:

| Tool | Usage |
|-------|---------|
| **Claude Code** | Primary agent |
| **OpenCode** | Local agent client |
| **Cursor / Codex** | Alternative clients |

## Proven Patterns

### 1. Agent instruction files

Larger projects can define a clear source of truth for AI behavior:

- **AGENTS.md / CLAUDE.md** — persona, constraints, and workflow.
- **DESIGN.md** — visual and interaction source of truth when relevant.
- Keep overlapping instructions consistent and avoid duplicating volatile details.

### 2. MCP (Model Context Protocol)

MCP connects an agent to external or local tools such as browser automation,
filesystem access, documentation search, memory, and design tools. A configured
server is not necessarily connected or authenticated; check the active client
session.

- Each client maintains its own MCP server registry; the number of configured
  servers varies per machine and per client.
- Client-level configuration is independent; enabling a server in one client does
  not enable it in another.
- Figma canvas editing from local clients uses the local `localfig` MCP bridge and
  a Figma Desktop plugin; it is separate from Figma REST and the official remote
  Figma MCP. See [localfig Figma Write Bridge](../Tools/localfig%20Figma%20Write%20Bridge.md).
- `enabled: true` or a registered endpoint is only configuration, not proof of
  runtime connection, authentication, or authorization.

### 3. AI in products and developer tooling

AI-powered products and local tooling evolve over time. Check the source
repositories before treating a historic product note as current.

### 4. AI-assisted workflow

```text
Human provides context and validates → AI researches/implements → review and verification → human approves sensitive actions
```

AI can accelerate research and implementation, while the developer remains responsible
for product decisions, validation, and explicit approval of sensitive or external
changes.

## Best Practices

- Keep one clear source of truth per project (for example, AGENTS.md/CLAUDE.md
  and DESIGN.md where appropriate).
- Manually verify quality-sensitive or externally sourced data.
- Keep secrets out of documentation and source control; use environment variables
  or an approved credential store.
- Verify model/tool-call compatibility rather than assuming every model supports
  the same tool-use behavior.
- Treat connection state, model limits, and skill/plugin availability as dated
  snapshots, not durable guarantees.

## References

- [AI Index](README.md)
