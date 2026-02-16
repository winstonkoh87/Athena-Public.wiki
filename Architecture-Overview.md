# 🏗️ Architecture Overview

Athena is the **Operating System for AI Agents** — a Hybrid RAG system that keeps your data locally (Markdown) and syncs to the cloud (Supabase) for fast semantic retrieval.

*Last Updated: 2026-02-17 · v9.2.0*

---

## 🧠 The OS Analogy

> **Athena is not just a coding assistant. It is the infrastructure that gives AI agents state, time-awareness, and self-correction.**

| OS Layer | Linux | Athena |
|----------|-------|--------|
| **Kernel** | Hardware abstraction | Memory persistence + retrieval (VectorRAG, Supabase) |
| **File System** | ext4, NTFS | Canonical Memory, Session Logs, Tag Index |
| **Process Mgmt** | cron, systemd | Heartbeat, Daily Briefing, Self-Optimization (launchd) |
| **Shell / CLI** | bash, zsh | MCP Tool Server, `/start`, `/end`, `think` |
| **Permissions** | chmod, users/groups | 4-level Permissioning Layer, Secret Mode |
| **Package Manager** | apt, yum | Protocols, Skills, Workflows |

---

## 🏛️ The Hub Architecture

Athena is a central workspace for your projects, knowledge, and decisions.

```mermaid
graph TD
    subgraph "Your Desktop"
        WORK["📁 Work"]
        WEALTH["📁 Wealth"]
        HEALTH["📁 Health"]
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
    ATHENA <-.-> WORK
    ATHENA <-.-> WEALTH
    ATHENA <-.-> HEALTH

    style ATHENA fill:#16a34a,stroke:#333,stroke-width:2px
    style IDE fill:#2563eb,stroke:#333,stroke-width:2px
```

| Component | Role |
|-----------|------|
| **Athena** | The OS — memory, scheduling, governance |
| **External Folders** | The Body — raw files, documents |
| **Agentic IDE** | The Nervous System — compute & interface |

### Which Structure Should You Use?

| Approach | Description | Best For |
|----------|-------------|----------|
| **Nested (Recommended)** | Work/Wealth/Health folders **inside** your Athena folder | **New users**. Zero config. |
| **Separated (Advanced)** | Folders live **outside** Athena, connected via symlinks | **Power users**. Cleaner desktop. |

> **💡 Tip**: Start nested, graduate to separated.

---

## 🧩 System Manifest

Three primary layers:

1. **The Soul (`.framework/`)**: Immutable laws, identity core, operating principles.
2. **The Brain (`.context/`)**: Long-term memory, project state, user profile.
3. **The Hands (`.agent/`)**: Executable scripts, tools, protocols.

```mermaid
graph TD
    subgraph Local_Filesystem ["Local: Your Machine"]
        Framework[".framework<br/>(Core Identity)"]
        Context[".context<br/>(Memories)"]
        Agent[".agent<br/>(Scripts & Tools)"]
    end

    subgraph Cloud_Infrastructure ["Cloud: Supabase"]
        VectorDB[("pgvector<br/>Embeddings")]
    end

    subgraph Intelligence ["AI Models"]
        Gemini["Gemini Pro"]
        Claude["Claude Opus"]
    end

    Agent -->|Reads| Framework
    Agent -->|Reads/Writes| Context
    Agent -->|Syncs| VectorDB
    VectorDB -->|Retrieves| Agent
    Agent -->|Infers| Gemini
    Agent -->|Infers| Claude
```

---

## 🔌 MCP Server (v9.2.0)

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

1. **Semantic Search**: Finds conceptually similar documents via embeddings.
2. **Keyword Search (BM25)**: Finds exact matches.
3. **Reciprocal Rank Fusion (RRF)**: Combines semantic and keyword results.
4. **Agentic Validation** (v9.2.0): Cosine similarity validation filters low-confidence results.
5. **Semantic Cache**: LRU cache with disk persistence and cosine matching for repeat queries.

> **Result**: Athena finds the *meaning*, not just the word.

---

## 🛠️ Tech Stack

| Component | Choice | Rationale |
| :--- | :--- | :--- |
| **SDK** | `athena` Python package (v9.2.0) | Core search, reranking, memory. |
| **Orchestrator** | Google Antigravity | Integrated agentic IDE environment. |
| **Language** | Python 3.10+ | Standard for AI/ML engineering. |
| **Vector DB** | Supabase (pgvector) | Open-source, SQL-compatible, scale-to-zero. |
| **Embeddings** | `text-embedding-004` | Google's latest model (768-dim). |
| **Reranking** | FlashRank | Local, fast cross-encoder reranking. |
| **Memory Format** | Markdown (.md) | Future-proof, vendor-neutral, human-readable. |
| **File Watcher** | `watchdog` | Auto-index on file change (Heartbeat). |
| **Scheduling** | `launchd` | macOS daemon for Daily Briefing, Self-Optimize. |
