# ⚡ Workflow Reference

Athena uses a "Slash Command" interface to trigger complex agentic behaviors. These commands are defined in `.agent/workflows/`.

*Last Updated: 2026-02-17 · v9.2.0*

---

## 🖥️ CLI Commands

> **`athena` CLI**: Global CLI for managing your Athena workspace.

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

## 🟢 `/start` (The Boot Sequence)

> **Purpose**: Initialize a new work session.

**What it does:**

1. **Loads Core Identity**: Reads `.framework/v8.2-stable/modules/Core_Identity.md`.
2. **Loads Project State**: Reads `.context/project_state.md`.
3. **Priming**: Runs `boot.py` to fetch context from the *previous* session.
4. **Ready**: hands control to you.

**Usage:**
Type `/start` at the beginning of any new chat thread.

---

## 🔴 `/end` (The Commit Sequence)

> **Purpose**: Save progress and close the session.

**What it does:**

1. **Summarize**: Generates a bulleted list of what was accomplished.
2. **Extract**: Identifies new decisions, protocols, or debts.
3. **File**: Writes a new session log to `.context/memories/session_logs/`.
4. **Sync**: Pushes new memories to the Vector DB.

**Usage:**
Type `/end` when you are done. *Never close a tab without ending.*

---

## 🧠 `/think` (Deep Reasoning)

> **Purpose**: Force a high-latency, high-quality response.

**What it does:**

1. **Escalation**: Switches the model to "Executive Mode."
2. **Constraint Check**: Validates the request against the "Constraints Master" file.
3. **Parallel Reasoning**: Explores 3 concurrent mental "tracks."
4. **Synthesis**: Converges on the most robust answer.

**Usage:**
Use for architectural decisions, risk analysis, or complex coding tasks.

---

## 🧹 `/refactor` (System Maintenance)

> **Purpose**: Clean up the workspace and sync state.

**What it does:**

1. **Audit**: Checks for orphaned files and broken links.
2. **Sync**: Ensures Supabase and Local files are 1:1.
3. **Format**: Standardizes Markdown formatting.

**Usage:**
Run weekly or after a heavy coding sprint.

---

## 🛡️ Protocol Usage

Protocols are "Standard Operating Procedures" for the AI. You can invoke them by ID.

- **Protocol 168**: Project State Management
- **Protocol 242**: Latent Cluster Activation
- **Protocol 41**: Adaptive Response Mode
- **Protocol 409**: Parallel Worktree Orchestration
- **Protocol 414**: IDE Bridge ACP Adapter

*See `examples/protocols/` in the repo for the full registry.*
