# Workflow Reference

Workflows are reusable task sequences triggered by slash commands.

## Core Workflows

| Command | Purpose | Latency |
|:--------|:--------|:--------|
| `/start` | Boot session, load core identity | Ultra-low |
| `/end` | Close session, save insights | Low |
| `/refactor` | Deep workspace audit and sync | High |
| `/diagnose` | Read-only health check | Low |

## Research Workflows

| Command | Purpose |
|:--------|:--------|
| `/research` | Multi-source deep research |
| `/search` | Web search with citations |
| `/semantic` | Vector DB + local search |

## Thinking Workflows

| Command | Purpose | Depth |
|:--------|:--------|:------|
| `/think` | Force elevated reasoning | Medium |
| `/ultrathink` | Maximum reasoning depth | Maximum |

## Creating Your Own Workflow

Workflows are Markdown files in `.agent/workflows/` with YAML frontmatter:

```yaml
---
description: Brief description of what this workflow does
---

# /your-workflow — Execution Script

## Step 1: First Action
...

## Step 2: Second Action
...
```

## Examples

See the [examples/workflows](https://github.com/winstonkoh87/Athena-Public/tree/main/examples/workflows) directory for complete workflow files.
