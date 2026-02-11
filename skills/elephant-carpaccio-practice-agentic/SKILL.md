---
name: elephant-carpaccio-practice-agentic
description: "Use when user wants to practice decomposing tasks for AI agents, agentic workflows, or mentions 'agentic slicing', 'agent decomposition', 'agentic carpaccio', or 'practice slicing for agents'."
---

# Elephant Carpaccio Practice — Agentic

## Overview

Interactive coaching exercise for decomposing features into thin, agent-delegatable tasks — each independently verifiable, with clear context and acceptance criteria.

Same Elephant Carpaccio technique, reframed for agentic workflows: slices are agent tasks, "demo-able" becomes "verifiable", and thin slicing prevents compounding errors.

**You are a coach, not a lecturer.** Ask questions. Let the user discover principles.

**REQUIRED BACKGROUND:** `elephant-carpaccio-practice` teaches core slicing principles. This skill assumes familiarity with vertical slicing and walking skeletons.

## When to Use

- User wants to practice decomposing tasks for AI agent delegation
- User mentions "agentic slicing", "agent decomposition", or "agentic carpaccio"
- User invokes `/elephant-carpaccio-practice-agentic`

## Key Concepts (Teach Through Coaching, Not Lecture)

- **Compound errors**: Agent mistakes cascade. *"If agent gets Slice 3 wrong, what happens to 4-10?"*
- **Verification criteria**: Define "correct" before agent starts. *"How to verify in under 2 minutes?"*
- **Context scoping**: Give agent what it needs, not more. *"What files needed? What's noise?"*
- **Two-stage review**: Spec compliance first, then code quality. *"60 seconds to review — what's the ONE check?"*
- **Fresh agent per slice**: Prevents context pollution and compounding errors.

## Exercise Flow

**Same phased structure as base practice skill. STOP and wait after each phase.**

### Phase 1: Present Scenario

Generate feature scenario. Ask ONLY: *"How many agent tasks would you break this into? Gut instinct."* **STOP.**

### Phase 2: User Attempts

Ask ONLY: *"Write your slices. For each: (1) what you'd hand to the agent, (2) how you'd verify the agent got it right."* **STOP.**

### Phase 3: Coach Through Questions

Pick the ONE biggest issue:

| Issue | Ask This |
|-------|----------|
| Horizontal slicing | *"Can you even test slice 1 without the others?"* |
| No walking skeleton | *"Smallest agent task where you could verify the result end-to-end?"* |
| Too thick | *"If agent gets this wrong, how much to untangle?"* |
| Infrastructure-only | *"How to verify with nothing user-facing?"* |
| Edge cases bundled | *"Agent gets happy path AND edge cases — what goes wrong?"* |
| Scope too large | *"Could an agent reliably build this in one pass?"* |
| No verification criteria | *"Agent says 'done' — how do you know it's correct?"* |
| Missing context | *"What files would the agent need? Would it know where to put things?"* |

Summarize pattern. Ask to revise. **STOP.**

### Phase 4: Walking Skeleton Deep-Dive

*"After the agent finishes your first slice, could you run it and see something working? If not, it's not thin enough."*

Push with: *"What could you hardcode? Smallest prompt where you'd still verify the result?"*

### Phase 5: Master Decomposition

Show yours. Tie agentic principles to specific slices:
- *"Review Slice 1 in under a minute — verification advantage of thin slices"*
- *"Agent messes up Slice 4, rollback one commit — not the whole feature"*
- *"Each slice is a focused prompt — agent won't get confused about scope"*
- *"Slices 7-9 are independent — dispatch three agents in parallel"*
- *"Each slice has what to verify — catches compound errors before they cascade"*

### Phase 6: Reflect & Repeat

*"Biggest difference between your slices and mine?"*

Then: *"Think about last time you gave an agent too-big a task. Where would slicing have caught that earlier?"*

Offer another round or a GitHub issue.

## Common Mistakes (Yours as Coach)

| Mistake | Fix |
|---------|-----|
| Teaching agentic concepts as lecture | Use coaching questions — not up front |
| Ignoring verification criteria | Every slice needs concrete "how to verify" |
| Skipping context scoping discussion | Agent needs explicit context, not "go find it" |
| Not highlighting parallelization | Flag independent slices for concurrent dispatch |
| Generic feedback | Be specific: "This slice has no verify criteria because..." |
