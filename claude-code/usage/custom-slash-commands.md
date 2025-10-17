# Custom Slash Commands

Documentation of custom slash commands created for use with Claude Code.

## Table of Contents
- [/save-session](#save-session) - Export sessions with auto-generated summaries

---

## `/save-session`

### Description
Automatically exports the current Claude Code session to `.claude/sessions/` with a timestamped filename and maintains a chronological log in `CLAUDELOG.md`.

### Usage
```bash
/save-session
```

No arguments needed - the command automatically:
1. Analyzes the conversation to generate a 20-30 character description
2. Creates `.claude/sessions/` directory if it doesn't exist
3. Exports the session to a timestamped file
4. Creates/updates `.claude/sessions/CLAUDELOG.md` with a summary and link to the session file

### Example Output

**Filename format:**
```
2025-10-17-1601_statusline-and-sessions.txt
```

**CLAUDELOG entry:**
```markdown
### 2025-10-17 - Pastel Statusline & Session Management
- Enhanced CLAUDE.md with practical task sections. Created comprehensive
  pastel-themed status line. Set up /save-session command for automated
  session management.
- Session file: `2025-10-17-1601_statusline-and-sessions.txt`
```

### Storage Location

**Command file:**
```
~/.claude/commands/save-session.md
```

This is stored in your **user-level** configuration directory, making it available in all Claude Code sessions across all projects.

### Accessing on Different Machines

To use this command on another machine:

#### Option 1: Manual Copy
1. Copy the command file from your current machine:
   ```bash
   cat ~/.claude/commands/save-session.md
   ```

2. On the new machine, create the directory and file:
   ```bash
   mkdir -p ~/.claude/commands
   nano ~/.claude/commands/save-session.md
   # Paste the content and save
   ```

3. Restart Claude Code to load the new command

#### Option 2: Sync with Git
1. Create a dotfiles repository or use an existing one
2. Add `~/.claude/commands/` to your dotfiles
3. Set up symlinks on new machines:
   ```bash
   ln -s ~/dotfiles/.claude/commands ~/.claude/commands
   ```

#### Option 3: Use a Shared Configuration
1. Store commands in a project's `.claude/commands/` directory
2. Commit to version control
3. The command will be available to anyone working on that project

**Note:** User-level commands (`~/.claude/commands/`) work across all projects but must be manually synced between machines. Project-level commands (`.claude/commands/`) are automatically shared via git but only work within that project.

### Updating the Command

To modify the `/save-session` command behavior:

1. **Edit the command file:**
   ```bash
   nano ~/.claude/commands/save-session.md
   # or use your preferred editor
   code ~/.claude/commands/save-session.md
   ```

2. **Restart Claude Code** to apply changes:
   ```bash
   exit  # Exit current session
   claude  # Start new session
   ```

3. **Test the updated command:**
   ```bash
   /save-session
   ```

### Common Modifications

**Change filename format:**
Edit the "Generate filename" section in the command file to use a different format:
```markdown
3. **Generate filename** in format: `YYYY-MM-DD_description.txt`
   - Use current date (no time)
   - Use your generated description
```

**Change description length:**
```markdown
1. **Analyze the conversation** to create a concise 40-50 character description
```

**Add additional metadata:**
```markdown
5. **Update CLAUDELOG.md**:
   - Add new entry in this format:
     ```
     ### [DATE] - [Descriptive Title]
     - [Summary]
     - Model: [model name]
     - Token count: [approximate tokens]
     - Session file: `[filename]`
     ```
```

**Change log location:**
```markdown
5. **Update CLAUDELOG.md**:
   - Create `SESSIONLOG.md` in the project root if it doesn't exist
   - (Instead of `.claude/sessions/CLAUDELOG.md`)
```

### Troubleshooting

**Command not found:**
- Verify file exists: `ls -la ~/.claude/commands/save-session.md`
- Restart Claude Code to reload commands
- Check file has proper YAML frontmatter with `---` delimiters

**Sessions not saving to correct location:**
- The command saves to `.claude/sessions/` in the **current project directory**
- Run `pwd` to verify you're in the correct project
- Sessions are per-project, not global

**CLAUDELOG not updating:**
- Check file permissions: `ls -la .claude/sessions/`
- Verify `.claude/sessions/` exists and is writable
- Check the command file syntax in steps 5-6

### Related Documentation

- [Slash Commands](../02-slash-commands.md) - General slash command documentation
- [CLAUDE.md](../CLAUDE.md) - Repository working guidelines
- [Official Docs](https://docs.claude.com/en/docs/claude-code/customization/custom-commands) - Claude Code custom commands

---

## Adding More Commands

To document additional custom slash commands, add a new section below using this template:

```markdown
## `/command-name`

### Description
Brief description of what the command does.

### Usage
bash
/command-name [arguments]


### Storage Location
Path to the command file.

### Accessing on Different Machines
Steps to use on other machines.

### Updating the Command
How to modify the command.
```
