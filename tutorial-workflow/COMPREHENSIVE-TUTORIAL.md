# Claude Code Plugin Development: Comprehensive Tutorial

**A complete guide to building robust plugins with Commands, Agents, Skills, Hooks, and Settings**

---

## Sources

This tutorial compiles information from:
- [Official Claude Code Hooks Guide](https://code.claude.com/docs/en/hooks-guide)
- [Official Claude Code Skills Documentation](https://code.claude.com/docs/en/skills)
- [Building My First Claude Code Plugin](https://alexop.dev/posts/building-my-first-claude-code-plugin/)
- [Understanding Claude Code's Full Stack](https://alexop.dev/posts/understanding-claude-code-full-stack/)
- [Claude Code Plugins README](https://github.com/anthropics/claude-code/blob/main/plugins/README.md)

---

## Table of Contents

1. [Introduction](#introduction)
2. [Plugin Architecture](#plugin-architecture)
3. [Commands: User-Triggered Workflows](#commands-user-triggered-workflows)
4. [Agents: Specialized Sub-Agents](#agents-specialized-sub-agents)
5. [Skills: Automatic Behaviors](#skills-automatic-behaviors)
6. [Hooks: Event-Driven Automation](#hooks-event-driven-automation)
7. [Plugin Settings: Configuration Pattern](#plugin-settings-configuration-pattern)
8. [Advanced Patterns](#advanced-patterns)
9. [Best Practices](#best-practices)
10. [Complete Example Plugin](#complete-example-plugin)

---

## Introduction

### What is a Claude Code Plugin?

A plugin is a **distributable package** that extends Claude Code's capabilities. Plugins can contain:
- **Commands**: Slash-commands users trigger manually
- **Agents**: Specialized AI personalities for delegation
- **Skills**: Automatic behaviors that activate based on context
- **Hooks**: Event-driven automation scripts
- **Settings**: Per-project configuration

### Why Build Plugins?

1. **Shareability**: Distribute your setup to teammates or the community
2. **Modularity**: Organize related functionality into packages
3. **Reusability**: Use the same plugin across multiple projects
4. **Maintainability**: Update once, apply everywhere

### The Feature Hierarchy

```
MCP (External Tools)
         ↓
Claude Code Core (CLAUDE.md, Commands, Agents, Hooks)
         ↓
Plugins (Distributable Packages)
         ↓
Skills (Automatic Behaviors)
```

---

## Plugin Architecture

### Directory Structure

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json          # Required: Plugin manifest
├── commands/                 # Slash commands (.md files)
├── agents/                   # Subagent definitions (.md files)
├── skills/                   # Agent skills (subdirectories)
│   └── skill-name/
│       └── SKILL.md         # Required for each skill
├── hooks/
│   └── hooks.json           # Event handler configuration
├── scripts/                  # Helper scripts
└── README.md                 # Documentation
```

### Plugin Manifest (plugin.json)

**Location**: `.claude-plugin/plugin.json`

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Brief explanation of plugin purpose",
  "author": "Your Name",
  "commands": "./custom-commands",      // Optional: Custom path
  "agents": ["./agents", "./specialized"], // Optional: Multiple paths
  "hooks": "./config/hooks.json",        // Optional: Custom path
  "permissions": {
    "filesystem": "read-write",
    "network": "read"
  }
}
```

**Key Points**:
- Only `name` is required
- Custom paths **supplement** defaults (they don't replace)
- Paths must be relative to plugin root, starting with `./`

### Portable Paths

**ALWAYS use** `${CLAUDE_PLUGIN_ROOT}` for intra-plugin references:

```json
{
  "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/validate.sh"
}
```

**NEVER use**:
- Hardcoded absolute paths: `/Users/name/plugins/...`
- Relative paths from working directory: `./scripts/...`
- Home directory shortcuts: `~/plugins/...`

---

## Commands: User-Triggered Workflows

### What Are Commands?

Commands are **markdown files with YAML frontmatter** that define repeatable workflows users trigger manually by typing `/command-name [args]`.

### Command Structure

```markdown
---
description: Clear explanation of what this command does
argument-hint: [filename] [optional-hint]
allowed-tools: Read, Write, Bash(prettier:*), Bash(echo:*)
---

# Command Name

## Purpose
Brief explanation of why this command exists

## Contract
**Inputs:**
- `$1` — First argument description
- `$2` — Second argument description
- `--flag` — Optional flag description

**Outputs:** STATUS=<SUCCESS|FAIL> PATH=<path>

## Instructions
Step-by-step instructions for Claude to follow.
```

### Key Frontmatter Fields

| Field | Purpose |
|-------|---------|
| `description` | What the command does (used for autocomplete) |
| `argument-hint` | Template shown during autocomplete: `[file] [format]` |
| `allowed-tools` | Tools Claude can use without asking permission |
| `disable-model-invocation` | If `true`, only user can invoke (not Claude) |

### Argument Passing

```markdown
---
description: Process a file
---

# Process File

**Input:** File path is `$1` or `$ARGUMENTS`
**Optional:** Second argument is `$2`

Process the file at: $ARGUMENTS
```

**Usage**: `/process-file src/main.ts --format`

### Advanced Command Features

#### 1. File Inlining with `@`

```markdown
---
description: Refactor code
---

Read the file: @components/Button.vue

Analyze and refactor it following these patterns:
...
```

#### 2. Pre-Approved Tools

```markdown
---
allowed-tools: Bash(prettier:*), Bash(eslint:*)
---

Run prettier without asking:
```bash
npx prettier --write "$FILE"
```
```

#### 3. XML-Tagged Prompts

```markdown
---
description: Generate API endpoint
---

<requirements>
- RESTful naming
- JWT authentication
- Input validation
</requirements>

<tech-stack>
- Express.js
- TypeScript
- Zod for validation
</tech_stack>

Generate the endpoint based on these requirements.
```

---

## Agents: Specialized Sub-Agents

### What Are Agents?

Agents are **pre-configured AI personalities** with specific expertise areas. Each agent has:
- System prompt shaping behavior
- Allowed tools restricting access
- Optional model selection (haiku/sonnet/opus)
- Separate context window

### Agent Definition

**File**: `agents/agent-name.md`

```markdown
---
name: security-auditor
description: Analyzes code for security vulnerabilities. Use when reviewing code changes, before deployment, or when security is a concern.
tools: Read, Grep, Bash
model: sonnet
---

You are a security-focused code auditor specializing in web application security.

## Your Expertise

- OWASP Top 10 vulnerabilities
- XSS, SQL injection, CSRF protection
- Authentication and authorization patterns
- Dependency vulnerabilities
- Data validation and sanitization

## Audit Process

1. **Input Validation**: Check all user inputs
2. **Authentication**: Verify auth mechanisms
3. **Authorization**: Ensure proper access controls
4. **Data Handling**: Review sensitive data handling
5. **Dependencies**: Check for vulnerable packages

## Severity Levels

- **Critical**: Immediate fix required (RCE, data exposure)
- **High**: Fix urgently (SQLi, XSS)
- **Medium**: Fix soon (CSRF, weak auth)
- **Low**: Nice to have (info leaks, headers)

## Output Format

For each vulnerability found:
```
[SEVERITY] Issue Name
Location: file.ts:line
Description: What's wrong
Recommendation: How to fix
```
```

### Agent Model Tiers

| Model | Use Case | Cost/Speed |
|-------|----------|------------|
| `haiku` | Simple tasks, pattern matching | Fast, cheap |
| `sonnet` | Standard implementation work | Balanced |
| `opus` | Complex reasoning, architecture | Slower, expensive |

### Best Practices

1. **One expertise per agent**: Don't make a "do-everything" agent
2. **Minimal tool access**: Only grant necessary tools
3. **Clear descriptions**: Help Claude know when to delegate
4. **Model selection**: Use `haiku` for fast tasks, `opus` for complex analysis

---

## Skills: Automatic Behaviors

### What Are Skills?

Skills are **folders with `SKILL.md`** that activate **automatically** when their description matches the task context. Unlike commands, you don't invoke skills manually — Claude decides when to use them.

### Skill Structure

```
skill-name/
├── SKILL.md           # Required: Main instructions
├── reference.md       # Optional: Detailed reference
├── examples.md        # Optional: Usage examples
└── scripts/
    └── helper.py      # Optional: Helper scripts
```

### SKILL.md Format

```markdown
---
name: vue-component-generator
description: Generates Vue 3 components with TypeScript, Composition API, and best practices. Use when creating new components, scaffolding UI, or building features.
disable-model-invocation: false
user-invocable: true
allowed-tools: Read, Write, Bash
---

# Vue Component Generator

Generate Vue 3 components following our project standards.

## Component Template

```vue
<script setup lang="ts">
interface Props {
  // Define props
}

interface Emits {
  // Define emits
}
</script>

<template>
  <!-- Component markup -->
</template>

<style scoped>
/* Component styles */
</style>
```

## Best Practices

1. Use Composition API with `<script setup>`
2. Define props and emits interfaces
3. Use scoped styles
4. Follow naming convention: PascalCase for files
5. Place in appropriate directory (components/, features/, etc.)

## Generated Component

After generating the component:
1. Create the file in the correct directory
2. Add basic props based on user requirements
3. Include proper TypeScript types
4. Add scoped styles
5. Register if necessary (auto-import preferred)
```

### Skill vs Command: When to Use Which

| Use Case | Best Choice | Why |
|----------|-------------|-----|
| Generate commit message | **Command** | User triggers when ready |
| Enforce Vue best practices | **Skill** | Should always apply |
| Deploy to production | **Command** | Dangerous, needs explicit control |
| Auto-format on save | **Hook** | Event-driven |
| Check security before commits | **Skill** | Automatic behavior |

### Skill Frontmatter Fields

| Field | Purpose |
|-------|---------|
| `name` | Skill name (becomes `/skill-name` if user-invocable) |
| `description` | **CRITICAL**: How Claude decides when to activate |
| `disable-model-invocation` | If `true`, only user can invoke |
| `user-invocable` | If `false`, Claude-only (background knowledge) |
| `allowed-tools` | Tools available when skill is active |
| `context` | Set to `fork` to run in isolated subagent |
| `agent` | Which agent type when `context: fork` |

### Advanced Skill Pattern: Dynamic Context

Use `!command` syntax to inject dynamic data:

```markdown
---
name: pr-reviewer
description: Reviews pull requests with comprehensive analysis
allowed-tools: Bash(gh:*)
---

## PR Context

- **Diff**: !`gh pr diff`
- **Comments**: !`gh pr view --comments`
- **Changed files**: !`gh pr diff --name-only`

## Review Checklist

Analyze the above PR for:
1. Code quality and style
2. Potential bugs
3. Security issues
4. Performance concerns
5. Test coverage
6. Documentation updates
```

The `!command` executes **before** Claude sees the content. The output replaces the placeholder.

---

## Hooks: Event-Driven Automation

### What Are Hooks?

Hooks are **JSON-configured handlers** that trigger automatically on Claude Code lifecycle events. They provide **deterministic control** — unlike prompts, hooks always execute when triggered.

### Hook Events

| Event | When It Fires | Use For |
|-------|---------------|---------|
| `PreToolUse` | Before any tool call | Validation, blocking dangerous operations |
| `PostToolUse` | After tool completes | Formatting, logging, feedback |
| `UserPromptSubmit` | When user submits prompt | Context injection, validation |
| `Notification` | Claude sends notification | Desktop notifications |
| `Stop` | Main agent finishes | Completeness checks |
| `SubagentStop` | Subagent finishes | Task validation |
| `SessionStart` | Session begins | Context loading, initialization |
| `SessionEnd` | Session ends | Cleanup, logging |
| `PreCompact` | Before context compaction | Preserve critical info |

### Hook Configuration

**Two formats**:

**1. Plugin hooks.json** (with wrapper):
```json
{
  "description": "Optional description",
  "hooks": {
    "PreToolUse": [...],
    "Stop": [...]
  }
}
```

**2. Settings format** (direct, in `.claude/settings.json`):
```json
{
  "PreToolUse": [...],
  "Stop": [...]
}
```

### Hook Types

#### 1. Command Hooks (Fast, Deterministic)

```json
{
  "PreToolUse": [
    {
      "matcher": "Edit|Write",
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

**Use for**: Fast validation, file operations, external tool integration

#### 2. Prompt Hooks (Flexible, Context-Aware)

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

**Use for**: Complex decisions, context-aware validation, edge cases

### Matchers

Match specific tools or patterns:

```json
// Single tool
"matcher": "Write"

// Multiple tools
"matcher": "Edit|Write"

// Wildcard (all tools)
"matcher": "*"

// Regex pattern
"matcher": "mcp__.*__delete.*"

// MCP tools from specific plugin
"matcher": "mcp__plugin_asana_.*"
```

### Hook Input Format

Hooks receive JSON via stdin:

```json
{
  "session_id": "abc123",
  "transcript_path": "/path/to/transcript.txt",
  "cwd": "/current/dir",
  "permission_mode": "ask",
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.txt",
    "content": "..."
  }
}
```

### Hook Output Format

```json
{
  "continue": true,
  "suppressOutput": false,
  "systemMessage": "Message for Claude",
  "hookSpecificOutput": {
    "permissionDecision": "allow|deny|ask",
    "updatedInput": {"field": "value"}
  }
}
```

### Complete Hook Examples

#### 1. File Protection Hook

**Block edits to sensitive files:**

```json
{
  "PreToolUse": [
    {
      "matcher": "Edit|Write",
      "hooks": [
        {
          "type": "command",
          "command": "python3 -c \"import json, sys; data=json.load(sys.stdin); path=data.get('tool_input',{}).get('file_path',''); sys.exit(2 if any(p in path for p in ['.env', 'package-lock.json', '.git/']) else 0)\""
        }
      ]
    }
  ]
}
```

Exit code 2 **blocks** the operation.

#### 2. Auto-Format Hook

**Format TypeScript after edits:**

```json
{
  "PostToolUse": [
    {
      "matcher": "Edit|Write",
      "hooks": [
        {
          "type": "command",
          "command": "jq -r '.tool_input.file_path' | { read file_path; if echo \"$file_path\" | grep -q '\\.ts$'; then npx prettier --write \"$file_path\"; fi; }"
        }
      ]
    }
  ]
}
```

#### 3. SessionStart Context Loading

**Load project context on session start:**

```json
{
  "SessionStart": [
    {
      "matcher": "*",
      "hooks": [
        {
          "type": "command",
          "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/load-context.sh",
          "timeout": 10
        }
      ]
    }
  ]
}
```

**Script** (`scripts/load-context.sh`):
```bash
#!/bin/bash
# Load project-specific context

PROJECT_TYPE=$(node -p "require('./package.json').type // 'commonjs'")
echo "export PROJECT_TYPE=$PROJECT_TYPE" >> "$CLAUDE_ENV_FILE"

# Persist environment variables for the session
```

### Hook Lifecycle

**Critical**: Hooks load at **session start** and **cannot be hot-swapped**.

To test hook changes:
1. Edit hook configuration
2. Exit Claude Code
3. Restart: `claude` or `cc`
4. Changes take effect

### Security Best Practices

#### 1. Always Validate Inputs

```bash
#!/bin/bash
set -euo pipefail

input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name')

# Validate tool name format
if [[ ! "$tool_name" =~ ^[a-zA-Z0-9_]+$ ]]; then
  echo '{"decision": "deny", "reason": "Invalid tool name"}' >&2
  exit 2
fi
```

#### 2. Check Path Traversal

```bash
file_path=$(echo "$input" | jq -r '.tool_input.file_path')

# Deny path traversal
if [[ "$file_path" == *".."* ]]; then
  echo '{"decision": "deny", "reason": "Path traversal detected"}' >&2
  exit 2
fi
```

#### 3. Quote All Variables

```bash
# GOOD: Quoted
echo "$file_path"
cd "$CLAUDE_PROJECT_DIR"

# BAD: Unquoted (injection risk)
echo $file_path
cd $CLAUDE_PROJECT_DIR
```

---

## Plugin Settings: Configuration Pattern

### What Are Plugin Settings?

**`.claude/plugin-name.local.md`** files store **per-project configuration** using YAML frontmatter. This pattern allows runtime control without restart.

### Settings File Structure

**File**: `.claude/my-plugin.local.md`

```markdown
---
enabled: true
strict_mode: false
max_retries: 3
notification_level: info
mode: standard
---

# Additional Context

This markdown body can contain instructions that Claude reads
when the plugin configuration is loaded.
```

### Reading Settings from Hooks

```bash
#!/bin/bash
set -euo pipefail

STATE_FILE=".claude/my-plugin.local.md"

# Quick exit if not configured
if [[ ! -f "$STATE_FILE" ]]; then
  exit 0
fi

# Parse YAML frontmatter (between --- markers)
FRONTMATTER=$(sed -n '/^---$/,/^---$/{ /^---$/d; p; }' "$STATE_FILE")

# Extract fields
ENABLED=$(echo "$FRONTMATTER" | grep '^enabled:' | sed 's/enabled: *//')
MODE=$(echo "$FRONTMATTER" | grep '^mode:' | sed 's/mode: *//')

# Check if enabled
if [[ "$ENABLED" != "true" ]]; then
  exit 0
fi

# Use configuration
case "$MODE" in
  strict)
    # Apply strict validation
    ;;
  standard)
    # Apply standard validation
    ;;
esac
```

### Common Patterns

#### 1. Temporarily Active Hooks

Enable/disable hooks via settings file:

```bash
# In hook script
STATE_FILE=".claude/my-plugin.local.md"

if [[ ! -f "$STATE_FILE" ]]; then
  exit 0  # Not configured, skip
fi

ENABLED=$(echo "$FRONTMATTER" | grep '^enabled:' | sed 's/enabled: *//')

if [[ "$ENABLED" != "true" ]]; then
  exit 0  # Disabled
fi

# Run hook logic
```

#### 2. Configuration-Driven Behavior

```markdown
---
validation_level: strict
max_file_size: 1000000
allowed_extensions: [".js", ".ts", ".tsx"]
enable_logging: true
---
```

```bash
LEVEL=$(echo "$FRONTMATTER" | grep '^validation_level:' | sed 's/validation_level: *//')

case "$LEVEL" in
  strict) apply_strict_validation ;;
  standard) apply_standard_validation ;;
  lenient) apply_lenient_validation ;;
esac
```

### Settings Best Practices

1. **Always add to .gitignore**:
   ```gitignore
   .claude/*.local.md
   ```

2. **Provide defaults** when settings don't exist:
   ```bash
   if [[ ! -f "$STATE_FILE" ]]; then
     MODE="default"
   else
     MODE=$(read_setting "mode" || echo "default")
   fi
   ```

3. **Document restart requirement**:
   > Changes to settings files take effect immediately for hooks that read them. But hook configuration changes require restart.

---

## Advanced Patterns

### Pattern 1: Multi-Agent Orchestration

**Spawn multiple agents in parallel**:

```python
# All agents start in parallel (single message)
Task(subagent_type="explore", model="haiku", prompt="Find auth patterns")
Task(subagent_type="explore", model="haiku", prompt="Find error handling")
Task(subagent_type="security-reviewer", model="opus", prompt="Review auth security")
```

### Pattern 2: Conditional Hook Activation

**Activate hooks based on flag file**:

```bash
#!/bin/bash
FLAG_FILE="$CLAUDE_PROJECT_DIR/.enable-strict-validation"

if [ ! -f "$FLAG_FILE" ]; then
  exit 0  # Not active, skip
fi

# Flag present, run validation
# ...
```

### Pattern 3: Skill with Subagent

**Run skill in isolated context**:

```markdown
---
name: deep-research
description: Research a topic thoroughly
context: fork
agent: Explore
---

Research $ARGUMENTS thoroughly:

1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Summarize findings with file references
```

### Pattern 4: Progressive Disclosure

**Keep SKILL.md focused, use supporting files**:

```
my-skill/
├── SKILL.md              # Overview (under 500 lines)
├── reference.md          # Detailed API docs
├── examples.md           # Usage examples
└── patterns.md           # Design patterns
```

**In SKILL.md**:
```markdown
## Additional Resources

- For complete API details, see [reference.md](reference.md)
- For usage examples, see [examples.md](examples.md)
- For design patterns, see [patterns.md](patterns.md)
```

### Pattern 5: Visual Output Generation

**Generate interactive HTML**:

**SKILL.md**:
```markdown
---
name: codebase-visualizer
description: Generate interactive tree visualization of codebase
allowed-tools: Bash(python:*)
---

Generate visualization:

```bash
python ~/.claude/skills/codebase-visualizer/scripts/visualize.py .
```

This creates `codebase-map.html` and opens it in your browser.
```

**Script** generates self-contained HTML with collapsible tree, file sizes, color-coded types.

---

## Best Practices

### 1. Naming Conventions

| Component | Pattern | Example |
|-----------|---------|---------|
| Plugins | kebab-case | `vue-toolkit`, `api-helper` |
| Commands | kebab-case | `create-component`, `run-tests` |
| Agents | kebab-case, role-based | `security-auditor`, `test-generator` |
| Skills | kebab-case | `vue-best-practices`, `api-design` |

### 2. Error Handling

**Always use** in bash scripts:
```bash
#!/bin/bash
set -euo pipefail  # Exit on error, undefined vars, pipe failures
```

**Validate inputs**:
```bash
if [[ ! "$INPUT" =~ ^[a-zA-Z0-9_-]+$ ]]; then
  echo "Invalid input" >&2
  exit 2
fi
```

### 3. Portability

**Always use** `${CLAUDE_PLUGIN_ROOT}`:
```json
{
  "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/run.sh"
}
```

### 4. Documentation

**Every plugin needs**:
- README.md with installation and usage
- Example outputs where applicable
- Configuration documentation
- Troubleshooting section

### 5. Testing

**Test locally before publishing**:
```bash
cd /path/to/plugin
cc --plugin-dir .
```

**Verify**:
- Commands appear in `/` menu
- Skills activate automatically
- Hooks execute correctly
- Agents delegate properly

---

## Complete Example Plugin

### Overview: Vue Toolkit Plugin

A comprehensive plugin for Vue 3 development with TypeScript.

### Structure

```
vue-toolkit/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   ├── create-component.md
│   ├── create-composable.md
│   └── generate-types.md
├── agents/
│   ├── vue-architect.md
│   └── code-reviewer.md
├── skills/
│   └── vue-best-practices/
│       └── SKILL.md
├── hooks/
│   └── hooks.json
├── scripts/
│   ├── validate-component.sh
│   └── format-on-save.sh
└── README.md
```

### plugin.json

```json
{
  "name": "vue-toolkit",
  "version": "1.0.0",
  "description": "Comprehensive Vue 3 development toolkit with TypeScript support",
  "author": "Your Name",
  "commands": "./commands",
  "agents": "./agents",
  "skills": "./skills",
  "hooks": "./hooks/hooks.json",
  "permissions": {
    "filesystem": "read-write",
    "network": "none"
  }
}
```

### Example Command: create-component.md

```markdown
---
description: Generate Vue 3 component with TypeScript and Composition API
argument-hint: ComponentName [path]
allowed-tools: Bash(mkdir:*), Bash(cat:*), Write
---

# /create-component

Generate a Vue 3 component with TypeScript following project best practices.

**Inputs:**
- `$1` — Component name (PascalCase)
- `$2` — Path (default: src/components)

**Outputs:** STATUS=CREATED PATH=<path>

## Steps

1. **Validate name**: PascalCase, alphanumeric
2. **Create directory**: `<path>/<ComponentName>/`
3. **Generate files**:
   - `ComponentName.vue` - Main component
   - `index.ts` - Export file
   - `ComponentName.test.ts` - Test file
4. **Add TypeScript interfaces** for props and emits
5. **Include basic template** with setup script
6. **Add scoped styles** section

## Component Template

```vue
<script setup lang="ts">
interface Props {
  // Define props here
}

interface Emits {
  // Define emits here
}

defineProps<Props>()
defineEmits<Emits>()
</script>

<template>
  <div class="component-name">
    <!-- Component content -->
  </div>
</template>

<style scoped>
.component-name {
  /* Component styles */
}
</style>
```
```

### Example Skill: vue-best-practices/SKILL.md

```markdown
---
name: vue-best-practices
description: Enforces Vue 3 best practices with TypeScript and Composition API. Activates automatically when creating or modifying Vue components.
allowed-tools: Read, Grep
---

# Vue 3 Best Practices

Follow these conventions when working with Vue 3 components.

## Composition API

✅ **DO**: Use `<script setup lang="ts">`
❌ **DON'T**: Use Options API

```vue
<script setup lang="ts">
interface Props {
  title: string
}

const props = defineProps<Props>()
</script>
```

## Component Organization

1. **Props**: Define interface, use `defineProps<Props>()`
2. **Emits**: Define interface, use `defineEmits<Emits>()`
3. **Refs**: Use `ref<T>()` for reactivity with explicit types
4. **Computed**: Use `computed<T>()` for derived state

## File Naming

- Components: PascalCase (`UserProfile.vue`)
- Composables: camelCase with 'use' prefix (`useUserData.ts`)
- Utils: camelCase (`formatDate.ts`)

## Style Guidelines

- Use `<style scoped>` for component-specific styles
- Prefer CSS modules for complex styling
- Avoid deep selectors (`>>>`, `::v-deep`)

## Auto-Fix

When generating or modifying Vue components:
1. Ensure TypeScript interfaces for props/emits
2. Use Composition API with `<script setup>`
3. Add proper type annotations
4. Include `<style scoped>` section
5. Follow file naming conventions
```

### Example Hook: hooks.json

```json
{
  "description": "Vue toolkit hooks for auto-formatting and validation",
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/format-on-save.sh"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/validate-component.sh"
          }
        ]
      }
    ]
  }
}
```

### Example Hook Script: scripts/validate-component.sh

```bash
#!/bin/bash
set -euo pipefail

input=$(cat)
file_path=$(echo "$input" | jq -r '.tool_input.file_path // ""')

# Only validate Vue files
if [[ ! "$file_path" =~ \.(vue|ts)$ ]]; then
  exit 0
fi

# Check for common issues
if grep -q "export default" "$file_path"; then
  echo "⚠️  Warning: Using Options API instead of Composition API" >&2
  echo "Consider refactoring to use <script setup>" >&2
fi

# Check for TypeScript
if ! grep -q "lang=\"ts\"" "$file_path"; then
  echo "⚠️  Warning: Missing TypeScript in script tag" >&2
fi

# Allow the operation
exit 0
```

### README.md

```markdown
# Vue Toolkit Plugin

Comprehensive Vue 3 development toolkit for Claude Code.

## Features

- **Commands**: Generate components, composables, types
- **Skills**: Automatic best practices enforcement
- **Hooks**: Auto-format and validation
- **Agents**: Vue architecture review

## Installation

```bash
/plugin install vue-toolkit
```

## Usage

### Generate Component

```bash
/create-component UserProfile src/components
```

### Automatic Best Practices

The `vue-best-practices` skill activates automatically when creating Vue components, ensuring:
- Composition API with `<script setup>`
- TypeScript interfaces for props/emits
- Proper file naming conventions

### Hooks

- **PostToolUse**: Auto-format Vue files after edits
- **PreToolUse**: Validate component structure before writes

## Configuration

Create `.claude/vue-toolkit.local.md`:

```markdown
---
strict_mode: true
auto_format: true
component_path: src/components
---
```

## Requirements

- Vue 3.0+
- TypeScript 5.0+
- Node.js 18+

## License

MIT
```

---

## Summary

`★ Insight ─────────────────────────────────────`
**1. Plugins are Multi-Component**: A plugin is a bundle of commands, agents, skills, and hooks. Each component serves a different purpose: commands (manual), skills (automatic), hooks (event-driven), agents (delegation).

**2. Portability is Critical**: Always use `${CLAUDE_PLUGIN_ROOT}` for paths. Never hardcode absolute paths. This ensures plugins work across different installation methods and operating systems.

**3. Hooks Load at Session Start**: Hook changes require restarting Claude Code. Use `.local.md` settings files for runtime control without restart.
`─────────────────────────────────────────────────`

### Quick Reference

| Feature | Trigger | Use For |
|---------|---------|---------|
| **Command** | Manual (`/name`) | Repeatable workflows |
| **Skill** | Automatic | Context-driven behaviors |
| **Agent** | Automatic | Specialized delegation |
| **Hook** | Event-driven | Lifecycle automation |
| **Settings** | File-based | Per-project configuration |

### Next Steps

1. **Start Simple**: Build a single-command plugin
2. **Add Gradually**: Add skills, then hooks
3. **Test Thoroughly**: Test locally before publishing
4. **Document Well**: README with examples
5. **Share**: Publish to GitHub for community use

---

**Sources**:
- [Get started with Claude Code hooks](https://code.claude.com/docs/en/hooks-guide)
- [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Building My First Claude Code Plugin](https://alexop.dev/posts/building-my-first-claude-code-plugin/)
- [Understanding Claude Code's Full Stack](https://alexop.dev/posts/understanding-claude-code-full-stack/)
- [Claude Code Plugins README](https://github.com/anthropics/claude-code/blob/main/plugins/README.md)
