# Slash Commands in Claude Code

## Overview

Slash commands control Claude's behavior during interactive sessions. They range from built-in commands to custom user-defined prompts stored as Markdown files.

## Built-in Commands

Key built-in commands include:
- `/help` - Usage help
- `/clear` - Clear conversation history
- `/model` - Select AI model
- `/cost` - Show token usage statistics
- `/memory` - Edit CLAUDE.md memory files
- `/mcp` - Manage MCP server connections
- `/permissions` - View/update permissions
- `/agents` - Manage subagents
- `/output-style` - Change output style

## Custom Slash Commands

### Creation & Storage

Custom commands are Markdown files organized by scope:

- **Project commands** (`.claude/commands/`) - Shared with team via repository
- **Personal commands** (`~/.claude/commands/`) - Available across all projects

### Basic Syntax

```
/<command-name> [arguments]
```

### Using Arguments

Commands support dynamic values through placeholders:

- `$ARGUMENTS` - Captures all passed arguments
- `$1`, `$2`, etc. - Access specific arguments individually

**Example command file** (`.claude/commands/review-pr.md`):
```markdown
Review PR #$1 with priority $2 and assign to $3
```

**Usage:**
```
/review-pr 123 high @alice
```

### Advanced Features

#### Namespacing
Organize commands in subdirectories:
- `.claude/commands/frontend/component.md` creates `/frontend:component`
- `.claude/commands/backend/api.md` creates `/backend:api`

#### Bash Execution
Use `!` prefix to run bash commands before execution:
```markdown
!git status
Analyze the current git status and suggest next steps
```

#### File References
Use `@` prefix to include file contents:
```markdown
Review the code in @src/utils/helper.js and suggest improvements
```

#### Frontmatter Metadata
Add YAML frontmatter for advanced configuration:

```markdown
---
description: Review a pull request with detailed analysis
allowed-tools: Read, Grep, Bash
model: claude-sonnet-4
argument-hint: <pr-number> <priority> <assignee>
---

Review PR #$1 with priority $2 and assign to $3
```

Available frontmatter fields:
- `description` - Command description shown in help
- `allowed-tools` - Comma-separated list of permitted tools
- `model` - Specific model override
- `argument-hint` - Expected arguments display

## Plugin Commands

Plugins can provide custom slash commands with format:
```
/plugin-name:command-name
```

They support all standard command features and appear automatically in `/help` once installed.

## MCP Slash Commands

MCP servers expose prompts as commands following the pattern:
```
/mcp__<server-name>__<prompt-name> [arguments]
```

Commands are dynamically discovered from connected servers.

## SlashCommand Tool

Claude can execute custom slash commands programmatically via the `SlashCommand` tool. This allows Claude to:
- Invoke custom commands based on your request
- Chain multiple commands together
- Use commands as part of complex workflows

## Best Practices

1. **Use descriptive names** - Make command names clear and memorable
2. **Document with frontmatter** - Add descriptions and argument hints
3. **Organize by category** - Use subdirectories for related commands
4. **Share project commands** - Commit `.claude/commands/` to version control
5. **Keep personal commands separate** - Use `~/.claude/commands/` for individual preferences
6. **Test with arguments** - Verify `$ARGUMENTS` and numbered placeholders work as expected

## Examples

### Simple Command
File: `.claude/commands/test.md`
```markdown
Run all tests and report any failures
```

### Command with Arguments
File: `.claude/commands/fix-imports.md`
```markdown
---
description: Fix import statements in a file
argument-hint: <file-path>
---

Fix all import statements in $1 to use absolute paths
```

### Complex Command with Bash
File: `.claude/commands/deploy.md`
```markdown
---
description: Deploy to specified environment
allowed-tools: Bash, Read
argument-hint: <environment>
---

!git status
!npm test

Deploy the application to $1 environment, ensuring:
1. All tests pass
2. Git working directory is clean
3. Environment variables are properly set
```
