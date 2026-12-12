# Multi-Agent AI Travel Planner

**Four AI agents that work together to plan a complete trip from one sentence.**
Ask for *"a 7-day Japan trip with flights, hotels and sightseeing under ₹2 lakh"* and get a full plan.

![App screenshot](docs/screenshot.png)

---

## How it works

Each agent has one job, and LangGraph passes the shared state between them:

```
 User request
     │
     ▼
 ✈️ Flight Agent ──► 🏨 Hotel Agent ──► 🗓️ Itinerary Agent ──► 🤖 Final Agent ──► Trip plan
  (AviationStack)     (Tavily search)     (day-by-day plan)     (combines all)
                                │
                       🧠 PostgreSQL memory (remembers the conversation)
```

## Features

- **Multi-agent workflow** built as a LangGraph graph
- **Real-time data** — live flight info (AviationStack) and web search for hotels and places (Tavily)
- **Conversation memory** with the LangGraph PostgreSQL checkpointer, so follow-up questions keep context
- **Streamlit web UI** plus a terminal mode for quick testing
- Fast responses from **Llama 3.3 70B on Groq**

## Tech stack

LangGraph · LangChain · Groq (Llama 3.3 70B) · PostgreSQL · Streamlit · Tavily API · AviationStack API

## Run locally

**1. Set up Python**
```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install langgraph langchain langchain-groq langchain-community langchain-tavily \
  "psycopg[binary,pool]" langgraph-checkpoint-postgres python-dotenv tavily-python requests streamlit
```

**2. Create the database**
```sql
CREATE DATABASE langgraph_memory_demo;
```

**3. Add a `.env` file** (never commit this)
```
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/langgraph_memory_demo
```
Free keys: [Groq](https://console.groq.com) · [Tavily](https://tavily.com) · [AviationStack](https://aviationstack.com)

**4. Run**
```bash
python main.py              # terminal mode
streamlit run frontend.py   # web app
```

## Project structure

```
main.py        # LangGraph graph: agents, edges, memory
frontend.py    # Streamlit UI
tools/         # flight, hotel and search tools used by the agents
travel_plans/  # saved trip plans
```

## What I learned / what I'd do next

- Splitting work into small, focused agents made each prompt simpler and easier to debug than one giant prompt.
- **Next:** a budget breakdown agent, a Next.js frontend with streaming responses, and caching API results to cut cost.
