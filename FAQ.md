# ❓ Frequently Asked Questions

*Last Updated: 2026-02-12 · v8.5.0*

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

Athena is model-agnostic by design. It's optimized for **Gemini 3 Pro** and **Claude Opus 4.6** because of their large context windows, but the memory layer works with any LLM. That's the point — *own the state, rent the intelligence*.

### 📉 Does it hallucinate?

All LLMs hallucinate. Athena minimizes this via **Hybrid RAG** (Retrieval Augmented Generation) — forcing the model to read *your own notes* before answering. Agentic Search (v8.5.0) adds cosine validation to filter low-confidence results.

### 📁 Should I put my life data inside or outside the Athena folder?

**Start nested (inside), graduate to separated (outside) later.**

See [Architecture Overview](Architecture-Overview#which-structure-should-you-use) for details.

### 🏗️ What's new in v8.5.0?

- **Agentic RAG v2**: Multi-query decomposition + validation pipeline
- **Heartbeat**: Auto-indexes file changes (watchdog daemon)
- **Daily Briefing Agent**: RSS → AI synthesis → morning briefing
- **Self-Optimization**: Weekly meta-analysis of your session patterns
- **Shower Thought Capture**: Zero-friction CLI idea capture
- **9 MCP Tools**: Up from 8 (added `agentic_search`)
