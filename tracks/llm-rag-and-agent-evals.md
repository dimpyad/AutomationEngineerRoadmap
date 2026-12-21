# Track 05: LLM, RAG & Agent Evaluation

> **Goal:** Shift from *using AI to test software* to *testing non-deterministic AI systems themselves*, building reproducible evaluation harnesses, golden datasets, RAG faithfulness checks, agent tool-call/memory tests, and CI-gated LLM tracing.

- **Target Role:** AI Quality Lead/Architect, AI SDET, LLM Eval Engineer
- **Estimated Time:** ~7 weeks (~32 hours at 4–5 hours/week; about 3.5 weeks at 8–10 hours/week)
- **Prerequisite:** Completed **[Track 04: AI-Assisted QA Workflows](ai-assisted-qa-workflows.md)** (and working Python/TypeScript + CI foundations from Tracks 01–02)
- **Core Deliverable:** Your Track 01–04 repository upgraded with a small RAG/agent service under test (`app/ai/`), an isolated `evals/` suite containing a versioned golden dataset, deterministic + LLM-as-a-judge checks (**DeepEval**, **Ragas**, or **Promptfoo**), a multi-turn agent/memory test suite, and basic trace observability (**Langfuse** or **LangSmith**).

> **Assistant-first habit:** Use the coding assistant (Copilot / Claude Code) to scaffold eval scripts, Pydantic schemas, and synthetic edge-case prompts, but never let the same model grade its own output unchecked. Always calibrate LLM judges against human-labeled examples and run evals with `temperature=0` where supported.

> **Pacing tip:** Week 1–2: Section 0 and 1. Week 3–4: Sections 2–3. Week 5–6: Section 4. Week 7: Section 5 and the report. Keep the golden dataset small and high-signal.

---

## 0. The System Under Test (Build or Pick a Minimal AI App)

Tracks 01–04 test a conventional web app. To evaluate (Track 05) and red-team (Track 06) an AI system, you need one to point at. Keep it small: **about 150 lines and one weekend**. An AI coding assistant may scaffold it, and you must understand every tool and prompt.

- [ ] **Service:** A FastAPI (or similar) endpoint such as `POST /ask` in `app/ai/` that takes a `user_id` and a question.
- [ ] **RAG:** 5–10 short Markdown documents (for example, a fictional product FAQ), embedded into an in-memory or Chroma vector store, returning an answer with citations.
- [ ] **Agent tools:** Two mockable tools (for example, `lookup_order(order_id)` and `send_email(to, body)`) with schema-validated arguments and a hard step cap.
- [ ] **Memory:** A simple per-user memory store (a dictionary keyed by `user_id` is enough) the agent can read and write.
- [ ] **Model access:** Any hosted LLM API key, or a local model (for example, via Ollama) to avoid cost. Set a monthly spend cap before you start.

> **Cost note:** A 20-case eval run with two judge metrics typically costs cents on small models. Cache results and run the full suite only when prompts, models, or retrieval settings change.

---

## 1. Golden Datasets & Eval Foundations

Traditional unit tests assert exact equality. LLM outputs are probabilistic, so the test oracle becomes a **versioned golden dataset** paired with clear pass/fail rubrics and regression thresholds.

- [ ] **Dataset design:** Build a small, high-signal dataset (**20 curated cases to start**; grow toward 50 over time) covering:
  - **Happy paths** (representative user queries with expected facts/actions).
  - **Edge cases & ambiguity** (underspecified inputs, typos, multi-intent prompts, unsupported languages).
  - **Negative / refusal cases** (out-of-scope questions where the model *must* abstain or say "I don't know").
  - **Regression cases** (every production bug or hallucination turned into a permanent test case).
- [ ] **Versioning & decoupling:** Store datasets in version control (JSONL/YAML/CSV) with unique IDs, tags, and expected metadata, decoupled from prompt templates and application code.
- [ ] **Run metadata & baselines:** Record the model name/version, prompt hash, temperature, retrieval config, and latency/token cost alongside every eval run so you can compare two changes apples-to-apples.

---

## 2. Deterministic vs. LLM-as-a-Judge Evaluation

Run cheap, fast, deterministic checks *first*, and pay for LLM-as-a-judge grading only where semantic meaning or nuance actually matters.

- [ ] **Deterministic graders (fast, zero flakiness):**
  - **Schema & format validation:** Strict JSON/Pydantic parsing, required keys, enum constraints.
  - **Rule-based checks:** Regex patterns, exact/substring assertions, citation URL/ID presence, max length, and forbidden-phrase checks.
  - **Code-based metrics:** Token count, latency (`p95`/`p99`), and cost-per-request budgets.
- [ ] **LLM-as-a-judge graders (semantic nuance):**
  - **Rubric design:** Use concrete, binary or tightly anchored rubrics (for example, 1–5 with explicit definitions for each score) instead of vague *"is this good?"* prompts.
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
  - **Faithfulness (Groundedness):** Is every claim and number in the answer directly supported by the retrieved context, with zero invented facts?
  - **Answer Relevancy:** Does the output directly answer the user's question rather than dodging or dumping raw context?
  - **Citation accuracy:** Confirm inline citations actually point to the chunk that supports the claim.
