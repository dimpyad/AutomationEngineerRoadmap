# Automation Engineer Roadmap (2026 - 2027 Edition)

> **A roadmap for Modern and AI-Enabled Automation Engineers**, moving beyond legacy tool checklists toward deterministic quality guardrails, performance & security testing, automated AI evaluation, and production-grade CI/CD gates.

![Edition](https://img.shields.io/badge/Edition-2026--2027-blue)
![Focus](https://img.shields.io/badge/Focus-AI--Enabled_SDET_%26_QE_Architecture-green)
![Status](https://img.shields.io/badge/Status-Active_Modernization-orange)

---

## What Changed in 2026–2027?

The role of the Automation Engineer / SDET has shifted from automating web/mobile/service layers to **building reliable test infrastructure, enforcing non-functional & security gates, and evaluating non-deterministic AI features**.

- **Pruned:** Heavy Java-based exercises, console CRUD menu apps, and outdated checklists *(preserved in the `v1-legacy-baseline` tag for reference)*.
- **Upgraded:** Playwright-first web automation, full **Testing Pyramid** implementation (integration & contract testing), **deterministic guardrails** (linting, static analysis, mutation testing), **Testcontainers / ephemeral environments**, **advanced mocking** (WireMock, Floci), and **classic Performance & Security testing** (NFRs, SAST, DAST, pentesting basics, secret scans).
- **Added:** Dedicated tracks for **AI-Assisted QA Workflows** *(including coverage gap analysis & dashboards)*, **LLM & RAG Evaluation**, **Testing AI Agents & Monitoring**, and **AI Security**.

---

## Core Philosophy

Assure AI assistants are part of every step, from drafting specs to triaging diffs. Every track is designed to end with a **concrete engineering artifact**:

- A runnable test or evaluation harness in GitHub
- A CI/CD release gate with clear thresholds
- A concise review checklist, quality dashboard, or evaluation scorecard
- Lessons learnt note

---

## Choose Your Track

> **Note:**
> - This roadmap is a **guideline**, not a complete syllabus—adapt it to your stack and goals.
> - **Tracks 01 and 02** are the core foundation; complete them before moving to the AI tracks (**04–06**).
> - **Problem solving and critical thinking** aren't separate tracks because they apply to every step here.

| Target Role | Recommended Tracks | Key Outcome |
| :--- | :--- | :--- |
| **SDET** | **01 → 02** *(Foundation)* + **03** | Master **system design fundamentals**, the full Test Pyramid (unit, integration, contract, E2E), ephemeral environments, deterministic guardrails, AWS/CI quality gates, **SLI/SLO/SLA & error budgets**, and performance/security checks. |
| **AI-Enabled SDET** | **01 → 02** *(Prerequisite)* → **04 → 05** | Build on a solid SDET foundation to use AI coding tools safely, close coverage gaps, evaluate LLM/RAG outputs, and test AI agents. |
| **Quality / AI Eval Architect** | **All Tracks (01–06)** + **Capstones** | Shift from writing tests to **designing shared test & evaluation platforms**, owning **org-wide NFR & AI security release gates** (including red-teaming), and turning production incidents into automated regression suites. |

---

## Roadmap Tracks
> **⚡ Starting Point : AI-First Dev Setup:**
> Before writing your first test, set up **one** coding assistant (**VS Code + GitHub Copilot** or **Claude Code**) with a project rules file (`.github/copilot-instructions.md` or `CLAUDE.md`).  
> *See [Section 0 of Modern SDET Foundations](tracks/sdet-foundations.md#0-ai-first-dev-setup-pick-one) for the 5-minute setup.*

| Track | Module | Focus Areas |
| :--- | :--- | :--- |
| **01** | [Modern SDET Foundations](tracks/sdet-foundations.md) | Python/TS essentials, **System Design fundamentals** (APIs, microservices, queues, SQL/NoSQL), **Test Pyramid** (integration & contract tests), **Playwright** (desktop & mobile web; *Appium for native mobile*), deterministic guardrails (linting, static analysis, mutation testing), **Testcontainers & ephemeral environments**, **advanced mocking** (WireMock, Floci), flaky test management |
| **02** | [Cloud, CI/CD & Quality Gates](tracks/cloud-cicd-quality-gates.md) | **GitHub Actions & quality gates** (*block/warn/quarantine*), **cloud cross-browser & real-device testing** (**BrowserStack / LambdaTest / Sauce Labs**), **deployment practices** (canary, blue/green, feature flags, rollbacks), **AWS fundamentals** (IAM, S3, ECS/Lambda, CloudWatch, Secrets Manager), **reliability & observability** (**SLIs, SLOs, SLAs, error budgets**, logs, metrics, traces) |
| **03** | [Performance NFRs & App Security](tracks/performance-and-security.md) | **Performance testing & NFRs** (load, stress, spike, soak, p95/p99 latency with k6/Locust/JMeter), **App Security** (SAST, DAST, secret/dependency scans, API/OWASP Top 10 & pentesting basics) |
| **04** | [AI-Assisted QA Workflows](tracks/ai-assisted-qa-workflows.md) | Governed use of Cursor / Claude Code / Copilot, **prompt & context engineering** (*write, select, compress, isolate*), MCP basics, **AI-assisted test coverage improvement & quality dashboards**, PR review guardrails, avoiding "hope-driven prompting" |
| **05** | [LLM, RAG & Agent Evaluation](tracks/llm-rag-and-agent-evals.md) | **LLM & RAG evals** (golden datasets, deterministic vs. LLM-as-judge with DeepEval / Ragas / Promptfoo); **Testing AI Agents & Memory** (tool calls, multi-step workflows, **agent memory**: recall, freshness, contradiction handling, forgetting & cross-user isolation, tracing failures with Langfuse / LangSmith) |
| **06** | [AI Security & Red-Teaming](tracks/ai-security.md) | **OWASP Top 10 for LLM Applications**, adversarial testing (prompt injection, jailbreaks, PII/data leakage, cross-tenant memory leaks, unauthorized tool use) using **Promptfoo red-team / LLM Vulnerability Scanner (Garak)** |
---

## 2026–2027 Tool Stack Snapshot

Choose **one** primary stack per layer and go deep rather than sampling everything:

| Layer | Primary 2026–2027 Stack | Alternatives |
| :--- | :--- | :--- |
| **Languages** | **Python** *(AI evals, APIs, data pipelines)* & **TypeScript** *(Playwright / web)* | **Java / C#** when working inside established enterprise codebases. |
| **Web, API & Mobile** | **Playwright** *(web & mobile web)*, **PyTest**, Postman / OpenAPI, **Pact** | **Appium** *(native/hybrid mobile)*, **Selenium** *(legacy)* |
| **Mocking & Ephemeral Infra** | **Docker**, **Testcontainers**, **WireMock**, **Floci** *(cloud/service mocking)* | Shared staging envs only when full ephemeral isolation isn't feasible. |
| **Cloud, CI/CD, Device Grids & Observability** | **GitHub Actions**, **BrowserStack** *(cross-browser & real devices)*, **AWS** *(IAM, S3, ECS/Lambda, CloudWatch)*, **OpenTelemetry** | **LambdaTest / Sauce Labs / AWS Device Farm**, GitLab CI / Jenkins, Azure / GCP, Datadog / Prometheus / ELK |
| **Deterministic Guardrails** | **Ruff / ESLint**, **SonarQube / Semgrep**, **Stryker / Pitest / mutmut** *(mutation testing)* | Pair with strict branch protection rules before merging AI-authored PRs. |
| **Performance & App Security** | **k6**, **Locust**, **OWASP ZAP**, **Semgrep / SonarQube**, **TruffleHog / Talisman** | **JMeter / Gatling** for JVM-heavy load testing environments. |
| **AI Coding & Coverage** | **Claude Code**, **Cursor**, **GitHub Copilot**, Playwright MCP | Use for test generation, coverage gap discovery, and reporting dashboards—always under human review. |
| **LLM, RAG & Agent Evals** | **DeepEval**, **Ragas**, **Promptfoo**, **Langfuse** *(open-source)*, **LangSmith** | Custom Python harnesses when domain rubrics need tight control. |
| **AI Security & Red-Teaming** | **Promptfoo red-team**, **Garak**, OWASP LLM Top 10 | Internal guardrail proxies for PII scrubbing & policy enforcement. |

---

## Capstones

- **[Capstone Project Specs](projects/capstone-specs.md)** — Three self-contained portfolio projects aligned to each path:
  1. **SDET Track:** Playwright + API/Contract tests + Testcontainers + GitHub Actions & BrowserStack
  2. **Performance & Security Track:** k6 NFR thresholds + SAST/DAST/secret scan CI gates
  3. **AI Track:** LLM/RAG & Agent evaluation harness + Langfuse tracing + AI security checks

---

## How to Follow This Roadmap

1. **Commit to 1 hour daily (or 4–5 focused hours/week).** Consistency beats weekend marathons.
2. **Build in public.** Push every track's deliverable to a dedicated GitHub repo with a clear README and a green CI badge.
3. **Measure before optimizing.** Know why a test or eval exists, what failure mode it catches, and what it costs to run in CI.
4. **Stay grounded in fundamentals.** AI speeds up authoring, coverage analysis, and triage, but test design, risk-based coverage, and debugging remain human responsibilities.

---

## Maintainer & Connect

Maintained by **Dimpy Adhikary** — Quality Architect.
- **Blog:** [DTestHive (blog.dtesthive.in)](https://blog.dtesthive.in)
- **LinkedIn:** [linkedin.com/in/dimpy-adhikary](https://www.linkedin.com/in/dimpy-adhikary/)

*Found this useful? Consider giving the repo a ⭐ or opening an issue to suggest improvements.*
