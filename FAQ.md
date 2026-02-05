# ❓ Frequently Asked Questions

*Last Updated: 2026-02-05*

---

### 💰 Is this free?

**Yes.** The Athena code is open-source (MIT License).
However, you must provide your own API keys for the LLMs (Google Gemini or Anthropic Claude) and the Vector Database (Supabase).

- **Gemini**: Free tier available (AI Studio).
- **Supabase**: Free tier is sufficient for personal use.

### 🚀 How do I install it?

```bash
pip install athena-cli
mkdir MyAgent && cd MyAgent
athena init .
```

Then open the folder in your AI IDE and type `/start`.

### 🤖 How is this different from ChatGPT / Claude Web UI?

**Memory and Ownership.**

- **ChatGPT**: A stateless chat interface. It forgets you when the context window slides.
- **Athena**: A stateful OS. It indexes everything, so you can recall a decision made 6 months ago. Plus, **you own the data** (local Markdown files).

### 🔒 Is my data private?

**Yes.**

- Your "Brain" lives in local Markdown files on your disk.
- Embeddings are sent to Supabase (if configured), but you control the keys.
- Nothing is sent to "Winston's server." There is no middleman.

### 🧠 Can I use other models (OpenAI, Llama)?

Currently, Athena is optimized for **Gemini 1.5/3.0** (Google) and **Claude 3.5/Opus** (Anthropic) because of their large context windows.
Support for generic OpenAI-compatible endpoints is on the roadmap, but not prioritized.

### 📉 Does it hallucinate?

All LLMs hallucinate. Athena minimizes this via **RAG (Retrieval Augmented Generation)**.
By forcing the model to read your *own* notes before answering, accuracy increases significantly.

### 📁 Should I put my life data inside or outside the Athena folder?

**Start nested (inside), graduate to separated (outside) later.**

| Approach | Best For |
|----------|----------|
| **Nested** | New users. Zero config. AI sees everything. |
| **Separated** | Power users. Requires symlinks. |

See [Architecture Overview](Architecture-Overview#which-structure-should-you-use) for details.
