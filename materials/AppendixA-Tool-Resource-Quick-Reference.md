# Appendix A: Tool & Resource Quick Reference

> This is a lookup sheet, not required reading. Use the **Start here** lists in each day first, and come here when you need to find a page quickly. All links were checked on 2 Dec 2026. OpenAI, Anthropic and LangChain moved their docs to new domains in 2025-2026, so these are the current addresses.

## LLM Provider APIs

| Provider | Documentation | Pricing | Models |
|----------|--------------|---------|--------|
| OpenAI | https://developers.openai.com/api/docs | https://developers.openai.com/api/docs/pricing | https://developers.openai.com/api/docs/models/gpt-6.2-astra |
| Anthropic | https://platform.claude.com/docs/en/home | https://platform.claude.com/docs/en/about-claude/pricing | https://platform.claude.com/docs/en/models/fable-5-2/overview |
| Google AI | https://aistudio.google.com/docs | https://aistudio.google.com/docs/pricing | https://aistudio.google.com/docs/models/gemini-4-argon |
| AWS Bedrock | https://docs.aws.amazon.com/bedrock | https://aws.amazon.com/bedrock/pricing | n/a |

## Agent Frameworks

| Framework | Documentation | GitHub |
|-----------|--------------|--------|
| LangGraph / LangChain | https://docs.langchain.com/oss/python/langgraph/overview | https://github.com/langchain-ai/langgraph |
| CrewAI | https://docs.crewai.com | https://github.com/crewAIInc/crewAI |
| OpenAI Agents | https://openai.github.io/openai-agents-python | https://github.com/openai/openai-agents-python |
| Claude Agent SDK | https://platform.claude.com/docs/en/agent-sdk/overview | https://github.com/anthropics/claude-agent-sdk-python |
| Google ADK | https://adk.dev/ | https://github.com/google/adk-python |
| Microsoft Agent Framework | https://learn.microsoft.com/en-us/agent-framework/overview/ | https://github.com/microsoft/agent-framework |
| Pydantic AI | https://ai.pydantic.dev/ | https://github.com/pydantic/pydantic-ai |
| AWS Strands | https://strandsagents.com | https://github.com/strands-agents/harness-sdk (monorepo; the old `sdk-python` repo is deprecated) |
| smolagents | https://huggingface.co/learn/agents-course/en/unit2/smolagents/introduction | https://github.com/huggingface/smolagents |

## Protocols & Standards

| Standard | Purpose | Link |
|----------|---------|------|
| MCP | Connect agents to tools/data (spec 2026-07-28) | https://modelcontextprotocol.io/specification/2026-07-28 |
| A2A | Agent-to-agent communication (v1.0) | https://a2a-protocol.org/latest/ |
| AGENTS.md | Project instructions for coding agents | https://agents.md/ |
| Agent Skills | Portable skill folders (`SKILL.md`) for agents | https://agentskills.io/ |
| OpenTelemetry GenAI | Standard trace attributes for LLM/agent spans | https://opentelemetry.io/docs/specs/semconv/gen-ai/ |

## Data & Retrieval

| Tool | Focus | Documentation |
|------|-------|--------------|
| SQLite | Dev database | https://sqlite.org/docs.html |
| PostgreSQL (+ RLS) | Production database, row-level security | https://www.postgresql.org/docs/current/ddl-rowsecurity.html |
| pgvector | Vector search in Postgres | https://github.com/pgvector/pgvector |
| ChromaDB | Local vector DB | https://docs.trychroma.com/docs/overview/getting-started |
| Faker | Synthetic data | https://faker.readthedocs.io/en/master/ |

## App & Backend

| Tool | Focus | Documentation |
|------|-------|--------------|
| FastAPI | Backend API | https://fastapi.tiangolo.com/ |
| Pydantic | Schemas and validation | https://docs.pydantic.dev/latest/ |
| uv | Python env/package manager | https://docs.astral.sh/uv/ |
| Gradio | Chat/demo UI | https://www.gradio.app/guides/quickstart |
| Streamlit | Chat/demo UI | https://docs.streamlit.io/develop/tutorials/chat-and-llm-apps/build-conversational-apps |

## Observability Platforms

| Platform | Type | Documentation |
|----------|------|--------------|
| Langfuse | OSS + Cloud | https://langfuse.com/docs/observability/get-started |
| LangSmith | Cloud | https://docs.langchain.com/langsmith/observability-quickstart |
| Braintrust | Cloud | https://docs.braintrust.dev/ |
| Phoenix | OSS | https://arize.com/docs/phoenix |
| OpenLLMetry | OSS instrumentation | https://github.com/traceloop/openllmetry |

## Evaluation Tools

| Tool | Focus | Documentation |
|------|-------|--------------|
| DeepEval | Built-in metrics | https://deepeval.com/docs/getting-started |
| promptfoo | Red-teaming and prompt tests | https://www.promptfoo.dev/docs/ |
| Ragas | RAG evaluation | https://docs.ragas.io/en/stable/ |
| OpenAI Evals | Hosted evals | https://developers.openai.com/api/docs/guides/evals |
| LangSmith Evaluation | Datasets and experiments | https://docs.langchain.com/langsmith/evaluation |

## Safety & Guardrails

| Tool | Focus | Documentation |
|------|-------|--------------|
| NeMo Guardrails | Conversation safety | https://docs.nvidia.com/nemo/guardrails/latest/index.html |
| Guardrails AI | Output validation | https://github.com/guardrails-ai/guardrails |
| Presidio | PII detection | https://microsoft.github.io/presidio/ |
| OpenAI Moderation | Content moderation | https://developers.openai.com/api/docs/guides/moderation |
| OWASP GenAI Security | Threat lists | https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/ |

> Retired or changed: Perspective API (Google/Jigsaw) ends service on 31 Dec 2026. OpenAI Swarm is superseded by the OpenAI Agents SDK. The `langgraph-supervisor` package pattern is now documented as subagents in LangChain v1.

## Learning Courses

| Course | Level | Link |
|--------|-------|------|
| AI Python for Beginners | Beginner | https://www.deeplearning.ai/courses/ai-python-for-beginners |
| Generative AI for Everyone | Beginner, no code | https://www.deeplearning.ai/courses/generative-ai-for-everyone |
| Agentic AI (Andrew Ng) | Intermediate | https://www.deeplearning.ai/courses/agentic-ai |
| Hugging Face AI Agents Course | Intermediate | https://huggingface.co/learn/agents-course/en/unit0/introduction |
| Karpathy: Neural Networks, Zero to Hero | Advanced | https://karpathy.ai/zero-to-hero.html |
