# 🚀 Getting Started

Ready to build your own sovereign AI system? Follow this guide to boot Athena.

*Last Updated: 2026-02-05*

---

## Option A: Start Fresh (Recommended)

### Step 1: Install the CLI

```bash
pip install athena-cli
```

> Or via [uv](https://docs.astral.sh/uv/) (faster): `uv tool install athena-cli --from git+https://github.com/winstonkoh87/Athena-Public.git`

### Step 2: Create Your Agent Folder

```bash
mkdir MyAgent
cd MyAgent
```

### Step 3: Initialize Athena

```bash
athena init .
```

> This creates `.agent/`, `.context/`, `.framework/` in your folder.

### Step 4: Open in Your AI IDE

- Open `MyAgent` folder in [Antigravity](https://antigravity.google/), Cursor, or VS Code
- Type `/start` to boot your agent
- Work with your agent
- Type `/end` to save the session

### Optional: IDE-Specific Config

```bash
athena init --ide antigravity  # Creates AGENTS.md
athena init --ide cursor       # Creates .cursor/rules.md
athena check                   # Verify installation
```

---

## Option B: Clone & Explore (Full Reference)

| Step | Action |
|------|--------|
| **1** | **[Download Antigravity](https://antigravity.google/)** — Install the IDE |
| **2** | **Clone this repo** — `git clone https://github.com/winstonkoh87/Athena-Public` |
| **3** | **Open the folder** — Open in Antigravity as a workspace |
| **4** | **Ask the AI: "What should I do next?"** — It reads the repo and guides you |
| **5** | **Enjoy your bionic brain** — Type `/start` to boot, work, then `/end` to save |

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
athena --version          # Show version
athena --help             # Show all commands
```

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

## Next Steps

- Try the **[Workflow Reference](Workflow-Reference)** for advanced commands.
- Read the **[Architecture Overview](Architecture-Overview)** to understand the system.
- Customize your **[Philosophy](Philosophy)** in `.framework/`.
