# Hooks vs Skills: Decision Guide

**When to use hooks vs skills for automation and behavior modification**

---

## Quick Decision Tree

```
Need to automate or modify behavior?
        │
        ▼
   Is it about UNDERSTANDING context?
   │                              │
   YES                            NO
   │                              │
   ▼                              ▼
Skills                    Is it about EVENTS?
│                          │                    │
│                          YES                  NO
│                          │                    │
│                          ▼                    ▼
│                    Hooks              Use both (see below)
│
└─→ When in doubt, start with Skills
```

## Key Differences

| Dimension | Hooks | Skills |
|-----------|-------|--------|
| **Trigger** | Event-based (PreToolUse, Stop, etc.) | Semantic-based (task description match) |
| **Purpose** | Validation, automation, enforcement | Understanding, guidance, knowledge |
| **Control** | Can block operations (exit code 2) | Cannot block, only influences behavior |
| **Best for** | Security checks, formatting, notifications | Requirements clarification, best practices, patterns |
| **Activation** | Always fires when event matches | Activates when description matches task |
| **LLM usage** | Optional (prompt-based hooks) | Core to skill behavior |
| **Flexibility** | Rigid (same behavior each time) | Flexible (adapts to context) |

## When to Use Skills

### ✅ Use Skills For

| Scenario | Example Skill | Why Skill Works |
|----------|---------------|----------------|
| **Clarify requirements** | `requirements-clarifier` | Context-aware questioning |
| **Enforce coding standards** | `typescript-best-practices` | Applies patterns based on context |
| **Guide architecture** | `api-design-patterns` | Semantic understanding of task |
| **Teach framework patterns** | `vue-component-patterns` | Activates when working with Vue |
| **Provide domain knowledge** | `django-admin-patterns` | Loads expertise when relevant |
| **Guide debugging process** | `systematic-debugging` | Provides structured approach |

### Why Skills Work Better for These

1. **Semantic Understanding**: Skills understand *what* you're doing, not just *when* something happens
2. **Contextual**: Different questions based on actual task context
3. **Flexible**: Adapt approach based on user responses
4. **No Hardcoding**: Behavior evolves with conversation

## When to Use Hooks

### ✅ Use Hooks For

| Scenario | Example Hook | Why Hook Works |
|----------|-------------|---------------|
| **Block dangerous operations** | PreToolUse on .env files | Deterministic security |
| **Auto-format after edits** | PostToolWrite with prettier | Consistent automation |
| **Verify completion** | Stop hook checks tests pass | Enforce quality gates |
| **Send notifications** | Notification hook for alerts | Event-driven messaging |
| **Initialize session** | SessionStart loads context | One-time setup |
| **Log operations** | PostToolUse logs all writes | Audit trail |
| **Validate file paths** | PreToolUse path checking | Security enforcement |

### Why Hooks Work Better for These

1. **Deterministic**: Always execute when triggered
2. **Can Block**: Exit code 2 prevents operations
3. **Fast**: Command hooks run quickly (no LLM latency)
4. **Event-driven**: Perfect for lifecycle-based automation

## When to Combine Both

### Pattern: Hook Suggests Skill

**Use hook to detect need, skill to provide behavior**:

```json
// UserPromptSubmit hook detects vague request
{
  "UserPromptSubmit": [
    {
      "hooks": [
        {
          "type": "prompt",
          "prompt": "Check if user request is vague or needs clarification. If yes, suggest using /requirements-clarifier"
        }
      ]
    }
  ]
}
```

**Flow**:
1. User submits vague request
2. Hook detects vagueness
3. Hook suggests: "Consider using `/requirements-clarifier` for better planning"
4. User invokes skill (or it auto-activates)
5. Skill asks clarifying questions

### Pattern: Skill Instructs, Hook Enforces

**Skill provides guidance, hook enforces compliance**:

```markdown
# Skill: security-best-practices
Always validate inputs, never trust user data, use parameterized queries.
```

```json
// Hook enforces security
{
  "PreToolUse": [
    {
      "matcher": "Write",
      "hooks": [
        {
          "type": "command",
          "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/security-check.sh"
        }
      ]
    }
  ]
}
```

**Flow**:
1. Skill tells Claude what to do
2. Hook validates Claude actually did it
3. Combined effect: Knowledge + enforcement

## Scenario Analysis

### Scenario 1: Requirements Clarification

**Question**: "Should I use a hook or skill to clarify requirements during planning?"

**Answer**: **Use a skill**

**Why**:
- ✅ Requires understanding of task context
- ✅ Questions should adapt to user's domain
- ✅ No need to block operations
- ✅ LLM reasoning improves questions

