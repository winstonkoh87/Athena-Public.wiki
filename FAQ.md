# ❓ Frequently Asked Questions

*Last Updated: 2026-02-17 · v9.2.0*

---

### 💰 Is this free?

**Yes.** Athena is open-source (MIT License).
You provide your own API keys for the LLMs and Vector Database.

- **Gemini**: Free tier available (AI Studio).
- **Supabase**: Free tier is sufficient for personal use.

### 🚀 How do I install it?

```bash
git clone https://github.com/winstonkoh87/Athena-Public.git MyAgent
cd MyAgent
pip install -e .
athena check    # Verify installation
# Open in Antigravity, Cursor, or VS Code → type /start
```

Or use [GitHub Codespaces](https://codespaces.new/winstonkoh87/Athena-Public) for zero-setup.

### 🤖 How is this different from ChatGPT / Claude?

**You're confusing RAM with a Hard Drive.**

- **ChatGPT/Claude**: Context window tricks — fast but fragile. They get wiped, compressed, or hallucinated away.
- **Athena**: A persistent OS. Your data lives in local Markdown files. It remembers because it *wrote a file to disk* in Session 42. Switch models tomorrow — your memory stays.

| | SaaS Memory | Athena OS |
|---|---|---|
| **Ownership** | Rented (Vendor Lock-in) | **Owned (Local Files)** |
| **Lifespan** | Until session/project deleted | **Forever (Git Versioned)** |
| **Structure** | Opaque Blob | **Structured Knowledge Graph** |
| **Agency** | ZERO (Waits for you) | **Bounded Autonomy (Heartbeat, Cron)** |

### 🔒 Is my data private?

**Yes.**

- Your "Brain" lives in local Markdown files on your disk.
- Embeddings are sent to Supabase (if configured), but you control the keys.
- There is no middleman. No telemetry. No server.

### 🧠 Can I use other models (OpenAI, Llama)?

Athena is model-agnostic by design. It's optimized for **Gemini Pro** and **Claude Opus** because of their large context windows, but the memory layer works with any LLM. That's the point — *own the state, rent the intelligence*.

### 📉 Does it hallucinate?

All LLMs hallucinate. Athena minimizes this via **Hybrid RAG** (Retrieval Augmented Generation) — forcing the model to read *your own notes* before answering. Agentic Search adds cosine validation to filter low-confidence results, and the Semantic Cache avoids redundant retrievals.

### 📁 Should I put my life data inside or outside the Athena folder?

**Start nested (inside), graduate to separated (outside) later.**

See [Architecture Overview](Architecture-Overview#which-structure-should-you-use) for details.

### 🏗️ What's new in v9.2.0?

- **Sovereignty Convergence**: Root↔Public codebase unification
- **CVE-2025-69872 Patch**: DSPy DiskCache security mitigation
- **Semantic Cache**: Production-grade LRU with disk persistence + cosine matching
- **Agentic RAG v2**: Multi-query decomposition + validation pipeline
- **Governance Engine v2**: Portable with injectable `state_dir` + backward compatibility
- **8 New Modules**: `security`, `diagnostic_relay`, `shutdown`, `cli/`, `heartbeat`, `agentic_search`, `__main__`, `schema.sql`
- **9 MCP Tools**: Added `agentic_search` tool
- **Debug Log Redaction**: Permission audit logs no longer expose sensitive metadata
- **FlashRank Reranking**: Local cross-encoder for result quality