- [ ] **Stale & conflicting docs:** Test what happens when retrieved documents are outdated or contradict each other.

---

## 4. Testing AI Agents, Tool Calls & Memory

When an LLM can call tools, plan multi-step loops, and persist memory across turns, single-turn answer scoring isn't enough. You must verify **trajectory**, **state**, and **memory hygiene**.

- [ ] **Tool-call & trajectory checks:**
  - Verify the agent picks the **right tool** with **valid arguments** (schema-checked).
  - Assert step limits and loop guards so a confused agent cannot spin indefinitely or rack up runaway token bills.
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
- [ ] **Tooling (pick one):** **Langfuse** (open-source, self-hostable via Docker) or **LangSmith** (managed tracing and dataset workflows).
- [ ] **Production feedback loop:** Tag low-scoring traces, user thumbs-down signals, or tool errors, and promote representative failures straight into the golden dataset.
- [ ] **CI regression gates:** Run a small smoke subset (10 golden cases) on prompt/model PRs to catch format breaks and faithfulness drops before merging.

---

## Track 05 Deliverable (Definition of Done)

1. **System under test (`app/ai/`):** The minimal RAG/agent service from Section 0, with a README line explaining how to start it and which model it uses.
2. **Golden dataset (`evals/datasets/`):** **20 curated test cases** covering happy paths, edge/ambiguous inputs, and negative/refusal cases, with versioned tags and expected criteria.
3. **Automated eval harness (`evals/`):** Runnable via **one** of DeepEval, Ragas, or Promptfoo, combining:
   - **Deterministic checks** (JSON/schema validity, required/forbidden fields, latency or token budget).
   - **Semantic / RAG checks** (**2 LLM-as-a-judge metrics**, such as *Faithfulness* and *Answer Relevancy*, with `temperature=0`).
4. **Agent / memory test cases:** **3 multi-turn or tool-call tests** demonstrating tool-argument validation and at least two memory properties (for example, *freshness* plus *cross-user isolation* or *forgetting*).
5. **Trace screenshot and short report (`docs/eval-report.md`):** Output from **Langfuse** or **LangSmith** showing one traced run (prompt, retrieved context/tool call, latency, token cost, pass/fail score), plus one real failure you caught and fixed.
6. **AI Assistance Note:** One judge bias, hallucination, or weak rubric you caught during calibration and how you tightened the eval.

*(Stretch: a CI smoke job that runs 10 golden cases on prompt changes; an eval cost-per-run line in the report.)*

---

## Recommended Sources

**Docs**
- [Promptfoo](https://www.promptfoo.dev/docs/intro/), [DeepEval](https://deepeval.com/docs/getting-started), and [Ragas](https://docs.ragas.io/): pick one for your harness.
- [Langfuse](https://langfuse.com/docs) and [LangSmith](https://docs.smith.langchain.com/): tracing and datasets.

**Reading**
- [Your AI Product Needs Evals — Hamel Husain](https://hamel.dev/blog/posts/evals/): the most practical introduction to error analysis and eval design.
- [Task-Specific LLM Evals that Do & Don't Work — Eugene Yan](https://eugeneyan.com/writing/evals/).
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685): the source for judge biases (position, verbosity, self-preference).

**Practice**
- Manually label 10 of your golden cases, then compare your labels with the judge's. The disagreements tell you where to tighten the rubric.

---

## FAQ

**Do I need to build an AI app before I can evaluate one?**
>- Yes, but a small one. Section 0 describes a minimal RAG/agent service. Track 06 attacks the same service, so build it once.

**How big should the golden dataset be?**
>- Start with 20 high-quality cases. Ten well-chosen edge cases beat 200 generic ones. Add every production bug as a new regression case.

**Can the same model grade its own answers?**
>- Avoid it. Models favor their own outputs (self-preference bias). Use a different judge model, a human spot-check, or both.

**What does an eval run cost?**
>- Usually cents on small models for 20 cases. Cache results, use a cheaper judge for iteration, and run the full suite only when prompts, models, or retrieval settings change.

**Promptfoo, DeepEval, or Ragas?**
>- Promptfoo for YAML-driven prompt regression and CI thresholds, DeepEval for pytest-style Python tests, Ragas for RAG-specific metrics. Pick one; add another only when it fills a clear gap.

**What if my eval scores fluctuate between runs?**
>- Use `temperature=0`, fix the model version, record run metadata, and compare against a baseline with a tolerance rather than an exact score.

**What is the difference between faithfulness and relevancy?**
>- Faithfulness asks whether the answer is supported by the retrieved context. Relevancy asks whether it answers the question. An answer can be faithful and irrelevant, or relevant and unfaithful.

---

## Next Track

Proceed to **[Track 06: AI Security & Adversarial Testing](ai-security.md)** to red-team this exact AI pipeline against prompt injection, jailbreaks, PII/data leakage, cross-tenant memory leaks, and unauthorized tool use.
