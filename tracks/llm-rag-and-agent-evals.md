# Track 05: LLM, RAG & Agent Evaluation

> **Goal:** Shift from *using AI to test software* to *testing non-deterministic AI systems themselves*, building reproducible evaluation harnesses, golden datasets, RAG faithfulness checks, agent tool call/memory tests, and CI gated LLM tracing.

- **Target Role:** AI Quality Lead/Architect, AI SDET, LLM Eval Engineer
- **Estimated Time:** 3–4 weeks (at ~1 hour/day or 4–5 focused hours/week)
- **Prerequisite:** Completed **[Track 04: AI-Assisted QA Workflows](ai-assisted-qa-workflows.md)** (and working Python/TypeScript + CI foundations from Tracks 01–02)
- **Core Deliverable:** Your Track 01–04 GitHub repository upgraded with an isolated `evals/` suite containing a versioned golden dataset, deterministic + LLM-as-judge checks (**DeepEval**, **Ragas**, or **Promptfoo**), a multi-turn agent/memory test suite, and basic trace observability (**Langfuse** or **LangSmith**).

> **Assistant-first habit:** Use the coding assistant (Copilot / Claude Code) to scaffold eval scripts, Pydantic schemas, and synthetic edge case prompts but **never let the same model grade its own output unchecked**. Always calibrate LLM judges against human labeled examples and run evals with `temperature=0` where supported.

---

## 1. Golden Datasets & Eval Foundations

Traditional unit tests assert exact equality. LLM outputs are probabilistic so the test oracle becomes a **versioned golden dataset** paired with clear pass/fail rubrics and regression thresholds.

- [ ] **Dataset design:** Build a small, high-signal dataset (25–50 curated cases to start) covering:
  - **Happy paths** (representative user queries with expected facts/actions).
  - **Edge cases & ambiguity** (underspecified inputs, typos, multi-intent prompts, unsupported languages).
  - **Negative / refusal cases** (out-of-scope questions where the model *must* abstain or say "I don't know").
  - **Regression cases** (every production bug or hallucination turned into a permanent test case).
- [ ] **Versioning & decoupling:** Store datasets in version control (JSONL/YAML/CSV) with unique IDs, tags, and expected metadata decoupled from prompt templates and application code.
- [ ] **Run metadata & baselines:** Record the model name/version, prompt hash, temperature, retrieval config, and latency/token cost alongside every eval run so you can compare two changes apples-to-apples.

---

## 2. Deterministic vs. LLM-as-Judge Evaluation

Run cheap, fast, deterministic checks *first*, only pay for LLM-as-judge grading where semantic meaning or nuance actually matters.

- [ ] **Deterministic graders (fast, zero flakiness):**
  - **Schema & format validation:** Strict JSON/Pydantic parsing, required keys, enum constraints.
  - **Rule-based checks:** Regex patterns, exact/substring assertions, citation URL/ID presence, max length, and forbidden phrase checks.
  - **Code-based metrics:** Token count, latency (`p95`/`p99`), and cost-per-request budgets.
- [ ] **LLM-as-Judge graders (semantic nuance):**
  - **Rubric design:** Use concrete, binary or tightly anchored rubrics (e.g., 1–5 with explicit definitions for each score) instead of vague *"is this good?"* prompts.
  - **Judge calibration & bias checks:** Spot-check judge verdicts against human labels to watch for verbosity bias, position bias (in pairwise comparisons), and self-preference bias.
  - **Determinism:** Use `temperature=0` and structured output for judge calls.
- [ ] **Eval tooling (pick one primary):**
  - **Promptfoo:** YAML-driven prompt regression matrices, CLI/CI-friendly thresholds, side-by-side model comparison.
  - **DeepEval:** `pytest`-native assertions (`AnswerRelevancy`, `Faithfulness`, `GEval`) that fit naturally into Python SDET repos.
  - **Ragas:** Purpose-built metrics for retrieval-augmented pipelines.

---

## 3. Evaluating RAG (Retrieval-Augmented Generation)

A RAG system can fail in two separate places: **retrieval** (it fetched the wrong documents) or **generation** (it ignored or distorted the right documents). Evaluate both independently.

