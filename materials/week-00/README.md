# Week 0: Foundations (Self-Paced, 3-4 Days)

**Theme:** What you need before Day 1: a working Python setup, SQL and API basics, a rough mental model of how LLMs work, and enough supply chain vocabulary to follow the capstone.

**Who this is for:** engineers who are new to AI, to modern Python tooling, or to supply chain. If you already know some of it, use the self-check below to skip days.

> **Reading the resource lists.** Each day has a short **Start here** list. That is enough to finish the day. The collapsed **Optional and advanced** list has extra reading, tagged **[Optional]** (nice to have) or **[Advanced]** (papers, specs, long videos; skip these the first time through). You never need them to complete a deliverable.

---

## Self-check: can you skip a day?

| Day | Skip if you can... |
|-----|--------------------|
| 0A | Create a `uv` project, write typed Python with Pydantic models, run `pytest`, and keep secrets in `.env` |
| 0B | Write a SQL `JOIN` + `GROUP BY` query from memory and expose it via a FastAPI endpoint |
| 0C | Explain tokens, context window, temperature and why LLMs hallucinate, and make an API call from a script |
| 0D | Compute reorder point and days of supply, and explain fill rate vs OTIF |

---

## Day 0A: Python & Developer Environment for AI Work

**Learning Objectives**

- Set up a reproducible Python 3.12+ project with `uv`
- Use type hints and Pydantic models to describe data (the basis of tool schemas and structured outputs)
- Write tests with `pytest`; manage secrets safely; use git branches and commits

**Core Concepts**

| Concept | Why it matters for agents |
|---------|---------------------------|
| Virtual environments / `uv` | Agent libraries change fast. Pinning and isolating them avoids "works on my machine" problems |
| Type hints + Pydantic | Tool inputs, tool outputs and structured LLM answers are all described as Pydantic models |
| `async`/`await` basics | Most agent SDKs and web servers use async code |
| `.env` and secrets | Never commit API keys. Keep them in `.env`, list it in `.gitignore`, and load it with `python-dotenv` or `uv run --env-file` |
| `pytest` | Evals are really tests, so build the habit now |

**Hands-On**

- Create a project: `uv init supply-chain-agent && cd supply-chain-agent && uv add pydantic pytest python-dotenv`
- Model a `Product` (sku, name, unit_cost, reorder_point) and a `StockLevel` (sku, warehouse, on_hand) with Pydantic, and reject negative quantities with a validator
- Write a script that reads a 20-row `inventory.csv` and prints SKUs below their reorder point; add 3 `pytest` tests
- Commit to git with a `.gitignore` that excludes `.env`, `.venv/`, `*.db`

**Resources**

**Start here (core, beginner-friendly)**

