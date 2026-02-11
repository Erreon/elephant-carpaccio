---
name: elephant-carpaccio-slice
description: "Use when user wants to slice a story, break down a ticket, decompose a feature into thin vertical slices, mentions 'slice this', 'break this down', 'thin slices', 'decompose this story', or provides a GitHub issue to be sliced."
---

# Elephant Carpaccio Slice

## Overview

Takes a feature, ticket, or GitHub issue and produces the thinnest possible vertically-integrated slices — each implementable, demo-able, and shippable on its own.

**RELATED SKILL:** `elephant-carpaccio-slice-agentic` for agent-optimized slice plans with verification criteria and context needs.

## When to Use

- User has a feature or ticket to break down
- User provides a GitHub issue URL to decompose
- User asks to "break down", "decompose", or "slice" a story
- For agent delegation, use `elephant-carpaccio-slice-agentic` instead

## Splitting Strategies

| Strategy | Approach | Example |
|----------|----------|---------|
| Workflow step | Each step is a slice | cart → address → payment → confirm |
| Business rule | One rule at a time | No discount → 10% over $100 → 15% over $500 |
| Data variation | One case first | Text → images → video |
| User type/role | One role first | Viewer → editor → admin |
| CRUD | One operation each | Create → Read → Update → Delete |
| Interface quality | Functional first | Working-but-ugly → polish → loading states |
| Error handling | Happy path first | Success → validation → errors → edge cases |

## Execution Process

### 1. Gather Context
- **GitHub issue**: `gh issue view <url> --comments`
- **Free text**: Ask ONE round of clarifying questions if critical context missing
- **Codebase**: Scan for relevant patterns

### 2. Map the Elephant
Present **Scope Summary** for user confirmation: core goal, key behaviors, data needs, user types, edge cases, integration points.

### 3. Walking Skeleton (Always Slice 1)
Thinnest end-to-end path. Hardcode what you can, simplest UI, single happiest path. **Test: could you build and demo this in an hour?**

### 4. Slice Outward
Apply strategies above. Target **10-25 slices**. Fold cross-cutting concerns (auth, config, setup) into the first feature slice that needs them — never standalone.

### 5. Output Format
```markdown
# Slice Plan: [Feature Name]

## Scope Summary
[2-3 sentences]

## Slices

### Slice 1: [Walking Skeleton — title]
**Demo**: [What a stakeholder sees]
**Layers**: [UI, API, DB, etc.]
**Details**: [What's included / what's deferred]

### Slice 2: [Title]
**Demo**: [What's new after this ships]
**Layers**: [Which layers touched]
**Details**: [What this adds]

## Summary
Total: N slices | Core complete by: Slice X | Polish: Slices Y-N

## Notes
[Ordering dependencies, parallelization, key decisions]
```

### 6. Self-Validate
Every slice: vertically integrated, demo-able, valuable. Walking skeleton truly minimal. Edge cases deferred. Under 10 slices? Try harder.

### 7. Next Steps
Create GitHub issues, start implementing, refine, or estimate.

## Codebase-Aware Enhancements
When codebase available: files likely touched, patterns to follow, test approach, migration needs.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| "Set up the data model" first | Walking skeleton — all layers, minimum depth |
| Auth/setup as standalone slice | Fold into first feature slice that needs it |
| Not demo-able | Every slice: "what changed for the user?" |
| Bundling behaviors | One behavior per slice |
| Over-engineering early | Hardcode first, generalize later |
| Skipping scope confirmation | Always present Scope Summary first |
