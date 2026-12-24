# Lemongraph for Cursor

[![Lemongraph MCP connector](https://glama.ai/mcp/connectors/dev.lemongraph/lemongraph/badges/score.svg)](https://glama.ai/mcp/connectors/dev.lemongraph/lemongraph)

Connect Cursor to [Lemongraph](https://www.lemongraph.dev), a personal task manager and shared context for AI agents. Ask Cursor what requires focus in Today and open any action item with exact quotes and people notes attached. It can also add an item, mark one done or approve suggestions waiting for you.

The plugin connects to the hosted Lemongraph MCP server at `https://api.lemongraph.dev/mcp` over Streamable HTTP. The first time you use it, Cursor opens a browser sign in so you can connect your Lemongraph account with OAuth.

To try the tool output without signing in, connect an MCP client to the read-only demo endpoint at `https://api.lemongraph.dev/mcp/demo` (`today`, `task` and `inbox` on a sample day).

## Docs

- [Lemongraph MCP guide](https://www.lemongraph.dev/docs/mcp)
- [MCP reference and sample JSON](https://www.lemongraph.dev/docs/mcp/reference) ([Markdown](https://www.lemongraph.dev/mcp.md))
- [Glama directory listing](https://glama.ai/mcp/connectors/dev.lemongraph/lemongraph)