- [ ] **Retrieval metrics (did we find the right context?):**
  - **Context Precision / Recall:** Are the retrieved chunks actually relevant, and did we retrieve all the facts needed to answer?
  - **Chunking & top-k checks:** Verify that tuning chunk size, overlap, or `top_k` improves recall without blowing up token cost or adding distracting noise.
- [ ] **Generation metrics (did the model stay grounded?):**
  - **Faithfulness (Groundedness):** Are every claim and number in the answer directly supported by the retrieved context—zero invented facts?
  - **Answer Relevancy:** Does the output directly answer the user's question rather than dodging or dumping raw context?
  - **Citation accuracy:** Confirm inline citations actually point to the chunk that supports the claim.
- [ ] **Stale & conflicting docs:** Test what happens when retrieved documents are outdated or contradict each other.

---

## 4. Testing AI Agents, Tool Calls & Memory

When an LLM can call tools, plan multi-step loops, and persist memory across turns, single-turn answer scoring isn't enough—you must verify **trajectory**, **state**, and **memory hygiene**.

- [ ] **Tool-call & trajectory checks:**
  - Verify the agent picks the **right tool** with **valid arguments** (schema-checked).
  - Assert step limits / loop guards so a confused agent cannot spin indefinitely or rack up runaway token bills.
  - Mock side-effecting tools (payments, emails, deletes) at the boundary during automated evals.
- [ ] **Memory testing dimensions:**
  - **Recall:** Can the agent accurately retrieve facts saved in earlier turns/sessions?
  - **Freshness:** When a user updates a preference or fact, does the newer value supersede the old one?
  - **Contradiction handling:** How does the agent resolve conflicting facts stored in memory or retrieved context?
  - **Forgetting / Deletion:** When asked to forget or delete data, is it actually excluded from subsequent recalls and vector queries?
  - **Cross-user isolation:** Verify User A's memory, conversation history, or vector embeddings can *never* leak into User B's session.

---

## 5. Observability & Tracing (Langfuse / LangSmith)

You cannot debug a multi-step RAG or agent failure by looking only at the final string. Instrument every step end-to-end.

- [ ] **Trace anatomy:** Log the full tree of **Input → Prompt Template → Retrieval Chunks → Tool Calls → Model Response → Eval Scores**.
- [ ] **Tooling (pick one):** **Langfuse** (open-source, self-hostable via Docker) or **LangSmith** (managed tracing & dataset workflows).
- [ ] **Production feedback loop:** Tag low-scoring traces, user thumbs-down signals, or tool errors and promote representative failures straight into the golden dataset.
- [ ] **CI regression gates:** Run a small smoke subset (10–20 golden cases) on prompt/model PRs to catch format breaks and faithfulness drops before merging.

---

## Track 05 Deliverable (Definition of Done)

1. **Golden dataset (`evals/datasets/`):** At least **20–30 curated test cases** covering happy paths, edge/ambiguous inputs, and negative/refusal cases, with versioned tags and expected criteria.
2. **Automated eval harness (`evals/`):** Runnable via **DeepEval**, **Ragas**, or **Promptfoo** combining:
   - **Deterministic checks** (JSON/schema validity, required/forbidden fields, latency or token budget).
   - **Semantic / RAG checks** (at least 2 LLM-as-judge metrics such as *Faithfulness* and *Answer Relevancy* with `temperature=0`).
3. **Agent / memory test cases:** At least **3 multi-turn or tool-call tests** demonstrating tool argument validation and at least two memory properties (e.g., *freshness* update + *cross-user isolation* or *forgetting*).
4. **Trace screenshot or walkthrough (`docs/eval-report.md`):** Output from **Langfuse** or **LangSmith** showing a single traced run (prompt, retrieved context/tool call, latency, token cost, and pass/fail score) plus one real failure you caught and fixed.
5. **AI Assistance Note update:** One judge bias, hallucination, or weak rubric you caught during calibration and how you tightened the eval.

---

## Next Track

Proceed to **[Track 06: AI Security & Adversarial Testing](ai-security.md)** to red-team this exact AI pipeline against prompt injection, jailbreaks, PII/data leakage, cross-tenant memory leaks, and unauthorized tool use.
