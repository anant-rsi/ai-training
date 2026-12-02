# AI Engineer Bootcamp: Phase 1, Coding-Tool Tracks

Follow **one track** (or sample from several). Every track uses the same layout: a list of modules, each with a focus and links. Use your track's tool to build real features for the capstone (the Supply Chain Operations Assistant), and record time-to-merge and how many iterations each feature took.

**How much to read:** pick one track and do M0 to M3 in order, starting with the setup module. Modules marked *(opt)* are optional. Skim the linked docs for what you need to finish each module's task; nobody needs to read them cover to cover.

**Cross-tool habits (all tracks)**

- Keep a repo-level `AGENTS.md` (read by Cursor, Codex, Copilot and others) with build and test commands, architecture notes and a list of things the agent must never do. Standard: [https://agents.md/](https://agents.md/)
- Give the agent a way to check its own work (tests, linter, type checker), and review every diff yourself.
- Never paste secrets into prompts; use `.env` and least-privilege credentials.

---

## Track A

**Cursor + Claude Code (Agentic IDE + Terminal Agents)**


| Module     | Focus                        | What they learn                                  | Links                                                                                                          |
| -------- | ---------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| M0       | Setup + guardrails           | Repo selection, security modes, safe agent usage | [Cursor Get Started](https://cursor.com/docs/get-started/quickstart), [Cursor Security](https://cursor.com/security), [Claude Code Security](https://code.claude.com/docs/en/security) |
| M1       | Cursor Agent fundamentals    | Multi-file edits, code understanding, diffs      | [Cursor Agent](https://cursor.com/docs/agent/overview)                                                                |
| M2       | Cursor Rules                 | Enforcing architecture, tests, conventions       | [Cursor Rules](https://cursor.com/docs/rules)                                                                  |
| M3       | Claude Code (terminal agent) | Plan → code → run → fix → test loops             | [Claude Code](https://code.claude.com/docs/en/overview), [Best practices](https://code.claude.com/docs/en/best-practices), [Permissions](https://code.claude.com/docs/en/permissions) |
| M4 (opt) | Delegation & playbooks       | Reusable workflows, subagents, memory files, autonomy limits | [Cursor Cloud Agents](https://cursor.com/docs/cloud-agent), [Claude Code subagents](https://code.claude.com/docs/en/sub-agents), [Claude Code memory (CLAUDE.md)](https://code.claude.com/docs/en/memory), [Agent Skills open standard](https://agentskills.io/) |


---

## Track B

**GitHub Copilot (IDE Pair Programmer at Scale)**


| Module | Focus               | What they learn                         | Links                                                                                                                             |
| ---- | ------------------- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| M0   | Setup               | Copilot Chat, expectations, limitations | [GitHub Copilot](https://docs.github.com/en/copilot), [About GitHub Copilot](https://docs.github.com/en/copilot/get-started/about-github-copilot) |
| M1   | Prompting & Chat    | Scaffolding, refactors, explanations    | [Chat with Copilot in your IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/chat-with-copilot), [Prompt engineering for Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering) |
| M2   | Test & PR workflows | Generate tests, fix CI failures, delegate to the coding agent | [Copilot how-to guides](https://docs.github.com/en/copilot/how-tos), [Copilot on GitHub (coding agent)](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github) |
| M3   | Team usage          | Shared patterns, custom instructions, coding standards | [Best practices for using Copilot](https://docs.github.com/en/copilot/get-started/best-practices), [Custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions), [GitHub Blog: Copilot](https://github.blog/ai-and-ml/github-copilot/) |


---

## Track C

**OpenAI Codex (Delegation, CI, Automation)**


| Module     | Focus               | What they learn                    | Links                                                           |
| -------- | ------------------- | ---------------------------------- | --------------------------------------------------------------- |
| M0       | Codex model & scope | What Codex is / is not, security model | [Codex overview](https://developers.openai.com/codex), [Codex security](https://learn.chatgpt.com/docs/security) |
| M1       | Codex CLI           | Delegate coding tasks locally      | [Codex CLI](https://learn.chatgpt.com/docs/codex/cli), [OpenAI Codex on GitHub](https://github.com/openai/codex) |
| M2       | Parallel delegation | Tests, refactors, docs in parallel | [OpenAI Agents guide](https://developers.openai.com/api/docs/guides/agents) |
| M3       | CI / automation     | Codex in workflows, maintenance    | [Codex GitHub Action](https://learn.chatgpt.com/docs/github-action), [OpenAI Tools](https://developers.openai.com/api/docs/guides/tools) |
| M4 (opt) | Agents & MCP        | Tool ecosystems, controlled access | [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro) |


---
