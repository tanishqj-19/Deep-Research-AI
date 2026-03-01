# Deep Research Agent System

A multi-agent research pipeline that plans web searches, executes them in parallel, synthesizes findings into a long-form report, and emails the result through SendGrid, with a Gradio UI for interactive use.

## Project Name

**Deep Research Agent System**

## What This Project Does

This project takes a user query and runs a staged AI workflow:

1. Plans the best web searches for the query.
2. Executes those searches concurrently.
3. Synthesizes search summaries into a detailed markdown report.
4. Converts and sends the report as an HTML email.
5. Streams status updates (and final report) back to the UI.

## Core Capabilities

- Multi-agent orchestration with explicit role separation.
- Structured outputs using Pydantic models.
- Parallelized search execution with `asyncio`.
- Built-in web search tool usage for retrieval.
- Report generation with follow-up research suggestions.
- Email delivery integration via SendGrid.
- Trace URL emission for observability/debugging in OpenAI traces.

## High-Level Architecture

```mermaid
flowchart TD
    A[User Query in Gradio UI] --> B[ResearchManager.run]
    B --> C[PlannerAgent]
    C --> D[WebSearchPlan searches]
    D --> E[Parallel Search Tasks]
    E --> F[Search Agent + WebSearchTool]
    F --> G[Search Summaries]
    G --> H[WriterAgent]
    H --> I[ReportData: summary/report/followups]
    I --> J[Email Agent]
    J --> K[SendGrid function_tool]
    I --> L[Markdown streamed to UI]
    B --> M[OpenAI Trace Link]
```

## Sequence of Execution

1. `deep_research.py` starts the Gradio app and loads environment variables.
2. User submits a research query.
3. `ResearchManager.run(query)` starts a trace and yields a trace link.
4. `plan_searches()` invokes `planner_agent` and receives a typed `WebSearchPlan`.
5. `perform_searches()` launches one async task per planned search.
6. Each task calls `search()` which runs `search_agent` with web search tool access.
7. Completed summaries are aggregated into a `list[str]`.
8. `write_report()` runs `writer_agent` and gets `ReportData`.
9. `send_email()` runs `email_agent`, which calls `send_email()` tool (SendGrid API).
10. Status messages and final markdown report are streamed back to Gradio output.

## Repository Structure

```text
deep_research/
├── deep_research.py      # Gradio entrypoint and async streaming hook
├── research_manager.py   # Orchestration layer and pipeline control flow
├── planner_agent.py      # Search planning agent + plan schemas
├── search_agent.py       # Web-search summarization agent
├── writer_agent.py       # Long-form report generation agent + schema
├── email_agent.py        # Email agent + SendGrid function tool
└── README.md             # Project documentation
```

## Module-by-Module Detail

### 1) `deep_research.py`

- Loads `.env` via `load_dotenv(override=True)`.
- Defines async generator `run(query: str)` that relays chunks from `ResearchManager`.
- Builds Gradio Blocks UI:
  - Title markdown (`# Deep Research`)
  - Input textbox
  - Run button
  - Markdown output panel
- Binds both button click and Enter submit to same async function.
- Launches app with `inbrowser=True`.

### 2) `research_manager.py`

Main orchestrator class: `ResearchManager`.

- `run(query)`:
  - Creates a trace id (`gen_trace_id()`).
  - Opens a trace context (`trace(...)`).
  - Streams user-facing progress updates.
  - Calls each stage in order: plan -> search -> write -> email.
  - Streams `report.markdown_report` as final output.
- `plan_searches(query)`:
  - Calls `Runner.run(planner_agent, ...)`.
  - Returns `WebSearchPlan`.
- `perform_searches(search_plan)`:
  - Creates async tasks for each `WebSearchItem`.
  - Uses `asyncio.as_completed()` for incremental completion.
  - Aggregates successful results.
- `search(item)`:
  - Calls `Runner.run(search_agent, ...)`.
  - Returns summary text.
  - Swallows exceptions and returns `None` on failure.
