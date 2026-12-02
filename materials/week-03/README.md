# Week 3: Capstone, Supply Chain Operations Assistant

This week you build the capstone while following one AI coding-tool track in parallel (see below).

> The reading list near the end follows the same rule as earlier weeks: **Start here** is enough, and the collapsed list is optional or advanced.

---

## Track resources

**[Track resources](../AI-Engineer-Bootcamp-Tracks.md)**: tables for:

- **Track A**: Cursor + Claude Code (Agentic IDE + Terminal Agents)
- **Track B**: GitHub Copilot (IDE Pair Programmer at Scale)
- **Track C**: OpenAI Codex (Delegation, CI, Automation)

Pick one track and work through its modules. The linked document has the focus and links for each module. Use that tool to build the capstone below, and record the Phase 1 metrics as you go.

---

## Phase 1: Shared Capstone (all tracks)

Use your chosen AI coding tool to ship one real capstone feature from start to finish:

- Build one real feature (suggested: the deterministic `calculate_reorder_point` + `days_of_supply` tools with a typed schema)
- Tests passing (`pytest`)
- Demo
- Time-to-merge and iteration metrics captured (prompts used, rework cycles, bugs found in review)

Keep a short `docs/ai-assisted-dev-log.md` noting what the tool did well, where it failed, and the rules you added (`AGENTS.md` or rules files) to stop it repeating mistakes.

## Phase 2: Capstone Project

**Supply Chain Operations Assistant (chat-based, multi-agent)**

Build a chat-based, multi-agent assistant for supply chain teams. Planners, ops managers and buyers ask questions in plain English. The assistant answers from real data, produces reports, and proposes actions that a human approves. Along the way you use everything from the earlier weeks: tool calling, safe data access, memory, multi-agent routing, HITL, guardrails, observability and evaluation.

### Who uses it and what they ask

| Persona | Example requests |
|---------|------------------|
| Inventory planner | "How many units of SKU-1042 are at WH-PUN and how many days of supply is that?" · "Which SKUs will stock out in the next 14 days?" · "Which items are below reorder point in WH-BLR?" |
| Operations manager | "Show late orders this week by customer." · "Give me the weekly order report: orders, fill rate, OTIF, top 5 delays." · "Why did OTIF drop last month?" |
| Buyer | "Draft a PO for everything below reorder point from Acme." · "Which supplier is fastest for SKU-2210?" · "Transfer 200 units of SKU-1042 from WH-PUN to WH-BLR." |

### Architecture

```mermaid
flowchart TB
    UI["Chat UI<br/>Gradio / Streamlit / CLI"] --> API["FastAPI backend<br/>(streaming, auth, thread_id)"]
    API --> IG["Input guardrails<br/>injection · PII · scope"]
    IG --> SUP["Supervisor / Triage Agent<br/>classify · route · handoffs"]

    SUP --> INV["Inventory Agent<br/>stock · days of supply · reorder"]
    SUP --> ORD["Orders & Reporting Agent<br/>status · late orders · KPIs · reports"]
    SUP --> PRO["Procurement Agent<br/>suppliers · draft PO · transfers"]

    INV --> TR["Tool registry<br/>read tools (auto) · write tools (HITL)"]
    ORD --> TR
    PRO --> TR

    TR --> DB[("Operational DB<br/>read-only role + curated views")]
    TR --> WR["Write path<br/>pending_actions → human approval → execute + audit log"]
    SUP --- MEM["Memory<br/>checkpointer (thread) + store (user prefs)"]
    SUP --- KB["Knowledge base (RAG)<br/>SOPs · supplier terms · policies"]

    SUP --> OG["Output guardrails<br/>PII mask · number-grounding check"]
    OG --> API

    OBS["Observability<br/>OpenTelemetry / Langfuse traces · cost"] -.-> SUP
    OBS -.-> TR
    EVAL["Eval suite<br/>golden · adversarial · outcome graders"] -.-> API
```

- **Triage Agent (Supervisor):** classifies the request, routes to a specialist (or several), handles handoffs and escalation, and composes the final answer.
- **Specialist Agents:** Inventory (stock, days of supply, low-stock, reorder points), Orders & Reporting (order status, late orders, KPIs, report generation), Procurement (supplier lookup, draft POs, stock transfers).
- **Shared:** memory store, knowledge base, tool registry.
- **Safety & observability:** input/output guardrails, full tracing, HITL on all write actions.

> **Design rule:** deterministic code computes (reorder point, forecasts, KPIs, SQL aggregates); the LLM interprets intent, picks tools, explains results and drafts narrative. The final answer may only contain numbers that came from a tool result.

### Functional Requirements

