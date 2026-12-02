# Week 1: LLM Foundations & Core Agentic Patterns

**Theme:** The core patterns behind agents: how LLMs behave, prompting, memory and context, tool calling and MCP, human approval, and your first complete agent.

> New to Python tooling, SQL or LLMs? Do [Week 0](../week-00/README.md) first.

> **Reading the resource lists.** Each day has a short **Start here** list. That is enough to finish the day. The collapsed **Optional and advanced** list has extra reading, tagged **[Optional]** (nice to have) or **[Advanced]** (papers, specs, long videos; skip these the first time through). You never need them to complete a deliverable.

---

## Day 1: Understanding How LLMs Work

**Learning Objectives**

- Understand, at a high level, how LLMs generate text (transformer internals are optional)
- Learn the main inference settings: temperature, top-p, top-k, and the newer reasoning-effort controls
- See why ordinary deterministic testing breaks down with LLMs
- Understand the training lifecycle: pre-training → fine-tuning → RLHF/DPO → reinforcement learning for reasoning
- Estimate token cost and latency for an agent workload

**Core Concepts**


| Concept            | Description                                                | Impact on Agents                                               |
| ------------------ | ---------------------------------------------------------- | -------------------------------------------------------------- |
| Product AI patterns | Assist vs automate, UX flows, failure modes | Keeps you from shipping a flashy demo that fails in real use |
| Temperature        | Controls randomness in token selection (typically 0.0-2.0) | 0.0-0.3 for deterministic tool use; 0.7-1.0 for creative tasks. Some reasoning models fix or ignore it; check the model page |
| Top-p (Nucleus)    | Samples from tokens until cumulative probability threshold | More dynamic diversity than fixed top-k                        |
| Reasoning / thinking models | Models that "think" before answering, with an effort or thinking-budget control | Better at multi-step planning and tool use; costs more tokens and latency. Set the effort level per task instead of prompting "think step by step" |
| Context Window     | Maximum tokens the model can process (input + output)      | As of Dec 2026, flagship models from OpenAI, Anthropic and Google all offer ~1M tokens. A bigger window has a cost: accuracy drops as it fills up ("context rot", see Day 3) |
| Prompt caching     | Reused prompt prefixes are billed at a steep discount      | Keep the system prompt and tool schemas stable and at the front. For agents this is one of the biggest cost savers |
| Pre-training       | Learning patterns from massive text corpora                | Base knowledge and language capabilities                       |
| Fine-tuning        | Adapting to specific tasks/domains                         | Custom agent behaviors; try prompting, RAG and tools first     |
| RLHF               | Aligning outputs with human preferences                    | Safety, helpfulness, instruction-following                      |
| Structured outputs | Model responses constrained to a JSON schema you define    | Reliable parsing, with far fewer validation retries |
| RAG Architecture & Evaluation | Embeddings, retrieval, reranking, Golden sets, regression tests | Grounds answers in your own data, which reduces hallucinations |

**Models at a glance (as of Dec 2026; confirm on the linked pages)**

| Tier | OpenAI | Anthropic | Google | Typical use |
|------|--------|-----------|--------|-------------|
| Flagship | GPT-6.2 Astra (1.05M ctx, $8 / $40 per 1M in/out) | Claude Fable 5.2 (1M ctx, $8 / $40) | Gemini 4 Argon (1M ctx, $4 / $20) | Hard reasoning, long-horizon agents |
| Balanced | GPT-6.2 Sol ($2 / $10) | Claude Sonnet 5.5 ($2 / $10) | Gemini 4 Neon ($3 / $15) | Default for most agent steps |
| Fast / cheap | n/a | Claude Haiku 5.5 (from $0.10 / $0.50) | Gemini 4 Hydrogen ($1.50 / $7.50) | Routing, classification, summarization |

A pattern worth remembering: **send easy steps to cheap models and keep the flagship model for planning and hard reasoning.**

**Hands-On**

- Temperature comparison: run the same prompt at temperatures 0.1, 0.5 and 1.0 (or at two effort levels for a reasoning model), 5 runs each, and note how much the answers vary.
- Token cost calculator: estimate the cost of one prompt and response for a flagship and a cheap model from each provider in the table above. Include cached-input pricing, and model a 5-step agent loop where the context grows at each step.
- Hallucination vs grounding: ask a model for the on-hand quantity of a SKU from your Week 0 `inventory.db`, first with no data and then with the row pasted in. Record both answers.