- [AI Python for Beginners (DeepLearning.AI)](https://www.deeplearning.ai/courses/ai-python-for-beginners): about 11.5 h. Take it only if Python is new to you; skip it if you already code
- [uv documentation](https://docs.astral.sh/uv/): install it and create your first project (15 min)
- [Pydantic documentation](https://docs.pydantic.dev/latest/): start with the page on models
- [pytest: getting started](https://docs.pytest.org/en/stable/getting-started.html): write and run a first test (10 min)
- [Pro Git (free book)](https://git-scm.com/book/en/v2): chapters 1 to 3 are enough (about 1 h)

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [The official Python tutorial](https://docs.python.org/3/tutorial/): handy when you get stuck
- **[Optional]** [pandas in 10 minutes](https://pandas.pydata.org/docs/user_guide/10min.html): useful later for reporting scripts

</details>

**Deliverable:** A git repo with a typed `Product`/`StockLevel` model, a low-stock script and 3 passing tests.

---

## Day 0B: Data & APIs: SQL, HTTP/JSON, FastAPI

**Learning Objectives**

- Write core SQL: `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, aggregates, date filters
- Understand HTTP methods, status codes and JSON, since tool calls are built on them
- Expose a function as a REST endpoint with FastAPI (agents call APIs, and your capstone will have one of its own)

**Core Concepts**

| Concept | Description | Agent relevance |
|---------|-------------|-----------------|
| Relational schema | Tables, keys, foreign keys | Your agent's source of truth lives here |
| Read vs write queries | `SELECT` vs `INSERT/UPDATE/DELETE` | Agents start with **read-only** access; writes need approval (Days 4-5) |
| REST + JSON | Resources, verbs, status codes | Most tools, including MCP servers, are thin wrappers around HTTP and JSON |
| Pydantic + FastAPI | Typed request and response validation, plus automatic docs | A quick way to serve tools and the chat backend |

**Hands-On**

- Build `inventory.db` (SQLite) with `products`, `warehouses`, `stock_levels`, `sales_orders`, `order_lines` (a starter schema is in [Appendix C](../AppendixC-Supply-Chain-Primer.md))
- Write 10 queries, such as: SKUs below reorder point; top 5 SKUs by units sold last 30 days; orders shipped late; stock value per warehouse
- Expose `GET /stock/{sku}` and `GET /orders/{order_id}` with FastAPI; test with the auto-generated `/docs` page
- Create a read-only SQLite connection (`file:inventory.db?mode=ro`) and confirm a write attempt fails

**Resources**

**Start here (core, beginner-friendly)**

- [SQLBolt](https://sqlbolt.com/): interactive SQL lessons, 2-3 h. Do all of them
- [FastAPI tutorial](https://fastapi.tiangolo.com/): only "First Steps" and "Path Parameters" for now

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [SQLite documentation](https://sqlite.org/docs.html): a reference to dip into
- **[Optional]** [Faker](https://faker.readthedocs.io/en/master/): generates realistic fake data to seed your inventory
- **[Advanced]** [SQLAlchemy 2.0 documentation](https://docs.sqlalchemy.org/en/20/): only if you move to Postgres later

</details>

**Deliverable:** `inventory.db` seeded with fake data, a `queries.sql` file with 10 answered business questions, and a FastAPI app with two endpoints.

---

## Day 0C: How AI and LLMs Work (No-Math Mental Models)

**Learning Objectives**

- Build a simple, accurate mental model: tokens → next-token prediction → pre-training → post-training → tool use
- Know what LLMs are good and bad at (they are uneven: brilliant at some tasks, unreliable at others) and why they hallucinate
- Make your first API call and inspect tokens, latency and cost

**Core Concepts**

| Concept | One-line explanation |
|---------|---------------------|
| Token | A chunk of text, roughly ¾ of a word. Pricing and limits are counted in tokens |
| Context window | How many tokens the model can handle at once (input plus output) |
| Pre-training / post-training | First the model learns language from huge amounts of text, then it is trained to act as a helpful assistant |
| Hallucination | A fluent but wrong answer. Fix it by giving the model real data through tools, not by asking it to be careful |
| Tool use | The model asks *your code* to run a function, then reads the result |

**Hands-On**

- Work through the Start here resources below, then explain tokens, context window, temperature and hallucination in about five lines of your own (the 3.5 h Karpathy video is optional, but very good once the basics feel familiar)
- Make a first API call (any provider) and print the token usage from the response
- Ask the same question 5 times at temperature 0 and again at 1, and note what changes
- Ask a question about your own `inventory.db` with no tools, then paste the relevant rows into the prompt and ask again. That gap is the difference between hallucination and grounding

**Resources**

**Start here (core, beginner-friendly)**

- [Generative AI for Everyone](https://www.deeplearning.ai/courses/generative-ai-for-everyone): about 5 h, no coding. The gentlest way in
- [3Blue1Brown: Neural networks](https://www.3blue1brown.com/topics/neural-networks): a visual explanation. The first two chapters are enough
- [OpenAI API concepts](https://developers.openai.com/api/docs/concepts): use it to make your first API call. You only need one provider's docs; the Anthropic and Gemini equivalents are listed below

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [Anthropic API docs](https://platform.claude.com/docs/en/home): use these instead if you picked Claude
- **[Optional]** [Google Gemini API docs](https://aistudio.google.com/docs): use these instead if you picked Gemini
- **[Optional]** [Andrej Karpathy: Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI): 3.5 h, probably the best single video for engineers. Watch it in parts
- **[Advanced]** [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/): older, but still the clearest diagrams of how transformers work inside
- **[Advanced]** [Karpathy: Neural Networks, Zero to Hero](https://karpathy.ai/zero-to-hero.html): builds a small language model from scratch in code
- **[Advanced]** [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1): a longer, code-heavy course

</details>

**Deliverable:** A notebook or script with your first API call, a printout of token usage, and a half-page note on what you learned about hallucination.

---

## Day 0D: Supply Chain Domain Primer

**Learning Objectives**

- Use the domain vocabulary: SKU, on-hand vs available, lead time, safety stock, reorder point, PO, SO, ASN, fill rate, OTIF
- Compute reorder point, safety stock and days of supply by hand
- Collect real questions from a domain expert to shape the capstone

**Core Concepts** (full formulas in [Appendix C](../AppendixC-Supply-Chain-Primer.md))

| Concept | Formula / meaning |
|---------|-------------------|
| Reorder point (ROP) | average daily demand × lead time + safety stock |
| Safety stock | z × σ(daily demand) × √lead time (demand variability only) |
| Days of supply | on-hand ÷ average daily demand |
| Fill rate | units shipped ÷ units ordered |
| OTIF | orders delivered on time and in full ÷ total orders |

**Hands-On**

- In a spreadsheet or Python, compute ROP, safety stock and days of supply for 5 SKUs from your `inventory.db`
- Compute fill rate and OTIF for last month's orders using SQL
- Spend 15 minutes with an inventory planner, buyer or ops manager (a colleague can stand in). Ask for **10 questions they ask every week** and **3 actions they would never let software do on its own**. Those become your capstone user stories and approval rules

**Resources**

**Start here (core, beginner-friendly)**

- [Inventory KPIs: 7 metrics and formulas](https://inact.io/en/blog/inventory-kpis-7-metrics/): DIO, days of supply, fill rate and OTIF on one page
- [Supply chain knowledge base](https://peterklausz.com/knowledge-base/): worked examples of reorder point, safety stock and EOQ

<details>
<summary><b>Optional and advanced</b> (skip on a first pass; come back when you want more depth)</summary>

- **[Optional]** [Building an inventory optimization agent](https://jaffarkazi.com/blog/inventory-optimization-agent): a walkthrough that is close to what you will build
- **[Advanced]** [AWS: from forecast to purchase order with agents](https://aws.amazon.com/blogs/architecture/from-zero-shot-forecast-to-purchase-order-with-amazon-bedrock-agentcore/): an architecture-level view
- **[Optional]** Practice data (free Kaggle account needed): [DataCo Smart Supply Chain](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) and [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

</details>

> One design rule you will use in every capstone tool: **plain code does the math (forecasts, reorder points, KPIs); the LLM handles judgment, wording and deciding which tool to call.** The AWS and inventory-agent articles above follow the same split.

**Deliverable:** A one-page domain cheat sheet and a `user_stories.md` listing the 10 questions and the 3 actions that always need a human.

---

## Week 0 Checkpoint

You are ready for Week 1 when you can:

- [ ] Run `uv run pytest` in your project and see green tests
- [ ] Query `inventory.db` for low-stock SKUs and late orders
- [ ] Explain tokens, context window and temperature to a colleague
- [ ] Show an LLM answer that is wrong without data and right with data
- [ ] Compute a reorder point by hand and in code

**Capstone thread:** keep `inventory.db`, the Pydantic models and `user_stories.md`. They become the starting point of the capstone repo in Week 2.
