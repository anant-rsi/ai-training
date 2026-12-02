# Appendix B: Glossary of Key Terms

## Core AI and Agent Terms

| Term | Definition |
|------|-----------|
| Agent | An LLM-powered system that decides what to do next and takes actions, usually by calling tools |
| Chain-of-Thought (CoT) | Prompting technique that elicits step-by-step reasoning |
| Checkpoint | Saved state allowing agent resumption after interruption |
| Constitutional AI | Training method using AI feedback guided by explicit principles |
| DPO | Direct Preference Optimization: RLHF alternative without separate reward model |
| Few-shot | Prompting with examples to guide output format/behavior |
| Guardrails | Safety mechanisms that filter/modify agent inputs and outputs |
| Hallucination | Model generating plausible but factually incorrect content |
| Handoff | Transfer of conversation/task from one agent to another |
| HITL | Human-in-the-Loop: involving humans in agent decision workflows |
| LLM-as-Judge | Using an LLM to evaluate another LLM's outputs |
| LoRA | Low-Rank Adaptation: efficient fine-tuning technique |
| MCP | Model Context Protocol: standard for connecting LLMs to external tools |
| RAG | Retrieval-Augmented Generation: grounding LLM outputs in retrieved documents |
| ReAct | Reasoning + Acting pattern for tool-using agents |
| RLHF | Reinforcement Learning from Human Feedback |
| Span | Individual unit of work within a trace (e.g., one LLM call) |
| Supervisor | Orchestrator agent that delegates to specialist agents |
| Swarm | Multi-agent pattern with peer-to-peer handoffs (originally an OpenAI experiment, now the OpenAI Agents SDK) |
| Temperature | Parameter controlling randomness in LLM token selection |
| Tool Calling | LLM capability to invoke external functions/APIs |
| Top-p | Nucleus sampling: selecting from tokens until cumulative probability threshold |
| Trace | Complete record of a request's journey through the system |

## Models, Context and Retrieval

| Term | Definition |
|------|-----------|
| Token | A chunk of text (roughly ¾ of an English word); the unit of billing and of context limits |
| Context window | Maximum number of tokens (input + output) a model can handle in one request |
| Context engineering | Curating the smallest set of high-signal tokens (instructions, tools, data, history) for each model call |
| Context rot | Declining recall and accuracy as the context window fills with more tokens |
| Compaction | Summarizing older conversation turns to free context while keeping decisions and open items |
| Reasoning model | A model that spends extra "thinking" tokens before answering, with an effort/budget control |
| Prompt caching | Discounted pricing for repeated prompt prefixes; favors stable system prompts and tool lists |
| Structured outputs | Model output constrained to a JSON schema so it can be parsed reliably |
| TOON | Token-Oriented Object Notation: compact text encoding of JSON data, efficient for uniform arrays |
| Embedding | A vector representing the meaning of text, used for semantic search |
| Chunking | Splitting documents into pieces before embedding for retrieval |
| Reranking | Re-scoring retrieved candidates with a stronger model to improve precision |
| Vector database | Store optimized for nearest-neighbor search over embeddings (Chroma, pgvector, Pinecone) |
| Text-to-SQL | Having an LLM generate SQL from a natural-language question; must run on a read-only, least-privilege role |

## Agents, Memory and Protocols

| Term | Definition |
|------|-----------|
| Workflow vs agent | Workflows follow predefined code paths; agents let the LLM choose steps and tools dynamically |
| Agent harness | The loop, tools, memory and guardrails wrapped around a model; you evaluate harness + model together |
| Agents as tools / subagents | Specialist agents wrapped as callable tools with their own isolated context |
| Thread (`thread_id`) | Identifier for a conversation's persisted state in a checkpointer |
| Checkpointer vs store | Checkpointer saves per-thread state; a store keeps long-term data across threads |
| Interrupt | A pause point where the graph waits for human input and later resumes |
| A2A | Agent2Agent protocol: open standard for agents from different vendors to discover and call each other |
| AGENTS.md | Plain-markdown project instructions that coding agents read |
| Agent Skill | A folder with a `SKILL.md` that agents load on demand (open standard) |
| Idempotency | Running an operation twice has the same effect as once; important for retries and resumed nodes |

## Safety, Evaluation and Observability

| Term | Definition |
|------|-----------|
| Prompt injection (direct) | User input that tries to override the agent's instructions |
| Indirect prompt injection | Malicious instructions hidden in data the agent reads (documents, DB fields, web pages, tool output) |
| Excessive agency | Giving an agent more tools, permissions or autonomy than the task needs |
| Least agency / least privilege | Grant only the autonomy and permissions strictly required |
| PII | Personally identifiable information; mask or exclude from agent-visible data |
| Row-level security (RLS) | Database feature restricting which rows a role can see or change |
| Red teaming | Systematically attacking your own system to find vulnerabilities |
| Task / trial / grader | An eval test case / one attempt at it / the logic that scores it |
| Outcome vs transcript | The final environment state vs the record of messages and tool calls |
| Golden dataset | Hand-curated cases used for regression testing |
| Error analysis | Reviewing real traces, labeling failures and grouping them into a taxonomy before writing evals |
| OpenTelemetry (OTel) | Vendor-neutral standard for traces, metrics and logs; GenAI conventions cover LLM and agent spans |

## Supply Chain Terms (see [Appendix C](AppendixC-Supply-Chain-Primer.md))

| Term | Definition |
|------|-----------|
| SKU | Stock keeping unit: unique identifier for a sellable/storable item |
| On-hand / allocated / available | Physical units in stock / units reserved for orders / on-hand minus allocated |
| Lead time | Time from placing a purchase order to receiving the goods |
| Safety stock | Buffer inventory held against demand and supply variability |
| Reorder point (ROP) | Stock level at which a replenishment order should be placed |
| Days of supply (cover) | On-hand inventory divided by average daily demand |
| EOQ | Economic order quantity: order size balancing ordering and holding costs |
| MOQ | Minimum order quantity set by a supplier |
| PO / SO | Purchase order (to a supplier) / sales order (from a customer) |
| ASN | Advance shipping notice sent by a supplier before delivery |
| Stockout | Demand arrives when available stock is zero |
| Fill rate | Share of ordered units (or lines) shipped from stock |
| OTIF | On time, in full: share of orders delivered on time and complete |
| Service level (cycle) | Target probability of not stocking out during a replenishment cycle (different from fill rate) |
| DIO / inventory turnover | Days inventory outstanding / how many times inventory is sold and replaced per period |
| ABC analysis | Classifying SKUs by value or volume (A = top contributors) to set policy per class |

---
