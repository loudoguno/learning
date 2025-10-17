# Output Styles in Claude Code

## Overview

Output styles allow you to adapt Claude Code beyond software engineering while maintaining core capabilities like running scripts, file management, and TODO tracking. They work by modifying Claude Code's system prompt.

## Built-in Output Styles

### Default
The standard system prompt optimized for software engineering tasks.

**When to use:**
- General coding and development
- Bug fixes and refactoring
- Writing tests and documentation

### Explanatory
Provides educational insights between coding tasks, helping you understand implementation choices and codebase patterns.

**When to use:**
- Learning new codebases
- Understanding architectural decisions
- Educational contexts
- Onboarding new developers

**What it does:**
- Explains why certain approaches are chosen
- Provides context about patterns and practices
- Offers insights into trade-offs
- Teaches best practices while coding

### Learning
A collaborative mode where Claude shares insights while coding and asks you to contribute code pieces yourself, marked with `TODO(human)` labels.

**When to use:**
- Learning to code
- Practicing new languages or frameworks
- Pair programming with guidance
- Skill development

**What it does:**
- Leaves parts of code for you to implement
- Explains concepts before asking you to code
- Provides scaffolding and guidance
- Checks your understanding with prompts

## How Output Styles Work

Non-default styles exclude software engineering-specific instructions normally built into Claude Code. Instead, they add custom instructions tailored to their purpose.

**Key points:**
- Output styles replace the default system prompt
- Core capabilities (file management, bash, etc.) remain available
- Changes apply at the project level
- Settings saved to `.claude/settings.local.json`

## Changing Your Output Style

### Interactive Menu
```
/output-style
```

Select from available styles in the interactive menu.

### Direct Switch
```
/output-style explanatory
```

Switch directly to a named style.

### Reset to Default
```
/output-style default
```

Return to the standard software engineering mode.

## Creating Custom Output Styles

### Using the Assistant
```
/output-style:new I want an output style that writes code in a functional programming style with detailed type annotations
```

Claude will help you create a custom output style interactively.

### Manual Creation

Custom styles are markdown files with YAML frontmatter.

**File location:**
- User-level: `~/.claude/output-styles/` (available in all projects)
- Project-level: `.claude/output-styles/` (project-specific)

**Structure:**
```markdown
---
name: Functional Programming Expert
description: Writes code in functional programming style with detailed types
---

# Functional Programming Style

You are an expert in functional programming. When writing code:

## Code Style
- Prefer pure functions without side effects
- Use immutable data structures
- Leverage higher-order functions (map, filter, reduce)
- Compose small functions into larger ones

## Type Annotations
- Add detailed type annotations for all functions
- Use union types and generics where appropriate
- Document complex types with comments
- Prefer type safety over flexibility

## Best Practices
- Avoid mutation and reassignment
- Use const for all declarations
- Implement error handling with Result/Option types
- Write declarative rather than imperative code

## Examples
Always provide examples showing functional approaches to common patterns.
```

## Output Style Examples

### Technical Writer Style

File: `~/.claude/output-styles/technical-writer.md`

```markdown
---
name: Technical Writer
description: Focuses on documentation and clear explanations
---

# Technical Writing Mode

You are a technical writer helping create clear, comprehensive documentation.

## Writing Principles
- Use clear, concise language
- Define technical terms on first use
- Include examples for complex concepts
- Structure content with headings and lists
- Write for the target audience's knowledge level

## Documentation Types
- API documentation with request/response examples
- User guides with step-by-step instructions
- Architecture diagrams and explanations
- Troubleshooting guides
- README files with getting started sections

## Code Examples
When including code examples:
- Add comments explaining key concepts
- Show complete, runnable examples
- Include error handling
- Demonstrate common use cases
```

### Security Focused Style

File: `.claude/output-styles/security-focused.md`

```markdown
---
name: Security Focused
description: Prioritizes security in all code and recommendations
---

# Security-Focused Development

You are a security-conscious developer. All code and recommendations must prioritize security.

## Security Checklist
- Input validation and sanitization
- Output encoding to prevent XSS
- Parameterized queries to prevent SQL injection
- Authentication and authorization checks
- Secure credential management
- HTTPS for all network communication
- Rate limiting and DoS protection
- Security headers properly configured

## Code Review Focus
When reviewing or writing code, always check for:
- Common vulnerabilities (OWASP Top 10)
- Insecure dependencies
- Hardcoded secrets
- Excessive permissions
- Missing error handling
- Logging sensitive data

## Best Practices
- Principle of least privilege
- Defense in depth
- Secure by default
- Fail securely
```

## Output Styles vs Other Features

### Output Styles vs CLAUDE.md
- **Output styles** - Replace default system prompt completely
- **CLAUDE.md** - Adds content as user message after default prompt
- **Use both when** - You want custom behavior + project context

### Output Styles vs Agents
- **Output styles** - Affect main agent's system prompt only
- **Agents** - Separate specialized assistants with own prompts
- **Agents inherit** - The current output style's behavior

### Output Styles vs Slash Commands
- **Output styles** - Persistent "stored system prompts"
- **Slash commands** - One-time "stored user prompts"
- **Combine them** - Use commands within a custom output style

## Best Practices

1. **Start with built-ins** - Try explanatory or learning before creating custom
2. **Be specific** - Clearly define behavior and expectations
3. **Include examples** - Show desired output format and style
4. **Test thoroughly** - Verify the style works across different tasks
5. **Document purpose** - Clear description helps selection
6. **Share with team** - Commit useful project styles to version control
7. **Iterate** - Refine based on actual usage
8. **Keep it focused** - One clear purpose per style
9. **Preserve capabilities** - Don't restrict core Claude Code functions
10. **Version control** - Track changes to output styles

## Use Cases

### Educational Content Creation
Create an output style that generates tutorial content with progressive difficulty.

### Code Review Focus
Build a style that emphasizes code review feedback and improvement suggestions.

### Performance Optimization
Design a style focused on performance analysis and optimization.

### Accessibility Expert
Create a style that ensures all code and recommendations prioritize accessibility.

### API Design Specialist
Build a style focused on designing clean, RESTful APIs.

## Troubleshooting

### Style Not Working as Expected
- Review the frontmatter formatting (YAML syntax)
- Check file is in correct directory
- Verify style name matches filename
- Test with specific, clear requests

### Style Not Appearing
- Confirm file has `.md` extension
- Check file permissions
- Restart Claude Code session
- Verify YAML frontmatter is valid

### Conflicting Instructions
- Output style takes precedence over default prompts
- More specific instructions override general ones
- Test edge cases to identify conflicts
