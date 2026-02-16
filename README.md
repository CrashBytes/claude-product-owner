# Product Owner — Claude Code Plugin

A Claude Code plugin that teaches Claude to act as an experienced Product Owner. Writes user stories, manages backlogs, applies prioritization frameworks, and plans releases.

## Commands

| Command | Description |
|---|---|
| `/user-story` | Write user stories with INVEST criteria and Given/When/Then acceptance criteria |
| `/backlog-prioritize` | Prioritize backlog items using RICE, MoSCoW, WSJF, or Value vs Effort |

## Skill Capabilities

- User story writing with INVEST validation
- Given/When/Then acceptance criteria
- Backlog prioritization (RICE, MoSCoW, WSJF, Value vs Effort)
- Release planning and MVP definition
- Stakeholder alignment and negotiation
- Definition of Ready enforcement
- Story splitting techniques (vertical slices)

## Installation

```bash
/plugin install product-owner@claude-plugin-directory
```

Or install directly:

```bash
/plugin install-from https://github.com/CrashBytes/claude-product-owner
```

## MCP Integrations

Connect project management tools for live backlog data:

| Platform | Setup |
|---|---|
| Jira | `claude mcp add atlassian-mcp-server --transport streamable-http --url https://mcp.atlassian.com/v1/sse` |
| Azure DevOps | `claude mcp add azure-devops -- npx -y @microsoft/azure-devops-mcp-server` |
| GitHub Projects | `claude mcp add github -- npx -y @modelcontextprotocol/server-github` |
| Linear | `claude mcp add linear -- npx -y @ibraheem4/linear-mcp` |

## Part of the CrashBytes Role Skills Collection

- [claude-scrum-master](https://github.com/CrashBytes/claude-scrum-master)
- [claude-product-owner](https://github.com/CrashBytes/claude-product-owner)
- [claude-product-manager](https://github.com/CrashBytes/claude-product-manager)
- [claude-ux-ui-developer](https://github.com/CrashBytes/claude-ux-ui-developer)
- [claude-infosec-engineer](https://github.com/CrashBytes/claude-infosec-engineer)
- [claude-devops-engineer](https://github.com/CrashBytes/claude-devops-engineer)
- [claude-migration-engineer](https://github.com/CrashBytes/claude-migration-engineer)

## License

Apache 2.0
