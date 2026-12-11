# Remato MCP server

Remato exposes a [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants call the Remato external API as tools — list projects, manage tasks, query crew, pull time reports, and more.

Instead of copy-pasting data into a chat, the AI can securely query systems directly and act on live information.

## Endpoint

| | |
|---|---|
| URL | `https://api.ai-tools.remato.com/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth (sign in through the browser) or `x-api-key: <Remato API key>` |
| Health probe | `GET https://api.ai-tools.remato.com/mcp/health` (no auth) |
| Rate limit | 100 req/min per key |

## API keys

Create a key in the Remato app under **Settings → My account → API keys**. You can use a key if you are an organization admin or have a role with the **External API** permission. If the API keys section is missing, your organization does not have API access yet: contact Remato.

What the assistant can do is limited by the key owner's Remato permissions. A key whose owner has fewer permissions still connects, but some tools return errors or fewer results. An organization admin's key gives access to every tool.

## Installation guides

Claude, ChatGPT and other tool installation guides are avaliable here: https://remato.notion.site/mcp
