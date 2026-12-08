# Equinix MCP Servers

Equinix hosts Model Context Protocol (MCP) servers that let AI assistants and developer tools call Equinix APIs on your behalf. This repository lists the servers and points to the documentation for each one.

## Available Servers

| Server | URL | Description | Documentation |
| ----- | ----- | ----- | ----- |
| Fabric MCP server | `https://mcp.equinix.com/fabric` | Search and change Equinix Fabric resources, and read Network Edge resources. | [MCP Server Overview](https://docs.equinix.com/equinix-api/mcp-servers/overview) |

The Fabric MCP server is generally available. Any Equinix Customer Portal user with Fabric access can connect. There is no allowlist and no package to install.

## Quick Start

1. Add `https://mcp.equinix.com/fabric` to your MCP client as a remote (Streamable HTTP) server.
2. Complete the browser login with your Equinix Customer Portal credentials and select a permission level.
3. Ask the client to list the Equinix Fabric metros. A list of metro codes confirms the connection.

Example configuration for Visual Studio Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "fabric-mcp": {
      "type": "http",
      "url": "https://mcp.equinix.com/fabric"
    }
  }
}
```

For Claude Desktop, Claude Code, Cursor, Codex, and OpenCode, see [Setup and Configuration](https://docs.equinix.com/equinix-api/mcp-servers/overview#setup-and-configuration).

The server URL is for MCP clients only. A browser request returns an error.

## Documentation

| Topic | Link |
| ----- | ----- |
| Setup, authentication, permissions, and security | [MCP Server Overview](https://docs.equinix.com/equinix-api/mcp-servers/overview) |
| Fabric tools and the permission level each one needs | [Fabric Tools](https://docs.equinix.com/equinix-api/mcp-servers/fabric-mcp-server) |
| Network Edge tools | [Network Edge Tools](https://docs.equinix.com/equinix-api/mcp-servers/ne-mcp-tools) |
| Fabric skills and the server installed as one plugin | [Fabric Skills Plugin](https://docs.equinix.com/equinix-api/mcp-servers/fabric-skills-plugin) |
| Troubleshooting | [Troubleshooting](https://docs.equinix.com/equinix-api/mcp-servers/overview#troubleshooting) |

The tool reference on docs.equinix.com is the current one. This repository does not keep a separate copy.

## Things to Know

- The server calls the Fabric API as the user who logged in. It cannot do anything that the user's account is not already permitted to do.
- The server does not accept API keys or personal access tokens. Every session starts with an interactive browser login.
- The server publishes no delete tools. Delete resources in Equinix Customer Portal or through the API.
- Enable tool confirmation in your MCP client for any tool that creates or updates a resource. Some create operations are billed.

## Support

- Email [fabric-intelligence-support@equinix.com](mailto:fabric-intelligence-support@equinix.com).
- To report a problem with this repository, [open an issue](https://github.com/equinix/mcp/issues).
