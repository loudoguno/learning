# Claude Code Learning Resources

Welcome to your Claude Code learning directory! This collection contains comprehensive documentation about all things Claude Code.

## Contents

1. **[Overview](./01-overview.md)** - Introduction, installation, and getting started
2. **[Slash Commands](./02-slash-commands.md)** - Built-in and custom commands
3. **[Agents](./03-agents.md)** - Specialized AI assistants (subagents)
4. **[Hooks](./04-hooks.md)** - Event-driven automation
5. **[MCP (Model Context Protocol)](./05-mcp.md)** - External tool integrations
6. **[Output Styles](./06-output-styles.md)** - Customizing Claude's behavior
7. **[Common Workflows](./07-common-workflows.md)** - Practical usage patterns

## Quick Start

If you're new to Claude Code, follow this learning path:

1. **Start here:** [Overview](./01-overview.md) - Understand what Claude Code is and install it
2. **Learn the basics:** [Common Workflows](./07-common-workflows.md) - See how to use Claude Code day-to-day
3. **Customize commands:** [Slash Commands](./02-slash-commands.md) - Create shortcuts for common tasks
4. **Add integrations:** [MCP](./05-mcp.md) - Connect to external tools and databases
5. **Automate workflows:** [Hooks](./04-hooks.md) - Add event-driven automation
6. **Delegate tasks:** [Agents](./03-agents.md) - Use specialized AI assistants
7. **Adjust behavior:** [Output Styles](./06-output-styles.md) - Customize how Claude responds

## Key Concepts

### Customization Hierarchy

Claude Code can be customized at multiple levels:

1. **Output Styles** - Change how Claude communicates and approaches tasks
2. **Agents** - Delegate specialized tasks to focused AI assistants
3. **Slash Commands** - Create reusable prompt templates
4. **Hooks** - Automate actions based on events
5. **MCP Servers** - Connect to external tools and data

### Configuration Scopes

Settings can be applied at different scopes:

- **User-level** (`~/.claude/`) - Personal, available across all projects
- **Project-level** (`.claude/`) - Shared with team via version control
- **Local-level** (`.claude/*.local.json`) - Override project settings, gitignored

## Common Use Cases

### For Individual Developers
- Create personal slash commands in `~/.claude/commands/`
- Set up user-level MCP servers for databases and APIs
- Configure hooks for code formatting
- Use output styles for different types of work

### For Teams
- Share slash commands in `.claude/commands/`
- Define project-level MCP servers in `.mcp.json`
- Create specialized agents in `.claude/agents/`
- Document team workflows in custom commands

### For Organizations
- Deploy centralized MCP configurations
- Provide standard agents for common tasks
- Enforce security with hooks
- Create output styles for different roles

## Advanced Features

### Plan Mode
Read-only exploration mode for safely understanding code before making changes.
```bash
claude --plan
```

### Extended Thinking
Enable deeper reasoning for complex problems by pressing `Tab` or asking Claude to "think hard."

### CI/CD Integration
Use Claude Code in automated pipelines:
```bash
claude "run tests and report failures" --output json
```

## Tips for Learning

1. **Experiment freely** - Claude Code is designed to be safe with git integration
2. **Start simple** - Master basic workflows before advanced features
3. **Read examples** - Each guide includes practical examples
4. **Ask Claude** - Claude Code can explain its own features
5. **Share knowledge** - Document your workflows as slash commands

## Getting Help

- Run `/help` within Claude Code for available commands
- Visit [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code/)
- Check [GitHub Issues](https://github.com/anthropics/claude-code/issues) for support

## Additional Resources

### Official Documentation
- [Claude Code Docs](https://docs.claude.com/en/docs/claude-code/)
- [MCP Protocol Spec](https://modelcontextprotocol.io/)
- [Claude API Reference](https://docs.anthropic.com/)

### Community
- GitHub Discussions
- Discord Server
- Example repositories

## Contributing

Found an error or want to add content? These docs are stored in your local `learning/claude-code` directory and can be edited freely!

---

Happy coding with Claude Code!
