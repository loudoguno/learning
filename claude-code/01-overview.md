# Claude Code Overview

## What is Claude Code?

Claude Code is Anthropic's agentic coding tool designed to operate within developers' terminal environments. It enables you to transform ideas into functional code through natural language interaction.

## Key Capabilities

### Development Tasks
- **Build features from descriptions** - Claude can plan, write, and validate code based on plain English requests
- **Debug issues** - Analyze codebases and implement fixes when provided error messages
- **Navigate and understand projects** - Understand entire project structures with full codebase awareness
- **Automate repetitive work** - Handle linting fixes, merge conflict resolution, and other routine tasks

### Integration Features
- Operates directly in the terminal (no separate chat interface needed)
- Can edit files, execute commands, and create commits autonomously
- Supports Model Context Protocol (MCP) for accessing external tools like Google Drive, Figma, and Slack
- Compatible with CI/CD pipelines for automated workflows

## Why Developers Prefer It

- Follows Unix philosophy principles, making it composable and scriptable
- Works where you already work with familiar tools
- Enterprise-grade security, privacy, and compliance features built-in
- Multiple deployment options including AWS Bedrock and Google Vertex AI

## Installation

### Requirements
- Node.js 18+
- Claude.ai subscription or Console account with API credits

### Installation Methods

**NPM Installation:**
```bash
npm install -g @anthropic-ai/claude-code
```

**Native Installation:**

Homebrew (macOS/Linux):
```bash
brew install --cask claude-code
```

Unix-based systems:
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Windows PowerShell:
```powershell
irm https://claude.ai/install.ps1 | iex
```

## Getting Started

1. Navigate to your project directory
2. Run `claude` to start a session
3. Follow login prompts to authenticate
4. Ask Claude about your codebase (e.g., "what does this project do?")
5. Request code modifications, which Claude will propose before applying
6. Use Git commands conversationally (e.g., "commit my changes")

## Essential Commands

| Command | Purpose |
|---------|---------|
| `claude` | Start interactive mode |
| `claude "task"` | Execute single task |
| `/help` | View available commands |
| `exit` | Quit Claude Code |

## Next Steps

- Learn about [slash commands](./02-slash-commands.md) for customizing Claude's behavior
- Explore [agents](./03-agents.md) for specialized task delegation
- Set up [hooks](./04-hooks.md) for automation
- Configure [MCP servers](./05-mcp.md) for external integrations
