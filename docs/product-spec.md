# MoatMind V1 Product Specification

## Status

Draft awaiting final implementation approval.

## Purpose

MoatMind is a local, single-user financial research workspace for long-term investing. It interprets conversational requests, answers ordinary questions directly, and proposes specialized multi-agent research workflows when financial analysis is appropriate.

The product produces research recommendations but cannot place, submit, or execute orders.

## Primary User

A single local user researching US equities, A-shares, and crypto assets with a long-term, fundamentals-first investment style.

## Interaction Model

### Ordinary conversation

Messages that do not require a financial workflow are answered by a general assistant.

### Workflow routing

A low-cost, fast model classifies messages into ordinary conversation or a possible Research Run. A workflow route contains:

- Up to three candidate Workflow Presets
- A recommended candidate
- Confidence for each candidate
- A concise routing rationale
- Extracted workflow variables
- Missing required variables

The router prefers fundamental research for broad requests such as "analyze Apple." Technical analysis is preferred only when the request explicitly concerns topics such as price action, trends, support, resistance, chart patterns, or technical indicators.

### Run Proposal

No workflow starts automatically. Every proposed workflow is presented for approval, even when routing confidence is high.

Before approval, the user can edit:

- Selected Workflow Preset
- Target asset
- Market
- Timeframe or research horizon
- Whether cached data may be refreshed

If required inputs are missing, the system asks a clarification question before presenting an executable proposal.

### Report follow-up

Questions about a completed Research Run are answered from its saved Task Reports and final report without rerunning the workflow. The answer identifies the report and data timestamp it relies on.

A new Run Proposal is created only when the user explicitly requests a refresh, rerun, or new analysis that requires current data.

## Initial Workflow Presets

V1 supports these five presets:

1. `fundamental_research_team`
2. `technical_analysis_panel`
3. `investment_committee`
4. `risk_committee`
5. `macro_strategy_forum`

The YAML files define specialist Agents, prompts, required tools and skills, task dependencies, workflow variables, and final aggregation tasks.

The runtime must validate each YAML file before execution. The project does not reuse Vibe-Trading implementation code. Required tools are reimplemented against real data sources and exposed through OpenAI Agents SDK tools.

V1 does not promise a complete recreation of every Vibe-Trading tool. A missing capability must be reported explicitly and must never be replaced by invented data.

## Workflow Runtime

### Orchestration

- The backend loads and validates a Workflow Preset.
- Task dependencies form a directed acyclic graph.
- Tasks with satisfied dependencies may execute concurrently.
- Dependent tasks receive the visible outputs of declared upstream tasks.
- Model-private reasoning is never persisted or shown.
- The final workflow output is the output of the terminal aggregation task.

### Queueing

- Multiple Research Runs may be submitted.
- Only one Research Run executes at a time.
- Runs waiting to execute remain queued.
- Independent tasks inside the active Run may execute concurrently.

### Strict failure policy

There are no automatic Agent retries in V1.

If any Agent fails:

- The active Research Run is immediately marked failed.
- Tasks that have not started are cancelled.
- Concurrent tasks still running are cancelled where possible.
- The failing Agent, task, error reason, and timestamps are recorded.
- Outputs completed before the failure remain visible for diagnosis.
- Partial outputs are not presented as a valid research conclusion.

The user can also cancel a queued or active Research Run.

### Progress delivery

The backend publishes Research Run events with Server-Sent Events (SSE). Events cover queue state, task state, visible task output, failure details, completion, cancellation, timing, and token usage. Cancellation commands use regular HTTP endpoints.

## Agents And Models

- Router and lightweight classification use a configurable low-cost, fast model.
- Research Agents use a configurable stronger model.
- Model identifiers are environment configuration rather than hard-coded product assumptions.
- V1 does not enforce a token or monetary budget.
- The UI reports actual request and token usage after calls complete.

## Data And Evidence

### Markets

V1 serves:

- US equities
- A-shares
- Crypto assets

The system does not require real-time data. Delayed data is acceptable for the long-term research use case, but every output must make data recency visible.

### Default sources

Free sources are the default, with extension points for optional paid APIs:

- Yahoo Finance for market prices and basic public asset information
- SEC EDGAR for US company filings
- AkShare public interfaces for A-share data
- CoinGecko and public exchange market APIs for crypto data
- FRED for macroeconomic series

### Local calculations

Required analytics are implemented locally from retrieved source data where applicable, including:

- Returns
- Technical indicators
- Realized volatility
- Value at Risk
- Conditional Value at Risk
- Maximum drawdown
- Other workflow-specific deterministic calculations added during implementation

