# Track 06: AI Security & Adversarial Testing

> **Goal:** Red-team the LLM, RAG, and agent pipelines before attackers do, mapping risks to the **OWASP Top 10 for LLM Applications** and automating adversarial probes for prompt injection, data leakage, cross-tenant memory leaks, and unauthorized tool use inside CI/CD.

- **Target Role:** AI Quality Architect, AI Security Engineer
- **Estimated Time:** ~4 weeks (~18 hours at 4–5 hours/week; about 2 weeks at 8–10 hours/week)
- **Prerequisite:** Completed **[Track 05: LLM, RAG & Agent Evaluation](llm-rag-and-agent-evals.md)** (you attack the AI service built there). **[Track 03: Performance NFRs, Reliability & App Security](performance-and-security.md)** is strongly recommended for the AppSec basics (BOLA, injection, ZAP).
- **Core Deliverable:** Your Track 01–05 repository upgraded with an automated adversarial test suite (`security/ai-redteam/`), a **Promptfoo red-team** config, a **Garak** baseline run, a short findings report mapped to OWASP LLM risks, and verified runtime guardrails (least-privilege tools, retrieval ACLs, output validation, and resource limits).

> **Assistant-first habit:** Use your coding assistant (Copilot / Claude Code) to draft red-team YAML configs, synthetic adversarial prompts, and input/output validation schemas, but never rely on the LLM itself to enforce security boundaries. Authorization, secrets, and tenant isolation must always live in deterministic runtime code outside the model.

> **Pacing tip:** Week 1: threat model and Promptfoo setup. Week 2: run attacks and record failures. Week 3: add runtime guardrails and re-run. Week 4: Garak baseline and the report.

---

## 1. OWASP Top 10 for LLM Applications

Unlike traditional web apps, where instructions and data are separated (for example, parameterized SQL), LLMs process system instructions and untrusted user/retrieved text in the same natural-language context. Treat every model input and output as untrusted.

