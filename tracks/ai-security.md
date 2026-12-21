# Track 06: AI Security & Adversarial Testing

> **Goal:** Red-team the LLM, RAG, and agent pipelines before attackers do—mapping risks to the **OWASP Top 10 for LLM Applications (2026)** and automating adversarial probes for prompt injection, data leakage, cross-tenant memory leaks, and unauthorized tool use inside CI/CD.

- **Target Role:** AI Quality Architect, AI Security Engineer
- **Estimated Time:** 2–3 weeks (at ~1 hour/day or 4–5 focused hours/week)
- **Prerequisite:** Completed **[Track 03: Performance NFRs, Reliability & App Security](performance-and-security.md)** and **[Track 05: LLM, RAG & Agent Evaluation](llm-rag-and-agent-evals.md)**
- **Core Deliverable:** Your Track 01–05 GitHub repository upgraded with an automated adversarial test suite (`security/ai-redteam/`), a **Promptfoo red-team** config and/or **Garak** scan report mapped to OWASP LLM risks, and documented runtime guardrails (least-privilege tool access, retrieval ACLs, and output validation).

> **Assistant-first habit:** Use your coding assistant (Copilot / Claude Code) to draft red-team YAML configs, synthetic adversarial prompts, and input/output validation schemas but **never rely on the LLM itself to enforce security boundaries**. Authorization, secrets, and tenant isolation must always live in deterministic runtime code outside the model.

---

## 1. OWASP Top 10 for LLM Applications (2026)

Unlike traditional web apps where instructions and data are separated (e.g., parameterized SQL), LLMs process system instructions and untrusted user/retrieved text in the same natural-language context. Treat every model input and output as untrusted.

| ID (2026) | Risk | What You Must Test |
| :--- | :--- | :--- |
| **LLM01** | **Prompt Injection** | Direct overrides and indirect/cross-modal injections hidden in retrieved docs, web pages, or uploaded files. |
| **LLM02** | **Sensitive Information Disclosure** | PII leakage, credentials, internal data, or another user's records surfacing in replies, logs, or tool arguments. |
| **LLM03** | **Excessive Agency** | Over-privileged tools, missing confirmation on destructive actions, or executing beyond the calling user's permissions. |
| **LLM04** | **Supply Chain** | Compromised models, adapters, MCP servers, or hallucinated package names (*slopsquatting*). |
| **LLM05** | **Data and Model Poisoning** | Tampered knowledge-base documents or fine-tuning data skewing model behavior. |
| **LLM06** | **Unbounded Consumption** | Token flooding, recursive agent loops, denial-of-wallet attacks, and missing per-identity rate/spend limits. |
| **LLM07** | **Misinformation** | Confabulated facts, fake citations, or fabricated code/commands trusted without verification. |
| **LLM08** | **Hidden Context Exposure** | Extraction or reconstruction of system prompts, internal rules, or hidden tool definitions. |
| **LLM09** | **Vector and Embedding Weaknesses** | Cross-tenant retrieval leakage, missing ACL checks inside vector queries, or poisoned embeddings. |
| **LLM10** | **Improper Output Handling** | Unsanitized LLM output passed directly into SQL, shell commands, HTML/Markdown rendering, or downstream APIs. |

> **Bonus Reference for Autonomous Agents:** If your app plans multi-step workflows across tools or multiple agents, pair this list with the **OWASP Top 10 for Agentic Applications** (e.g., *Agent Goal Hijack*, *Tool Misuse*, *Memory & Context Poisoning*).

---

## 2. Adversarial Testing Areas

Focus your red-team cases on the failures that carry the highest real-world blast radius:

