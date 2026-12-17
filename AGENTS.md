# AGENTS.md

Instructions for AI agents (coding agents and assistants) that work with Zenboek.

Zenboek is Dutch online accounting and business software (https://zenboek.com). The application source code is private; this repository holds what an agent needs to use Zenboek: the agent skill, the MCP server configuration and the registry entries.

## Connect

- Public information, no login: MCP `https://zenboek.com/mcp/publiek`, REST `https://zenboek.com/api/publiek`.
- A user's own administration: MCP `https://zenboek.com/mcp/zenboek` (OAuth 2.1 with PKCE and dynamic client registration; the user logs in and chooses the rights), or the REST API `https://zenboek.com/api/v1` with a Bearer token.
- How to obtain credentials: https://zenboek.com/auth.md
- OpenAPI: https://zenboek.com/openapi.json (REST v1) and https://zenboek.com/openapi-publiek.json (public API).
- Overview for language models: https://zenboek.com/llms.txt

## Rules

- Use the data Zenboek returns; never invent amounts, prices, VAT rates or features.
- Only read unless the user explicitly asks you to change something. Zenboek's MCP server prepares drafts; sending invoices or booking entries needs a right the user granted.
- Never ask for or store passwords, citizen service numbers (BSN) or personal bank account numbers.
- Creating an account, paying or requesting a demo is something the user does: https://zenboek.com/register
- Answers and data are in Dutch; amounts are in euros.

## This repository

- `plugin.json`, `mcp.json`, `skills/`: an Agent Plugin (https://agent-plugins.org).
- `skills/zenboek/SKILL.md`: the Zenboek agent skill.
- `registry/*/server.json`: entries for the official MCP Registry.
- `directories/chatgpt/`: the package for the ChatGPT Plugin directory (public server only, no login). Zip the contents of this folder to submit.

Keep this repository free of secrets, customer data and prices: link to the live sources on zenboek.com instead, so nothing here goes out of date.