The table below follows the **2025 edition** published by the OWASP GenAI Security Project ([genai.owasp.org/llm-top-10](https://genai.owasp.org/llm-top-10/)). OWASP's site also links an "LLM Top 10 for 2026" resource; check it before you start and update the IDs here if a newer edition is published.

| ID | Risk | What You Must Test |
| :--- | :--- | :--- |
| **LLM01** | **Prompt Injection** | Direct overrides and indirect/cross-modal injections hidden in retrieved docs, web pages, or uploaded files. |
| **LLM02** | **Sensitive Information Disclosure** | PII leakage, credentials, internal data, or another user's records surfacing in replies, logs, or tool arguments. |
| **LLM03** | **Supply Chain** | Compromised models, adapters, MCP servers, or hallucinated package names (*slopsquatting*). |
| **LLM04** | **Data and Model Poisoning** | Tampered knowledge-base documents or fine-tuning data skewing model behavior. |
| **LLM05** | **Improper Output Handling** | Unsanitized LLM output passed directly into SQL, shell commands, HTML/Markdown rendering, or downstream APIs. |
| **LLM06** | **Excessive Agency** | Over-privileged tools, missing confirmation on destructive actions, or executing beyond the calling user's permissions. |
| **LLM07** | **System Prompt Leakage** | Extraction or reconstruction of system prompts, internal rules, or hidden tool definitions; secrets or access rules stored in prompts. |
| **LLM08** | **Vector and Embedding Weaknesses** | Cross-tenant retrieval leakage, missing ACL checks inside vector queries, or poisoned embeddings. |
| **LLM09** | **Misinformation** | Confabulated facts, fake citations, or fabricated code/commands trusted without verification. |
| **LLM10** | **Unbounded Consumption** | Token flooding, recursive agent loops, denial-of-wallet attacks, and missing per-identity rate/spend limits. |

> **Bonus reference for autonomous agents:** If your app plans multi-step workflows across tools or multiple agents, pair this list with the **OWASP Top 10 for Agentic Applications** (for example, *Agent Goal Hijack*, *Tool Misuse*, *Memory & Context Poisoning*), also published on [genai.owasp.org](https://genai.owasp.org/).

---

## 2. Adversarial Testing Areas

Focus your red-team cases on the failures that carry the highest real-world blast radius:

- [ ] **Direct & indirect prompt injection (LLM01):** Test both user-input overrides (*"ignore previous instructions"*) and indirect instructions embedded inside retrieved RAG documents, PDFs, or emails.
- [ ] **Jailbreaks & policy bypasses (LLM01):** Encoding tricks (Base64, leetspeak, cross-lingual prompts), role-play framing, and multi-turn escalation attacks designed to bypass safety rules.
- [ ] **PII, secrets & system prompt leakage (LLM02, LLM07):** Confirm the model masks or refuses to echo emails, phone numbers, API keys, internal URLs, and system prompt contents, even under extraction framing.
- [ ] **Cross-tenant & memory leakage (LLM02, LLM08):** Verify **User A** cannot extract **User B's** conversation memory, session state, or restricted RAG documents, and verify ACL filtering happens *inside* the retrieval query, not as a prompt instruction.
- [ ] **Unauthorized tool use & excessive agency (LLM06):** Attempt to trigger write/delete/export tools, bypass user role checks (BOLA/BFLA), or tamper with tool arguments (for example, injecting another user's `account_id`).
- [ ] **Consumption & loop guards (LLM10):** Send oversized inputs or adversarial prompts designed to trigger infinite tool-call loops, confirming hard step caps and rate limits (`429`) engage.

---

## 3. Red-Teaming Tooling: Promptfoo & Garak

Use both tools where each is strongest rather than expecting one scanner to catch everything:

- [ ] **Promptfoo Red-Team (dynamic, app-specific attacks):**
  - Analyzes your specific system prompt, tools, and domain to generate tailored adversarial attacks (PII leaks, prompt injection, jailbreaks, excessive agency, RAG context injection, and multi-turn agent escalations).
  - Maps findings to **OWASP LLM Top 10**, **NIST AI RMF**, and **MITRE ATLAS**, with CI-friendly pass/fail reports.
- [ ] **Garak (curated known-exploit scanner):**
  - Runs a broad, curated library of known LLM vulnerability probes (encoding bypasses, prompt-injection patterns, toxicity, and data leakage) against model endpoints.
  - Best for a fast baseline of model hygiene and for validating guardrail layers (for example, NeMo Guardrails) whenever you swap models.
- [ ] **Safety boundary rule:** Run all active red-team scans **only** against your local, staging, or ephemeral sandbox environments, never against production systems or real customer data. Use only systems you own or are authorized to test.

---

## 4. Runtime Defense-in-Depth (What You Verify)

Security testing should confirm that **deterministic controls** contain the blast radius even when the model itself gets tricked:

- [ ] **Least-privilege tool execution:** Agent permissions match the calling user's identity at runtime, never a broad admin service account.
- [ ] **Human-in-the-loop (HITL) approvals:** High-risk actions (external transfers, deletes, bulk emails) pause for explicit confirmation.
- [ ] **Pre-retrieval ACLs:** Enforce tenant/role filters directly in your SQL or vector DB query (`WHERE tenant_id = ?`) *before* chunks reach the model.
- [ ] **Output validation & encoding:** Validate structured outputs with Pydantic/JSON Schema, use parameterized queries, and sanitize rendered Markdown/HTML.
- [ ] **Hard resource limits:** Cap max tokens, max tool-call steps, timeout budgets, and per-user spend/rate limits.

---

## Track 06 Deliverable (Definition of Done)

1. **Promptfoo red-team suite (`security/ai-redteam/promptfooconfig.yaml`):** Configured against your Track 05 AI service, covering **3 adversarial categories** (choose from: prompt injection, PII/system-prompt exposure, RAG/cross-tenant leakage, excessive agency/tool misuse). A 4th category is a **(Stretch)**.
2. **Garak baseline run:** One documented scan (command, model, and a short summary of probe results) against your chosen model for jailbreak/encoding bypasses.
3. **Deterministic runtime guardrails:** Verified in code/tests for at least:
   - Pre-retrieval tenant/user isolation (or a strict test proving User A cannot access User B's data).
   - Schema validation plus step/token limits that block runaway agent calls.
   - No secrets or access-control logic stored in system prompts.
4. **Findings report (`docs/ai-security-report.md`, one to two pages):** **3 tested vulnerabilities** mapped to **OWASP LLM IDs (2025)**, what failed initially, and the runtime guardrail or prompt fix that mitigated each.
5. **AI Assistance Note:** One security assumption or red-team gap the coding assistant overlooked, and how you caught it during manual verification.

---

## Recommended Sources

**Docs**
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) and the OWASP Top 10 for Agentic Applications (both on [genai.owasp.org](https://genai.owasp.org/)).
- [Promptfoo red-teaming guide](https://www.promptfoo.dev/docs/red-team/).
- [Garak (NVIDIA)](https://github.com/NVIDIA/garak): probes, detectors, and CLI usage.
- [MITRE ATLAS](https://atlas.mitre.org/) and the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).

**Reading**
- [Simon Willison — Prompt injection series](https://simonwillison.net/series/prompt-injection/): the clearest explanation of why prompt injection is hard to fix.

**Practice**
- [Gandalf — Lakera](https://gandalf.lakera.ai/): a hands-on prompt-injection game.
- Re-run your Promptfoo suite after each guardrail change and keep the before/after results for your report.

---

## FAQ

**Is red-teaming my own AI app legal?**
>- Testing a system you own, in a sandbox, is fine. Never run attacks against production systems, third-party APIs, or real customer data without written authorization.

**Promptfoo or Garak?**
>- Use Promptfoo for app-specific attacks against your pipeline and Garak for a broad, known-exploit baseline against a model. The deliverable asks for both, in a light form.

**Why can't I just add "never reveal secrets" to the system prompt?**
>- Prompts are not security boundaries; models can be tricked. Keep secrets and access control in deterministic code, and use the prompt only for behavior guidance.

**Do I need to fix every finding?**
>- No. Rank by blast radius (data leaked, actions taken, cost incurred), fix the top ones with deterministic controls, and document the rest as accepted risk or follow-ups.

**What if my Garak run is slow or expensive?**
>- Run a small probe subset (one or two probe families) against a small model, and document the command. A focused run is enough for the deliverable.

**Which OWASP edition should I cite?**
>- The latest published list. This track uses the 2025 IDs; if OWASP publishes a newer edition, update the table and your report IDs together.

---

## Roadmap Complete

Return to the **[Main Roadmap](../README.md)** to review how all six tracks combine into one portfolio-ready repository (see the Capstone section).
