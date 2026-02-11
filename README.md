# Elephant Carpaccio

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin for slicing features into the thinnest possible vertical slices.

**Elephant Carpaccio** is a technique for decomposing large features into tiny, vertically-integrated increments — each demo-able, shippable, and valuable on its own. Instead of building layer-by-layer (database, then API, then UI), you build thin end-to-end slices that deliver working functionality from day one.

## Skills

| Skill | Slash Command | What it does |
|-------|--------------|--------------|
| **Slice** | `/elephant-carpaccio-slice` | Takes a feature/ticket/GitHub issue and produces 10-25 thin vertical slices |
| **Slice (Agentic)** | `/elephant-carpaccio-slice-agentic` | Same slicing, optimized for AI agent delegation with verification criteria |
| **Practice** | `/elephant-carpaccio-practice` | Interactive coaching exercise to learn the slicing technique |
| **Practice (Agentic)** | `/elephant-carpaccio-practice-agentic` | Practice decomposing features into agent-delegatable tasks |

### When to Use Which

|  | **Learning** | **Doing** |
|--|-------------|----------|
| **Human implementation** | `/elephant-carpaccio-practice` | `/elephant-carpaccio-slice` |
| **Agent delegation** | `/elephant-carpaccio-practice-agentic` | `/elephant-carpaccio-slice-agentic` |

## Installation

### From GitHub (plugin install)

```
/plugin install https://github.com/Erreon/elephant-carpaccio.git
```

### Manual install

Clone the repo and point Claude Code at it:

```bash
git clone https://github.com/Erreon/elephant-carpaccio.git
```

Then run Claude Code with the plugin:

```bash
claude --plugin-dir /path/to/elephant-carpaccio
```

Or copy the skills directly into your local skills directory:

```bash
cp -r elephant-carpaccio/skills/* ~/.claude/skills/
```

## Usage Examples

### Slice a feature

```
/elephant-carpaccio-slice

Build a multi-tenant billing system with usage-based pricing,
invoice generation, and Stripe integration.
```

### Slice a GitHub issue

```
/elephant-carpaccio-slice https://github.com/org/repo/issues/42
```

### Slice for agent delegation

```
/elephant-carpaccio-slice-agentic

Add real-time collaborative editing to the document editor.
```

### Practice the technique

```
/elephant-carpaccio-practice
```

The coach will generate a scenario, ask for your gut instinct on slice count, have you attempt your own slices, then guide you through improving them.

## Splitting Strategies

| Strategy | Approach | Example |
|----------|----------|---------|
| Workflow step | Each step is a slice | cart -> address -> payment -> confirm |
| Business rule | One rule at a time | No discount -> 10% over $100 -> 15% over $500 |
| Data variation | One case first | Text -> images -> video |
| User type/role | One role first | Viewer -> editor -> admin |
| CRUD | One operation each | Create -> Read -> Update -> Delete |
| Interface quality | Functional first | Working-but-ugly -> polish -> loading states |
| Error handling | Happy path first | Success -> validation -> errors -> edge cases |

## Why Agentic Slicing?

When delegating to AI agents, thin slicing becomes even more critical:

- **Compound errors**: Agent mistakes cascade across slices. Thin slices = smaller blast radius.
- **Verification**: Each slice has concrete "how to verify" criteria — checkable in under 2 minutes.
- **Context scoping**: Agents get exactly the files and patterns they need, not "go find it."
- **Parallelization**: Independent slices can be dispatched to multiple agents concurrently.
- **Fresh agent per slice**: Prevents context pollution and compounding errors.

## Customization

Skills are plain Markdown files in `skills/`. Edit them to match your team's conventions, add domain-specific splitting strategies, or adjust the coaching style.

## License

MIT
