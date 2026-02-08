# 🏛️ Welcome to Project Athena

> **Build Your Own AI Agent in 5 Minutes**

*Last Updated: 2026-02-08*

Athena is not just a "chatbot." It is a comprehensive **AI-augmented knowledge management system** designed to solve the "Context Window Problem" of modern LLMs. It acts as a persistent memory layer and executive function for your digital life.

---

## ⚡ The Core Loop

How Athena converts "Chat" into "Capital":

```mermaid
graph LR
    Start([/start]) -->|Load Context| Work[Deep Work Session]
    Work -->|Generate| Insight[New Insight/Decision]
    Insight -->|/end| Commit[Commit to Memory]
    Commit -->|Index| VectorDB[(Vector DB)]
    Commit -->|Update| Markdown[Markdown Files]
    VectorDB -->|Retrieve| Start
    Markdown -->|Retrieve| Start
    
    style Start fill:#2ecc71,stroke:#27ae60,color:white
    style Work fill:#3498db,stroke:#2980b9,color:white
    style Commit fill:#e74c3c,stroke:#c0392b,color:white
```

1. **Boot (`/start`)**: Loads your Core Identity and relevant project state.
2. **Work**: You collaborate with AI (Gemini/Claude) to solve problems.
3. **Commit (`/end`)**: The system summarizes the session, extracts decisions, and updates its long-term memory.
4. **Compounding**: Next time you boot, you start *smarter*.

---

## 🚀 Quick Start (5 Minutes)

```bash
# Step 1: Install the CLI
pip install athena-cli

# Step 2: Create your agent folder
mkdir MyAgent && cd MyAgent

# Step 3: Initialize Athena
athena init .

# Step 4: Open in your AI IDE and type /start
```

> See [Getting Started](Getting-Started) for detailed instructions.

---

## 🗺️ Navigation

| Module | Description |
| :--- | :--- |
| **🚀 [Getting Started](Getting-Started)** | Installation, CLI commands, and your first boot. |
| **🏗️ [Architecture](Architecture-Overview)** | Deep dive into the Exocortex Model, Hybrid RAG, and Tech Stack. |
| **⚡ [Workflows](Workflow-Reference)** | Usage guide for `/start`, `/think`, `/refactor`, and other commands. |
| **🧠 [Philosophy](Philosophy)** | The "Amoral Realism" and "Schlep Acceptance" mindsets behind the code. |
| **❓ [FAQ](FAQ)** | Common questions about privacy, cost, and models. |

---

### Why "Antigravity"?

Athena is built on top of **Google Antigravity**, a next-generation agentic IDE.

- **Antigravity** provides the engine (the car).
- **Athena** is the custom navigation system and driver's manual (the software).

See the [Main Repository](https://github.com/winstonkoh87/Athena-Public) for code.