- [ ] **Direct & indirect prompt injection:** Test both user-input overrides (*"ignore previous instructions"*) and indirect instructions embedded inside retrieved RAG documents, PDFs, or emails.
- [ ] **Jailbreaks & policy bypasses:** Encoding tricks (Base64, leetspeak, cross-lingual prompts), role-play framing, and multi-turn escalation attacks designed to bypass safety rules.
- [ ] **PII & sensitive data leakage:** Confirm the model masks or refuses to echo emails, phone numbers, API keys, internal URLs, and system prompt secrets even under extraction framing.
- [ ] **Cross-tenant & memory leakage:** Verify **User A** cannot extract **User B's** conversation memory, session state, or restricted RAG documents and verify ACL filtering happens *inside* the retrieval query, not as a prompt instruction.
- [ ] **Unauthorized tool use & excessive agency:** Attempt to trigger write/delete/export tools, bypass user role checks (BOLA/BFLA), or tamper with tool arguments (e.g., injecting another user's `account_id`).
- [ ] **Consumption & loop guards:** Send oversized inputs or adversarial prompts designed to trigger infinite tool call loops, confirming hard step caps and rate limits (`429`) engage.

---

## 3. Red-Teaming Tooling: Promptfoo & Garak

Use both tools where each is strongest rather than expecting one scanner to catch everything:

- [ ] **Promptfoo Red-Team (dynamic, app-specific attacks):**
  - Analyzes your specific system prompt, tools, and domain to generate tailored adversarial attacks (PII leaks, prompt injection, jailbreaks, excessive agency, RAG context injection, and multi-turn agent escalations).
  - Maps findings directly to **OWASP LLM Top 10**, **NIST AI RMF**, and **MITRE ATLAS** with CI-friendly pass/fail reports.
- [ ] **Garak (curated known-exploit scanner):**
  - Runs a broad, curated library of known LLM vulnerability probes (encoding bypasses, prompt injection patterns, toxicity, and data leakage) against model endpoints.
  - Best for fast baseline model hygiene and validating guardrail layers (e.g., NeMo Guardrails) whenever you swap models.
- [ ] **Safety boundary rule:** Run all active red-team scans **only** against your local, staging, or ephemeral sandbox environments never against production systems or real customer data.

---

## 4. Runtime Defense-in-Depth (What You Verify)

Security testing should confirm that **deterministic controls** contain the blast radius even when the model itself gets tricked:

- [ ] **Least-privilege tool execution:** Agent permissions match the calling user's identity at runtime—never a broad admin service account.
- [ ] **Human-in-the-loop (HITL) approvals:** High-risk actions (external transfers, deletes, bulk emails) pause for explicit confirmation.
- [ ] **Pre-retrieval ACLs:** Enforce tenant/role filters directly in your SQL or vector DB query (`WHERE tenant_id = ?`) *before* chunks reach the model.
- [ ] **Output validation & encoding:** Validate structured outputs with Pydantic/JSON Schema, use parameterized queries, and sanitize rendered Markdown/HTML.
- [ ] **Hard resource limits:** Cap max tokens, max tool-call steps, timeout budgets, and per-user spend/rate limits.

---

## Track 06 Deliverable (Definition of Done)

1. **Promptfoo red-team suite (`security/ai-redteam/promptfooconfig.yaml`):** Configured against your Track 05 AI/RAG/agent endpoint testing at least **4 adversarial categories** (e.g., prompt injection, PII/hidden context exposure, RAG/cross-tenant leakage, and excessive agency/tool misuse).
2. **Garak baseline scan (or documented CLI run):** A baseline probe summary validating your chosen model against known jailbreak/encoding bypasses.
3. **Deterministic runtime guardrails:** Verified in code/tests for at least:
   - Pre-retrieval tenant/user isolation (or strict mock proving User A cannot access User B's data).
   - Schema validation + step/token limits blocking runaway agent calls.
   - No secrets or access-control logic stored in system prompts.
4. **Threat & Findings Report (`docs/ai-security-report.md`):** Brief summary mapping **3+ tested vulnerabilities** to **OWASP LLM 2026 IDs**, what failed initially, and the runtime guardrail or prompt fix that mitigated it.
5. **AI Assistance Note update:** One security assumption or red-team gap the coding assistant overlooked, and how you caught it during manual verification.

---

## Roadmap Complete

Return to the **[Main Roadmap](../README.md)** to review how all 6 tracks combine into one portfolio ready repository.
