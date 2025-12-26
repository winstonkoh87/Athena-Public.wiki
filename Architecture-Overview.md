# Architecture Overview

Athena uses a modular, file-based architecture designed for AI-native workflows.

## Core Principles

| Principle | Description |
|:----------|:------------|
| **Modular** | Each capability lives in its own file (<500 lines) |
| **Protocol-Driven** | Logic flows reference Protocol IDs for traceability |
| **Script-First** | All features must be executable via scripts |
| **Persistent Memory** | Sessions logged and searchable via vector DB |

## Directory Structure

```
.framework/     → The Soul (Core Identity, Laws)
.context/       → The Brain (Memories, State, Profile)
.agent/         → The Hands (Scripts, Workflows, Protocols)
```

## The Memory Cycle

```
Session Start → Load Core Identity
     ↓
Conversation → Semantic Search (Prior Context)
     ↓
Insight → Auto-Document to Appropriate Location
     ↓
Session End → Quicksave + Index Update
     ↓
Periodic → Refactor (Sync to Vector DB)
```

## Key Components

### Workflows

Reusable task sequences triggered by `/commands`. Example: `/start`, `/refactor`, `/end`.

### Protocols

Numbered decision frameworks (e.g., Protocol 77: Adaptive Latency). Referenced inline during reasoning.

### Sessions

Timestamped logs of every conversation, enabling full auditability and pattern analysis.

## Learn More

- [Workflow Reference](Workflow-Reference)
- [Main README](https://github.com/winstonkoh87/Athena-Public)