### Evidence rules

Every material factual claim and numeric conclusion must identify:

- Source name
- Source URL or stable source identifier
- Retrieval timestamp
- Relevant observation period
- Tool or calculation that produced the value

Untraceable data cannot support a conclusion. Reports contain a data-gap section when required evidence is unavailable.

When data is missing, the system does not estimate unsupported numbers. It may offer to continue with explicitly labeled qualitative analysis when doing so remains meaningful.

### Caching

Data is cached by type. Market prices use a shorter cache duration than filings and macroeconomic releases. A Run Proposal allows the user to request a refresh. Cache policy is configurable and optimized for long-term analysis rather than real-time trading.

## Persistence

### Conversation state

OpenAI Agents SDK `AdvancedSQLiteSession` persists conversation history, message structure, tool usage, and per-turn usage. The application explicitly calls `store_run_usage()` after every SDK Agent run.

### Application state

Application-owned SQLite tables persist:

- Research Conversations
- Workflow Routes
- Clarifications
- Run Proposals
- Research Runs
- Task states
- Task Reports
- Evidence references
- Queue state
- Failure and cancellation details
- Token usage associated with tasks and runs

SDK Session storage is not used as the source of truth for workflow state.

### Investor memory

V1 does not implement an Investor Profile or inferred long-term preference memory. The fundamentals-first routing rule is application configuration, not dynamically learned personal memory.

## Observability

Pydantic Logfire receives complete OpenAI Agents SDK tracing data, including Agent inputs, outputs, and tool calls. The user accepts uploading complete trace content to Logfire.

The SDK default OpenAI trace exporter is disabled or replaced so traces are not duplicated to the OpenAI Trace Dashboard.

Logfire is used for engineering observability. SQLite remains the source of truth for user-visible conversation, workflow, report, and usage data.

## User Interface

### Technology

- React
- Fluent UI
- Responsive desktop and mobile behavior

### Desktop workspace

- Left: Research Conversation navigation
- Center: chat messages, Run Proposals, progress, and final reports
- Right: collapsible DAG inspector

### DAG inspector

The inspector displays:

- Task dependency structure
- Agent and task names
- Queued, running, completed, failed, and cancelled states
- Task duration
- Visible Task Report output
- Input, output, and total token usage
- Failure reason where applicable

The interface does not display hidden chain-of-thought or other private model reasoning.

### Mobile

Conversation and research results remain primary. DAG inspection moves to a dedicated tab or full-screen view instead of compressing three desktop panes into one viewport.

### Required states

The UI includes complete loading, empty, queued, streaming, success, partial diagnostic, failure, and cancellation states.

## API And Deployment

- FastAPI backend
- React frontend
- Local single-user deployment
- No account authentication in V1
- API credentials stored in local environment variables
- API endpoints for conversations, messages, proposals, approvals, runs, cancellation, reports, usage, and SSE events

## Out Of Scope

V1 excludes:

- Automatic or manual order submission
- Brokerage integration
- Automatic execution of high-confidence routes
- Real-time market-data guarantees
- Reuse of Vibe-Trading implementation modules
- Full recreation of all Vibe-Trading tools and skills
- Local trace viewer
- OpenAI Trace Dashboard export
- Investor preference memory
- Multi-user authentication and authorization
- Token or monetary budget enforcement

## Acceptance Criteria

V1 is acceptable when:

1. An ordinary message receives a normal assistant response without starting a Research Run.
2. A financial request produces ranked workflow candidates and an editable Run Proposal.
3. No Research Run starts without explicit approval.
4. Each of the five initial presets loads, validates, and executes through the DAG runtime.
5. Independent tasks run concurrently while dependent tasks wait for declared upstream outputs.
6. Multiple Research Runs queue and execute one at a time.
7. A single Agent failure stops the Run and exposes a concrete failure reason without presenting partial work as valid research.
8. SSE updates the UI throughout queueing and execution.
9. The UI shows the DAG, each Agent state, visible output, duration, and token usage.
10. Conversations and usage persist through `AdvancedSQLiteSession` after an application restart.
11. Workflow state and reports persist in application-owned SQLite tables.
12. Material facts and numeric claims are source-attributed and timestamped.
13. Missing data never results in fabricated numeric output.
14. Follow-up questions can explain saved reports without rerunning a workflow.
15. Complete SDK traces are visible in Logfire.
16. The application works as a responsive local React and FastAPI system.

## Implementation Approval

Implementation begins only after the user explicitly confirms this specification as the shared understanding.
