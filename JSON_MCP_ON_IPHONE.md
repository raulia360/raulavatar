# Can You Create JSON MCP on iPhone?

## Quick Answer

You **cannot** directly create and use a JSON MCP configuration on an iPhone. The Claude iOS app does not support adding or editing MCP server configurations locally. However, there are practical workarounds.

## What is JSON MCP?

JSON MCP (Model Context Protocol) configuration defines how AI tools like Claude connect to external servers, APIs, and data sources. A typical config looks like:

```json
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://my-cloud-server.example.com/mcp/"
    },
    "local-tool": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "my-mcp-server"]
    }
  }
}
```

## Why It Doesn't Work Directly on iPhone

1. **No JSON config UI**: Claude iOS has no interface for editing `.mcp.json` files
2. **No shell environment**: iPhones can't run `stdio`-based MCP servers
3. **Read-only MCP access**: The iOS app can only use servers configured elsewhere
4. **No local server hosting**: iOS sandboxing prevents running background MCP server processes

## Workarounds

### Option 1: Configure on Desktop, Use on iPhone

1. Set up MCP servers on **Claude Desktop** or **claude.ai**
2. Log into Claude iOS with the same account
3. Remote MCP servers sync automatically

### Option 2: Deploy Remote HTTP MCP Servers

1. Host your MCP server on a cloud provider (AWS, GCP, Vercel, etc.)
2. Configure it as an HTTP/SSE server on claude.ai
3. Access the tools from your iPhone

### Option 3: Use a Git-Based Workflow

1. Edit `.mcp.json` on iPhone using apps like **Working Copy** or **Textastic**
2. Push to your repo
3. Use the config on a desktop machine running Claude Code

## Recommended Setup

For the best experience:

- **Desktop/Laptop**: Create and test JSON MCP configs, run local `stdio` servers
- **claude.ai**: Configure remote HTTP-based MCP servers
- **iPhone**: Access pre-configured remote MCP servers through the Claude iOS app

## Useful Links

- [MCP Documentation](https://modelcontextprotocol.io)
- [Claude Code MCP Guide](https://code.claude.com/docs/en/mcp)
