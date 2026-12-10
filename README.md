# Zenboek for AI agents

[Zenboek](https://zenboek.com) is Dutch online accounting and business software. This repository contains the agent skill, MCP server configuration and registry entries for using Zenboek from AI agents such as Claude, ChatGPT, Cursor and other MCP clients.

## MCP servers

| Server | URL | Login |
|---|---|---|
| Zenboek (public) | `https://zenboek.com/mcp/publiek` | none |
| Zenboek | `https://zenboek.com/mcp/zenboek` | OAuth in the browser |

Add a server to your agent with only its URL. Documentation: https://zenboek.com/ai-assistenten and https://zenboek.com/api-documentatie

## Install

- Agent skill: `npx skills add zenboek/zenboek-agents`
- Agent Plugin: this repository is a plugin root (`plugin.json`, `mcp.json`, `skills/`).

## Links

- API documentation: https://zenboek.com/api-documentatie
- OpenAPI: https://zenboek.com/openapi.json
- Authentication for agents: https://zenboek.com/auth.md
- llms.txt: https://zenboek.com/llms.txt
