# 🏛️ Welcome to Project Athena

> **The Linux for AI Agents**
> Sovereign. Bounded. Bionic.

*Last Updated: 2026-02-17 · v9.2.0*

Athena is not an AI Agent. It is the **Operating System** they run on.

Just as Linux provides the kernel, file system, and permissions for applications to run, Athena provides **persistent memory, scheduling, governance, and self-optimization** for AI models (Claude, Gemini, GPT) to operate as continuous agents.

| OS Layer | Linux | Athena |
|----------|-------|--------|
| **Kernel** | Hardware abstraction | Memory persistence + VectorRAG |
| **File System** | ext4, NTFS | Canonical Memory, Session Logs, Tag Index |
| **Process Mgmt** | cron, systemd | Heartbeat, Daily Briefing, Self-Optimization |
| **Shell / CLI** | bash, zsh | MCP Tool Server, `/start`, `/end` |
| **Permissions** | chmod, users/groups | 4-level Permissioning, Secret Mode |
| **Package Manager** | apt, yum | Protocols, Skills, Workflows |

---

## ⚡ The Core Loop

```
/start → Work → /end → Repeat
```

1. **Boot (`/start`)**: Loads your Core Identity and relevant project state.
2. **Work**: You collaborate with AI (Gemini/Claude) to solve problems.
3. **Commit (`/end`)**: Summarizes the session, extracts decisions, updates long-term memory.
4. **Compounding**: Next boot starts *smarter*. Session 500 feels like a colleague, not a stranger.

---

## 🚀 Quick Start (5 Minutes)

**Option A: Cloud (Fastest)**

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/winstonkoh87/Athena-Public)

**Option B: Local (Recommended)**

```bash
git clone https://github.com/winstonkoh87/Athena-Public.git MyAgent
cd MyAgent
pip install -e .
athena check              # Verify installation
# Open in Antigravity, Cursor, or VS Code → type /start
```

> See [Getting Started](Getting-Started) for detailed instructions.

---

## 🗺️ Navigation

| Module | Description |
| :--- | :--- |
| **🚀 [Getting Started](Getting-Started)** | Installation, first boot, CLI commands. |
| **🏗️ [Architecture](Architecture-Overview)** | OS layers, Hybrid RAG, MCP Server, Tech Stack. |
| **⚡ [Workflows](Workflow-Reference)** | `/start`, `/end`, `/think`, `/refactor` and other commands. |
| **🧠 [Philosophy](Philosophy)** | Own the state. Rent the intelligence. |
| **❓ [FAQ](FAQ)** | Privacy, cost, models, and comparisons. |

---

## 📊 Community

- **1,076+** Sessions Logged · **324** Protocols · **218** Scripts
- **#1 All-Time** on r/ChatGPT · **#2 All-Time** on r/GeminiAI
- **271** GitHub Stars · **MIT Licensed**

See the [Main Repository](https://github.com/winstonkoh87/Athena-Public) for code.
