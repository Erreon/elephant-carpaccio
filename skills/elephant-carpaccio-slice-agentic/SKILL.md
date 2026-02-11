---
name: elephant-carpaccio-slice-agentic
description: "Use when user wants to decompose a feature into agent-delegatable tasks, mentions 'agentic slicing', 'agent tasks', 'slice for agents', or plans to use subagents to implement slices."
---

# Elephant Carpaccio Slice — Agentic

## Overview

Takes a feature, ticket, or GitHub issue and produces thin slices optimized for AI agent delegation — each with verification criteria, context needs, and risk flags.

**REQUIRED BACKGROUND:** `elephant-carpaccio-slice` for core slicing principles and strategies.

## When to Use

- User plans to delegate slices to AI agents or subagents
- User mentions "agentic slicing", "agent tasks", or "slice for agents"
- User invokes `/elephant-carpaccio-slice-agentic`

## Execution Process

Same steps as `elephant-carpaccio-slice` (gather context, map elephant, walking skeleton, slice outward) with enhanced output and validation.

### Output Format

```markdown
# Slice Plan: [Feature Name]

## Scope Summary
[2-3 sentences]

## Slices

### Slice 1: [Walking Skeleton — title]
**Verify**: [What to check — run this command, see this behavior, confirm this output]
**Layers**: [UI, API, DB, etc.]
**Context needed**: [Files agent must read, patterns to follow, decisions already made]
**Details**: [What's included / what's deferred]
**Risk**: [Where agent is most likely to go wrong]

### Slice 2: [Title]
**Verify**: [Spec compliance check — what "correct" looks like]
**Layers**: [Which layers touched]
**Context needed**: [What agent needs from previous slices + codebase]
**Details**: [What this adds]
**Risk**: [Agent risk area]

## Summary
Total: N slices | Core complete by: Slice X | Polish: Slices Y-N
Parallelizable: [Which slices could run concurrently]

## Agent Execution Notes
- **Context isolation**: Fresh agent per slice to prevent compounding errors
- **Review per slice**: Spec compliance first (matches Verify?), then code quality
- **Dependencies**: [Which slices need output from previous slices]
- **Parallelization**: [Independent slices for concurrent dispatch]
```

### Self-Validate (Additional Checks)

Beyond standard validation (`elephant-carpaccio-slice`):
- **Every slice has Verify criteria?** Confirmable in under 2 minutes.
- **Context is explicit?** Agent gets everything upfront — no "go find it."
- **Risk flags are honest?** Where would YOU lose confidence in agent output?
- **Parallelizable slices identified?** Independent slices flagged for concurrent dispatch.

### Next Steps

- **Dispatch to agents**: Hand slices to subagents (see `superpowers:subagent-driven-development`)
- Create GitHub issues, start implementing, refine, or estimate

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| No verification criteria | Every slice needs concrete "how to verify" — not just "it works" |
| Reusing same agent across slices | Fresh agent per slice prevents compounding errors |
| Skipping spec compliance review | Check Verify criteria BEFORE reviewing code quality |
| Vague context ("read the codebase") | List specific files, patterns, and prior decisions |
| Not flagging parallel opportunities | Independent slices should be dispatched concurrently |
| Slice too complex for one agent pass | If you'd lose confidence in agent output, split further |
