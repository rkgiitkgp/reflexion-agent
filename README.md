# v2 Reflexion Agent

## Overview
This project implements an advanced agentic system using the **Reflexion** architectural pattern. Built with **LangGraph**, **LangChain**, and **OpenAI**, the agent continuously drafts, critiques, and refines its answers through an iterative process of self-reflection and dynamic web research via **Tavily**.

## Features
- **Reflexion Pattern:** The agent generates an initial draft, critically reflects on missing or superfluous information, and revises its output.
- **Dynamic Research:** Uses `TavilySearch` to perform real-time web searches based on self-generated search queries arising from its critique.
- **Structured Outputs:** Enforces typed Pydantic models to construct highly structured tool calls orchestrating the answer, reflection, generated search queries, and references.
- **LangGraph Integration:** Employs a stateful graph architecture to manage the flow between drafting, tool execution, and revision.

## Architecture
The application flow is orchestrated by LangGraph (`main.py`):
1. **Draft Node:** The `first_responder` generates an initial draft (~250-word answer) along with a self-reflection (critique) and suggested search queries.
2. **Execute Tools Node:** The `execute_tool` node invokes `TavilySearch` to perform searches with the suggested queries to fetch real-world context.
3. **Revise Node:** The `revisor` uses the original draft, the critique, and the newly gathered information from Tavily to create a revised, polished answer with citations.
4. **Event Loop:** The process loops up to a predefined limit (`MAX_ITERATIONS = 2`), progressively refining the response in each cycle before yielding the final answer.

## Prerequisites
- Python (managed via `uv`)
- [uv](https://github.com/astral-sh/uv) (Fast Python package and project manager)
- API Keys:
  - `OPENAI_API_KEY`: For OpenAI model access (`gpt-4o-mini`).
  - `TAVILY_API_KEY`: For Tavily search engine capabilities.

## Setup Instructions

1. **Navigate to the project directory:**
   ```bash
   cd v2_reflexion-agent
   ```

2. **Install dependencies:**
   To synchronize your virtual environment using `uv`, run:
   ```bash
   uv sync
   ```

3. **Set up Environment Variables:**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   OPENAI_API_KEY="your_openai_api_key_here"
   TAVILY_API_KEY="your_tavily_api_key_here"
   ```

## Usage
Run the main script to start the agent:
```bash
uv run python main.py
```

The script is currently configured to research the problem domain of "AI-Powered SOC / autonomous soc", evaluating startups that operate within this space. You can customize the initial query within the `main()` function in `main.py`.

## Project Structure
- `main.py`: Graph definition and main execution logic loop for the LangGraph agent.
- `chain.py`: Prompt definitions, components, and LLM setup for the `first_responder` and `revisor` actors.
- `schema.py`: Pydantic models (`AnswerQuestion`, `ReviseAnswer`, `Reflection`) defining the strict schema to guide the agent outputs.
- `tool_executor.py`: LangGraph `ToolNode` logic responsible for dispatching searches to Tavily.
