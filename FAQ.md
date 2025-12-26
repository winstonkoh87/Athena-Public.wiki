# Frequently Asked Questions

## General

### What AI models work with Athena?

Athena is designed for AI IDEs with agentic capabilities:

- **Google Antigravity** (Gemini) — Primary development environment
- **Cursor** — Compatible with adaptations
- **Windsurf** — Compatible with adaptations

The framework is model-agnostic; the patterns work with any sufficiently capable LLM.

### Is this a library I install?

No. Athena is a **framework** — a set of files, patterns, and workflows you adapt to your needs. There's no package to install; you clone/fork the repo and customize.

### How much does it cost?

The framework itself is free (MIT License). Costs come from your AI provider usage. At heavy usage with Gemini Pro, expect ~$5-15/day in API costs.

## Technical

### Why file-based instead of a database?

- **Portability**: Works with any AI IDE
- **Transparency**: All state is human-readable
- **Git-native**: Full version control for free
- **No dependencies**: No server, no runtime

### What's the vector database for?

Supabase (pgvector) stores embeddings of your session logs and documents for semantic search. This enables "memory" across sessions — the AI can find relevant past context even with fuzzy queries.

### Can I use this without a vector database?

Yes. The vector DB is optional. You can use local grep/file search as a fallback. You'll lose semantic search but retain all other functionality.

## Troubleshooting

### My AI isn't following the protocols

Ensure:

1. Core Identity is loaded at session start (`/start`)
2. Protocols are referenced by number in your prompts
3. Files are under 500 lines (context limits)

### Session logs aren't being saved

Check that:

1. `quicksave.py` script exists and is executable
2. The session log directory exists
3. The AI has tool access to run commands

## More Questions?

Open an [issue](https://github.com/winstonkoh87/Athena-Public/issues) with the Question template.
