# R Systems Agentic AI Engineering Accelerator

## A zero-to-production training program: from "never called an LLM" to a supply chain chat agent

### Introduction

A structured programme for engineers who want to go from AI beginner to building AI agents that can run in production. It covers the basics of AI and LLMs, then practical agent engineering. Every week builds toward one goal:

> **Capstone:** a chat-based **Supply Chain Operations Assistant**. It handles **inventory management** (stock lookups, low-stock alerts, reorder recommendations, transfers) and **order reporting** (order status, late orders, KPIs, weekly reports). Risky actions need human approval, and the system has guardrails, tracing and automated evaluation.

**What you will be able to do afterwards**

- Explain how LLMs work, and pick a suitable model, settings and budget for a task
- Build agent prototypes that use several tools (including MCP) and read databases safely
- Coordinate several agents using supervisor, handoff and graph patterns, and know when *not* to use more than one agent
- Build evaluation pipelines with outcome-based graders, LLM-as-judge and error analysis
- Use feedback to improve an agent over time
- Add guardrails, defend against prompt injection (direct and indirect), give tools only the access they need, and keep audit logs
- Take a domain agent (supply chain) from design to demo

---

### How to use this guide (zero → 100)

| Level | Where | You are here if... | Exit criteria |
|-------|-------|--------------------|---------------|
| **0. Foundations** | [Week 0](materials/week-00/README.md) | You are new to Python tooling, SQL/APIs, LLMs or supply chain terms | You can call an LLM API from a script, query a SQLite DB, explain tokens/temperature, and compute a reorder point |
| **1. Core patterns** | [Week 1](materials/week-01/README.md) | You can code but have not built an agent | You shipped a tool-calling agent with memory, HITL and logging |
| **2. Multi-agent and production** | [Week 2](materials/week-02/README.md) | You have built a single agent | You have a multi-agent system with evals, tracing and guardrails |
| **3. Capstone** | [Week 3](materials/week-03/README.md) | You are ready to build the end-to-end product | Supply Chain Assistant demo + README + 30+ eval cases |

If you are experienced, skim or skip Week 0 (it has a self-check). Every day ends with a **Capstone thread** item, so what you build in Weeks 0 to 2 feeds straight into the capstone repo.

**How to read the resource lists**

Each day has a short **Start here** list of beginner-friendly resources, with a note on what to read and roughly how long it takes. That list is enough to finish the day. Extra reading is in a collapsed **Optional and advanced** list, and each item is tagged **[Optional]** (nice to have) or **[Advanced]** (research papers, specifications, long videos). Beginners can ignore those lists completely and come back later.

**Program Structure Overview**

| Week | Theme | Focus Areas |
| ---- | ----- | ----------- |
| Week 0 (3-4 days, self-paced) | Foundations | Python tooling, SQL/APIs, how LLMs work, supply chain primer |
| Week 1 | Foundations & Core Patterns | LLM fundamentals, prompting, memory/context, tool calling and MCP, HITL, first agent build |
| Week 2 | Multi-Agent & Production | Choosing a framework, multi-agent patterns, evals, observability, responsible AI, capstone kickoff |
| Week 3 | Capstone | Build, evaluate and demo the Supply Chain Operations Assistant; AI coding-tool tracks |

**Daily Commitment**

- 6-8 hours of focused learning per day
- Each day goes: reading, then hands-on exercises, then a small project
- A Slack or Teams channel for questions, with optional daily office hours

**Tooling baseline (used throughout)**

- Python 3.12+, [`uv`](https://docs.astral.sh/uv/) for environments, `pytest`, `git`
- One LLM provider key (OpenAI, Anthropic or Google), kept in a git-ignored `.env`
- SQLite for development, Postgres optional for the capstone
- Default agent framework: **LangGraph + LangChain** (alternatives are explained in Day 8)

> Models, prices and SDKs change quickly. Anywhere this guide quotes model names or prices it says "as of Dec 2026". Check the linked pricing and model pages before relying on them.

---

## Index: Week and Day-wise Topics

### [Week 0](materials/week-00/README.md): Foundations (self-paced, 3-4 days)

| Day | Topic |
|-----|--------|
| Day 0A | Python & developer environment for AI work |
| Day 0B | Data & APIs: SQL, HTTP/JSON, FastAPI |
| Day 0C | How AI and LLMs work (no-math mental models) |
| Day 0D | Supply chain domain primer (inventory and orders) |

---

### [Week 1](materials/week-01/README.md): LLM Foundations & Core Agentic Patterns

| Day | Topic |
|-----|--------|
| Day 1 | Understanding How LLMs Work |
| Day 2 | Prompt Engineering for Agents |
| Day 3 | Memory, State & Context Engineering |
| Day 4 | Tool Calling, MCP & Safe Data Access |
| Day 5 | Human-in-the-Loop & Interrupts |
| Days 6-7 | Build Your First Complete Agent Application (Personal Research Assistant) |

---

### [Week 2](materials/week-02/README.md): Multi-Agent Systems, Evaluation & Production

| Day | Topic |
|-----|--------|
| Day 8 | Agent Framework Landscape |
| Day 9 | Multi-Agent Architecture Patterns |
| Day 10 | Evaluation & Metrics for Agents |
| Day 11 | Observability & Production Debugging |
| Day 12 | Responsible AI & Guardrails |
| Days 13-14 | Capstone Kickoff: design, data and tools for the Supply Chain Assistant |

---

### [Week 3](materials/week-03/README.md): Capstone Build & Coding-Tool Tracks

| Day | Topic |
|-----|--------|
| Day 15 | Inventory Agent and Orders & Reporting Agent (single-agent versions) |
| Day 16 | Supervisor, handoffs, memory, Procurement Agent and HITL |
| Day 17 | Guardrails and security hardening |
| Day 18 | Observability and the full evaluation suite |
| Day 19 | Polish, UI, README, demo |

In parallel, follow one of the tool tracks (A, B or C) described in the [tracks doc](materials/AI-Engineer-Bootcamp-Tracks.md), and use that tool to build the capstone.

---

## Appendices

| Appendix | Description |
|----------|-------------|
| [Appendix A: Tool & Resource Quick Reference](materials/AppendixA-Tool-Resource-Quick-Reference.md) | Provider, framework, observability, eval and safety tool links |
| [Appendix B: Glossary of Key Terms](materials/AppendixB-Glossary-of-Key-Terms.md) | AI/agent and supply chain terms |
| [Appendix C: Supply Chain Domain Primer](materials/AppendixC-Supply-Chain-Primer.md) | Inventory and order concepts, KPI formulas, data model |

---

## Resource policy

- Core resources are picked so a beginner can read them: official quickstarts, short articles and hands-on tutorials. Papers, specs and framework alternatives are always tagged optional or advanced.
- Every link was checked on **2 Dec 2026**. Pages that had moved were replaced with their current address.
- Comparisons written by vendors are labelled as such. Prefer official docs and primary sources.
- A few older pages are kept because the concept has not changed, even if the product examples have. They say so next to the link.
- Entries without a link, such as the "R Systems Evals PoV", are internal material. Ask your trainer for access.
