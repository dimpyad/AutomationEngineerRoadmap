# Track 04: AI-Assisted QA Workflows

> **Goal:** Move toward governed, repeatable AI-assisted engineering workflows where AI assistants accelerate test design, coverage analysis, and triage, while deterministic guardrails and human judgment own overall quality.

- **Target Role:** AI-Enabled SDET, AI Quality Lead/Architect
- **Estimated Time:** ~3 weeks (~14 hours at 4–5 hours/week; about 1.5 weeks at 8–10 hours/week)
- **Prerequisite:** Completed **[Track 01: Modern SDET Foundations](sdet-foundations.md)** (including Section 0, AI-First Dev Setup) and **[Track 02: Cloud, CI/CD & Quality Gates](cloud-cicd-quality-gates.md)**. [Track 03](performance-and-security.md) is recommended but not required.
- **Core Deliverable:** Your Track 01–02 repository (plus Track 03, if completed) upgraded with governed assistant rules (`CLAUDE.md` / `.github/copilot-instructions.md` / `.cursor/rules/`), a short prompt library, one MCP-backed QA workflow, an AI-assisted coverage gap report, and a PR review checklist.

> **Assistant-first habit:** Treat your coding assistant like a junior engineer with zero memory of your product knowledge or production outages. Give it scoped context, clear constraints, and deterministic checks, and never merge generated tests purely because they are green.

---

## 1. Governed Use of Copilot / Claude Code / Cursor

Unstructured AI usage produces brittle artifacts (tests, mocks, bloated frameworks) and false confidence. Govern the tool inside the repository so every contributor gets consistent and safe output.

- [ ] **Repository-level rules files:** Maintain version-controlled instructions in `CLAUDE.md`, `.github/copilot-instructions.md`, or `.cursor/rules/` that specify project-specific details.
- [ ] **Data & privacy boundaries:** Know what must never leave your machine or enter prompts (production logs with PII, API keys, customer payloads, proprietary auth tokens).
- [ ] **Right-sized loops:** Use inline/edit modes for small refactors and fixture updates; reserve agentic terminal loops (explore → write → run → fix) for bounded, testable tasks with clear pass/fail criteria.
- [ ] **Human ownership rule:** The author of the PR, not the model, owns every assertion, edge case, and security assumption in the diff.

---

## 2. Prompt & Context Engineering (Write, Select, Compress, Isolate)

Poor output from an AI assistant is usually a **context problem**, not a model problem. Replace vague one-liners with disciplined context management.

- [ ] **Write:** Give the assistant concrete inputs (specs, acceptance criteria, error schemas, existing test fixtures) instead of *"write tests for checkout."*
- [ ] **Select:** Attach only the relevant files (route handler, schema, target test file). Dumping the entire repo degrades signal and increases hallucinations.
- [ ] **Compress:** Summarize long PR diffs, stack traces, or requirement docs into crisp constraints, invariants, and boundary conditions before generating tests.
- [ ] **Isolate:** Separate **test design** (listing risks, failure modes, and negative cases from the spec) from **test coding** (implementing approved scenarios in pytest/Playwright). This prevents circular validation, where tests merely mirror buggy implementation code.

---

## 3. MCP (Model Context Protocol) Basics

MCP lets a coding assistant pull live, structured context from tools instead of relying on stale copy-pasted snippets.

- [ ] **Core mental model:** Understand how **MCP servers** expose tools/resources (browser DOM, OpenAPI docs, GitHub PRs, issue trackers, databases) to an **MCP client** (VS Code/Copilot, Claude Code, Cursor).
- [ ] **Playwright MCP in practice:** Use `@playwright/mcp` against your **local or ephemeral app** to inspect real accessibility trees, validate user-facing locators, and debug failing states interactively.
- [ ] **Read-only vs. write guardrails:** Default to read-only MCP access for exploratory analysis, log triage, and test design. Require explicit confirmation for any tool call that mutates state, creates issues, or touches external environments.
- [ ] **Token & noise hygiene:** Disable unused MCP servers so bulky tool schemas don't crowd the context window or slow down agent loops.

---

## 4. AI-Assisted Test Coverage Improvement & Quality Dashboards

Use AI to spot blind spots across specs, code diffs, and CI history.

