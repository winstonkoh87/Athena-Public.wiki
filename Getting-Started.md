# 🚀 Getting Started

Boot your own AI Operating System in 5 minutes.

*Last Updated: 2026-02-17 · v9.2.0*

---

## Option A: Cloud Factory (Fastest — Zero Setup)

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/winstonkoh87/Athena-Public)

1. Click the badge above.
2. Wait for the cloud environment to build (~2 minutes).
3. Type `/start` in the terminal.

> No Python, no GPU required. Runs entirely in the cloud.

---

## Option B: Local Install (Recommended)

### Step 1: Clone the repo

```bash
git clone https://github.com/winstonkoh87/Athena-Public.git MyAgent
cd MyAgent
```

### Step 2: Install the SDK

```bash
pip install -e .
athena check    # Verify installation
```

### Step 3: Open in your AI IDE

- Open `MyAgent` in [Antigravity](https://antigravity.google/), Cursor, or VS Code
- Type `/start` to boot your agent
- Work with your agent
- Type `/end` to save the session

> The folder structure (`.agent/`, `.context/`, `.framework/`) is already set up. That's it.

---

## Option C: Clone & Explore (Full Reference)

| Step | Action |
|------|--------|
| **1** | **[Download Antigravity](https://antigravity.google/)** — Install the IDE |
| **2** | **Clone this repo** — `git clone https://github.com/winstonkoh87/Athena-Public` |
| **3** | **Open the folder** — Open in Antigravity as a workspace |
| **4** | **Ask the AI: "What should I do next?"** — It reads the repo and guides you |
| **5** | **Start building** — `/start` to boot, work, then `/end` to save |

---

## Prerequisites (Optional Cloud Features)

- **Python 3.10+** (3.13 recommended)
- **Supabase Account** (Free tier, for cloud vector search)
- **API Keys**: Google Gemini or Anthropic Claude

Edit `.env` and add your keys:

```ini
GOOGLE_API_KEY="your_gemini_key"
SUPABASE_URL="your_supabase_url"
SUPABASE_KEY="your_supabase_anon_key"
```

---

## CLI Commands Reference

```bash
athena                    # Boot session
athena init .             # Initialize workspace in current directory
athena init --here        # Same as above (alias)
athena init --ide cursor  # Init with IDE-specific config
athena check              # Run system health check
athena save "summary"     # Quicksave checkpoint
athena --end              # Close session and save
athena --version          # Show version (v9.2.0)
athena --help             # Show all commands
```

---

## Next Steps

- Try the **[Workflow Reference](Workflow-Reference)** for advanced commands.
- Read the **[Architecture Overview](Architecture-Overview)** to understand the OS layers.
- Explore the **[FAQ](FAQ)** for common questions.
