# ❓ Frequently Asked Questions

*Last Updated: 2026-03-10 · v9.4.8*

---

### 💰 Is this free?

**Yes.** Athena is open-source (MIT License). The only cost is your AI subscription — the LLM that reads your Athena workspace.

| Tier | Example Plans | Cost (USD) |
|:-----|:-------------|:-----------|
| **Free** | Google Antigravity (free tier) | **$0** |
| **Entry** | Claude Pro · Google AI Pro | ~$20/mo |
| **Power** | Claude Max 20× · Google AI Ultra | $200–250/mo |

**Start free with Antigravity.** Upgrade to $20/month when you hit daily limits.

### 🚀 How do I install it?

```bash
git clone https://github.com/winstonkoh87/Athena-Public.git MyAgent
cd MyAgent
# Open in Antigravity, Cursor, or VS Code → type /start
```

Or use [GitHub Codespaces](https://codespaces.new/winstonkoh87/Athena-Public) for zero-setup.

See the [Getting Started](Getting-Started) page for full details.

### 🤖 How is this different from ChatGPT / Claude Memory?

**You're confusing RAM with a Hard Drive.**

| | SaaS Memory (ChatGPT/Claude) | **Athena** |
|:--|:---|:---|
| **Ownership** | Rented (Vendor Lock-in) | **Owned (Local Files)** |
| **Lifespan** | Until session/project deleted | **Forever (Git Versioned)** |
| **Structure** | Opaque Blob | **Structured Knowledge Graph** |
| **Search** | Basic keyword | **Hybrid RAG (5 sources + RRF fusion)** |
| **Portability** | Locked to one platform | **Model-agnostic, IDE-agnostic** |
| **Agency** | Zero (waits for you) | **Bounded Autonomy (Heartbeat, Cron)** |

### 🔒 Is my data private?

**Yes.**

- Your "Brain" lives in local Markdown files on your disk.
- Embeddings are sent to Supabase (if configured), but you control the keys.
- There is no middleman. No telemetry. No server.

### 🧠 Can I use other models (OpenAI, Llama)?

Athena is model-agnostic by design. It's optimized for **Gemini 3 Pro** and **Claude Opus 4.6** because of their large context windows, but the memory layer works with any LLM. That's the point — *own the state, rent the intelligence*.

### 📉 Does it hallucinate?

All LLMs hallucinate. Athena minimizes this via **Hybrid RAG** — forcing the model to read *your own notes* before answering. Agentic Search adds cosine validation to filter low-confidence results. Five retrieval sources (Canonical, Semantic, BM25, GraphRAG, Tags) are fused via RRF for robust recall.

### ❓ Won't this eat my subscription tokens?

**No.** The 10K boot cost is per **context window** (5% of one session), not per subscription. Your subscription limits are based on **message count**, not token count — whether you send a 10K or 200K message, it counts as one message.

| User Type | Plan | Sessions/Day | Verdict |
|:----------|:-----|:-------------|:--------|
| **Casual** | Pro ($20/mo) | 1–2 | ✅ 95% of context stays free |
| **Daily Driver** | Max 5× ($100/mo) | 3–5 | ✅ Each session is independent |
| **Power User** | Max 20× ($200/mo) | 10+ parallel | ✅ Multiple agents, multiple projects |

### 📁 Should I put my project inside or outside the Athena folder?

**Start with Standalone** (Athena as its own workspace). If you need both visible, use **Multi-Root (Sidecar)**.

See [Architecture Overview — Workspace Modes](Architecture-Overview#workspace-modes) for details.

### 🔄 What IDE should I use?

Athena works with any agent that can read Markdown files. For first-class integrations with `athena init`:

- **Claude Code** — `athena init --ide claude`
- **Antigravity** — `athena init --ide antigravity`
- **Cursor** — `athena init --ide cursor`
- **Gemini CLI** — `athena init --ide gemini`
- **VS Code + Copilot** — `athena init --ide vscode`
- **Kilo Code** — `athena init --ide kilocode`
- **Roo Code** — `athena init --ide roocode`

See the [full compatibility guide](https://github.com/winstonkoh87/Athena-Public/blob/main/docs/COMPATIBLE_IDES.md).

### 🎨 How do I customize the AI's personality?

Edit `.framework/v8.2-stable/modules/Core_Identity.md`. This file contains the **Laws** (non-negotiable rules), **Committee Seats** (reasoning perspectives), and **reasoning standards** that shape how Athena thinks and responds. Look for `[CUSTOMIZE]` markers to add your own rules.

For output formatting preferences, edit `.framework/v8.2-stable/modules/Output_Standards.md`.

See the [framework README](https://github.com/winstonkoh87/Athena-Public/blob/main/README.md) for a guide.

### 📈 Does Athena get better over time?

**Yes — and not because the AI model improves.** Your empirical data compounds: revealed preferences, decision outcomes, blind spot patterns, calibrated frameworks. By Session 50, Athena's recommendations are tuned to how *you* actually think, not generic best practices.

The mechanism is structural: every `/end` commit extracts decisions, patterns, and learnings into your memory bank. The next `/start` loads that accumulated intelligence. Simple loop, exponential results.

See [The Compounding Effect](The-Compounding-Effect) for the full data science behind this.

### 💾 How is this different from saving my chat history?

**Saved chat history is raw data. Athena's session pipeline produces structured knowledge.**

| | Chat Export | Athena `/end` |
|:--|:---|:---|
| **Format** | Raw transcript | Structured decisions, patterns, learnings |
| **Searchable** | Ctrl+F text search | Hybrid RAG (semantic + keyword + graph) |
| **Compounds** | No — each chat is isolated | Yes — each session builds on all previous |
| **Portable** | Platform-dependent | Markdown files, model-agnostic |

The difference is the same as raw satellite pixels vs. a processed occupancy analysis — same source data, but one produces actionable insight and the other is just noise.