**Implementation**: `requirements-clarifier` skill (already created)

### Scenario 2: Block Production File Edits

**Question**: "Should I use a hook or skill to prevent editing production files?"

**Answer**: **Use a hook**

**Why**:
- ✅ Needs to block operations (exit code 2)
- ✅ Deterministic behavior needed
- ✅ No contextual understanding required
- ✅ Speed matters (security check)

**Implementation**:
```json
{
  "PreToolUse": [
    {
      "matcher": "Edit|Write",
      "hooks": [
        {
          "type": "command",
          "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/block-production.sh"
        }
      ]
    }
  ]
}
```

### Scenario 3: Auto-Format Code

**Question**: "Should I use a hook or skill to auto-format after edits?"

**Answer**: **Use a hook**

**Why**:
- ✅ Event-driven (after edit)
- ✅ Deterministic (always format)
- ✅ Fast (no LLM needed)
- ✅ No contextual decisions

**Implementation**:
```json
{
  "PostToolUse": [
    {
      "matcher": "Write|Edit",
      "hooks": [
        {
          "type": "command",
          "command": "prettier --write \"$FILE\""
        }
      ]
    }
  ]
}
```

### Scenario 4: Enforce Testing Before Completion

**Question**: "Should I use a hook or skill to ensure tests pass before stopping?"

**Answer**: **Use a hook**

**Why**:
- ✅ Event-driven (when agent stops)
- ✅ Can block completion (exit code 2)
- ✅ Deterministic check required
- ✅ Enforcement, not guidance

**Implementation**:
```json
{
  "Stop": [
    {
      "hooks": [
        {
          "type": "prompt",
          "prompt": "Verify tests passing, build succeeded. Return 'approve' or 'block' with reason."
        }
      ]
    }
  ]
}
```

### Scenario 5: Guide API Design

**Question**: "Should I use a hook or skill to guide API design decisions?"

**Answer**: **Use a skill**

**Why**:
- ✅ Requires understanding of API domain
- ✅ Should adapt to specific API being designed
- ✅ Guidance, not enforcement
- ✅ Contextual recommendations

**Implementation**:
```markdown
---
name: api-design-guide
description: Provides REST API design patterns, endpoint structure, and best practices
---

When designing APIs:
- Use noun-based endpoints (/users, not /getUsers)
- HTTP verbs indicate actions (GET, POST, PUT, DELETE)
- Return consistent error formats
- Version via URL (/v1/users)
...
```

## Decision Matrix

| Need | Hook | Skill | Both |
|------|------|-------|------|
| Block dangerous ops | ✅ | ❌ | - |
| Auto-format code | ✅ | ❌ | - |
| Send notifications | ✅ | ❌ | - |
| Enforce quality gates | ✅ | ❌ | - |
| Clarify requirements | ❌ | ✅ | - |
| Teach best practices | ❌ | ✅ | - |
| Guide architecture | ❌ | ✅ | - |
| Provide domain knowledge | ❌ | ✅ | - |
| Detect vague requests | ✅ | ❌ | Hook suggests skill |
| Guide + enforce | - | - | Skill instructs, Hook validates |

## Quick Reference

### Choose Skills When You Need

- ✅ Understanding and reasoning
- ✅ Context-dependent behavior
- ✅ Flexible responses
- ✅ Knowledge and guidance
- ✅ Domain expertise

### Choose Hooks When You Need

- ✅ Deterministic execution
- ✅ Event-driven automation
- ✅ Ability to block operations
- ✅ Fast execution
- ✅ Security enforcement

## Summary

`★ Insight ─────────────────────────────────────`
**1. Skills = Understanding, Hooks = Automation**: Skills provide contextual knowledge and guidance. Hooks provide deterministic automation and enforcement. Use skills when you need Claude to think, hooks when you need Claude to act consistently.

**2. Planning/Clarification = Skills**: For your use case (clarifying user requests during planning), skills are the right choice. The semantic understanding and flexible questioning that skills provide are exactly what planning needs.

**3. Hybrid When Needed**: Hook can detect need (vague request → suggest `/plan`), skill provides behavior (clarification questions), hook enforces result (Stop hook verifies plan complete before implementation).
`─────────────────────────────────────────────────`

### For Your Use Case: Planning Stage Clarification

**Use Skills**:
1. `requirements-clarifier` — Ask the right questions
2. `implementation-planner` — Create structured plan

**Optional Hook**:
- UserPromptSubmit hook that detects vague requests and suggests using planning skills

This gives you: Smart detection (hook) + Smart clarification (skill)
