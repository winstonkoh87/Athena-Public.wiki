# ❓ Frequently Asked Questions

---

### 💰 Is this free?

**Yes.** The Athena code is open-source (MIT License).
However, you must provide your own API keys for the LLMs (Google Gemini or Anthropic Claude) and the Vector Database (Supabase).

- **Gemini**: Free tier available (AI Studio).
- **Supabase**: Free tier is sufficient for personal use.

### 🤖 How is this different from ChatGPT / Claude Web UI?

**Memory and Ownership.**

- **ChatGPT**: A stateless chat interface. It forgets you when the context window slides.
- **Athena**: A stateful OS. It indexes everything, so you can recall a decision made 6 months ago. Plus, **you own the data** (local Markdown files).

### 🔒 Is my data precise?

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
