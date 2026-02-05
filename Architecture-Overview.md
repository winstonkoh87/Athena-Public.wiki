# 🏗️ Architecture Overview

Athena is designed as a **Hybrid RAG** system. It keeps your data locally (Markdown) but syncs it to the cloud (Supabase) for fast semantic retrieval.

*Last Updated: 2026-02-05*

---

## 🧠 The Exocortex Model

> **Athena is not just a coding assistant. It is a Centralised HQ for your entire life.**

```mermaid
graph TD
    subgraph "Your Desktop"
        WORK[📁 Work]
        WEALTH[📁 Wealth]
        HEALTH[📁 Health]
    end

    subgraph "The Brain"
        ATHENA[🧠 Project Athena]
    end

    subgraph "The Interface"
        IDE[⚡ Agentic IDE]
        USER[👤 You]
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
| **Athena** | The Brain — logic, memory, protocols |
| **External Folders** | The Body — raw files, documents |
| **Agentic IDE** | The Nervous System — compute & interface |

### Which Structure Should You Use?

| Approach | Description | Best For |
|----------|-------------|----------|
| **Nested (Recommended)** | Work/Wealth/Health folders **inside** your Athena folder (e.g., `.context/Life/`) | **New users**. Zero config. AI sees everything automatically. |
| **Separated (Advanced)** | Folders live **outside** Athena on your Desktop, connected via symlinks | **Power users**. Cleaner desktop, but requires symlink setup. |

> **💡 Tip**: Start nested, graduate to separated. The diagram above shows the *aspirational end-state*. On Day 1, just run `athena init MyAgent` — everything lives inside one folder and the AI works out of the box.

---

## 🧩 System Manifest

The system is composed of three primary layers:

1. **The Soul (`.framework/`)**: Immutable laws, identity core, and operating principles.
2. **The Brain (`.context/`)**: Long-term memory, project state, and user profile.
3. **The Hands (`.agent/`)**: Executable scripts, tools, and protocols.

```mermaid
graph TD
    subgraph Local_Filesystem [Local: /Users/username/Project Athena]
        Framework[.framework<br/>(Core Identity)]
        Context[.context<br/>(Memories)]
        Agent[.agent<br/>(Scripts & Tools)]
        Public[Athena-Public<br/>(Sanitized Mirror)]
    end

    subgraph Cloud_Infrastructure [Cloud: Supabase]
        VectorDB[(pgvector<br/>Embeddings)]
        Edge[Edge Functions<br/>(Sync Logic)]
    end

    subgraph Intelligence [AI Models]
        Gemini[Gemini 3 Pro]
        Claude[Claude Opus]
    end

    Agent -->|Reads| Framework
    Agent -->|Reads/Writes| Context
    Agent -->|Syncs| VectorDB
    VectorDB -->|Retrieves| Agent
    Agent -->|Infers| Gemini
    Agent -->|Infers| Claude
    Agent -->|Publishes| Public

    style Local_Filesystem fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Cloud_Infrastructure fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px
    style Intelligence fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px
```

---

## 🛠️ Tech Stack

| Component | Choice | Rationale |
| :--- | :--- | :--- |
| **CLI** | `athena-cli` (pip) | One-command setup. |
| **Orchestrator** | Google Antigravity | Integrated agentic IDE environment. |
| **Language** | Python 3.10+ | Standard for AI/ML engineering. |
| **Vector DB** | Supabase (pgvector) | Open-source, SQL-compatible, scale-to-zero. |
| **Embeddings** | `text-embedding-004` | Google's latest model (768-dim), optimized for Gemini. |
| **Memory Format** | Markdown (.md) | Future-proof, vendor-neutral, human-readable. |

---

## ⚡ The Retrieval Pipeline (Hybrid RAG)

Athena doesn't just "search." It fuses multiple signals to find the right context.

1. **Semantic Search**: Finds conceptually similar documents (e.g., "investment strategy" matches "financial planning").
2. **Keyword Search (BM25)**: Finds exact matches (e.g., "Protocol 168").
3. **Reciprocal Rank Fusion (RRF)**: Combines semantic and keyword results.
4. **Cross-Encoder Reranking**: A smaller model reads the top 10 results and re-orders them by true relevance.

> **Result**: Athena finds the *meaning*, not just the word.
