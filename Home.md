# 🏛️ Welcome to Project Athena

> **The Bionic Operating System towards Sovereign Agency.**

*Last Updated: 2026-02-02*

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

## 🗺️ Navigation

| Module | Description |
| :--- | :--- |
| **🚀 [Getting Started](Getting-Started)** | Installation, configuration, and your first boot. |
| **🏗️ [Architecture](Architecture-Overview)** | Deep dive into the Hybrid RAG, System Prompt, and Tech Stack. |
| **⚡ [Workflows](Workflow-Reference)** | Usage guide for `/start`, `/think`, `/refactor`, and other commands. |
| **🧠 [Philosophy](Philosophy)** | The "Amoral Realism" and "Schlep Acceptance" mindsets behind the code. |
| **❓ [FAQ](FAQ)** | Common questions about privacy, cost, and models. |

---

### Why "Antigravity"?

Athena is built on top of **Google Antigravity**, a next-generation agentic IDE.

- **Antigravity** provides the engine (the car).
- **Athena** is the custom navigation system and driver's manual (the software).

See the [Main Repository](https://github.com/winstonkoh87/Athena-Public) for code.