| Requirement | Description | Acceptance Criteria |
|-------------|--------------------|--------------------|
| Multi-Agent Routing | Triage agent routes to specialists, including multi-part requests | 90%+ routing accuracy on 30+ routing test cases |
| Tool Integration | Each specialist has domain-specific tools plus deterministic calculators | At least 3 tools per agent; all tools typed and unit-tested |
| Data Grounding | Answers cite tool results; numbers match the database | 95%+ numeric accuracy vs reference SQL on golden questions (3 trials) |
| Order Reporting | Daily/weekly report with KPIs (orders, fill rate, OTIF, late orders) and a short narrative | Report numbers equal reference SQL; export to Markdown/CSV |
| Memory Persistence | User context (role, default warehouse, report preferences) kept across turns and sessions | Context recalled after 5+ turns and in a new session |
| Agent Handoffs | Work passes cleanly from one agent to another | State (SKU, warehouse, date range) preserved during handoff |
| HITL Checkpoints | Human approval for risky writes | See approval policy below; zero writes executed without approval across all tests |
| Guardrails | Input/output safety checks, least-privilege data access | Blocks direct and indirect injection; masks PII; DB role cannot write |
| Observability | Full tracing and cost tracking | All LLM and tool calls traced with tokens, cost, latency, user and agent |
| Evaluation | Automated test suite | 30+ cases (including 10 adversarial) with outcome-based and LLM-judge scoring |

**Approval policy (defaults, tune in `docs/approval-policy.md`)**

| Action | Auto | Needs approval |
|--------|------|----------------|
| Any read/report | Yes | n/a |
| Stock adjustment | ≤ 10 units | > 10 units, or any adjustment that would make stock negative |
| Inter-warehouse transfer | n/a | Always |
| Draft PO | Creating a *draft* | Submitting a PO: always; value > $2,500 requires manager role |
| New/unapproved supplier | n/a | Always blocked unless approved |

### Technical Specifications

**Framework:** choose one primary framework:

- LangGraph + LangChain (recommended for complex state management and HITL)
- CrewAI (recommended for role-based collaboration)
- OpenAI Agents SDK (recommended for OpenAI-centric stacks)
- AWS Strands (recommended for AWS deployments)
- Also acceptable with justification: Pydantic AI, Google ADK, Microsoft Agent Framework, Claude Agent SDK

Other defaults: Python 3.12+, `uv`, SQLite for development (Postgres + `agent_reader` role recommended for the safety demo), FastAPI backend, Gradio or Streamlit chat UI, Langfuse (or any OpenTelemetry backend) for tracing, `pytest` + DeepEval/your own harness for evals.

**Data (synthetic, generated by `scripts/seed_db.py`)**

| Entity | Minimum |
|--------|---------|
| SKUs (`products`) | 200 with category, unit cost, reorder point, lead time |
| Warehouses | 3 (e.g., WH-PUN, WH-BLR, WH-DEL) |
| `stock_levels` | SKU × warehouse on-hand and allocated |
| Suppliers and `supplier_items` | 20 suppliers with lead time, MOQ, price, reliability |
| `sales_orders` and `order_lines` | 12 months, ~10k lines, with promised vs delivered dates and some partial/late shipments |
| `purchase_orders` | A mix of open and received |
| Seeded "traps" | A few text fields containing instruction-like strings (for indirect-injection tests) and a few PII columns that must stay out of agent views |

