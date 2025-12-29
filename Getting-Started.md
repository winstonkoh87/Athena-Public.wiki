# 🚀 Getting Started

Ready to build your own sovereign AI system? Follow this guide to boot Athena locally.

---

## Prerequisites

- **Python 3.10+** (3.12 recommended)
- **Git**
- **Supabase Account** (Free tier is sufficient)
- **API Keys**: Google Gemini (AI Studio) or Anthropic Claude.

---

## 1. Clone the Repository

```bash
git clone https://github.com/winstonkoh87/Athena-Public.git
cd Athena-Public
```

## 2. Install Dependencies

We use `pip` with `pyproject.toml` for modern dependency management.

```bash
# Basic install (SDK only)
pip install -e .

# Full install (Search + Reranking support)
pip install -e ".[full]"
```

## 3. Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and add your keys:

```ini
GOOGLE_API_KEY="your_gemini_key"
SUPABASE_URL="your_supabase_url"
SUPABASE_KEY="your_supabase_anon_key"
```

## 4. First Boot

Run the bootstrapper to initialize your local memory:

```bash
python examples/quickstart/01_boot.py
```

You should see:

```text
⚡ ATHENA BOOT SEQUENCE
----------------------
✅ Core Identity loaded
✅ Semantic Memory primed
⚡ Ready. Session 1 started.
```

---

## 5. Next Steps

- Try the **[Search Demo](Workflow-Reference)** used in the README.
- Customize your **[Core Identity](Philosophy)** in `.framework/`.
- Read the **[Architecture Overview](Architecture-Overview)** to understand how to scale.
