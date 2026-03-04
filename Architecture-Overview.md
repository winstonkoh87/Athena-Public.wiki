# 🏗️ Architecture Overview

Athena is the **Operating System for AI Agents** — a Hybrid RAG system that keeps your data locally (Markdown) and optionally syncs to the cloud (Supabase) for fast semantic retrieval.

*Last Updated: 2026-03-04 · v9.4.1*

---

## 🧠 The OS Analogy

> **Athena is not a coding assistant. It is the infrastructure that gives AI agents state, time-awareness, and self-correction.**

| OS Layer | Linux | Athena |
|----------|-------|--------|
| **Kernel** | Hardware abstraction | Memory persistence + retrieval (Hybrid RAG, Supabase) |
| **File System** | ext4, NTFS | Markdown files, session logs, tag index |
| **Scheduler** | cron, systemd | Heartbeat daemon, auto-indexing |
| **Shell** | bash, zsh | MCP Tool Server, `/start`, `/end`, `/think` |
| **Permissions** | chmod, users/groups | 4-level capability tokens + Secret Mode |
| **Package Manager** | apt, yum | Protocols, skills, workflows |

---

## 🏛️ The Hub Architecture

Athena is a central brain that connects to external project folders.

```mermaid
graph TD
    subgraph "Your Desktop"
        CLIENT_A["📁 Client-A"]
        CLIENT_B["📁 Client-B"]
        SIDE["📁 Side Project"]
    end

    subgraph "The OS"
        ATHENA["🧠 Project Athena"]
    end

    subgraph "The Interface"
        IDE["⚡ Agentic IDE"]
        USER["👤 You"]
    end

    USER --> IDE
    IDE <--> ATHENA
    ATHENA <-.-> CLIENT_A
    ATHENA <-.-> CLIENT_B
    ATHENA <-.-> SIDE

    style ATHENA fill:#16a34a,stroke:#333,stroke-width:2px
    style IDE fill:#2563eb,stroke:#333,stroke-width:2px
```

| Component | Role |
|-----------|------|
| **Athena** | The OS — memory, scheduling, governance |
| **External Folders** | The Body — client projects, side projects |
| **Agentic IDE** | The Nervous System — compute & interface |

### Workspace Modes

| Mode | Setup | Best For |
|:-----|:------|:---------|
| **Standalone (Recommended)** | Open `Athena/` as your workspace | Personal brain, all-in-one users |
| **Multi-Root (Sidecar)** | Open your project → add `Athena/` folder | Devs with existing repos |
| **Nested** | Drop your project inside `Athena/` | Quick prototypes |

> **Tip**: Start with **Standalone**. Graduate to Multi-Root when you need your project visible in the same window.

---

## 🧩 System Layers

Three primary layers:

1. **The Soul (`.framework/`)**: Immutable laws, identity core, operating principles.
2. **The Brain (`.context/`)**: Long-term memory — session logs, case studies, user profile, active context.
3. **The Hands (`.agent/`)**: Executable scripts, tools, protocols, workflows.

### The Biological Stack (v9.4.0+)

Athena also models itself after the human body — built bottom-up by the creator, used top-down by the user:

| Biology | Athena | What It Does |
|---------|--------|-------------|
| Atom | Rule / Axiom | Smallest indivisible truth (`Law #1: No Irreversible Ruin`) |
| Molecule | Protocol (`.md`) | Rules composed into a reusable procedure |
| Cell | Skill | Self-contained executable unit |
| Organ | Cognitive Cluster | Multi-skill unit for one cognitive domain (15 clusters) |
| Organ System | Cognitive System | Multi-cluster orchestration for a human need archetype (8 systems) |
| Organism | Athena | The complete synthetic intelligence |

The **8 Cognitive Systems** (Survival, Life Decision, Trading, Social, Execution, Growth, Learning, Maintenance) are dispatched by an **Intent Classifier** (P508) that routes by *human need archetype*, not keywords. See [P507: Cognitive Systems](https://github.com/winstonkoh87/Athena-Public/blob/main/examples/protocols/architecture/507-cognitive-systems.md) for details.

```mermaid
graph TD
    subgraph Local_Filesystem ["Local: Your Machine"]
        Framework[".framework<br/>(Core Identity)"]
        Context[".context<br/>(Memories)"]
        Agent[".agent<br/>(Scripts & Tools)"]
    end

    subgraph Cloud_Infrastructure ["Cloud: Supabase (Optional)"]
        VectorDB[("pgvector<br/>Embeddings")]
    end

    subgraph Intelligence ["AI Models (Any)"]
        Gemini["Gemini 3 Pro"]
        Claude["Claude Opus 4.6"]
    end

    Agent -->|Reads| Framework
    Agent -->|Reads/Writes| Context
    Agent -->|Syncs| VectorDB
    VectorDB -->|Retrieves| Agent
    Agent -->|Infers| Gemini
    Agent -->|Infers| Claude
```

---

## 🔌 MCP Server (v9.4.1)

9 tools + 2 resources via [Model Context Protocol](https://modelcontextprotocol.io/). Dual transport (stdio + SSE).

| Tool | Permission | Description |
|------|-----------|-------------|
| `smart_search` | read | Hybrid RAG with RRF fusion |
| `agentic_search` | read | Multi-query decomposition + validation |
| `quicksave` | write | Save checkpoint to session log |
| `health_check` | read | System health audit |
| `recall_session` | read | Read session log content |
| `governance_status` | read | Triple-Lock compliance state |
| `list_memory_paths` | read | Memory directory inventory |
| `set_secret_mode` | admin | Toggle demo mode |
| `permission_status` | read | Show access state & tool manifest |

---

## ⚡ The Retrieval Pipeline (Hybrid RAG)

Five sources fused via Reciprocal Rank Fusion (RRF):

1. **Canonical Search**: Exact filename and path matching.
2. **Semantic Search**: Finds conceptually similar documents via embeddings.
3. **Keyword Search (BM25)**: Finds exact text matches.
4. **GraphRAG**: Knowledge graph traversal (entities + relationships).
5. **Tag Index**: Metadata-based lookup across 8,000+ tags.

Results are reranked using **FlashRank** (lightweight cross-encoder) and scored by **CognitiveRouter** (adaptive latency by query complexity).

> **Result**: Athena finds the *meaning*, not just the word.

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|:------|:----------|:--------|
| **SDK** | `athena` Python package (v9.4.1) | Core search, reranking, memory |
| **Reasoning** | Gemini 3.1 Pro (High) / Claude Opus 4.6 (Thinking) | Multi-model reasoning |
| **Reranking** | FlashRank | Lightweight cross-encoder RRF |
| **IDE / Agent** | Antigravity, Cursor, Claude Code, Gemini CLI, VS Code | Agentic development environment |
| **Embeddings** | `text-embedding-004` (768-dim) | Google embedding model |
| **GraphRAG** | NetworkX + Leiden + ChromaDB | Knowledge graph |
| **Memory** | Supabase + pgvector / local ChromaDB | Vector database |
| **Routing** | Risk-Proportional Triple-Lock (SNIPER / STANDARD / ULTRA) | Adaptive latency by query complexity |
| **File Watcher** | Watchdog (event-driven) | Auto-index on file change |