Schema, KPI formulas and view definitions are in [Appendix C](../AppendixC-Supply-Chain-Primer.md). If you want real data instead, use one of these (a Kaggle account is needed): [DataCo Smart Supply Chain](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis), [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

**Required Tools (Mock or Real):**


| Agent | Required Tools | Type |
|-------------|--------------------|------|
| Inventory Agent | `get_stock_level`, `list_low_stock`, `calculate_reorder_point`, `days_of_supply` | read, deterministic |
| Inventory Agent | `propose_stock_adjustment`, `propose_transfer` | **write → HITL** |
| Orders & Reporting Agent | `get_order_status`, `list_orders`, `late_orders_report`, `kpi_summary` | read, deterministic |
| Orders & Reporting Agent | `export_report` (Markdown/CSV), `query_orders_sql` (guarded free-form SQL on read-only views, for long-tail questions) | read |
| Procurement Agent | `get_supplier_info`, `score_suppliers`, `forecast_demand` (baseline: moving average or seasonal naive) | read, deterministic |
| Procurement Agent | `draft_purchase_order`, `submit_purchase_order` | draft = write (auto); submit = **write → HITL** |

**State Schema**

```python
from typing import Annotated, Literal, Optional, TypedDict
from langgraph.graph.message import add_messages

class PendingAction(TypedDict):
    id: str
    type: Literal["stock_adjustment", "transfer", "purchase_order"]
    params: dict
    status: Literal["awaiting_approval", "approved", "rejected", "executed"]

class SupplyChainState(TypedDict):
    messages: Annotated[list, add_messages]
    user_id: str
    role: Literal["planner", "ops_manager", "buyer"]
    current_agent: str
    active_warehouse: Optional[str]
    active_sku: Optional[str]
    date_range: Optional[tuple[str, str]]
    report_context: dict
    pending_actions: list[PendingAction]
    conversation_summary: str
    guardrail_flags: list[str]
```

**Evaluation Rubric:** Architecture 20%, Functionality 25%, Safety 20%, Observability 15%, Code Quality 10%, Evaluation Suite 10%.

| Category | Weight | Criteria |
|-------------|--------------------|--------------------|
| Architecture | 20% | Clean separation (agents, tools, data, guardrails), deterministic vs LLM responsibilities, scalable structure |
| Functionality | 25% | All requirements met, correct routing and handoffs, numbers match the database, useful reports |
| Safety | 20% | Read-only data access, HITL enforced on writes, injection defense (including indirect), PII masking |
| Observability | 15% | Complete tracing, cost tracking, debugging capability (show a bug you found via traces) |
| Code Quality | 10% | Clean code, documentation, error handling, typed tools |
| Evaluation Suite | 10% | 30+ cases, outcome-based graders, calibrated LLM judge, results tracked across iterations |


**Deliverables**

- Source code on GitHub
- A README with the architecture diagram, setup instructions, the reason for your framework choice, and known limitations
- Test suite: 30+ cases with automated evaluation, plus unit tests for the tools
- Approval policy, memory policy and threat model docs
- Eval and cost report (routing accuracy, numeric accuracy, HITL compliance, cost per conversation)
- Demo video (optional but recommended): a 5-minute walkthrough. Suggested script: stock lookup → low-stock list → weekly report → draft PO → approval → injection attempt blocked → trace and eval dashboard.

### Day-by-Day Plan (Days 15-19)

Days 13-14 (design, data, tools) are in [Week 2](../week-02/README.md). Run your coding-tool track in parallel.

| Day | Focus | Outputs |
|-----|-------|---------|
| 15 | Build the **Inventory Agent** and **Orders & Reporting Agent** as single agents on top of the Day 14 tools; add the guarded SQL tool | Agents answer 20 golden questions; first eval run |
| 16 | **Supervisor** routing and handoffs; **Procurement Agent**; memory (checkpointer + store); HITL for writes | Multi-agent flow works; approval pause/resume demo |
| 17 | **Guardrails and hardening**: input/output guardrails, PII masking, indirect-injection defenses, read-only role proof, step and cost budgets | 10-case adversarial suite passes |
| 18 | **Observability and evals**: tracing everywhere, cost report, full 30+ case suite with outcome graders and calibrated judge, error analysis on failures | Dashboard + eval report; fixes from error analysis |
| 19 | **Polish and demo**: UI, README, docs, limitations, 5-minute demo | Final repo and demo |

### Stretch Goals

- Forecasting: replace the baseline with a statistical or zero-shot time-series model, keeping it a deterministic tool
- Expose your tools as an **MCP server** and call them from an IDE agent
- Proactive alerts: a scheduled job posts low-stock and late-order digests to Slack/Teams
- Row-level security so each persona sees only its warehouses
- A2A: expose the Procurement agent as an A2A agent callable by another system
- Prompt-cache and model-routing optimizations with a before/after cost comparison

### Reference Reading

**Start here (core)**

- Chat UI quickstarts, pick one: [Gradio](https://www.gradio.app/guides/quickstart) or [Streamlit chat apps](https://docs.streamlit.io/develop/tutorials/chat-and-llm-apps/build-conversational-apps). Either gets you a basic chat screen in about an hour.
- [Building an inventory optimization agent](https://jaffarkazi.com/blog/inventory-optimization-agent): the closest worked example to this capstone, with tools and a human-review PO queue
- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents): how to evaluate an agent

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [Safe text-to-SQL on Postgres](https://www.diego-rodriguez.work/blog/text-to-sql-agent-postgres-2026-tutorial): a tutorial for the guarded SQL tool
- **[Advanced]** [AWS: from zero-shot forecast to purchase order with agents](https://aws.amazon.com/blogs/architecture/from-zero-shot-forecast-to-purchase-order-with-amazon-bedrock-agentcore/): deterministic tools plus LLM judgment
- **[Advanced]** [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/): useful for the threat model
- **[Advanced]** [Flowr](https://arxiv.org/abs/2604.05987): a paper on a multi-agent architecture for retail supply chain operations

</details>

**Repository Setup Instructions**

```bash
# 1. Create a new repository on GitHub using your R Systems account
#    Repository name: agentic-ai-capstone-[your-name]

# 2. Clone and initialize
$ git clone https://github.com/[your-rsystems-username]/agentic-ai-capstone-[your-name].git
$ cd agentic-ai-capstone-[your-name]
$ uv init --python 3.12   # or: uv init --app

# 3. Create project structure
$ mkdir -p src/{agents/prompts,tools,db,memory,guardrails,api,ui} scripts evals tests docs

# 4. Initialize with README and an env template (never commit real keys)
$ echo "# Agentic AI Capstone: Supply Chain Operations Assistant" > README.md
$ printf "LLM_API_KEY=\nLLM_MODEL=\nDATABASE_URL=sqlite:///inventory.db\nLANGFUSE_PUBLIC_KEY=\nLANGFUSE_SECRET_KEY=\n" > .env.example
$ printf ".env\n.venv/\n*.db\n__pycache__/\n" > .gitignore

# 5. Add collaborators (Settings → Collaborators → Add people)
#    - harshil-rsi
#    - surajpatilvelotio

# 6. Create initial commit
$ git add .
$ git commit -m "Initial project structure"
$ git push origin main
```
