# Agentic AI — Hands-On Notebooks & Workshop Implementations

A collection of five Google Colab / Jupyter notebooks covering the core building blocks of Agentic AI—from basic LLM chat loops and persistent memory to LangChain agents, Model Context Protocol (MCP) servers, and autonomous reasoning and resilience patterns.

## Overview

- **Goal:** Provide step-by-step, executable Python implementations demonstrating how LLMs transition from simple text generators into stateful, tool-using, and self-correcting agents.
- **Models & APIs:** OpenAI (`gpt-4.1-mini` via the `responses` API and `ChatOpenAI`), Google Gemini (`gemini-2.5-flash`), Open-Meteo Geocoding & Weather APIs, JokeAPI, and `icanhazdadjoke`.
- **Frameworks & Libraries:** `openai`, `langchain`, `langchain-openai`, `mcp` (`FastMCP`), `google-generativeai`, `pandas`, `reportlab`, and `openpyxl`.

## Repository Contents

| Notebook | Focus Area | Key Implementations |
| :--- | :--- | :--- |
| `Short_and_long_term_memory.ipynb` | **Stateful Agent Memory** | In-memory dictionary CRUD (store, retrieve, update), prompt context injection for personalized tutoring, and JSON file persistence (`memory.json`) across runtime restarts. |
| `langchain_agents.ipynb` | **LangChain Agents & LCEL** | Custom `@tool` creation, `create_agent()` tool-calling loops, live Open-Meteo weather integration with interactive CLI chat, single prompt chains, and multi-step `RunnableLambda` sequential chains (Topic → Summary → Quiz). |
| `MCP.ipynb` | **Model Context Protocol (MCP)** | `FastMCP` server exposing `@mcp.tool()` (`add_numbers`, `multiply_numbers`), `@mcp.resource()` (`college://students/{student_id}`), and `@mcp.prompt()`, culminating in a batch CSV/Excel student performance PDF generator (`ReportLab`) packaged as a `.zip` archive. |
| `Untitled39.ipynb` | **Gemini Conversational Loop** | Basic interactive CLI chatbot powered by `google-generativeai` (`models/gemini-2.5-flash`) with an exit loop. |
| `ReACT_Tool_Calling_IITB_2026 (1).ipynb` | **Reasoning & Fault-Tolerance Patterns** | Raw OpenAI function calling, multi-tool **ReAct** loops, **Reflexion** self-evaluation and error correction, **Tree of Thought** multi-option scoring, sequential & parallel (`ThreadPoolExecutor`) **Orchestrator–Worker** pipelines, retry loops, API fallback chains, and **Human-in-the-Loop (HITL)** email approval. |

## Prerequisites

- **Environment:** Google Colab (uses `google.colab.userdata` and `google.colab.files`) or a local Python 3.10+ environment.
- **API Keys:**
  - `OPENAI_API_KEY` (stored in Colab Secrets for the OpenAI, LangChain, MCP, and ReAct notebooks)
  - Google Gemini API key (configured in `Untitled39.ipynb`)

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Zoco03/Agentic-AI.git](https://github.com/Zoco03/Agentic-AI.git)
   cd Agentic-AI
   ```

2. **Open in Google Colab (Recommended):**
   - Upload any `.ipynb` file to [Google Colab](https://colab.research.google.com/) or open it directly from GitHub.
   - Add `OPENAI_API_KEY` in the **Secrets** (key icon) sidebar in Colab.
   - Run the cells sequentially—each notebook includes inline `!pip install` commands for its dependencies.

3. **Running Locally (Optional):**
   Install the combined dependencies across all notebooks:
   ```bash
   pip install openai langchain langchain-openai "mcp<2" google-generativeai pandas openpyxl reportlab requests jupyter
   ```
   *(Note: If running outside Google Colab, replace `userdata.get("OPENAI_API_KEY")` with `os.getenv("OPENAI_API_KEY")` and swap `files.upload()` / `files.download()` for local file paths.)*

## End-to-End Capstone Mini-Projects Included

- **Interactive Weather & Outfit Assistant** (`langchain_agents.ipynb`): Geocodes user-queried cities via Open-Meteo, fetches live temperature, humidity, and wind speed, and advises on clothing.
- **Automated Student Performance Report Generator** (`MCP.ipynb`): Ingests a `.csv` or `.xlsx` roster (`Student_ID`, `Name`, `Course`, `Marks`, `Attendance`), serves records via dynamic `college://students/{student_id}` MCP resources, generates grounded AI assessments, renders styled A4 PDFs with `ReportLab`, and exports `All_Student_Reports.zip`.
- **Parallel Workshop Content Orchestrator** (`ReACT_Tool_Calling_IITB_2026 (1).ipynb`): Uses `ThreadPoolExecutor` to concurrently dispatch presentation, Python code, and student exercise generation to specialized worker agents with fault isolation.[cite: 1, 2, 3, 4, 5]
