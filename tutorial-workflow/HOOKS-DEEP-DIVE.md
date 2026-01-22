# Claude Code Hooks: Complete Deep Dive

**The comprehensive guide to hooks system for advanced automation and control**

---

## Sources

This guide compiles information from:
- [Official Claude Code Hooks Guide](https://code.claude.com/docs/en/hooks-guide)
- [DataCamp: Claude Code Hooks Tutorial](https://www.datacamp.com/tutorial/claude-code-hooks)
- [Max Techera: Claude Code Hooks Guide](https://maxtechera.dev/en/guides/claude-code-hooks)
- [Developer's Hooks Reference](https://www.eesel.ai/blog/hooks-reference-claude-code)
- [Official plugin-dev hook-development skill](https://github.com/anthropics/claude-code/blob/main/plugins/plugin-dev/skills/hook-development/SKILL.md)

---

## Table of Contents

1. [Introduction to Hooks](#introduction-to-hooks)
2. [Hook Events Reference](#hook-events-reference)
3. [Hook Types: Command vs Prompt](#hook-types-command-vs-prompt)
4. [Hook Input/Output Format](#hook-inputoutput-format)
5. [Configuration Methods](#configuration-methods)
6. [Matchers and Filtering](#matchers-and-filtering)
7. [Exit Codes and Control Flow](#exit-codes-and-control-flow)
8. [Security Best Practices](#security-best-practices)
9. [Advanced Patterns](#advanced-patterns)
10. [Complete Hook Examples](#complete-hook-examples)
11. [Debugging Hooks](#debugging-hooks)
12. [Performance Considerations](#performance-considerations)
13. [Common Pitfalls](#common-pitfalls)

---

## Introduction to Hooks

### What Are Hooks?

Hooks are **user-defined shell commands or prompts** that execute automatically at specific points during Claude Code's lifecycle. They provide **deterministic control** over Claude's behavior — unlike prompts, hooks always execute when triggered.

### Why Hooks Matter

**Without hooks**: Claude might forget to format code, run tests, or follow security protocols. You repeat reminders constantly.

**With hooks**: Automation runs exactly when needed, enforcing standards consistently without manual intervention.

### Core Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Code Session                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  User Input → [UserPromptSubmit Hook] → Claude Processing   │
│                     ↓                                         │
│            [PreToolUse Hook] → Tool Execution                │
│                     ↓                                         │
│            Tool Result → [PostToolUse Hook]                 │
│                     ↓                                         │
│            [Stop Hook] → Response Complete                  │
│                     ↓                                         │
│            [Notification Hook] → User Alert                 │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

`★ Insight ─────────────────────────────────────`
**1. Hooks Are Deterministic**: Unlike skills that activate based on context, hooks fire when their event triggers. This makes them ideal for validation and enforcement.

**2. Two Hook Types**: Command hooks (fast, shell scripts) vs Prompt hooks (LLM-powered, context-aware). Choose based on complexity vs speed needs.

**3. Exit Codes Control Flow**: Exit code 0 = allow, 2 = block. This is how hooks enforce rules and guide Claude's behavior.
`─────────────────────────────────────────────────`

---

## Hook Events Reference

### Complete Event List

| Event | When It Fires | Use Cases | Input Data |
|-------|---------------|-----------|------------|
| **PreToolUse** | Before any tool call | Validation, blocking dangerous ops | `tool_name`, `tool_input` |
| **PostToolUse** | After tool completes | Formatting, testing, logging | `tool_name`, `tool_input`, `tool_result` |
| **UserPromptSubmit** | When user submits prompt | Context injection, validation | `user_prompt` |
| **Notification** | Claude sends notification | Desktop notifications, alerts | `notification_type`, `message` |
| **PermissionRequest** | Permission dialog shown | Auto-approve/deny requests | `permission_type`, `tool_name` |
| **Stop** | Main agent finishes | Completeness checks, quality gates | `reason` |
| **SubagentStop** | Subagent finishes | Subagent completion validation | `reason`, `agent_id` |
| **PreCompact** | Before context compaction | Preserve critical info | `context_size` |
| **SessionStart** | Session begins | Initialization, context loading | `session_id` |
| **SessionEnd** | Session ends | Cleanup, reporting | `session_id`, `duration` |

### Detailed Event Explanations

#### PreToolUse

**The most powerful event** — runs before Claude executes any tool. Can block operations entirely.

**Common uses**:
- Block edits to sensitive files (.env, production configs)
- Validate file paths for security
- Check for secrets in content about to be written
- Require approval for dangerous operations

**Critical for**: Security enforcement, quality gates

#### PostToolUse

**Runs after tool completion** — cannot block, but can react to results.

**Common uses**:
- Auto-format code after edits
- Run tests after file changes
- Log operations for audit trails
- Trigger notifications

**Critical for**: Automation, formatting, testing

#### UserPromptSubmit

**Runs before Claude processes user input** — can modify or enhance prompts.

**Common uses**:
- Inject project context automatically
- Validate prompt requirements
- Add reminders for specific task types
- Log user prompts for analytics

**Unique**: No matcher field — triggers on all prompts

#### Stop / SubagentStop

**Runs when agent finishes** — final validation before completion.

**Common uses**:
- Verify all tests passing
- Check documentation updated
- Ensure commit message written
- Validate task completion criteria

**Critical difference**: Stop = main agent, SubagentStop = spawned helpers

#### Notification

**Runs when Claude needs user attention** — desktop notifications, alerts.

**Common uses**:
- Desktop notifications when awaiting input
- Custom alert sounds
- Team messaging integration
- Progress indicators

#### SessionStart

**Runs when Claude Code session begins** — initialization.

**Common uses**:
- Load project context
- Set environment variables
- Initialize session state
- Send "session started" notifications

**Special capability**: Can persist env vars via `$CLAUDE_ENV_FILE`

#### SessionEnd

**Runs when session closes** — cleanup and reporting.

**Common uses**:
- Save session state
- Generate activity reports
- Cleanup temporary files
- Send "session ended" notifications

#### PreCompact

**Runs before context compaction** — preserve important info.

**Common uses**:
- Add critical context to survive compaction
- Mark important information
- Preserve state across compaction

#### PermissionRequest

**Runs when permission dialog shown** — auto-approve/deny.

**Common uses**:
- Auto-approve safe operations
- Auto-deny dangerous patterns
- Custom permission UI

---

## Hook Types: Command vs Prompt

### Command Hooks (`type: "command"`)

**What they are**: Shell scripts that execute deterministically.

**Characteristics**:
- ✅ Fast execution (no LLM latency)
- ✅ Predictable behavior
- ✅ Performance-critical
- ✅ Security-critical operations
- ❌ Limited to script logic
- ❌ Cannot understand nuance

**Best for**:
- Security validation (path checking, secret detection)
- Performance-critical operations
- Deterministic rules (file size limits, extension checks)
- External tool integration (linters, formatters)

**Example**:
```json
{
  "PreToolUse": [
    {
      "matcher": "Write|Edit",
      "hooks": [
        {
          "type": "command",
          "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/validate.sh",
          "timeout": 30
        }
      ]
    }
  ]
}
```

### Prompt Hooks (`type: "prompt"`)

**What they are**: LLM-powered hooks that use Claude for reasoning.

**Characteristics**:
- ✅ Context-aware decisions
- ✅ Handles edge cases
- ✅ Flexible logic
- ✅ Natural language reasoning
- ❌ Slower (LLM latency)
- ❌ Less predictable
- ❌ Higher cost

**Best for**:
- Complex validation (architecture patterns, code quality)
- Nuanced decisions (is this API key real or a variable name?)
- Content analysis (does this follow our style guide?)
- Context-dependent rules

**Example**:
```json
{
  "Stop": [
    {
      "matcher": "*",
      "hooks": [
        {
          "type": "prompt",
          "prompt": "Verify task completion: tests passing, build succeeded, no errors. Return 'approve' or 'block' with reason.",
          "timeout": 30
        }
      ]
    }
  ]
}
```

### Decision Tree

```
Need to validate/automate?
        │
        ▼
   Is logic simple?
   │                    │
   YES                  NO
   │                    │
   ▼                    ▼
Command Hook       Is speed critical?
(type: command)     │                   │
                  YES                  NO
                  │                    │
                  ▼                    ▼
            Command Hook         Prompt Hook
          (optimize script)    (type: prompt)
```

### Performance Comparison

| Operation | Command Hook | Prompt Hook |
|-----------|--------------|-------------|
| File path validation | ~1ms | ~500ms |
| Secret detection | ~5ms | ~1000ms |
| Architecture review | Not possible | ~2000ms |
| Auto-format | ~50ms | Not suitable |

---

## Hook Input/Output Format

### Standard Input (All Hooks)

Every hook receives JSON via stdin:

```json
{
  "session_id": "abc123",
  "transcript_path": "/path/to/transcript.jsonl",
  "cwd": "/current/working/directory",
  "hook_event_name": "PreToolUse"
}
```

### Event-Specific Inputs

#### PreToolUse / PostToolUse

```json
{
  "session_id": "abc123",
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.py",
    "content": "print('hello world')"
  }
}
```

**PostToolUse additionally includes**:
```json
{
  "tool_result": {
    "filePath": "/path/to/file.py",
    "success": true
  }
}
```

#### UserPromptSubmit

```json
{
  "session_id": "abc123",
  "hook_event_name": "UserPromptSubmit",
  "user_prompt": "Create a function to calculate factorial"
}
```

#### Stop / SubagentStop

```json
{
  "session_id": "abc123",
  "hook_event_name": "Stop",
  "reason": "task_complete"
}
```

### Output Format

#### Standard Output (stdout)

Appears in Claude Code transcript (view with Ctrl+O):

```bash
#!/bin/bash
echo "This message appears in transcript"
```

#### Standard Error (stderr)

- Exit code 0: Shown to user only
- Exit code 2: Fed to Claude for automatic response

```bash
#!/bin/bash
echo "Error message for Claude" >&2
exit 2  # Send stderr to Claude
```

#### JSON Output (Structured)

```json
{
  "continue": true,
  "suppressOutput": false,
  "systemMessage": "Additional context for Claude",
  "hookSpecificOutput": {
    "permissionDecision": "allow|deny|ask",
    "updatedInput": {"field": "modified_value"}
  }
}
```

---

## Configuration Methods

### Method 1: Interactive `/hooks` Command

**Easiest for beginners**:

```
1. Type /hooks in Claude Code
2. Select event (PreToolUse, PostToolUse, etc.)
3. Add matcher (tool pattern)
4. Add hook command or prompt
5. Save location (User settings or Project)
6. Press Esc three times to exit
```

### Method 2: Settings File (Direct Edit)

**For precise control**:

**Global settings**: `~/.claude/settings.json`
**Project settings**: `.claude/settings.json`

```json
{
  "hooks": {
    "PreToolUse": [...],
    "PostToolUse": [...],
    "Stop": [...]
  }
}
```

### Method 3: Plugin hooks.json

**For distributable hooks**:

**Location**: `my-plugin/hooks/hooks.json`

```json
{
  "description": "Plugin hooks (optional)",
  "hooks": {
    "PreToolUse": [...],
    "PostToolUse": [...]
  }
}
```

**Note**: Plugin hooks use wrapper format with `hooks` key and optional `description`.

### Method 4: Plugin Manifest (Inline)

**For simple plugins**:

**Location**: `.claude-plugin/plugin.json`

```json
{
  "name": "my-plugin",
  "hooks": {
    "PreToolUse": [...],
    "PostToolUse": [...]
  }
}
```

### Configuration Priority

```
Plugin hooks.json (lowest)
         ↓
    Plugin manifest
         ↓
   Project settings
         ↓
User settings (highest)
```

Higher priority overrides lower. User settings always win.

---

## Matchers and Filtering

### Matcher Syntax

Matchers are **regex patterns** that filter which tool actions trigger hooks.

### Basic Patterns

| Pattern | Matches | Example |
|---------|---------|---------|
| `Write` | Exact tool name | `Write` tool only |
| `Edit\|Write` | Multiple tools | `Edit` OR `Write` |
| `.*` | All tools | Wildcard for everything |
| `mcp__.*` | All MCP tools | Any MCP server tool |
| `Notebook.*` | Tools starting with | ` NotebookEdit`, `NotebookRead` |

### Common Combinations

```json
// All file operations
"matcher": "Read|Write|Edit"

// All modifications (not reads)
"matcher": "Write|Edit|Bash"

// Only Bash commands
"matcher": "Bash"

// All MCP tools from specific server
"matcher": "mcp__plugin_asana_.*"

// All tools (catch-all)
"matcher": "*"
```

### Advanced Patterns

```json
// All deletion-related tools
"matcher": ".*delete.*"

// All notebook tools
"matcher": "Notebook[A-Z].*"

// Specific MCP tools
"matcher": "mcp__plugin_playwright_playwright__browser_.*"
```

### Matcher Case Sensitivity

⚠️ **Matchers are case-sensitive**:

```json
// Correct
"matcher": "Write"

// Won't match
"matcher": "write"
"matcher": "WRITE"
```

### Combining Matchers

**Within same event**:
```json
{
  "PostToolUse": [
    {
      "matcher": "Write|Edit",
      "hooks": [...]  // Runs for Write OR Edit
    },
    {
      "matcher": "Bash",
      "hooks": [...]  // Runs for Bash (separate)
    }
  ]
}
```

**All matching hooks run in parallel** when their matcher triggers.

---

## Exit Codes and Control Flow

### Exit Code Meanings

| Exit Code | Behavior | Use Case |
|-----------|----------|----------|
| **0** | Success, show stdout | Normal operation |
| **2** | Block, send stderr to Claude | Security violations, validation failures |
| **3** | Deferred execution | Postponed effects |
| **Other** | Non-blocking error | Show stderr to user, continue |

### Exit Code 0: Normal Operation

**Example**:
```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path')

# Log operation
echo "Processed: $file_path"

# Success
exit 0  # Default, explicit for clarity
```

**Result**: Message appears in transcript, operation continues.

### Exit Code 2: Blocking with Feedback

**Example**:
```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path')

# Check for dangerous path
if [[ "$file_path" == *"/etc/"* ]] || [[ "$file_path" == *"production"* ]]; then
  echo "Blocked: Modification of $file_path not allowed" >&2
  exit 2  # Block operation
fi

exit 0  # Allow
```

**Result**: Operation blocked, Claude receives error message and can respond.

### Exit Code Other: Non-Blocking Error

**Example**:
```bash
#!/bin/bash
if ! command -v prettier &> /dev/null; then
  echo "Warning: prettier not found, skipping format" >&2
  exit 1  # Non-blocking
fi

prettier --write "$file"
exit 0
```

**Result**: Warning shown in transcript, operation continues.

### Structured Output (JSON)

For complex control, use JSON output:

```json
{
  "continue": false,
  "suppressOutput": true,
  "systemMessage": "Operation blocked for security reasons",
  "hookSpecificOutput": {
    "permissionDecision": "deny",
    "updatedInput": {"file_path": "/safe/path/instead"}
  }
}
```

---

## Security Best Practices

### 1. Validate All Inputs

**Never trust hook input**:

```bash
#!/bin/bash
set -euo pipefail

input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')

# Validate tool name format
if [[ ! "$tool_name" =~ ^[a-zA-Z0-9_]+$ ]]; then
  echo "Invalid tool name format" >&2
  exit 2
fi
```

### 2. Check Path Traversal

**Block relative path traversal**:

```bash
file_path=$(echo "$input" | jq -r '.tool_input.file_path')

# Deny path traversal attempts
if [[ "$file_path" == *".."* ]]; then
  echo "Path traversal detected" >&2
  exit 2
fi

# Deny absolute paths outside project
if [[ "$file_path" == /* ]] && [[ ! "$file_path" == "$CLAUDE_PROJECT_DIR"* ]]; then
  echo "Absolute path outside project detected" >&2
  exit 2
fi
```

### 3. Quote All Variables

**Prevent injection attacks**:

```bash
# GOOD - Quoted
echo "$file_path"
cd "$CLAUDE_PROJECT_DIR"

# BAD - Unquoted (injection risk)
echo $file_path
cd $CLAUDE_PROJECT_DIR
```

### 4. Set Timeouts

**Prevent hanging hooks**:

```json
{
  "type": "command",
  "command": "bash script.sh",
  "timeout": 30
}
```

**Defaults**: Command hooks (60s), Prompt hooks (30s)

### 5. Use ${CLAUDE_PLUGIN_ROOT}

**Never hardcode paths**:

```json
// GOOD
{
  "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/validate.sh"
}

// BAD
{
  "command": "bash /Users/username/plugins/my-plugin/scripts/validate.sh"
}
```

### 6. Sensitive Data Handling

**Never log secrets**:

```bash
#!/bin/bash
content=$(echo "$input" | jq -r '.tool_input.content')

# Check for secrets
if echo "$content" | grep -qE "(api[_-]?key|secret|password|token)"; then
  echo "Potential secret detected" >&2
  exit 2
fi

# Never log the actual content
# BAD: echo "Content: $content"
```

---

## Advanced Patterns

### Pattern 1: Conditional Hook Activation

**Enable hooks via flag file**:

```bash
#!/bin/bash
# Only active when flag file exists
FLAG_FILE="$CLAUDE_PROJECT_DIR/.enable-strict-validation"

if [ ! -f "$FLAG_FILE" ]; then
  exit 0  # Not active, skip
fi

# Flag present, run validation
input=$(cat)
# ... validation logic ...
```

**Usage**:
```bash
# Enable strict validation
touch .enable-strict-validation

# Disable
rm .enable-strict-validation
```

### Pattern 2: File Type Filtering

**Hook only for specific files**:

```bash
#!/bin/bash
file_path=$(echo "$input" | jq -r '.tool_input.file_path')

# Only process Python files
if [[ ! "$file_path" =~ \.py$ ]]; then
  exit 0
fi

# Run Python-specific checks
python -m pylint "$file_path"
```

### Pattern 3: Smart Notifications

**Different alerts by importance**:

```bash
#!/bin/bash
file_path=$(echo "$input" | jq -r '.tool_input.file_path')

# Categorize importance
if [[ "$file_path" =~ (package\.json|requirements\.txt|Dockerfile) ]]; then
  # Critical - loud notification
  notify-send -u critical "Config Changed" "$file_path"
elif [[ "$file_path" =~ \.(py|js|ts)$ ]]; then
  # Code - normal notification
  notify-send "Code Updated" "$file_path"
else
  # Not important - silent
  exit 0
fi
```

### Pattern 4: Parallel Hook Execution

**All matching hooks run simultaneously**:

```json
{
  "PostToolUse": [
    {
      "matcher": "Write",
      "hooks": [
        {
          "type": "command",
          "command": "prettier --write \"$FILE\""
        },
        {
          "type": "command",
          "command": "eslint \"$FILE\""
        },
        {
          "type": "prompt",
          "prompt": "Review code quality..."
        }
      ]
    }
  ]
}
```

**All three run in parallel** when Write tool matches.

### Pattern 5: State Persistence

**Save state across hook invocations**:

```bash
#!/bin/bash
STATE_FILE="$CLAUDE_PROJECT_DIR/.claude/hook-state.json"

# Read current state
if [ -f "$STATE_FILE" ]; then
  state=$(cat "$STATE_FILE")
else
  state="{}"
fi

# Update state
new_state=$(echo "$state" | jq --arg count "$(($(echo "$state" | jq '.count // 0') + 1))" '.count = $count')

# Save state
echo "$new_state" > "$STATE_FILE"
```

---

## Complete Hook Examples

### Example 1: File Protection Hook

**Block edits to sensitive files**:

**Configuration**:
```json
{
  "PreToolUse": [
    {
      "matcher": "Edit|Write",
      "hooks": [
        {
          "type": "command",
          "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/protect-files.sh"
        }
      ]
    }
  ]
}
```

**Script** (`hooks/protect-files.sh`):
```bash
#!/bin/bash
set -euo pipefail

# Read hook input
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // ""')

# Sensitive file patterns
sensitive_patterns=(
  ".env"
  "package-lock.json"
  ".git/"
  "production"
  "credentials"
  "secrets"
)

# Check against patterns
for pattern in "${sensitive_patterns[@]}"; do
  if [[ "$file_path" == *"$pattern"* ]]; then
    echo "❌ Protected file: $file_path contains '$pattern'" >&2
    echo "Use --force flag or edit manually if you're sure" >&2
    exit 2  # Block the operation
  fi
done

# Safe to proceed
exit 0
```

### Example 2: Auto-Format Hook

**Format code after edits**:

**Configuration**:
```json
{
  "PostToolUse": [
    {
      "matcher": "Edit|Write",
      "hooks": [
        {
          "type": "command",
          "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/auto-format.sh"
        }
      ]
    }
  ]
}
```

**Script** (`hooks/auto-format.sh`):
```bash
#!/bin/bash
set -euo pipefail

# Read hook input
input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // ""')

# Determine file type and formatter
case "$file_path" in
  *.py)
    formatter="python -m black"
    ;;
  *.js|*.jsx|*.ts|*.tsx)
    formatter="prettier --write"
    ;;
  *.go)
    formatter="gofmt -w"
    ;;
  *)
    # Unknown type, skip
    exit 0
    ;;
esac

# Run formatter
if command -v $formatter &> /dev/null; then
  $formatter "$file_path"
  echo "✓ Formatted: $file_path"
else
  echo "⚠ Formatter not found: $formatter" >&2
fi

exit 0
```

### Example 3: Stop Hook for Completion Checks

**Verify completion before stopping**:

**Configuration**:
```json
{
  "Stop": [
    {
      "matcher": "*",
      "hooks": [
        {
          "type": "prompt",
          "prompt": "Verify task completion:\n\n1. All tests passing?\n2. Build succeeded?\n3. Documentation updated?\n4. No TODO/FIXME remaining?\n\nReturn 'approve' to stop or 'block' with reason to continue.",
          "timeout": 30
        }
      ]
    }
  ]
}
```

### Example 4: SessionStart Context Loading

**Load project context on session start**:

**Configuration**:
```json
{
  "SessionStart": [
    {
      "matcher": "*",
      "hooks": [
        {
          "type": "command",
          "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/load-context.sh",
          "timeout": 10
        }
      ]
    }
  ]
}
```

**Script** (`hooks/load-context.sh`):
```bash
#!/bin/bash
set -euo pipefail

# Detect project type
if [ -f "package.json" ]; then
  PROJECT_TYPE="nodejs"
  FRAMEWORK=$(node -e "console.log(require('./package.json').dependencies?.react ? 'react' : 'node')")
elif [ -f "requirements.txt" ] || [ -f "pyproject.toml" ]; then
  PROJECT_TYPE="python"
elif [ -f "Cargo.toml" ]; then
  PROJECT_TYPE="rust"
else
  PROJECT_TYPE="unknown"
fi

# Persist environment variables
echo "export PROJECT_TYPE=$PROJECT_TYPE" >> "$CLAUDE_ENV_FILE"
echo "export FRAMEWORK=$FRAMEWORK" >> "$CLAUDE_ENV_FILE"

# Log session start
echo "[$(date -Iseconds)] Session started for $PROJECT_TYPE project" >> .claude/session-log.txt

exit 0
```

### Example 5: Notification Hook

**Desktop notifications**:

**Configuration**:
```json
{
  "Notification": [
    {
      "matcher": "",
      "hooks": [
        {
          "type": "command",
          "command": "notify-send 'Claude Code' 'Awaiting your input'"
        }
      ]
    }
  ]
}
```

### Example 6: Secret Detection Hook

**Detect secrets in file content**:

**Configuration**:
```json
{
  "PreToolUse": [
    {
      "matcher": "Write",
      "hooks": [
        {
          "type": "command",
          "command": "python3 ${CLAUDE_PLUGIN_ROOT}/hooks/detect-secrets.py",
          "timeout": 10
        }
      ]
    }
  ]
}
```

**Script** (`hooks/detect-secrets.py`):
```python
#!/usr/bin/env python3
import json
import sys
import re

# Read hook input
input_data = json.load(sys.stdin)
tool_input = input_data.get('tool_input', {})
file_path = tool_input.get('file_path', '')
content = tool_input.get('content', '')

# Secret patterns
secret_patterns = [
    (r'api[_-]?key\s*=\s*["\'][^"\']+["\']', 'API key'),
    (r'secret[_-]?key\s*=\s*["\'][^"\']+["\']', 'Secret key'),
    (r'password\s*=\s*["\'][^"\']+["\']', 'Password'),
    (r'token\s*=\s*["\'][^"\']+["\']', 'Token'),
    (r'Bearer\s+[A-Za-z0-9\-._~+/]+=*', 'Bearer token'),
]

# Check for secrets
for pattern, name in secret_patterns:
    if re.search(pattern, content, re.IGNORECASE):
        print(f"⚠️  Potential {name} detected in {file_path}", file=sys.stderr)
        print("Please remove secrets before committing", file=sys.stderr)
        sys.exit(2)  # Block operation

# No secrets found
sys.exit(0)
```

---

## Debugging Hooks

### Enable Debug Mode

```bash
claude --debug
```

**Look for**:
- Hook registration logs
- Execution timing
- Input/output JSON
- Error messages

### Test Hooks Manually

**Simulate hook input**:

```bash
# Create test input
cat > test-input.json <<EOF
{
  "session_id": "test123",
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/test/file.txt",
    "content": "test content"
  }
}
EOF

# Test hook script
cat test-input.json | bash /path/to/hook/script.sh

# Check exit code
echo "Exit code: $?"
```

### View Loaded Hooks

```bash
# List all hooks
/hooks

# View hook configuration
cat ~/.claude/settings.json | jq '.hooks'

# Or project hooks
cat .claude/settings.json | jq '.hooks'
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Hook not executing | Hook not loaded | Restart Claude Code after config changes |
| Script not found | Path error | Use ${CLAUDE_PLUGIN_ROOT} |
| Permission denied | Script not executable | `chmod +x script.sh` |
| JSON parse error | Invalid hook input | Add `set -euo pipefail` |
| Hook timing out | Script too slow | Increase timeout or optimize |
| Wrong event | Matcher incorrect | Check tool name exactly |

### Debug Script Template

```bash
#!/bin/bash
set -euo pipefail

# Enable debug logging
exec 2>>"${CLAUDE_PROJECT_DIR}/.claude/hook-debug.log"

# Log hook invocation
echo "=== HOOK DEBUG ===" >&2
echo "Event: $(echo "$input" | jq -r '.hook_event_name')" >&2
echo "Tool: $(echo "$input" | jq -r '.tool_name // "N/A"')" >&2
echo "Time: $(date)" >&2

# ... hook logic ...

# Log result
echo "Result: $?" >&2
```

---

## Performance Considerations

### Hook Execution Time

| Operation | Acceptable Time | Too Slow |
|-----------|----------------|----------|
| Path validation | < 10ms | > 100ms |
| Secret detection | < 100ms | > 1s |
| Code formatting | < 1s | > 5s |
| Test execution | < 10s | > 30s |
| LLM prompt | N/A | Variable |

### Optimization Strategies

1. **Use command hooks for fast checks**:
   ```json
   // Good - Fast path check
   {
     "type": "command",
     "command": "test -f \"$FILE_PATH\""
   }

   // Avoid - Slow LLM call
   {
     "type": "prompt",
     "prompt": "Check if file exists..."
   }
   ```

2. **Cache results**:
   ```bash
   # Cache expensive checks
   CACHE_FILE="/tmp/hook-cache-$$.txt"

   if [ -f "$CACHE_FILE" ]; then
     cat "$CACHE_FILE"
     exit 0
   fi

   # Expensive operation
   result=$(expensive_operation)

   # Save to cache
   echo "$result" > "$CACHE_FILE"
   ```

3. **Filter early**:
   ```bash
   # Exit fast if not relevant
   if [[ ! "$file_path" =~ \.py$ ]]; then
     exit 0
   fi

   # Only run expensive Python checks
   python -m pylint "$file_path"
   ```

4. **Parallel execution**:
   - All matching hooks run in parallel automatically
   - No need to implement parallelization manually

### Monitor Performance

```bash
# Add timing to hooks
start_time=$(date +%s%N)

# ... hook logic ...

end_time=$(date +%s%N)
elapsed=$((($end_time - $start_time) / 1000000))
echo "Hook took ${elapsed}ms" >&2
```

---

## Common Pitfalls

### Pitfall 1: Not Restarting After Config Changes

**Problem**: Hook configuration changes don't take effect until restart.

**Solution**:
```bash
# After editing settings.json or hooks.json
exit  # Exit Claude Code
claude  # Restart
```

### Pitfall 2: Using Wrong Configuration Format

**Problem**: Plugin hooks.json requires wrapper format.

**Wrong**:
```json
{
  "PreToolUse": [...]  # This won't work in hooks.json
}
```

**Correct**:
```json
{
  "description": "Optional description",
  "hooks": {
    "PreToolUse": [...]
  }
}
```

### Pitfall 3: Hardcoded Paths

**Problem**: Hardcoded paths break across installations.

**Wrong**:
```json
{
  "command": "bash /Users/username/.claude/scripts/run.sh"
}
```

**Correct**:
```json
{
  "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/run.sh"
}
```

### Pitfall 4: Not Quoting Variables

**Problem**: Unquoted variables allow injection attacks.

**Wrong**:
```bash
echo $file_path  # Injection risk
cd $CLAUDE_PROJECT_DIR  # Injection risk
```

**Correct**:
```bash
echo "$file_path"
cd "$CLAUDE_PROJECT_DIR"
```

### Pitfall 5: Infinite Loops in Stop Hooks

**Problem**: Stop hook that always blocks creates infinite loop.

**Wrong**:
```json
{
  "Stop": [
    {
      "hooks": [
        {
          "type": "prompt",
          "prompt": "Always block this"
        }
      ]
    }
  ]
}
```

**Correct**: Always have approval path:
```json
{
  "Stop": [
    {
      "hooks": [
        {
          "type": "prompt",
          "prompt": "Check completion. Return 'approve' if done, 'block' with reason if not."
        }
      ]
    }
  ]
}
```

### Pitfall 6: Assuming Hook Execution Order

**Problem**: Hooks execute in parallel, not sequentially.

**Reality**: All matching hooks run simultaneously. No guaranteed order.

**Solution**: Design hooks to be independent.

### Pitfall 7: Not Setting Timeouts

**Problem**: Long-running hooks freeze Claude Code.

**Solution**: Always set appropriate timeouts:
```json
{
  "type": "command",
  "command": "bash script.sh",
  "timeout": 30
}
```

---

## Quick Reference

### Hook Events Summary

| Event | Trigger | Input | Can Block |
|-------|---------|-------|-----------|
| PreToolUse | Before tool | tool_name, tool_input | ✅ Yes |
| PostToolUse | After tool | tool_name, tool_input, tool_result | ❌ No |
| UserPromptSubmit | User input | user_prompt | ❌ No |
| Notification | Alert sent | notification_type, message | ❌ No |
| Stop | Agent finishes | reason | ✅ Yes |
| SubagentStop | Subagent finishes | reason, agent_id | ✅ Yes |
| SessionStart | Session starts | session_id | ❌ No |
| SessionEnd | Session ends | session_id, duration | ❌ No |
| PreCompact | Before compact | context_size | ❌ No |

### Exit Codes

| Code | Meaning | stderr behavior |
|------|---------|-----------------|
| 0 | Success | Show to user |
| 2 | Block | Send to Claude |
| Other | Non-blocking error | Show to user |

### Configuration Locations

| Type | Location | Format |
|------|----------|--------|
| User global | `~/.claude/settings.json` | Direct |
| Project | `.claude/settings.json` | Direct |
| Plugin | `plugin/hooks/hooks.json` | Wrapped |
| Plugin inline | `.claude-plugin/plugin.json` | Inline |

### Best Practices Checklist

- [ ] Always validate inputs
- [ ] Use `${CLAUDE_PLUGIN_ROOT}` for paths
- [ ] Quote all shell variables
- [ ] Set appropriate timeouts
- [ ] Use command hooks for speed, prompt for nuance
- [ ] Test hooks with `claude --debug`
- [ ] Restart Claude after config changes
- [ ] Exit 0 for success, 2 for block
- [ ] Never log sensitive data
- [ ] Design for parallel execution

---

## Summary

`★ Insight ─────────────────────────────────────`
**1. Hooks Are Your Safety Net**: They turn suggestions into requirements. Unlike skills which Claude can ignore, hooks always execute. This makes them ideal for security validation, quality gates, and automation.

**2. Command vs Prompt Trade-off**: Command hooks are fast and deterministic. Prompt hooks are flexible and context-aware. Default to command hooks for performance, use prompt hooks for complex decisions.

**3. Exit Codes Are Your Control Mechanism**: Exit code 0 allows operations to continue. Exit code 2 blocks operations and feeds error messages to Claude. This is how hooks enforce rules and guide behavior.
`─────────────────────────────────────────────────`

### Key Takeaways

1. **PreToolUse for validation** — Block dangerous operations before they execute
2. **PostToolUse for automation** — Format, test, log after changes
3. **Stop for quality gates** — Verify completion before finishing
4. **Command hooks for speed** — Use for performance-critical operations
5. **Prompt hooks for nuance** — Use when context-aware decisions needed
6. **Security first** — Always validate inputs, quote variables, check paths
7. **Test thoroughly** — Use `claude --debug`, test manually, monitor logs
8. **Restart after changes** — Hook config reloads only on session start

### Next Steps

1. **Start simple**: Begin with logging hooks to understand execution
2. **Add validation**: Implement PreToolUse checks for security
3. **Automate formatting**: Add PostToolUse hooks for code quality
4. **Quality gates**: Implement Stop hooks for completion checks
5. **Monitor and iterate**: Use debug mode to optimize performance

---

**Sources**:
- [Official Claude Code Hooks Guide](https://code.claude.com/docs/en/hooks-guide)
- [DataCamp: Claude Code Hooks Tutorial](https://www.datacamp.com/tutorial/claude-code-hooks)
- [Max Techera: Claude Code Hooks Guide](https://maxtechera.dev/en/guides/claude-code-hooks)
- [Developer's Hooks Reference](https://www.eesel.ai/blog/hooks-reference-claude-code)
- [Official plugin-dev hook-development skill](https://github.com/anthropics/claude-code/blob/main/plugins/plugin-dev/skills/hook-development/SKILL.md)
