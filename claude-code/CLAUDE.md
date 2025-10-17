# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a learning resource repository containing comprehensive documentation about Claude Code features and capabilities. The repository consists of structured markdown documentation covering:

- Overview and installation
- Slash commands (built-in and custom)
- Subagents for specialized tasks
- Hooks for event-driven automation
- MCP (Model Context Protocol) integrations
- Output styles for customizing behavior
- Common workflows and practical usage patterns

## Content Structure

The documentation follows a numbered progression (01-07) designed as a learning path:

1. **01-overview.md** - Foundation: what Claude Code is, installation methods, essential commands
2. **02-slash-commands.md** - Command customization with arguments, frontmatter, and examples
3. **03-agents.md** - Subagent configuration, delegation patterns, example agents
4. **04-hooks.md** - All 9 hook types with configuration examples and use cases
5. **05-mcp.md** - MCP server setup, transport options, authentication, popular integrations
6. **06-output-styles.md** - System prompt customization and built-in styles
7. **07-common-workflows.md** - Practical patterns, plan mode, extended thinking, Unix integration

Each document is self-contained but cross-references related topics.

## Documentation Philosophy

When editing these files:

- **Prioritize examples** - Every concept should have practical, runnable examples
- **Include configuration snippets** - Show actual JSON/YAML/markdown configurations
- **Link concepts** - Cross-reference related features (e.g., hooks + MCP, commands + agents)
- **Maintain accuracy** - Content is sourced from official Claude Code documentation
- **Keep it practical** - Focus on real-world use cases over theoretical explanations

## Key Architecture Patterns

### Scoping Model
Claude Code features operate at three scopes with specific priority:
1. **Project-level** (`.claude/`) - Highest priority, version-controlled, team-shared
2. **User-level** (`~/.claude/`) - Cross-project, personal configurations
3. **Local-level** (`.claude/*.local.json`) - Gitignored overrides

### Customization Hierarchy
Features modify behavior at different levels:
- **Output Styles** - Replace entire system prompt
- **CLAUDE.md** - Adds user message after system prompt
- **Agents** - Separate context windows with custom prompts
- **Slash Commands** - One-time prompt injection
- **Hooks** - Intercept and modify tool execution

### Configuration Patterns
- **Frontmatter** - YAML metadata in markdown files (commands, agents, output styles)
- **JSON settings** - Hook configuration, MCP servers
- **Matchers** - Pattern-based tool/event matching for hooks
- **Arguments** - `$ARGUMENTS`, `$1`, `$2` etc. for dynamic values in commands

## Editing Guidelines

When updating documentation:

1. **Verify against official docs** - Check https://docs.claude.com/en/docs/claude-code/ for accuracy
2. **Test examples** - Ensure code snippets and configurations actually work
3. **Maintain consistent structure** - Each file follows: Overview → Concepts → Examples → Best Practices → Troubleshooting
4. **Update cross-references** - If changing one file, check if related files need updates
5. **Preserve formatting** - Use consistent markdown styling, code block languages, heading levels

## Content Standards

- **Code examples** use proper syntax highlighting (```json, ```bash, ```markdown)
- **File paths** are always absolute where relevant
- **Commands** show both usage and expected behavior
- **Configurations** include comments explaining each field
- **Troubleshooting** sections address common real-world issues

## Common Tasks

### Validating Documentation Changes
After editing documentation files, verify:
1. **Accuracy**: Cross-reference with official Claude Code docs at https://docs.claude.com/en/docs/claude-code/
2. **Examples**: Ensure all code examples use correct syntax and are properly formatted
3. **Cross-references**: Update related files if a change affects multiple topics
4. **Consistency**: Maintain the document structure (Overview → Concepts → Examples → Best Practices → Troubleshooting)

### Adding New Content
When adding new documentation:
1. Determine the appropriate file based on topic (01-07 numbering corresponds to learning progression)
2. Follow the existing structure and formatting conventions
3. Include practical, runnable examples with proper syntax highlighting
4. Add cross-references to related topics in other files
5. Ensure configuration examples include explanatory comments

### Verifying Examples
All configuration examples should be:
- Syntactically valid (JSON/YAML/Markdown)
- Properly formatted with appropriate code fences
- Commented to explain each field or section
- Tested or verified against official documentation

## File Organization

- **01-07 numbered files**: Core learning progression - ordered by increasing complexity
- **README.md**: Entry point with navigation, quick start, and learning path
- **CLAUDE.md**: Meta-documentation for AI assistance (this file)
- **CLAUDELOG.md**: Chronological log of significant coding sessions

Each numbered file is self-contained but includes cross-references to related topics.

## Important Notes

- This is a documentation-only repository with no build process, tests, or deployments
- All content is markdown-based with embedded code examples
- No external dependencies or package management required
- Primary validation is accuracy against official Claude Code documentation
