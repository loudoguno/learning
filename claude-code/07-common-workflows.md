# Common Workflows with Claude Code

## Understanding Codebases

### High-Level Overview
Ask Claude to explain what a project does:
```
What does this codebase do?
```

Claude will:
- Analyze project structure
- Read configuration files
- Identify main components
- Explain the project's purpose

### Explore Architecture
Understand how the system is organized:
```
Explain the architecture of this application
```

Claude will:
- Map out directory structure
- Identify design patterns
- Explain component relationships
- Highlight key technologies

### Trace Execution Flow
Follow how specific features work:
```
How does user authentication work in this codebase?
```

Claude will:
- Find relevant files
- Trace function calls
- Explain the flow
- Identify dependencies

## Code Maintenance

### Find Relevant Files
Locate code without knowing exact locations:
```
Where is the user validation logic?
```

Claude will:
- Search the codebase
- Identify relevant files
- Explain what each file does
- Suggest which to modify

### Fix Bugs
Provide error messages for debugging:
```
I'm getting this error: [paste error]
Can you find and fix the bug?
```

Claude will:
- Analyze the error message
- Find the problematic code
- Identify the root cause
- Implement a fix
- Explain the solution

### Refactor Legacy Code
Modernize old code:
```
Refactor the authentication module to use modern async/await patterns
```

Claude will:
- Analyze current implementation
- Propose refactoring approach
- Maintain functionality
- Add tests to verify behavior
- Improve code quality

## Testing & Quality

### Identify Untested Code
Find gaps in test coverage:
```
What code doesn't have tests?
```

Claude will:
- Analyze existing tests
- Identify untested modules
- Suggest testing priorities
- Propose test cases

### Generate Test Scaffolding
Create test structure:
```
Create unit tests for the UserService class
```

Claude will:
- Set up test files
- Write test scaffolding
- Add common test cases
- Include edge cases
- Follow project conventions

### Add Edge Case Coverage
Improve existing tests:
```
Add edge case tests for the payment processing module
```

Claude will:
- Review current tests
- Identify missing scenarios
- Add boundary condition tests
- Test error cases
- Validate input handling

### Code Review Integration
Use as a linter or reviewer:
```
Review my recent changes for code quality issues
```

Claude will:
- Analyze changes
- Check for common issues
- Suggest improvements
- Verify best practices
- Flag potential bugs

## Collaboration Features

### Create Pull Requests
Generate PRs with descriptions:
```
Create a pull request for my authentication feature
```

Claude will:
- Commit changes
- Push to remote
- Generate PR description
- Include test plan
- Add relevant labels

### Handle Documentation
Update docs automatically:
```
Update the README to reflect the new API endpoints
```

Claude will:
- Analyze code changes
- Update documentation
- Add examples
- Keep formatting consistent
- Update table of contents

### Work with Images
Provide visual context:
```
Implement this design [attach screenshot]
```

Claude can:
- Analyze design mockups
- Match visual specifications
- Extract color schemes
- Understand layout requirements

## Advanced Capabilities

### Plan Mode
Explore codebases safely without changes:
```
claude --plan
```

**When to use:**
- Initial codebase exploration
- Planning complex refactors
- Understanding before modifying
- Risk-free analysis

**Features:**
- Read-only operations
- Thorough exploration
- No file modifications
- Safe for production code

**Exit plan mode:**
Claude will present a plan and ask for approval before making changes.

### Extended Thinking
Deep reasoning for complex problems:

**Activation:**
- Press `Tab` to toggle
- Or request: "think hard about this"

**When to use:**
- Architectural decisions
- Complex debugging
- Performance optimization
- Security analysis
- Design patterns

**Benefits:**
- More thorough analysis
- Better problem solving
- Deeper reasoning
- Comprehensive solutions

### Subagents
Automatic delegation to specialists:

Claude automatically uses subagents for:
- **Security reviews** - Code vulnerability analysis
- **Test execution** - Running and fixing tests
- **Performance optimization** - Profiling and improvements
- **Documentation** - Writing comprehensive docs
- **Data analysis** - SQL queries and data tasks

**Explicit invocation:**
```
Use the code-reviewer subagent to check my changes
```

### Unix Integration
Use Claude as a CLI utility:

**Pipe input:**
```bash
git diff | claude "explain these changes"
```

**Structured output:**
```bash
claude "list all API endpoints" --output json
```

**CI/CD integration:**
```bash
claude "run tests and report failures" --streaming
```

**Benefits:**
- Composable with other tools
- Scriptable workflows
- Automation friendly
- Integrates with existing tools

## Custom Commands

### Create Reusable Workflows
Store common tasks as commands:

**File:** `.claude/commands/deploy.md`
```markdown
---
description: Deploy to specified environment
argument-hint: <environment>
---

!git status
!npm test

Deploy to $1 environment:
1. Run all tests
2. Build production bundle
3. Deploy to $1
4. Run smoke tests
5. Update deployment docs
```

**Usage:**
```
/deploy production
```

### Team Workflows
Share commands via version control:

**File:** `.claude/commands/review-pr.md`
```markdown
---
description: Review pull request with checklist
argument-hint: <pr-number>
---

Review PR #$1 with this checklist:
- [ ] Code follows style guide
- [ ] Tests added for new features
- [ ] Documentation updated
- [ ] No security vulnerabilities
- [ ] Performance impact considered
- [ ] Breaking changes documented
```

**Usage:**
```
/review-pr 123
```

## Project-Specific Workflows

### Frontend Development
```
Add a new React component for user profiles with:
- Profile picture upload
- Bio editing
- Social media links
- Responsive design
```

### Backend Development
```
Create a REST API endpoint for user search with:
- Pagination
- Filtering by name and email
- Rate limiting
- Input validation
- Error handling
```

### Database Work
```
Create a migration to add a user_preferences table with:
- Foreign key to users
- JSON column for settings
- Timestamps
- Appropriate indexes
```

### DevOps
```
Set up a GitHub Action that:
- Runs tests on pull requests
- Checks code coverage
- Lints code
- Builds Docker image
- Deploys to staging on merge
```

## Productivity Patterns

### Batch Operations
Handle multiple files at once:
```
Update all import statements across the project to use absolute paths
```

### Consistency Enforcement
Apply changes uniformly:
```
Ensure all API responses follow the same error format
```

### Pattern Application
Apply patterns across codebase:
```
Convert all class components to functional components with hooks
```

### Automated Fixes
Fix common issues automatically:
```
Fix all ESLint errors in the src directory
```

## Best Practices

1. **Be specific** - Provide clear, detailed requests
2. **Give context** - Share error messages, requirements, constraints
3. **Use plan mode** - For unfamiliar codebases
4. **Leverage subagents** - Let specialists handle their domains
5. **Create commands** - Codify repeated workflows
6. **Review changes** - Always review Claude's modifications
7. **Use version control** - Commit frequently during work
8. **Provide feedback** - Guide Claude with corrections
9. **Ask questions** - Request explanations when unsure
10. **Iterate** - Refine requests based on results

## Getting Help

- `/help` - View available commands
- `/cost` - Check token usage
- `/model` - Switch models if needed
- Read error messages carefully
- Ask Claude to explain its approach
- Request step-by-step breakdowns
