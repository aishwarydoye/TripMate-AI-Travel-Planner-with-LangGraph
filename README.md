# ✈️ TripMate AI — Multi-Agent Travel Planner with LangGraph

TripMate AI is a multi-agent AI travel planning web application built with **LangGraph**, **FastAPI**, **Groq**, **PostgreSQL**, **Tavily**, and **AviationStack**. Given a natural-language travel request, it orchestrates specialized agents to fetch live flight data, search hotel options, generate a day-by-day itinerary, and compile a structured travel plan with persistent conversation threads.

---

## ✨ Features

- **Multi-Agent LangGraph Workflow**: Sequential stateful pipeline (`flight_agent` → `hotel_agent` → `itinerary_agent` → `final_agent`) built with `StateGraph`.
- **Live Flight Lookup**: Resolves city/country names and IATA airport codes via `airportsdata` and `pycountry` and queries the AviationStack API for live flight schedules and status.
- **Hotel Discovery**: Searches hotel recommendations via the Tavily Search API.
- **Structured Travel Plans**: Generates a formatted response containing:
  1. Trip Summary
  2. Flight Information
  3. Hotel Suggestions
  4. Day-by-Day Itinerary
  5. Estimated Budget
  6. Final Recommendations
- **PostgreSQL State Persistence**: Uses `langgraph-checkpoint-postgres` (`PostgresSaver`) to persist graph checkpoints by `thread_id`.
- **Interactive Web UI**:
  - Quick-prompt presets (Japan, Dubai, Thailand, Global Flights) and `Ctrl + Enter` submission
  - Markdown rendering via `marked.js`
  - One-click **Copy** and **Download PDF** (`ai-travel-plan.pdf` via `html2pdf.js`)
  - Automatic `thread_id` persistence in browser `localStorage`
- **Docker Support**: Includes a `Dockerfile` and `.dockerignore` for containerized deployment.

---

## 🏗️ Architecture

```
START
  │
  ▼
flight_agent     ──► Calls AviationStack API (tools/flight_tool.py)
  │
  ▼
hotel_agent      ──► Calls Tavily Search API (tools/tavily_tool.py)
  │
  ▼
itinerary_agent  ──► Drafts practical, budget-aware itinerary via ChatGroq
  │
  ▼
final_agent      ──► Formats the complete 6-section travel response via ChatGroq
  │
  ▼
END (checkpointed to PostgreSQL via PostgresSaver)
```

---

## 📁 Project Structure

```
TripMate-AI-Travel-Planner-with-LangGraph/
├── app.py                 # FastAPI server, routes, and static/template mounting
├── backend.py             # LangGraph StateGraph, agents, LLM config, and PostgreSQL checkpointer
├── test.py                # Simple CLI script for testing run_travel_agent
├── requirements.txt       # Python dependencies
├── Dockerfile             # Container image definition (Python 3.11 slim + Uvicorn on port 8000)
├── .dockerignore          # Files/directories excluded from Docker build context
├── LICENSE                # Apache License 2.0
├── tools/
│   ├── __init__.py
│   ├── flight_tool.py     # AviationStack flight search & IATA/country/city parser
│   └── tavily_tool.py     # Tavily web search helper for hotel information
├── templates/
│   └── index.html         # Web UI template
└── static/
    ├── script.js          # Frontend API calls, Markdown rendering, copy & PDF export
    └── style.css          # Application styling
```

---

## 🛠️ Tech Stack

- **Orchestration**: `langgraph`, `langchain`, `langchain-groq` (`openai/gpt-oss-20b` on Groq)
- **Backend API**: `fastapi`, `uvicorn`, `jinja2`
- **Database / Checkpointer**: PostgreSQL, `psycopg`, `langgraph-checkpoint-postgres`
- **External APIs & Data**: `tavily-python`, `requests`, `airportsdata`, `pycountry`
- **Frontend**: HTML, CSS, Vanilla JavaScript, `marked.js`, `html2pdf.js`
- **Containerization**: Docker (`python:3.11-slim`)

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd TripMate-AI-Travel-Planner-with-LangGraph
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root with the following variables:

```env
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=postgresql://user:password@host:port/dbname
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key

# Optional: Default origin airport IATA code when only destination is specified (defaults to STV - Surat, India)
DEFAULT_ORIGIN_IATA=STV
```

> **Note**: `backend.py` automatically appends `sslmode=require` to `DATABASE_URL` if not already present, and initializes the LangGraph checkpoint tables on startup via `checkpointer.setup()`.

---

## 🚀 Running the Application

### Option 1: Run Locally

Start the FastAPI web app:

```bash
python app.py
```

Or run with `uvicorn` directly:

```bash
uvicorn app:app --host 127.0.0.1 --port 8000 --reload
```

Open your browser and visit:

- **Web UI**: `http://127.0.0.1:8000/`
- **Health Check**: `http://127.0.0.1:8000/health`
- **API Docs**: `http://127.0.0.1:8000/docs`

### Option 2: Run with Docker

Build the Docker image:

```bash
docker build -t tripmate-ai .
```

Run the container (passing your `.env` file):

```bash
docker run -p 8000:8000 --env-file .env tripmate-ai
```

Then visit `http://127.0.0.1:8000/` in your browser.

### Option 3: Run via CLI (`test.py`)

```bash
python test.py
```

---

## 📡 API Reference

### `POST /api/travel`

Generate a travel plan for a user query.

**Request Body:**
```json
{
  "message": "Plan a complete 7 days Japan trip from India under 2 lakhs.",
  "thread_id": null
}
```

**Success Response (`200 OK`):**
```json
{
  "success": true,
  "thread_id": "user_...",
  "answer": "...",
  "flight_results": "...",
  "hotel_results": "...",
  "itinerary": "...",
  "llm_calls": 4
}
```

### `GET /health`

Returns API health status:
```json
{
  "status": "ok",
  "message": "AI Travel Planner API is running"
}
```

---

## 📝 Notes

- **Flight Pricing**: AviationStack provides live flight schedules and status data rather than ticket fares. When live pricing is unavailable, the assistant notes this and estimates budgets based on general travel knowledge.

---

## 📄 License

This project is licensed under the **Apache License 2.0** — see the [LICENSE](LICENSE) file for details.
