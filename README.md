# AI Repository Doctor

**A team project by Nitin and Aakash Gulia**

We built AI Repository Doctor to help developers answer two questions when something breaks. Where does the relevant logic live? Which recent change might have affected it?

## Try a debugging question

Open the [sample e-commerce repository](data/sample-ecommerce-repo.zip) in the dashboard and index it if needed. In repository chat, ask the following question.

> Where is the HOLIDAY25 discount applied, and does it change the amount used to calculate tax?

Compare the answer with the order service. Then use **What Changed** to inspect the Git history, review the affected functions and identify tests to run.

## How it works

| Task | Implementation |
| --- | --- |
| Find relevant code | The [indexer](app/rag/repository_indexer.py) splits files into overlapping chunks and stores embeddings in a separate ChromaDB collection for each repository. |
| Answer a question | The [chat engine](app/agents/chat_engine.py) uses retrieval-augmented generation (RAG) to give a language model relevant snippets alongside the question. |
| Investigate a failure | The [diagnosis engine](app/agents/diagnosis_engine.py) uses the error and repository context to propose a cause. Check the suggestion against the code and tests. |
| Review a change | The [impact analyzer](app/analysis/impact_analyzer.py) examines changes and related code. The [test runner](app/testing/test_runner.py) can run selected tests. |
| Share findings | The [report generator](app/reports/automated_doctor.py) writes Markdown and JSON reports. |

The React and TypeScript dashboard calls a FastAPI service. Run tests only on trusted repositories. Chat and diagnosis can send selected code to Groq, so check that you have permission to share it.

The four [GitHub Actions workflows](.github/workflows-disabled/) are stored as inactive templates. To enable one, review its triggers and move it into `.github/workflows/`.

## ⚡ Quick Start

### Option 1: Docker Compose (Recommended)

1. **Clone the repository**:
   ```bash
   git clone https://github.com/nitin123-hue/AI-Repository-Doctor.git
   cd AI-Repository-Doctor
   ```

2. **Configure environment**:
   ```bash
   cp .env.example .env
   # Add your GROQ_API_KEY inside .env
   ```

3. **Start all services**:
   ```bash
   docker compose up -d
   ```

   - **Frontend UI**: [http://localhost:5173](http://localhost:5173) (or [http://localhost:80](http://localhost:80))
   - **Backend API**: [http://localhost:8000/docs](http://localhost:8000/docs)
   - **Health Check**: [http://localhost:8000/health](http://localhost:8000/health)

4. **Stop containers**:
   ```bash
   docker compose down
   ```

---

### Option 2: Native Local Development

#### Prerequisites
- Python 3.11+
- Node.js 20+ and npm
- Git

#### Windows (using `dev.ps1`)
```powershell
# 1. Install dependencies
.\dev.ps1 install

# 2. Run test suite
.\dev.ps1 test

# 3. Start Backend (in terminal 1)
.\dev.ps1 backend

# 4. Start Frontend (in terminal 2)
.\dev.ps1 frontend
```

#### Linux / macOS (using `Makefile`)
```bash
# 1. Install dependencies
make install

# 2. Run test suite
make test

# 3. Start Backend
uvicorn app.api.main:app --host 127.0.0.1 --port 8000 --reload

# 4. Start Frontend
cd frontend && npm run dev
```

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory (based on `.env.example`):

| Variable | Required | Default | Description |
|---|---|---|---|
| `GROQ_API_KEY` | **Yes** | — | Groq API Key for LLM diagnosis and chat |
| `GROQ_MODEL` | No | `llama-3.3-70b-versatile` | LLM model identifier |
| `API_HOST` | No | `0.0.0.0` | API bind address |
| `API_PORT` | No | `8000` | API port |
| `DATA_DIR` | No | `data` | Base directory for repositories and vector database |
| `VITE_API_BASE` | No | `http://127.0.0.1:8000` | Backend API URL for frontend client |

---

## 🧪 Testing & Quality Assurance

Run the test suite with Pytest:
```bash
# Using Python
pytest

# Using PowerShell runner
.\dev.ps1 test

# Using Makefile
make test
```

### Pre-commit Hooks
Set up automated pre-commit checks:
```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

---

## 📊 API Overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service health status |
| `GET` | `/health/ready` | Readiness probe and active repo status |
| `GET` | `/health/live` | Liveness probe |
| `POST` | `/api/diagnose` | AI bug diagnosis with confidence score |
| `POST` | `/api/chat` | RAG-powered repository chat |
| `POST` | `/api/changes` | Git diff and blast radius impact analysis |
| `POST` | `/api/test-change` | Selective test execution on impacted targets |
| `GET` | `/api/repositories` | List managed repositories |
| `POST` | `/api/repositories/upload` | Upload repository archive (.zip) |
| `POST` | `/api/repositories/{id}/index`| Build semantic vector index |