- `write_report(query, search_results)`:
  - Calls `Runner.run(writer_agent, ...)`.
  - Returns `ReportData`.
- `send_email(report)`:
  - Calls `Runner.run(email_agent, report.markdown_report)`.
  - Triggers actual email sending via tool call.

### 3) `planner_agent.py`

- Declares `HOW_MANY_SEARCHES = 5`.
- Defines typed schemas:
  - `WebSearchItem` with `reason` and `query`.
  - `WebSearchPlan` with `searches: list[WebSearchItem]`.
- Configures `planner_agent`:
  - Model: `gpt-4o-mini`
  - Output type: `WebSearchPlan`
  - Responsibility: generate high-value search plan.

### 4) `search_agent.py`

- Configures `search_agent` with:
  - Instructions to produce concise summaries.
  - `WebSearchTool(search_context_size="low")`.
  - `ModelSettings(tool_choice="required")` to force tool use.
  - Model: `gpt-4o-mini`.
- Output is plain text summary per search term.

### 5) `writer_agent.py`

- Defines `ReportData` schema:
  - `short_summary: str`
  - `markdown_report: str`
  - `follow_up_questions: list[str]`
- Configures `writer_agent`:
  - Model: `gpt-4o-mini`
  - Typed output: `ReportData`
  - Responsibility: produce detailed markdown report (target: long-form).

### 6) `email_agent.py`

- Defines `send_email(subject, html_body)` tool with `@function_tool`.
- Uses SendGrid client with `SENDGRID_API_KEY`.
- Constructs and sends HTML email payload.
- `email_agent` is configured to:
  - Receive detailed report text.
  - Produce formatted HTML email.
  - Call tool exactly once to send.

## Data Contracts and Interfaces

### `WebSearchItem`

- `reason`: why search is needed.
- `query`: concrete search term.

### `WebSearchPlan`

- `searches`: list of `WebSearchItem`.

### `ReportData`

- `short_summary`: quick executive summary.
- `markdown_report`: full report content.
- `follow_up_questions`: next-step research prompts.

## Async and Concurrency Model

- Pipeline orchestration is asynchronous end-to-end.
- Search stage is parallelized:
  - One task per planned search.
  - Results are processed as tasks complete.
- UI receives streamed chunks through async generator yielding intermediate states.

## Observability and Tracing

- Each run generates a trace id with a URL:
  - `https://platform.openai.com/traces/trace?trace_id=...`
- Helpful for:
  - Prompt debugging
  - Tool invocation visibility
  - Stage timing and output inspection


## Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
SENDGRID_API_KEY=your_sendgrid_api_key
FROM_EMAIL = your_senders_email or domain
TO_EMAIL = your_recipients_email
```

## Installation

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install requirements.tx
```

## Run the Project

```bash
python deep_research.py
```

Then open the local Gradio URL in browser, submit a research query, and wait for streamed updates.

## Configuration Points

- Number of searches: edit `HOW_MANY_SEARCHES` in `planner_agent.py`.
- Search context size: adjust `search_context_size` in `search_agent.py`.
- Agent models: change `model="gpt-4o-mini"` in each agent file.
- Email sender/recipient:
  - Update hardcoded addresses in `email_agent.py`.
  - Use a verified sender in SendGrid.


## Security and Secrets Guidance

- Never commit `.env` or API keys.
- Restrict SendGrid API key permissions to minimum required scope.
- Validate any model-generated HTML before sending in production environments.
- Use separate keys/accounts for development vs production.


## Example Usage Flow

1. User asks: "Research electric vehicle battery recycling economics in the US."
2. Planner creates 5 targeted web queries.
3. Search agent runs all 5 queries and summarizes each.
4. Writer produces 1000+ word markdown report + follow-ups.
5. Email agent sends formatted HTML summary/report.
6. UI shows progress updates and final markdown.