- [ ] **Spec-to-test gap analysis:** Feed acceptance criteria and current test filenames/descriptions to identify missing boundary conditions, negative flows, auth/permission checks, and error-state UI paths.
- [ ] **Mutation-backed verification:** Pair AI-generated tests with mutation testing (`mutmut` / `Stryker`, introduced in Track 01) or manual negative-case checks to catch weak or tautological assertions that stay green even when business logic breaks.
- [ ] **CI failure triage summaries:** Generate concise failure groupings from JUnit XML, Playwright traces, and CI logs (for example, product regression vs. environment flake vs. locator drift) to speed up PR turnaround.
- [ ] **Lightweight quality dashboards:** Track actionable signals over time rather than raw test count:
  - **Pass rate** and **top flaky tests** (from Track 01/02 CI runs).
  - **Coverage delta on changed files** and **defect escape rate**.
  - **AI-assisted test rejection/rework patterns** (which generated patterns needed manual fixes).

---

## 5. PR Review Guardrails for AI-Generated Tests

Reviewing AI-generated test PRs requires a sharper eye than reviewing handwritten ones. Generated code often *looks* clean while silently weakening coverage.

- [ ] **Assertion integrity:** Verify tests assert on real user-visible outcomes or API contracts.
- [ ] **No silent downgrades:** Check diffs carefully for removed assertions, loosened timeouts, added `retries`, `.skip()`/`.only()`, or overly broad mocks that hide integration bugs.
- [ ] **Isolation & determinism:** Confirm no shared mutable state, hardcoded timestamps/IDs, or arbitrary sleeps slipped in.
- [ ] **PR size & traceability:** Keep AI-assisted PRs small and scoped to one feature or bug, with a short note linking each new test to the risk or requirement it covers.

---

## Track 04 Deliverable (Definition of Done)

1. **Repository governance file:** One tailored `CLAUDE.md`, `.github/copilot-instructions.md`, or `.cursor/rules/` file covering test pyramid placement, locator rules, and forbidden shortcuts.
2. **Reusable prompt pack (`docs/qa-prompts.md`):** **3 short, scoped prompts** demonstrating *Write / Select / Compress / Isolate*:
   - Risk and boundary-case derivation from a spec (before coding).
   - Generating a Playwright or API test using existing fixtures.
   - Triaging a failing CI trace/log into root-cause buckets.
3. **One documented MCP workflow:** A screenshot or short walkthrough showing how you used **Playwright MCP** (or another read-only MCP server) against your local sample app to generate or fix a resilient test.
4. **Coverage gap snapshot (`docs/quality-dashboard.md`):** A Markdown table listing **3 missing test scenarios** found via AI-assisted review, plus 2–3 CI health numbers from Track 02 (pass rate, flaky count, run time). A generated chart is a **(Stretch)**.
5. **AI PR Review Checklist (`docs/ai-pr-review-checklist.md`):** A concise checklist applied to **one** AI-assisted test PR in your repo, noting at least one weak assertion or anti-pattern you caught and fixed.
6. **AI Assistance Note:** One case where context you supplied (or failed to supply) changed the quality of the assistant's output, and what you changed in your prompt or rules file as a result.

---

## Recommended Sources

**Docs**
- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/overview) and [GitHub Copilot documentation](https://docs.github.com/en/copilot): rules files, agent modes, and settings.
- [Cursor documentation](https://docs.cursor.com/): project rules.
- [Model Context Protocol](https://modelcontextprotocol.io/): concepts, servers, and clients.
- [Playwright MCP server](https://github.com/microsoft/playwright-mcp): setup and tool list.

**Reading**
- [Building effective agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents).
- [Effective context engineering for AI agents — Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).

**Practice**
- Take one failing CI log from your own repo and compare three prompts: a vague one, a scoped one, and a scoped one with isolated test-design and test-coding steps. Record which gave the best result in `docs/qa-prompts.md`.

---

## FAQ

**Which assistant should I use?**
>- Whichever you finished setting up in Track 01. The principles (rules file, scoped context, human review) transfer across tools.

**What must never go into a prompt?**
>- Production logs with PII, API keys and tokens, customer data, and anything your employer's policy prohibits. Use synthetic or scrubbed data instead.

**Why separate test design from test coding?**
>- If the assistant derives tests from the implementation, the tests tend to confirm the implementation, bugs included. Designing from the spec first keeps the tests independent.

**Is MCP required?**
>- No. It is a useful extension for live context. One documented, read-only workflow is enough for this track.

**How do I know an AI-written test is any good?**
>- Run it against a deliberately broken version of the code (or a mutation tool). If it still passes, the assertion is weak.

**Can I merge AI-generated tests if CI is green?**
>- Not without review. Check for removed assertions, loosened timeouts, added retries, and overly broad mocks (see Section 5).

---

## Next Track

Proceed to **[Track 05: LLM, RAG & Agent Evaluation](llm-rag-and-agent-evals.md)** to shift from *using AI to test software* to *testing AI systems themselves*, using golden datasets, deterministic vs. LLM-as-a-judge evals, RAG faithfulness, and agent memory/tool-call testing.