**Resources**

**Start here (core, beginner-friendly)**

- [OpenAI API concepts](https://developers.openai.com/api/docs/concepts): 15 min. Covers the vocabulary (tokens, context, parameters) you will use all week
- [LLM Parameters Demystified (Cohere, 2022)](https://cohere.com/blog/llm-parameters-best-outputs-language-ai): a 10 min plain-English read on temperature, top-p and top-k. It is old, but the concepts have not changed
- Pricing pages: [OpenAI](https://developers.openai.com/api/docs/pricing), [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [Google Gemini](https://aistudio.google.com/docs/pricing). Bookmark the one you use; the cost calculator needs it.
- [Structured outputs (OpenAI)](https://developers.openai.com/api/docs/guides/structured-outputs): read the intro only; you will use it from Day 2

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [OpenAI production best practices](https://developers.openai.com/api/docs/guides/production-best-practices): useful once you are close to deploying
- **[Optional]** [Andrej Karpathy: Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI): 3.5 h, also listed in Week 0C
- **[Optional]** [Andrej Karpathy: State of GPT](https://www.youtube.com/watch?v=bZQun8Y4L2A): a 2023 talk, older but still a good overview of the training pipeline
- **[Optional]** [FastAPI tutorial](https://fastapi.tiangolo.com/): revisit if you skipped Week 0B
- **[Optional]** [OpenAI retrieval guide](https://developers.openai.com/api/docs/guides/retrieval): a first look at RAG
- **[Advanced]** [Anthropic: Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback): the research paper on training with a written set of principles
- **[Advanced]** [Anthropic: Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval): ways to improve RAG retrieval quality
- **[Advanced]** [Ragas documentation](https://docs.ragas.io/en/stable/): measuring RAG quality

</details>

**Core glossary terms:** Token, Context window, Temperature, Top-p, Embedding, Hallucination, Grounding, Reasoning model, Prompt caching. Definitions are in [Appendix B](../AppendixB-Glossary-of-Key-Terms.md).

**Optional, advanced glossary terms:** Transformer, Attention, BPE tokenization, Softmax and logits, Greedy decoding and beam search, LoRA/QLoRA/PEFT, DPO, Constitutional AI, Context rot.

**Capstone thread:** Pick the three models you will use (cheap router, balanced worker, flagship planner) and record per-1M-token prices in `docs/model-choices.md`.

---

## Day 2: Prompt Engineering for Agents

**Learning Objectives**

- Get comfortable with structured output formats: JSON (with schema enforcement), YAML and TOON
- Understand and implement reasoning patterns (Chain-of-Thought, ReAct, Reflexion), and know when a reasoning model makes them unnecessary
- Write clear system prompts for agent roles
- Validate structured outputs so they are reliable

**Core Prompting Patterns**


| Pattern                | Structure                           | Best For                       |
| ---------------------- | ----------------------------------- | ------------------------------ |
| Zero-shot              | Direct instruction without examples | Simple, well-defined tasks     |
| Few-shot               | 2-5 examples before the task        | Complex formatting, edge cases |
| Chain-of-Thought (CoT) | "Let's think step by step..."       | Math, reasoning, planning on non-reasoning models. With reasoning models, raise the effort setting instead |
| ReAct                  | Thought → Action → Observation loop | Tool-using agents (this is what an agent loop does under the hood) |
| Reflexion              | ReAct + self-critique + memory      | Learning from mistakes         |

**Anatomy of an agent system prompt**

| Section | Example (inventory agent) |
|---------|---------------------------|
| Role and scope | "You are the Inventory Agent. You answer questions about stock levels and replenishment." |
| Tools and when to use them | "Use `get_stock_level` for any quantity. Never state a number you did not get from a tool." |
| Constraints / policy | "Never modify stock. For changes, call `propose_stock_adjustment`, which needs human approval." |
| Output contract | "Return JSON matching `InventoryAnswer`: `answer`, `sources` (tool names), `confidence`." |
| Examples | 2-3 short few-shot Q→tool→answer traces |

Keep the stable parts (role, policy, tool schemas) at the **start** of the prompt for prompt-cache hits, and put user-specific data last.

**Hands-On**

- ReAct simulation: write a prompt that makes the LLM follow the Thought → Action → Observation pattern to solve a multi-step problem (e.g., "Which SKUs at risk of stockout this week, and which supplier has the shortest lead time for each?" using mocked tools).
- Structured output validator: write a prompt that returns JSON and test it on 20 different inputs, measuring the success rate. Add Pydantic validation, then switch to the provider's structured outputs feature and compare.
- TOON experiment: convert a 10-row table (for example low-stock SKUs) to TOON and compare the token count with JSON. TOON helps with uniform lists of objects, not with deeply nested data.

**Resources**

**Start here (core, beginner-friendly)**

- [Prompt Engineering Guide](https://www.promptingguide.ai/): read the Techniques section (zero-shot, few-shot, chain-of-thought)
- [Anthropic prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview): practical, and applies to any model
- [OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs): how to get reliable JSON from a model

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** TOON, a compact data format that saves tokens: [official site](https://toonformat.dev/) and [spec](https://github.com/toon-format/spec)
- **[Optional]** [TOON vs JSON](https://dev.to/akki907/toon-vs-json-the-new-format-designed-for-ai-nk5): a short article
- **[Advanced]** [ReAct: Reasoning + Acting](https://arxiv.org/abs/2210.03629): the paper behind agent loops
- **[Advanced]** [Reflexion](https://arxiv.org/abs/2303.11366): a paper on agents that critique and correct themselves

</details>

**Deliverable:** Documented prompt library with at least 5 reusable prompt templates.

**Capstone thread:** Draft the system prompts for the three capstone specialists (Inventory, Orders & Reporting, Procurement) in `src/agents/prompts/`.

---

## Day 3: Memory, State & Context Engineering

**Learning Objectives**

- Understand memory taxonomy: short-term, long-term, episodic, semantic, procedural
- Implement conversation memory with summarization
- Design state schemas for complex agent workflows
- Use checkpointing so agent runs survive interruptions
- Apply context engineering: keep only the smallest set of high-signal tokens in the window

**Memory Architecture for Agents**


| Memory Type | Persistence    | Use Case                        | Implementation                 |
| ----------- | -------------- | ------------------------------- | ------------------------------ |
| Short-term  | Single session | Current conversation context    | Buffer in context window       |
| Long-term   | Cross-session  | User preferences, learned facts | Vector DB (ChromaDB, pgvector, Pinecone) or a key-value store |
| Episodic    | Cross-session  | Past interaction examples       | Few-shot retrieval             |
| Semantic    | Permanent      | Domain knowledge                | Knowledge graphs, RAG          |
| Procedural  | Evolving       | System prompts, behaviors       | Version-controlled prompts     |

**Two persistence layers in LangGraph:** *checkpointers* save a thread's state (conversation continuity, HITL, time-travel, fault tolerance), and *stores* keep long-term, cross-thread data (preferences, facts). Most apps use both. Use SQLite savers for demos and Postgres for production.

**Context engineering (the successor to "prompt engineering")**

| Technique | What it does | Example |
|-----------|--------------|---------|
| Just-in-time retrieval | Keep IDs/queries in context, load data with tools when needed | Store `sku_list_id`, not 5,000 SKU rows |
| Compaction / summarization | Summarize history near the limit, keep decisions and open items | Summarize at 2,000 tokens (hands-on below) |
| Tool-result clearing | Drop old, bulky tool outputs | Keep "42 low-stock SKUs; list saved as report #17" |
| Structured notes | Persist progress outside the window | `notes.md` or a state field |
| Sub-agents | Delegate to a fresh context, get back a short summary | Reporting sub-agent returns a 5-line digest |

**Hands-On**

- Conversation summarizer: build a chatbot that summarizes its history once it passes 2,000 tokens and keeps the summary as compressed context.
- Vector memory: add long-term memory with ChromaDB or FAISS. Store user facts and retrieve them in later conversations.
- State checkpoint demo: use LangGraph's `SqliteSaver` to build an agent that can be interrupted and resumed with its full state.
- Context budget lab: run one agent loop that dumps a 500-row tool result into the context and another that returns a 10-row summary plus a handle. Compare accuracy and cost.

**Resources**

**Start here (core, beginner-friendly)**

- [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents): why context is limited and how to manage it. A readable overview
- [LangChain short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory): handling chat history in code
- [Chroma getting started](https://docs.trychroma.com/docs/overview/getting-started): your first vector store (about 20 min)

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [LangChain long-term memory](https://docs.langchain.com/oss/python/langchain/long-term-memory): remembering across sessions
- **[Optional]** [LangGraph persistence (checkpointers and stores)](https://docs.langchain.com/oss/python/langgraph/persistence): how LangGraph saves state
- **[Optional]** [OpenAI latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization): making agents faster and cheaper
- **[Advanced]** [Claude Cookbook: context engineering tools](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools): code examples for memory, compaction and clearing old tool results
- **[Advanced]** [CoALA: Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427): a paper on how agent memory can be organised
- **[Advanced]** [pgvector](https://github.com/pgvector/pgvector): vector search inside Postgres

</details>

**Deliverable:** Memory-enabled chatbot that persists user preferences across sessions.

**Capstone thread:** Decide what the capstone remembers per user (default warehouse, preferred report format, role) and what it must *not* (customer PII). Write it down in `docs/memory-policy.md`.

---

## Day 4: Tool Calling, MCP & Safe Data Access

**Learning Objectives**

- Design tool schemas that LLMs can call reliably
- Implement tool calling with OpenAI, Claude, and open-source models
- Handle tool errors with sensible retries
- Know how to handle large toolsets
- Expose tools through MCP and give agents safe, read-only database access

**Tool Definition Best Practices**

```python
from openai import OpenAI

# OpenAI Responses API format (flat; "strict" enforces the schema)
tools = [{
    "type": "function",
    "name": "get_order_status",
    "description": "Retrieves the current status of a customer order including shipping updates and estimated delivery date. Read-only.",
    "strict": True,
    "parameters": {
        "type": "object",
        "properties": {
            "order_id": {
                "type": "string",
                "description": "Order ID in format ORD-XXXXXX (e.g., ORD-123456)"
            }
        },
        "required": ["order_id"],
        "additionalProperties": False
    }
}]
```

The same idea in LangChain, with a Pydantic schema (works with any provider):

```python
from langchain.tools import tool
from pydantic import BaseModel, Field

class StockQuery(BaseModel):
    sku: str = Field(description="SKU in format SKU-XXXX, e.g. SKU-1042")
    warehouse: str | None = Field(None, description="Warehouse code such as WH-PUN. Omit for all warehouses.")

@tool(args_schema=StockQuery)
def get_stock_level(sku: str, warehouse: str | None = None) -> dict:
    """Return on-hand, allocated and available units plus days of supply for a SKU. Read-only."""
    ...
```

**Principles for good tools** (from Anthropic's "Writing tools for agents")

- Fewer, higher-level tools beat many thin API wrappers (`get_stock_level` rather than five lookup endpoints)
- Names and descriptions are prompts: say *when* to use the tool and what the output means
- Return meaningful, compact data (names over opaque IDs; cap rows; include a `truncated` flag)
- Make errors instructive ("SKU not found; valid format is SKU-XXXX") so the agent can self-correct
- Mark each tool **read** or **write**; write tools need approval (Day 5)

**Tool Selection Strategies**


| Tool Count  | Strategy            | Implementation                                  |
| ----------- | ------------------- | ----------------------------------------------- |
| < 10 tools  | All in context      | Include all tool schemas in every request       |
| 10-50 tools | Categorized routing | Classify intent, then load relevant tool subset |
| 50+ tools   | RAG-based retrieval | Embed tool descriptions, retrieve top-k         |
| 100+ tools  | Hierarchical agents | Route to specialized sub-agents                 |

**Model Context Protocol (MCP)**

MCP is the open standard for connecting agents to tools and data (think "USB-C for AI apps"). A server exposes **tools**, **resources** and **prompts**; any MCP-capable client or framework can use them. The current spec revision is **2026-07-28**, which made the protocol *stateless* (no initialization handshake; each request carries its version and capabilities). In practice: use the official SDKs, which handle versions for you, and prefer **narrow, typed tools** over a generic `execute_sql` tool.

**Safe database access for agents (text-to-SQL and beyond)**

| Layer | Control | Why |
|-------|---------|-----|
| Database role | Dedicated `agent_reader` role with `SELECT` only on curated **views** | Privileges are the only hard boundary; app-level SQL parsing can be bypassed |
| Transaction | Run each query in a read-only transaction; one statement per call | Blocks writes and stacked statements |
| Resource limits | `statement_timeout`, row `LIMIT`, `EXPLAIN` cost gate (never `EXPLAIN ANALYZE`) | Stops runaway queries |
| Row/column scope | Views without PII columns; row-level security for multi-tenant data | A column that is not exposed cannot leak |
| Audit | Log user, question, generated SQL, rows returned | Needed for debugging and compliance |
| Tool shape | Prefer typed tools (`late_orders(start, end)`) for common questions; allow guarded free-form SQL only for long-tail questions | Predictable, testable behavior |

```python
import sqlite3

# SQLite (development): read-only connection plus query_only pragma
conn = sqlite3.connect("file:inventory.db?mode=ro", uri=True)
conn.execute("PRAGMA query_only = ON")
```

```sql
-- Postgres (capstone option): a least-privilege role for the agent
CREATE ROLE agent_reader LOGIN PASSWORD 'change-me';
GRANT USAGE ON SCHEMA reporting TO agent_reader;
GRANT SELECT ON reporting.v_stock, reporting.v_orders TO agent_reader;
ALTER ROLE agent_reader SET statement_timeout = '5s';
ALTER ROLE agent_reader SET default_transaction_read_only = on;
```

**Hands-On**

- Multi-tool agent: build an agent with at least 3 tools (calculator, weather API, mock web search) that picks the right tool for each query.
- Error handling: make the agent degrade gracefully when a tool fails, with retries, fallback answers and a clear message to the user.
- Tool tracing: log every tool call with its inputs, outputs and latency, and build a simple view of the log.
- Inventory tools: implement `get_stock_level`, `list_low_stock` and `get_order_status` against your Week 0 `inventory.db` over a read-only connection. Prove that an injected `DROP TABLE` or `UPDATE` request fails.
- MCP lab: wrap those tools in an MCP server using an official SDK and call them from an MCP-capable client (an IDE agent works well).

**Resources**

**Start here (core, beginner-friendly)**

- [OpenAI function calling guide](https://developers.openai.com/api/docs/guides/function-calling): how a model calls your function. The basic example is enough
- [Anthropic: Writing tools for agents](https://www.anthropic.com/research/writing-tools-for-agents): how to design tools a model can use well (about 20 min)
- [LangChain tools](https://docs.langchain.com/oss/python/langchain/tools): the `@tool` decorator you will use constantly
- [What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro): what it is and why it exists. The intro page is enough

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [LangChain SQL agent tutorial](https://docs.langchain.com/oss/python/langchain/sql-agent): the closest tutorial to the capstone; do it after the items above
- **[Optional]** [Anthropic tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview): the same ideas for Claude
- **[Optional]** [Text-to-SQL agent on Postgres](https://www.diego-rodriguez.work/blog/text-to-sql-agent-postgres-2026-tutorial): a tutorial with safety built in
- **[Optional]** [Text to SQL: build it safely](https://www.edgefirm.io/guides/text-to-sql): a guide to safe SQL access
- **[Optional]** [OpenAI tools overview](https://developers.openai.com/api/docs/guides/tools): the built-in tools
- **[Advanced]** [MCP specification (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28): the official spec. The SDKs hide most of it
- **[Advanced]** [PostgreSQL row-level security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html): restricting rows per user inside the database

</details>

**Deliverable:** A working multi-tool agent with error handling and logging.

**Capstone thread:** Build `src/tools/inventory_tools.py` and `src/tools/order_tools.py` (typed, read-only, unit-tested), and mark each tool `read` or `write` in a registry.

---

## Day 5: Human-in-the-Loop & Interrupts

**Learning Objectives**

- Implement approval workflows for sensitive agent actions
- Escalate to a human when the agent is unsure
- Use LangGraph's `interrupt()` to pause for human input
- Understand approval pitfalls (approval fatigue, misleading summaries)
- Build feedback loops that improve agent performance

**HITL Patterns**


| Pattern               | Trigger                                        | Implementation                        |
| --------------------- | ---------------------------------------------- | ------------------------------------- |
| Approve/Reject        | Before sensitive actions (payments, deletions) | `interrupt()` with binary choice      |
| Edit State            | When agent output needs correction             | `interrupt()` with state modification |
| Review Tool Calls     | Before external API calls                      | Preview tool call, await approval     |
| Confidence Escalation | When model uncertainty is high                 | Route to human queue                  |
| Feedback Collection   | After task completion                          | Thumbs up/down + optional comments    |

**LangGraph Interrupt Example**

`interrupt()` needs a **checkpointer** and a stable **`thread_id`**. On resume, the interrupted node re-runs from its start, so do side effects only *after* the interrupt (or make them idempotent).

```python
from langgraph.types import interrupt, Command

def sensitive_action_node(state):
    action = state["pending_action"]

    # Pause for human approval; the payload is surfaced to the caller
    human_response = interrupt({
        "question": f"Approve this action? {action['summary']}",
        "action": action,            # show the exact parameters, not just a friendly summary
        "options": ["approve", "reject", "modify"],
    })

    if human_response["choice"] == "approve":
        return {"result": execute_action(action)}          # side effect only after approval
    elif human_response["choice"] == "modify":
        return {"pending_action": human_response["modified_action"]}
    else:
        return {"status": "rejected"}

# Pause happens on the first invoke(); resume with the same thread_id:
config = {"configurable": {"thread_id": "po-approval-1"}}
graph.invoke({"pending_action": action}, config)                       # runs until interrupt
graph.invoke(Command(resume={"choice": "approve"}), config)            # continues
```

The OpenAI Agents SDK has an equivalent: mark a tool with `needs_approval=True`, read `result.interruptions`, approve or reject on the run state, then resume.

**Approval design rules**

- Show the **exact action and parameters** (SKU, quantity, supplier, total), not only a model-written summary. Polished explanations can mislead reviewers (OWASP calls this *human-agent trust exploitation*)
- Use thresholds so humans review what matters (for example PO > $2,500 or stock adjustment > 10 units) and avoid approval fatigue
- Log who approved what and when

**Hands-On**

- Approval workflow: build an agent that pauses for human approval before anything involving money or deleting data.
- Confidence router: build a classifier agent that hands off to a human when its confidence is below 0.7.
- Feedback loop: build a Q&A agent that collects user feedback and stores it for later analysis.
- Approval thresholds: add a `propose_stock_adjustment` tool that auto-applies changes under 10 units but requires approval above that. Test both paths.

**Resources**

**Start here (core, beginner-friendly)**

- [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts): the pause and resume pattern, with code you can run
- [LangChain human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop): ready-made approval middleware

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence): how state is saved so a run can resume
- **[Optional]** [OpenAI Agents SDK: human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/): the same idea in the OpenAI SDK
- **[Advanced]** [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/): see ASI09, human-agent trust exploitation, for the security side of approval fatigue

</details>

**Deliverable:** An agent with at least two HITL checkpoints and a feedback collection mechanism.

**Capstone thread:** Write the **approval policy table** (action, threshold, approver role) for stock adjustments, transfers and purchase orders in `docs/approval-policy.md`.

---

## Days 6-7: Build Your First Complete Agent Application

**Project: Personal Research Assistant**

**Requirements**


| Component     | Specification                                           |
| ------------- | ------------------------------------------------------- |
| Memory        | Short-term conversation + long-term fact storage        |
| Tools         | Web search (mock or real), note-taking, calendar lookup |
| HITL          | Approval before saving important notes                  |
| Prompting     | ReAct pattern with structured outputs                   |
| Observability | Log all LLM calls, tool invocations, latencies          |


**Architecture Diagram**
![Architecture Diagram](image.png)


**Evaluation Criteria**

- Agent correctly routes between tools by query intent
- Memory persists across conversation turns
- HITL checkpoint works
- Logs capture agent decisions and tool calls
- Code is clean and documented

**Stretch goals**

- Stream responses to the user as they are generated
- Summarize the conversation when the context gets long
- **Capstone head start:** swap the web-search tool for your `inventory.db` tools from Day 4 so the assistant can answer "what is low on stock?" and "where is order ORD-123456?"

### Week 1 Checkpoint

You are ready for Week 2 when your assistant:

- [ ] Chooses between at least 3 tools correctly and recovers from tool errors
- [ ] Remembers a user preference in a second session
- [ ] Pauses for approval and resumes from a checkpoint
- [ ] Writes a log or trace of every LLM and tool call

**Capstone thread:** Create the capstone repo skeleton now (see Week 3 for the layout) and move your Week 0-1 tools, prompts and policies into it.
