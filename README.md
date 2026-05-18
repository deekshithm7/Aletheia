<div align="center">

```
█████╗ ██╗     ███████╗████████╗██╗  ██╗███████╗██╗ █████╗
██╔══██╗██║     ██╔════╝╚══██╔══╝██║  ██║██╔════╝██║██╔══██╗
███████║██║     █████╗     ██║   ███████║█████╗  ██║███████║
██╔══██║██║     ██╔══╝     ██║   ██╔══██║██╔══╝  ██║██╔══██║
██║  ██║███████╗███████╗   ██║   ██║  ██║███████╗██║██║  ██║
╚═╝  ╚═╝╚══════╝╚══════╝   ╚═╝   ╚═╝  ╚═╝╚══════╝╚═╝╚═╝  ╚═╝
```

### *Truth through many minds.*

**Multi-Agent AI Collaboration Platform**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![LangGraph](https://img.shields.io/badge/LangGraph-0.1-FF6B35?style=flat-square)](https://langchain-ai.github.io/langgraph)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)]()

</div>

---

## What is Aletheia?

**Aletheia** *(Greek: ἀλήθεια — the process of uncovering truth)* is a multi-agent AI collaboration platform where multiple large language models work together, challenge each other, and refine each other's outputs before delivering a final verified response to the user.

Most AI tools hand you one model's answer. One perspective. One set of blindspots. Aletheia is different — it runs your query through a structured pipeline of AI agents that generate, critique, validate, and synthesize — the same way a good research team would.

> **One AI writes. Another reviews. Another verifies. You get the truth.**

---

## Why This Exists

| The Problem | The Solution |
|---|---|
| Single models hallucinate with confidence | Multiple agents cross-check each other |
| One model can't catch its own errors | A dedicated reviewer agent finds them |
| Code generation has no built-in review | A code-specific agent validates output |
| No way to know if an answer is reliable | Consensus scoring shows agreement level |
| Isolated models have no collaborative mechanism | Orchestrated agent pipeline with memory |

---

## How It Works

```
User Query
    │
    ▼
┌─────────────────────────────────────────────────┐
│              Aletheia Orchestrator               │
│                  (LangGraph)                     │
└─────────────────────────────────────────────────┘
    │           │            │            │
    ▼           ▼            ▼            ▼
┌────────┐ ┌────────┐ ┌──────────┐ ┌──────────┐
│ GPT-4o │ │Claude  │ │ Gemini   │ │Code Llama│
│Generate│ │ Review │ │Fact-check│ │   Code   │
└────────┘ └────────┘ └──────────┘ └──────────┘
    │           │            │            │
    └───────────┴────────────┴────────────┘
                        │
                        ▼
            ┌───────────────────────┐
            │  Consensus Synthesis  │
            │  + Confidence Score   │
            └───────────────────────┘
                        │
                        ▼
               Final Verified Answer
```

---

## Features

- **Multi-model pipeline** — Claude 3.5, GPT-4o, Gemini 1.5, and Code Llama collaborate on every query
- **Role-based agents** — each model has a specific job: generate, review, fact-check, or code-validate
- **Consensus scoring** — outputs include an agreement metric so you know how confident the system is
- **Real-time streaming** — watch agents think and respond via WebSocket streaming
- **Persistent memory** — vector store keeps context across sessions
- **Code sandbox** — generated code is executed and tested before being returned
- **Agent debate mode** — models argue opposing views and reach a consensus
- **REST + WebSocket API** — integrate Aletheia into any app

---

## Tech Stack

```
Frontend          →  React 18 + Vite, TailwindCSS, shadcn/ui, Socket.IO
Backend           →  FastAPI (Python 3.11), Celery, Pydantic, JWT Auth
Orchestration     →  LangGraph, LangChain, AutoGen (optional)
AI Models         →  Claude 3.5 (Anthropic), GPT-4o (OpenAI),
                     Gemini 1.5 (Google), Code Llama (Ollama)
Memory            →  Redis (session), Pinecone (vectors), PostgreSQL (persist)
Infrastructure    →  Docker, Kubernetes, GitHub Actions, Prometheus + Grafana
```

---

## Project Structure

```
aletheia/
├── frontend/                  # React + Vite chat interface
│   ├── src/
│   │   ├── components/        # UI components
│   │   ├── hooks/             # Custom React hooks
│   │   └── pages/             # Chat, dashboard, history
│   └── package.json
│
├── backend/                   # FastAPI server
│   ├── agents/                # Individual agent definitions
│   │   ├── generator.py       # GPT-4o: initial response
│   │   ├── reviewer.py        # Claude: critique + improve
│   │   ├── validator.py       # Gemini: fact-check
│   │   └── coder.py           # Code Llama: code tasks
│   ├── orchestrator/          # LangGraph pipeline
│   │   ├── graph.py           # Agent state machine
│   │   ├── consensus.py       # Synthesis + scoring
│   │   └── router.py          # Task routing logic
│   ├── memory/                # Storage layer
│   │   ├── redis_store.py
│   │   ├── vector_store.py
│   │   └── pg_store.py
│   ├── api/                   # REST + WebSocket routes
│   └── main.py
│
├── models/                    # API wrappers per model
│   ├── claude.py
│   ├── gpt4o.py
│   ├── gemini.py
│   └── codellama.py
│
├── docker/
│   ├── docker-compose.yml
│   └── Dockerfile
│
├── tests/
└── docs/
    ├── architecture.md
    └── agent-roles.md
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+
- Docker + Docker Compose
- API keys for Anthropic, OpenAI, and Google AI

### 1. Clone the repo

```bash
git clone https://github.com/yourusername/aletheia.git
cd aletheia
```

### 2. Set up environment variables

```bash
cp .env.example .env
```

Edit `.env` with your keys:

```env
ANTHROPIC_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here
GOOGLE_AI_API_KEY=your_key_here
REDIS_URL=redis://localhost:6379
DATABASE_URL=postgresql://user:pass@localhost:5432/aletheia
PINECONE_API_KEY=your_key_here
```

### 3. Start with Docker

```bash
docker-compose up --build
```

### 4. Or run manually

```bash
# Backend
pip install -r requirements.txt
uvicorn backend.main:app --reload --port 8000

# Frontend (in a new terminal)
cd frontend
npm install
npm run dev
```

### 5. Open the app

Visit `http://localhost:5173` — send a query and watch the agents collaborate in real time.

---

## API Usage

```python
import httpx

response = httpx.post("http://localhost:8000/api/query", json={
    "query": "Explain the difference between TCP and UDP with examples",
    "mode": "collaborative",       # or "debate", "code", "research"
    "agents": ["claude", "gpt4o", "gemini"]
})

print(response.json())
# {
#   "final_answer": "...",
#   "consensus_score": 0.91,
#   "agent_outputs": { "generator": "...", "reviewer": "...", "validator": "..." },
#   "confidence": "high"
# }
```

---

## Agent Roles

| Agent | Model | Role | Specialty |
|---|---|---|---|
| Generator | GPT-4o | Produces initial response | Breadth and fluency |
| Reviewer | Claude 3.5 | Critiques and improves | Reasoning and accuracy |
| Validator | Gemini 1.5 | Fact-checks output | Grounding and verification |
| Coder | Code Llama | Code-specific tasks | Code generation and review |

---

## Roadmap

- [x] Core multi-agent pipeline
- [x] Real-time WebSocket streaming
- [x] REST API
- [ ] Agent debate mode UI
- [ ] Confidence scoring dashboard
- [ ] Plugin system for custom agents
- [ ] Fine-tuned routing by task type
- [ ] Public API with rate limiting
- [ ] Mobile app

---

## Research Motivation

This project investigates a core hypothesis:

> *Collaborative intelligence among multiple large language models outperforms isolated single-model responses in accuracy, robustness, and reliability.*

Aletheia is the empirical proof of concept — benchmarked against single-model baselines across code generation, factual Q&A, and reasoning tasks.

---

## Contributing

Contributions are welcome. Please open an issue first to discuss what you'd like to change.

```bash
git checkout -b feature/your-feature-name
git commit -m "feat: add your feature"
git push origin feature/your-feature-name
```

---

## License

MIT — use it, fork it, build on it. See [LICENSE](LICENSE) for details.

---

<div align="center">

*Built as a final year project exploring Multi-Agent AI Systems.*

**Aletheia** — because truth is best found together.

</div>
