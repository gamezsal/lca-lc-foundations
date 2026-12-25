# 🔗 Introduction to LangChain - Python

## Introduction

Welcome to LangChain Academy's **Introduction to LangChain** course!

This repository is the companion to the course located [HERE](https://academy.langchain.com/courses/foundation-introduction-to-langchain-python).

---

## 🚀 Setup

### Prerequisites

- The [Chrome](https://www.google.com/chrome/) browser is recommended
- [git](https://git-scm.com/install/) is recommended
- A package/project manager: [uv](https://docs.astral.sh/uv/) (recommended) or [pip](https://pypi.org/project/pip/)
- note: `uv` is also required in Module 2, Lesson 1 to run the MCP server with `uvx`
- The course requires Python >=3.12, <3.14. If you use `uv`, it will take care of this for you.

### Installation

Download the course repository
```bash
# Clone the repo
git clone --depth 1 [https://github.com/langchain-ai/lca-lc-foundations.git](https://github.com/langchain-ai/lca-lc-foundations.git)
cd lca-lc-foundations
```

---

### Module 1: Create Agent

- [x] Foundational models
- [x] Tools
- [x] Short-Term Memory
- [x] Multimodal Messages
- [x] Project: Personal Chef (`notebooks/module-1/1.5_personal_chef.ipynb` & `1.5_personal_chef.py`)

#### Local Changes (`langgraph.json` & `1.5_personal_chef.py`)
- **`notebooks/module-1/1.5_personal_chef.py`:** Switched to **Google Gemini (`gemini-3.1-flash-lite`)** via `ChatGoogleGenerativeAI` and removed the manual `InMemorySaver()` checkpointer so LangGraph Server handles persistence automatically in Studio.


![Personal Chef Agent running in LangSmith Studio](./notebooks/module-1/resources/langsmith-studio-personal-chef.png)

## Module 2: Advanced Agent

Built and traced multi-tool, stateful, and multi-agent workflows in Python using **LangChain**, **LangGraph**, **Gemini (`gemini-3.1-flash-lite`)**, and **LangSmith** observability.

### Highlights & Notebooks
* **`2.1_mcp.ipynb`** — Connected local `stdio`, time, and remote `streamable_http` MCP servers (`Lumify` with Bearer auth from `.env`).
* **`2.2_runtime_context.ipynb`** — Passed typed runtime context (`ColourContext`) into agent tools using `ToolRuntime`.
* **`2.2_state.ipynb`** — Read and updated custom `AgentState` (`CustomState`) across turns with `InMemorySaver` and `Command`.
* **`2.3_multi_agent.ipynb`** — Wrapped specialized math subagents as callable tools for a coordinating `main_agent`.
* **`2.4_wedding_planners.ipynb`** — End-to-end multi-agent wedding coordinator (`London → Paris`, `100` guests, `jazz`) delegating in parallel to:
  * **Travel Agent** (`web_search` via Tavily, replacing the unavailable Kiwi MCP endpoint)
  * **Venue Agent** (`web_search` via Tavily)
  * **Playlist Agent** (`query_playlist_db` against SQLite `Chinook.db`)

### LangSmith Trace — Multi-Agent Wedding Orchestration
Coordinator updates shared `WeddingState` first, then fans out to all three subagents (`search_flights`, `search_venues`, `suggest_playlist`) 

![LangSmith Multi-Agent Wedding Orchestration](./notebooks/module-1/resources/langsmith-multiagent-wedding-orchestration.png)

## Module 3: Production-Ready Agent

Built and traced production-ready agent workflows with middleware, human-in-the-loop approvals, dynamic runtime adaptation, and **Google Gemini (`gemini-3.1-flash-lite` & `gemini-3.8-flash`)** via **LangChain**, **LangGraph**, and **LangSmith** observability.

### Highlights & Notebooks
* **`3.2_managing_messages-gemini.ipynb`** — Managed long conversation histories using `SummarizationMiddleware` (token-triggered summarization) and `@before_agent` trimming with `RemoveMessage` (`google_genai:gemini-3.1-flash-lite`).
* **`3.3_hitl-gemini.ipynb`** — Implemented human-in-the-loop execution pauses for **Approve**, **Reject**, and **Edit** workflows using `HumanInTheLoopMiddleware` and `Command(resume=...)`.
* **`3.4_dynamic_models-gemini.ipynb`** — Dynamically switched between `gemini-3.1-flash-lite` (short conversations) and `gemini-3.8-flash` (when `message_count > 10`) using `@wrap_model_call`.
* **`3.4_dynamic_prompts-gemini.ipynb`** — Adapted system prompts at runtime based on typed `LanguageContext` using `@dynamic_prompt`.
* **`3.4_dynamic_tools-gemini.ipynb`** — Dynamically filtered available tools (`web_search` vs. `sql_query`) based on `UserRole` runtime context via `@wrap_model_call`.
* **`3.5_email_agent-gemini.ipynb` & `3.5_email_agent-gemini.py`** — End-to-end authenticated Email Assistant combining:
  * **Authentication Gate** (`authenticate` tool updating `AuthenticatedState` via `Command`)
  * **Dynamic Tools & Prompts** (unlocking `check_inbox` and `send_email` only after authentication)
  * **Human-in-the-Loop Approval** (interrupting on `send_email` before sending)

### LangSmith Trace — Dynamic Agents Middleware Tool Calling
Dynamic middleware intercepting model calls to swap models, system prompts, and role-based tools at runtime.

![LangSmith Dynamic Agents Middleware Tool Calling](./notebooks/module-1/resources/langsmith-dymanic-agents-middleware-tool-calling.png)

### LangSmith Trace — Email Agent Project (Middleware & Tool Calling)
Full authenticated flow showing login, inbox check, draft generation, and human-in-the-loop approval before `send_email`.

![LangChain Email Agent with Middleware and Tool Calling](./notebooks/module-3/resources/langchain-email-agent-with-middleware-tool-calling-project.png)
