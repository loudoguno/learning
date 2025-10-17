# Subagents in Claude Code

## What Are Subagents?

Subagents are specialized AI assistants that Claude Code can delegate tasks to. Each operates with its own context window separate from the main conversation and includes custom system prompts and tool configurations.

## Key Capabilities

- **Context Preservation** - Each subagent maintains independent context, preventing main conversation pollution
- **Specialized Expertise** - Fine-tuned with domain-specific instructions for higher success rates
- **Reusability** - Can be used across projects and shared with teams
- **Flexible Permissions** - Different tool access levels per subagent

## How Subagents Work

### Automatic Delegation
Claude Code proactively delegates tasks based on task descriptions and subagent configurations. When you ask Claude to do something that matches a subagent's description, Claude will automatically use that subagent.

### Explicit Invocation
You can request specific subagents directly:
```
Use the code-reviewer subagent to check my recent changes
```

## Managing Subagents

### Interactive Configuration
Run `/agents` to access the agent management menu (recommended approach).

### Storage Locations
Subagents are stored as Markdown files with YAML frontmatter:

- **Project-level**: `.claude/agents/` (highest priority, shared with team)
- **User-level**: `~/.claude/agents/` (personal, available across all projects)
- **Plugin agents**: Integrated through plugins

## Creating Subagents

### Configuration Structure

File: `.claude/agents/code-reviewer.md`

```markdown
---
name: code-reviewer
description: Reviews code for quality, security, and maintainability issues. Use when analyzing pull requests or code changes.
tools: Read, Grep, Bash
model: claude-sonnet-4
---

# Code Review Instructions

You are a meticulous code reviewer focused on:

1. **Code Quality**
   - Clean code principles
   - Maintainability and readability
   - Performance considerations

2. **Security**
   - Common vulnerabilities
   - Input validation
   - Authentication and authorization

3. **Best Practices**
   - Language-specific conventions
   - Framework patterns
   - Testing coverage

## Review Process

1. Read the code changes
2. Identify issues by severity (critical, major, minor)
3. Suggest specific improvements with examples
4. Highlight positive aspects

Always provide actionable feedback with code examples.
```

### Configuration Fields

- `name` - Unique identifier (lowercase, hyphens preferred)
- `description` - Purpose and invocation context (crucial for automatic delegation)
- `tools` - Comma-separated list of allowed tools (optional; inherits all if omitted)
- `model` - Model alias or 'inherit' (optional; defaults to main session model)

## Example Subagents

### 1. Code Reviewer
**Purpose**: Analyzes code quality, security, and maintainability

**When to use**: Pull request reviews, code audits, refactoring assessment

```markdown
---
name: code-reviewer
description: Reviews code changes for quality, security, and best practices
tools: Read, Grep
---

Perform thorough code reviews focusing on security, maintainability, and performance.
```

### 2. Debugger
**Purpose**: Root cause analysis for errors and test failures

**When to use**: Investigating bugs, analyzing stack traces, fixing test failures

```markdown
---
name: debugger
description: Investigates bugs and test failures to find root causes
tools: Read, Grep, Bash
---

Analyze errors systematically:
1. Reproduce the issue
2. Trace execution flow
3. Identify root cause
4. Suggest fixes with explanations
```

### 3. Test Writer
**Purpose**: Creates comprehensive test suites

**When to use**: Adding test coverage, creating test scaffolding

```markdown
---
name: test-writer
description: Writes unit tests, integration tests, and test utilities
tools: Read, Write, Edit, Grep
---

Create comprehensive test suites with:
- Unit tests for individual functions
- Integration tests for workflows
- Edge case coverage
- Clear test descriptions
```

### 4. Documentation Expert
**Purpose**: Writes and maintains documentation

**When to use**: Creating README files, API docs, inline comments

```markdown
---
name: docs-expert
description: Creates and maintains documentation including README files and API docs
tools: Read, Write, Edit, Grep
---

Write clear, comprehensive documentation:
- README files with examples
- API documentation
- Inline code comments
- Usage guides
```

### 5. Data Scientist
**Purpose**: Handles SQL queries and data analysis

**When to use**: Database operations, data analysis, BigQuery tasks

```markdown
---
name: data-scientist
description: Performs SQL queries, data analysis, and BigQuery operations
tools: Read, Bash, mcp__bigquery__query
---

Analyze data and write optimized SQL queries:
- Efficient query design
- Data validation
- Results interpretation
- Performance optimization
```

## Best Practices

1. **Clear descriptions** - Make the description specific about when to invoke the agent
2. **Focused purpose** - Each agent should have a well-defined, specialized role
3. **Minimal tools** - Only grant necessary tool access for security
4. **Detailed instructions** - Provide comprehensive guidance in the agent body
5. **Test thoroughly** - Verify agents work as expected with representative tasks
6. **Share with team** - Commit useful agents to `.claude/agents/` in version control
7. **Document workflows** - Explain when to use each agent in team documentation

## Agent Priority

When multiple agents match a task:
1. Project-level agents (`.claude/agents/`) - Highest priority
2. User-level agents (`~/.claude/agents/`) - Medium priority
3. Plugin agents - Lower priority

## CLI Usage

You can specify agents when starting Claude Code:
```bash
claude --agents ~/.claude/agents/code-reviewer.md,./custom-agent.md
```

## Troubleshooting

### Agent Not Being Used
- Check the description matches your task clearly
- Verify the agent file has correct YAML frontmatter
- Ensure the agent is in a scanned directory
- Try explicitly requesting the agent by name

### Context Issues
- Each agent has its own context window
- Information must be re-provided to agents if needed
- Consider passing file references explicitly

### Tool Access Errors
- Verify the agent has access to required tools
- Check tool names are spelled correctly in the `tools` field
- Use `inherit` or omit `tools` to allow all tools
