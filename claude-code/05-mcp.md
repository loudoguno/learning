# Model Context Protocol (MCP) in Claude Code

## What is MCP?

MCP (Model Context Protocol) is an open-source standard enabling AI tools to integrate with external services. Claude Code can connect to hundreds of external tools and data sources through MCP.

## What Can You Do With MCP?

With MCP servers connected, Claude Code can:

- **Issue Tracking** - Implement features from issue trackers and create pull requests
- **Monitoring** - Analyze monitoring data from services like Sentry
- **Databases** - Query databases directly (PostgreSQL, MySQL, etc.)
- **Design Tools** - Integrate design files from Figma
- **Cloud Services** - Interact with AWS, Google Cloud, Azure
- **Communication** - Automate workflows across Slack, Discord
- **Data Sources** - Access Google Drive, Notion, Confluence
- **APIs** - Connect to Stripe, HubSpot, and custom APIs

## Configuration Methods

MCP servers support three transport options:

### 1. HTTP Servers (Recommended)
Best for remote cloud-based services.

**Configuration:**
```json
{
  "mcpServers": {
    "github": {
      "transport": "http",
      "url": "https://api.github.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### 2. Stdio Servers
Local processes with direct system access.

**Configuration:**
```json
{
  "mcpServers": {
    "postgres": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    }
  }
}
```

### 3. SSE (Server-Sent Events)
Deprecated - HTTP is preferred for new integrations.

## Installation Scopes

MCP servers can be configured at three levels:

### Project Scope (Recommended for Teams)
Configuration file: `.mcp.json` in project root

**Benefits:**
- Shared with team via version control
- Consistent environment across developers
- Project-specific integrations

**Example `.mcp.json`:**
```json
{
  "mcpServers": {
    "project-db": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/projectdb"]
    }
  }
}
```

### User Scope
Configuration file: `~/.config/claude/settings.json`

**Benefits:**
- Available across all projects
- Personal credentials and preferences
- No version control needed

### Local Scope
Project-specific override in `.claude/settings.local.json`

**Benefits:**
- Override project settings
- Local development configurations
- Gitignored personal settings

## Managing MCP Servers

### Interactive Management
Use the `/mcp` command to:
- View connected servers
- Connect/disconnect servers
- Authenticate with OAuth
- View available tools

### Configuration Files
Directly edit JSON configuration files:
- `.mcp.json` - Project scope
- `~/.config/claude/settings.json` - User scope
- `.claude/settings.local.json` - Local scope

## Popular MCP Servers

### GitHub
Manage repositories, issues, and pull requests.

```json
{
  "mcpServers": {
    "github": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"]
    }
  }
}
```

**Capabilities:**
- Create/update issues
- Manage pull requests
- Search repositories
- View commits and branches

### PostgreSQL
Query and manage PostgreSQL databases.

```json
{
  "mcpServers": {
    "postgres": {
      "transport": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:password@localhost/dbname"
      ]
    }
  }
}
```

### Sentry
Analyze error monitoring data.

```json
{
  "mcpServers": {
    "sentry": {
      "transport": "http",
      "url": "https://sentry.io/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SENTRY_TOKEN"
      }
    }
  }
}
```

### Notion
Access and update Notion pages.

```json
{
  "mcpServers": {
    "notion": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@notionhq/mcp-server"],
      "env": {
        "NOTION_API_KEY": "your-notion-api-key"
      }
    }
  }
}
```

### Filesystem
Safe filesystem operations with security boundaries.

```json
{
  "mcpServers": {
    "filesystem": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/allowed/path"]
    }
  }
}
```

## Authentication

### OAuth 2.0
Many MCP servers support OAuth 2.0 authentication:

1. Configure the server in settings
2. Run `/mcp` command
3. Select server to authenticate
4. Follow OAuth flow in browser
5. Tokens are stored securely

### API Keys
Pass API keys via environment variables or headers:

```json
{
  "mcpServers": {
    "api-service": {
      "transport": "http",
      "url": "https://api.example.com",
      "headers": {
        "X-API-Key": "your-api-key"
      }
    }
  }
}
```

### Environment Variables
Set credentials via environment:

```json
{
  "mcpServers": {
    "service": {
      "transport": "stdio",
      "command": "custom-mcp-server",
      "env": {
        "API_TOKEN": "your-token",
        "API_SECRET": "your-secret"
      }
    }
  }
}
```

## MCP Slash Commands

MCP servers can expose prompts as slash commands:

```
/mcp__<server-name>__<prompt-name> [arguments]
```

**Example:**
```
/mcp__github__create-issue "Bug in login" "Users cannot log in"
```

Commands are discovered automatically from connected servers.

## Enterprise Configuration

Organizations can deploy centralized MCP configurations:

1. **Managed Settings Files** - Deploy standardized configurations
2. **Access Control** - Control which servers employees can use
3. **Centralized Auth** - Manage credentials centrally
4. **Audit Logging** - Track MCP server usage

## Creating Custom MCP Servers

You can build custom MCP servers for proprietary tools:

### Using TypeScript SDK
```typescript
import { MCPServer } from "@modelcontextprotocol/sdk";

const server = new MCPServer({
  name: "my-custom-server",
  version: "1.0.0"
});

server.addTool({
  name: "query_data",
  description: "Query custom data source",
  parameters: {
    query: { type: "string" }
  },
  handler: async ({ query }) => {
    // Custom implementation
    return { result: "data" };
  }
});

server.listen();
```

### Using Python SDK
```python
from mcp import MCPServer

server = MCPServer(name="my-custom-server", version="1.0.0")

@server.tool("query_data")
async def query_data(query: str):
    """Query custom data source"""
    # Custom implementation
    return {"result": "data"}

server.run()
```

## Best Practices

1. **Version Control Project Config** - Commit `.mcp.json` for team sharing
2. **Use Environment Variables** - Never commit secrets
3. **Scope Appropriately** - Project vs user vs local
4. **Document Requirements** - List required MCP servers in README
5. **Test Connections** - Use `/mcp` to verify connectivity
6. **Monitor Usage** - Track API rate limits
7. **Handle Errors Gracefully** - MCP failures shouldn't break workflows
8. **Security First** - Minimize permissions, use least privilege
9. **Update Regularly** - Keep MCP servers updated
10. **Cache When Possible** - Reduce API calls for better performance

## Troubleshooting

### Server Not Connecting
- Verify command path and arguments
- Check network connectivity
- Review authentication credentials
- Ensure required dependencies are installed

### Authentication Failures
- Re-run OAuth flow via `/mcp`
- Verify API keys are correct
- Check token expiration
- Review permission scopes

### Performance Issues
- Check API rate limits
- Enable caching when available
- Reduce request frequency
- Use batch operations

### Tools Not Appearing
- Run `/mcp` to refresh server list
- Verify server is connected
- Check server logs for errors
- Restart Claude Code session
