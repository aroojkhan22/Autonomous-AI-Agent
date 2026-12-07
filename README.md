# NEURA: Autonomous AI Research Agent

NEURA is an autonomous research agent. You enter a research mission, and it plans the work, searches the web, summarizes the findings with a local language model, and produces a structured report. Progress streams to the browser as the agent works. It runs entirely locally and needs no paid API keys.

![NEURA interface](AI1.png)
![NEURA report output](AI2.png)

## How It Works

1. **Plan:** The agent breaks the mission into research steps.
2. **Search:** It searches the web through DuckDuckGo.
3. **Synthesize:** A local Ollama model summarizes the findings.
4. **Report:** The agent assembles a structured report.
5. **Stream:** Progress updates are sent to the React frontend as each step runs.

## Tech Stack

- **Frontend:** React, Framer Motion
- **Backend:** FastAPI, LangGraph (agent workflow)
- **Search:** DuckDuckGo
- **LLM:** Ollama, running `qwen2.5:3b` locally

## Requirements

- Windows
- Python 3.11 or newer (Python 3.12 is the safest choice if a package install fails)
- Node.js 20 or newer
- [Ollama](https://ollama.com/download/windows)

## Setup

1. Install Ollama from https://ollama.com/download/windows.
2. Download the model:
   ```bash
   ollama pull qwen2.5:3b
   ```
3. In the project folder, run:
   ```bash
   start.bat
   ```

The frontend runs at http://localhost:5173 and the API at http://localhost:8000.

## Usage

1. Open http://localhost:5173.
2. Enter a research task, such as a topic you want summarized from recent web sources.
3. Watch the progress updates as the agent plans, searches, and writes the report.

## Limitations

- Results depend on the quality of the web search results and on the capacity of a small local model (`qwen2.5:3b`).
- The agent summarizes web content and does not verify every claim.
- Currently runs on Windows through `start.bat`.

## Project Structure

```
backend/    # FastAPI server and LangGraph agent
frontend/   # React application
start.bat   # launches both servers
```

## Possible Extensions

- Swap in a larger local model for higher-quality reports.
- Add source citations to the generated report.
- Adapt the planning and search steps to business workflows, such as lead research for sales teams.
