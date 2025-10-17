# Claude Code Hooks Reference

## What Are Hooks?

Hooks are event-driven automation that execute bash commands at specific points in Claude Code's workflow. They enable validation, security checks, formatting, notifications, and custom integrations.

## Hook Types

Claude Code supports nine distinct hook events:

### 1. PreToolUse
Executes after Claude creates tool parameters but before processing the tool call.

**Use cases:**
- Validate tool parameters
- Enforce naming conventions
- Block dangerous operations
- Suggest alternative approaches

### 2. PostToolUse
Runs immediately after a tool completes successfully.

**Use cases:**
- Format code after edits
- Run linters
- Update documentation
- Log operations

### 3. Notification
Triggers when Claude sends notifications (permission requests or idle alerts).

**Use cases:**
- Custom notification systems
- Logging permission requests
- Security monitoring

### 4. UserPromptSubmit
Fires when users submit prompts, before Claude processes them.

**Use cases:**
- Block prompts with sensitive data
- Add context automatically
- Enforce prompt templates
- Security scanning

### 5. Stop
Runs when the main agent finishes responding.

**Use cases:**
- Run tests after code changes
- Generate summaries
- Trigger deployments
- Update issue trackers

### 6. SubagentStop
Executes when a subagent completes.

**Use cases:**
- Aggregate subagent results
- Chain subagent workflows
- Log specialized task completion

### 7. PreCompact
Triggers before context compaction operations.

**Use cases:**
- Save important context
- Log conversation state
- Export data before compaction

### 8. SessionStart
Runs at session initialization or resumption.

**Use cases:**
- Load project context
- Check for updates
- Initialize services
- Display status information

### 9. SessionEnd
Executes when sessions terminate.

**Use cases:**
- Save session state
- Generate reports
- Cleanup resources
- Send notifications

## Configuration

Hooks are configured in settings files (`.claude/settings.json` or `.claude/settings.local.json`):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write $FILE_PATH",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

### Configuration Structure

- **matcher** - Tool name pattern to match (case-sensitive, regex supported)
- **command** - Bash command to execute
- **timeout** - Maximum execution time in seconds (default: 60)
- **type** - Always "command" for hook definitions

### Matchers

Matchers use patterns to match tool names:
- Exact match: `"Edit"`
- Wildcard: `"*"` (matches all tools)
- Regex: `"Edit|Write"` (matches Edit or Write)

## Hook Input

Hooks receive JSON input via stdin containing:
- Tool name
- Tool parameters
- Context information
- Session data

Example for PreToolUse:
```json
{
  "tool": "Edit",
  "parameters": {
    "file_path": "/path/to/file.js",
    "old_string": "const x = 1",
    "new_string": "const x = 2"
  }
}
```

## Hook Output

Hooks control Claude Code's behavior through exit codes or JSON output:

### Exit Codes
- `0` - Success (stdout shown to user)
- `2` - Blocking error (stderr fed to Claude, operation blocked)
- Other codes - Non-blocking errors (logged but not shown)

### JSON Output
For advanced control, output JSON to stdout:

```json
{
  "continue": false,
  "decision": "block",
  "additionalContext": "Please use 'rg' instead of 'grep' for better performance"
}
```

**Fields:**
- `continue` - If false, stops processing
- `decision` - "block", "allow", or "deny" (controls tool execution)
- `additionalContext` - Context injected for Claude to see

## Common Use Cases

### 1. Code Formatting
Run prettier after file edits:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write \"$FILE_PATH\" 2>&1"
          }
        ]
      }
    ]
  }
}
```

### 2. Security Validation
Block prompts with sensitive patterns:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/check-sensitive-data.sh"
          }
        ]
      }
    ]
  }
}
```

### 3. Prevent Risky Operations
Block dangerous bash commands:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/validate-bash-command.sh"
          }
        ]
      }
    ]
  }
}
```

Example validation script:
```bash
#!/bin/bash
read -r input
command=$(echo "$input" | jq -r '.parameters.command')

if echo "$command" | grep -qE 'rm -rf /|dd if=|mkfs'; then
  echo '{"decision": "block", "additionalContext": "Dangerous command blocked"}'
  exit 2
fi

exit 0
```

### 4. Automatic Testing
Run tests when code changes:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "npm test 2>&1",
            "timeout": 300
          }
        ]
      }
    ]
  }
}
```

### 5. File Protection
Prevent edits to protected files:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/check-protected-files.sh"
          }
        ]
      }
    ]
  }
}
```

### 6. Notifications
Send desktop notifications:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code completed task\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

## Best Practices

1. **Keep hooks fast** - Slow hooks impact user experience
2. **Handle errors gracefully** - Use appropriate exit codes
3. **Log for debugging** - Output helpful error messages
4. **Test thoroughly** - Verify hooks work with different scenarios
5. **Use matchers wisely** - Be specific to avoid unnecessary executions
6. **Set appropriate timeouts** - Long-running operations need higher limits
7. **Avoid blocking unnecessarily** - Only block when truly needed
8. **Provide clear feedback** - Use additionalContext to explain blocks
9. **Document your hooks** - Comment why hooks exist in settings
10. **Version control** - Commit hooks to share with team

## Hook Execution

- Multiple hooks for the same event run in parallel
- Automatic deduplication prevents duplicate executions
- Hook failures don't crash Claude Code
- Hooks inherit environment variables
- Working directory is the project root

## Troubleshooting

### Hook Not Running
- Verify matcher pattern matches tool name
- Check hook is in correct event section
- Ensure command has execute permissions
- Review hook timeout settings

### Hook Blocking Incorrectly
- Check exit code logic
- Verify JSON output format
- Review matcher specificity
- Test hook script independently

### Performance Issues
- Profile hook execution time
- Consider running expensive operations async
- Use specific matchers instead of wildcards
- Cache results when possible
