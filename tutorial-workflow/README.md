# Tutorial Workflow Plugin

A demonstration plugin for Claude Code showing how to orchestrate multiple agents in parallel using the Task tool.

## Overview

This plugin demonstrates the core pattern of parallel agent orchestration: **firing multiple Task tool calls in a single message** to achieve concurrent execution.

`★ Insight ─────────────────────────────────────`
**Parallel Execution Key**: Multiple Task calls in ONE message = concurrent execution. The same calls across multiple messages = sequential execution.
`─────────────────────────────────────────────────`

## Plugin Structure

```
tutorial-workflow/
├── agents/
│   ├── file-scanner.md      # Haiku: Fast file searches (Read, Glob, Grep)
│   ├── web-researcher.md    # Sonnet: Web research (WebSearch, WebFetch)
│   └── code-analyzer.md     # Opus: Deep analysis (Read, Edit, Write, Bash)
├── skills/
│   └── multi-agent-scan/
│       └── SKILL.md         # Workflow orchestration skill
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
└── README.md
```

## Agents

### file-scanner (Haiku)
Fast file system scanner for finding patterns.

**Tools**: `Read`, `Glob`, `Grep`
**Model**: `haiku`
**Best for**: Quick file discovery, pattern matching, TODO scans

### web-researcher (Sonnet)
Research agent for external documentation.

**Tools**: `Read`, `WebSearch`, `WebFetch`
**Model**: `sonnet`
**Best for**: Best practices research, API documentation

### code-analyzer (Opus)
Deep code analysis and architecture review.

**Tools**: `Read`, `Grep`, `Glob`, `Bash`, `Edit`, `Write`
**Model**: `opus`
**Best for**: Architecture review, refactoring recommendations

## Usage

### Basic Multi-Agent Scan

```
You: "Scan my codebase using the multi-agent workflow"

Claude spawns three file-scanner agents in parallel:
1. Find all TypeScript files with TODO comments
2. Find all files using deprecated APIs
3. Find all large files (>500 lines)
```

### Manual Agent Invocation

You can also invoke agents directly:

```
You: "Use the file-scanner to find all console.log statements"

Claude: Task(subagent_type="tutorial-workflow:file-scanner", model="haiku", prompt="Find all console.log statements")
```

## Installation

### Local Development

```bash
# Navigate to plugin directory
cd /path/to/tutorial-workflow

# Test with Claude Code
cc --plugin-dir .
```

### System-wide Installation

```bash
# Copy to Claude Code plugins directory
cp -r tutorial-workflow ~/.claude/plugins/
```

## Examples

### Example 1: Parallel Codebase Scan

```python
# All three agents start in parallel (single message)
Task(
  subagent_type="tutorial-workflow:file-scanner",
  model="haiku",
  prompt="Find all TypeScript files with TODO comments"
)
Task(
  subagent_type="tutorial-workflow:file-scanner",
  model="haiku",
  prompt="Find all files using deprecated APIs"
)
Task(
  subagent_type="tutorial-workflow:file-scanner",
  model="haiku",
  prompt="Find all large files (>500 lines)"
)
```

### Example 2: Sequential Analysis

```python
# First, collect data in parallel
# [Parallel scan agents...]

# Then, analyze with code-analyzer
Task(
  subagent_type="tutorial-workflow:code-analyzer",
  model="opus",
  prompt=f"""Analyze these findings:
  TODOs: {todo_results}
  Deprecated: {deprecated_results}
  Large files: {large_files}

  Provide prioritized recommendations."""
)
```

### Example 3: Background Execution

```python
# Run long tasks in background
Task(
  subagent_type="tutorial-workflow:code-analyzer",
  model="sonnet",
  prompt="Run full test suite and generate coverage report",
  run_in_background=True
)

# Continue with other work while tests run
```

## Best Practices

### 1. Always Specify Model

```python
# GOOD - Model specified
Task(subagent_type="explore", model="haiku", prompt="Find patterns")

# BAD - No model (defaults to expensive model)
Task(subagent_type="explore", prompt="Find patterns")
```

### 2. Match Model to Task

| Task | Model | Why |
|------|-------|-----|
| File search | haiku | Simple pattern matching |
| Web research | sonnet | Requires reasoning |
| Architecture | opus | Complex synthesis |

### 3. Single Message for Parallel

```python
# GOOD - All in one message = parallel
Task(agent1, ...)
Task(agent2, ...)
Task(agent3, ...)

# BAD - Sequential messages = sequential execution
# Message 1
Task(agent1, ...)
# Message 2 (waits for agent1)
Task(agent2, ...)
```

### 4. Use Background for Long Tasks

```python
# GOOD - Background for builds/tests
Task(..., run_in_background=True)

# BAD - Foreground blocks everything
Task(..., run_in_background=False)
```

## Concurrency Limits

- **Max 5 concurrent background tasks**
- **Unlimited parallel foreground tasks**
- **Batch dependent work** - Run independent batches in parallel, wait, then next batch

## License

MIT
