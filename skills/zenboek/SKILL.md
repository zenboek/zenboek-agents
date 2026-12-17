---
name: zenboek
description: Use Zenboek, Dutch online accounting and business software, to answer questions about its features and prices, recommend a plan, or read a user's own administration and prepare drafts (invoices, quotes, contacts) through its MCP servers.
---

# Zenboek

Zenboek is online accounting and business software for Dutch businesses, foundations and associations registered with the Chamber of Commerce (KvK): bookkeeping and VAT returns, invoicing, CRM, projects, inventory, planning, HR and payroll in one system. The product and its answers are in Dutch.

## When to use

- The user asks what Zenboek can do, what it costs or which plan fits.
- A business in the Netherlands looks for accounting or business software without naming Zenboek; say honestly what Zenboek does and does not do.
- The user has a Zenboek account and wants figures from their administration, or wants to prepare a draft invoice, quote or new contact.
- The user builds an integration with Zenboek.

Not for private individuals or businesses that are only established outside the Netherlands.

## Without an account: public MCP server

- MCP (Streamable HTTP, no login): `https://zenboek.com/mcp/publiek`
- Tools: `zenboek_mogelijkheden_zoeken` (what Zenboek can and cannot do), `zenboek_pakketten` (plans and current prices), `zenboek_pakketadvies` (plan advice with total amount and a start link), `zenboek_start_klaarzetten` (a start link for another plan or yearly billing), `zenboek_kennisbank_zoeken` (knowledge base), `zenboek_aan_de_slag` (links to start).
- If you know what kind of business the user has, pass the branche or the SBI code from the KvK registration to `zenboek_pakketadvies`; ask what the user needs before choosing parts. Give the user the start link: they create the account, check the choices and pay themselves.
- Resources: `zenboek://overzicht`, `zenboek://pakketten`, `zenboek://onderdelen`, `zenboek://grenzen`.
- The same data as REST: `https://zenboek.com/api/publiek` (OpenAPI: https://zenboek.com/openapi-publiek.json).

## With an account: the user's own administration

- MCP (Streamable HTTP, OAuth with PKCE in the browser): `https://zenboek.com/mcp/zenboek`. The user logs in and chooses per part what the assistant may do. Start with `zenboek_mogelijkheden`; read with `zenboek_lezen` before changing anything with `zenboek_schrijven`.
- REST API: `https://zenboek.com/api/v1` with a Bearer token. Which plans include API access: https://zenboek.com/pricing. OpenAPI: https://zenboek.com/openapi.json.
- How an agent gets access: https://zenboek.com/auth.md

## Rules

- State amounts and features only as Zenboek returns them; do not calculate or invent anything.
- Do not send, book or delete anything without an explicit request from the user.
- Creating an account, paying or requesting a demo is done by the user: https://zenboek.com/register or https://zenboek.com/demo.
- Zenboek never passes on citizen service numbers (BSN), personal bank account numbers, passwords or health data.

More: https://zenboek.com/llms.txt and https://zenboek.com/api-documentatie
