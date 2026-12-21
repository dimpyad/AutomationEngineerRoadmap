# Automation Engineer Roadmap (2026 - 2027 Edition)

> **A roadmap for modern and AI-enabled automation engineers**, moving beyond legacy tool checklists toward deterministic quality guardrails, performance and security testing, automated AI evaluation, and production-grade CI/CD gates.

![Edition](https://img.shields.io/badge/Edition-2026--2027-blue)
![Focus](https://img.shields.io/badge/Focus-AI--Enabled_SDET_%26_QE_Architecture-green)
![Status](https://img.shields.io/badge/Status-Active_Modernization-orange)

---

## What Changed in 2026–2027?

The role of the Automation Engineer / SDET has shifted from automating web/mobile/service layers to **building reliable test infrastructure, enforcing non-functional and security gates, and evaluating non-deterministic AI features**.

- **Pruned:** Heavy Java-based exercises, console CRUD menu apps, and outdated checklists *(preserved in the `v1-legacy-baseline` tag for reference)*.
- **Upgraded:** Playwright-first web automation, the full **Testing Pyramid** (integration and contract testing), **deterministic guardrails** (linting, static analysis, mutation testing), **Testcontainers / ephemeral environments**, and **classic performance and security testing** (NFRs, SAST, DAST, pentesting basics, secret scans). Advanced mocking (WireMock, Floci) is available as a stretch topic.
- **Added:** Dedicated tracks for **AI-Assisted QA Workflows** *(including coverage gap analysis and dashboards)*, **LLM & RAG Evaluation**, **Testing AI Agents & Monitoring**, and **AI Security**.

---

## Core Philosophy

Make AI assistants part of every step, from drafting specs to triaging diffs under human review. Every track ends with a **concrete engineering artifact**:

- A runnable test or evaluation harness in GitHub
- A CI/CD release gate with clear thresholds
- A concise review checklist, quality dashboard, or evaluation scorecard
- A short **AI Assistance Note**: what the assistant got wrong and how you caught it

---

## Choose Your Track

> **Note:**
> - This roadmap is a **guideline**, not a complete syllabus. Adapt it to your stack and goals.
> - **Tracks 01 and 02** are the core foundation. Complete them before the AI tracks (**04–06**).
> - **Problem solving and critical thinking** aren't separate tracks because they apply to every step here.
> - Deliverables are sized for **4–5 hours per week**. Items marked **(Stretch)** are optional.

| Target Role | Recommended Tracks | Key Outcome |
| :--- | :--- | :--- |
| **SDET** | **01 → 02 → 03** | Master **system design fundamentals**, the full Test Pyramid (unit, integration, contract, E2E), ephemeral environments, deterministic guardrails, CI quality gates, **SLI/SLO & error budgets**, and performance/security checks. |
| **AI-Enabled SDET** | **01 → 02** *(Prerequisite)* → **04 → 05 → 06** *(03 recommended)* | Build on a solid SDET foundation to use AI coding tools safely, close coverage gaps, evaluate LLM/RAG outputs, test AI agents, and run basic AI security checks. |
| **Quality / AI Eval Architect** | **All Tracks (01–06)** + **Capstone** | Shift from writing tests to **designing shared test and evaluation platforms**, owning **org-wide NFR and AI security release gates** (including red-teaming). |

---

## Roadmap Tracks

> **⚡ Starting Point: AI-First Dev Setup**
> Before writing your first test, set up **one** coding assistant (**VS Code + GitHub Copilot** or **Claude Code**) with a project rules file (`.github/copilot-instructions.md` or `CLAUDE.md`).
> *See [Section 0 of Modern SDET Foundations](tracks/sdet-foundations.md#0-ai-first-dev-setup-pick-one) for the 5-minute setup.*

| Track | Module | Time (4–5 h/week) | Focus Areas |
| :--- | :--- | :--- | :--- |
| **01** | [Modern SDET Foundations](tracks/sdet-foundations.md) | ~6 weeks | Python/TS essentials, **system design fundamentals** (APIs, microservices, queues, SQL/NoSQL), **Test Pyramid** (integration and contract tests), **Playwright** (desktop and mobile web; *Appium for native mobile*), deterministic guardrails (linting, static analysis, mutation testing), **Testcontainers and ephemeral environments**, flaky test management; *(Stretch: WireMock, Floci)* |
| **02** | [Cloud, CI/CD & Quality Gates](tracks/cloud-cicd-quality-gates.md) | ~4 weeks | **GitHub Actions and quality gates** (*block/warn/quarantine*), **cloud cross-browser and real-device testing** (**BrowserStack / LambdaTest / Sauce Labs**), **deployment practices** (canary, blue/green, feature flags, rollbacks), **AWS fundamentals** (IAM, S3, ECS/Lambda, CloudWatch, Secrets Manager) |
| **03** | [Performance NFRs, Reliability & App Security](tracks/performance-and-security.md) | ~6 weeks | **Performance testing and NFRs** (load, stress, spike, soak, p95/p99 latency with k6/Locust/JMeter), **reliability and observability** (**SLIs, SLOs, SLAs, error budgets**, logs, metrics, traces), **App Security** (SAST, DAST, secret/dependency scans, API/OWASP Top 10 and pentesting basics) |
| **04** | [AI-Assisted QA Workflows](tracks/ai-assisted-qa-workflows.md) | ~3 weeks | Governed use of Cursor / Claude Code / Copilot, **prompt and context engineering** (*write, select, compress, isolate*), MCP basics, **AI-assisted test coverage improvement and quality dashboards**, PR review guardrails, avoiding "hope-driven prompting" |
| **05** | [LLM, RAG & Agent Evaluation](tracks/llm-rag-and-agent-evals.md) | ~7 weeks | A minimal **AI app under test**, **LLM and RAG evals** (golden datasets, deterministic vs. LLM-as-a-judge with DeepEval / Ragas / Promptfoo), **testing AI agents and memory** (tool calls, multi-step workflows, recall, freshness, contradiction handling, forgetting, cross-user isolation), tracing failures with Langfuse / LangSmith |
| **06** | [AI Security & Red-Teaming](tracks/ai-security.md) | ~4 weeks | **OWASP Top 10 for LLM Applications**, adversarial testing (prompt injection, jailbreaks, PII/data leakage, cross-tenant memory leaks, unauthorized tool use) using **Promptfoo red-team** and **Garak** |

---

## Suggested Timeline

Estimates assume **4–5 focused hours per week**. At 8–10 hours per week, divide by roughly two.

| Path | Tracks | Time | Approx. Hours |
| :--- | :--- | :--- | :--- |
| **SDET** | 01 + 02 + 03 | ~16 weeks | ~72 |
| **AI-Enabled SDET** | 01 + 02 + 04 + 05 + 06 | ~24 weeks (+6 if you add 03) | ~109 (+27) |
| **Quality / AI Eval Architect** | 01–06 + Capstone | ~32 weeks | ~145 |

---

## Capstone (Architect Path)

Consolidate the six track deliverables into **one portfolio-ready repository** (about 2 weeks, ~9 hours):

- [ ] A top-level `README.md` with an architecture diagram, one-command setup, and links to each track's deliverable.
- [ ] One end-to-end CI run (block/warn/quarantine gates, security scans, and a small eval smoke job).
- [ ] A one-page **quality strategy** (risks, test layers, release gates, and what you deliberately do not test).
- [ ] A short write-up or demo (blog post or 5-minute video) explaining the trade-offs you made.

---

## 2026–2027 Tool Stack Snapshot

Choose **one** primary stack per layer and go deep rather than sampling everything:

| Layer | Primary 2026–2027 Stack | Alternatives |
| :--- | :--- | :--- |
| **Languages** | **Python** *(AI evals, APIs, data pipelines)* and **TypeScript** *(Playwright / web)* | **Java / C#** when working inside established enterprise codebases. |
| **Web, API & Mobile** | **Playwright** *(web and mobile web)*, **PyTest**, Postman / OpenAPI, **Pact** | **Appium** *(native/hybrid mobile)*, **Selenium** *(legacy)* |
| **Mocking & Ephemeral Infra** | **Docker**, **Testcontainers** | **WireMock**, **Floci** / **LocalStack** *(cloud/service mocking; stretch)*. Shared staging environments only when full ephemeral isolation isn't feasible. |
| **Cloud, CI/CD, Device Grids & Observability** | **GitHub Actions**, **BrowserStack** *(cross-browser and real devices)*, **AWS** *(IAM, S3, ECS/Lambda, CloudWatch)*, **OpenTelemetry** | **LambdaTest / Sauce Labs / AWS Device Farm**, GitLab CI / Jenkins, Azure / GCP, Datadog / Prometheus / ELK |
| **Deterministic Guardrails** | **Ruff / ESLint**, **Semgrep / SonarQube**, **Stryker / Pitest / mutmut** *(mutation testing)* | Pair with strict branch protection rules before merging AI-authored PRs. |
| **Performance & App Security** | **k6**, **Locust**, **OWASP ZAP**, **Semgrep / CodeQL**, **Gitleaks**, **Trivy** | **JMeter / Gatling** for JVM-heavy load testing environments; **TruffleHog** for secret scanning. |
| **AI Coding & Coverage** | **Claude Code**, **Cursor**, **GitHub Copilot**, Playwright MCP | Use for test generation, coverage gap discovery, and reporting dashboards, always under human review. |
| **LLM, RAG & Agent Evals** | **DeepEval**, **Ragas**, **Promptfoo**, **Langfuse** *(open-source)*, **LangSmith** | Custom Python harnesses when domain rubrics need tight control. |
| **AI Security & Red-Teaming** | **Promptfoo red-team**, **Garak**, OWASP LLM Top 10 | Internal guardrail proxies for PII scrubbing and policy enforcement. |

---

## How to Follow This Roadmap

1. **Commit to 1 hour daily (or 4–5 focused hours per week).** Consistency beats weekend marathons.
2. **Build in public.** Push every track's deliverable to a dedicated GitHub repo with a clear README and a green CI badge.
3. **Measure before optimizing.** Know why a test or eval exists, what failure mode it catches, and what it costs to run in CI.
4. **Stay grounded in fundamentals.** AI speeds up authoring, coverage analysis, and triage, but test design, risk-based coverage, and debugging remain human responsibilities.
5. **Ship the smallest deliverable first.** A working minimal version beats an unfinished ambitious one; add Stretch items later.

---

## FAQ

**Which track do I start with?**
>- Starts with Track 01, then Track 02. After that, follow the path for your target role (see *Choose Your Track*).

**Python or TypeScript?**
>- Use the language your target employers use. If undecided: TypeScript for Playwright UI tests, Python for APIs and AI evals. Keep each track's repo to one primary language where possible.

**How much will the AI tracks cost?**
>- Often under a few dollars per track with small models, caching, and a small golden dataset. Set a monthly spend cap on any API key and consider a local model for experiments.

**Do I need paid cloud accounts?**
>- No. Free tiers, trials, and documented dry-runs are accepted wherever a deliverable mentions a cloud service.

**Can I skip Track 03 on the AI path?**
>- Yes, but it is recommended before Track 06: the AppSec basics (BOLA, injection, scanning) carry directly into AI security testing.

**I'm behind schedule. What do I cut?**
>- Drop **Stretch** items first, then reduce deliverable counts (for example, 2 prompts instead of 3). Never drop the AI Assistance Note or the CI run, they are the proof that the work is real.

---

## Glossary

| Term | Meaning |
| :--- | :--- |
| **Agent** | An LLM-driven program that plans steps and calls tools to reach a goal. |
| **BOLA / IDOR** | Broken Object Level Authorization / Insecure Direct Object Reference: accessing another user's resource by changing an ID. |
| **Canary release** | Sending a small share of traffic to a new version first, then expanding if health checks pass. |
| **Blue/Green deployment** | Running two identical environments and switching traffic between them for instant rollback. |
| **Contract test** | A test that verifies the agreed API shape between a consumer and a provider without running the whole system. |
| **DAST** | Dynamic Application Security Testing: scanning a *running* app for vulnerabilities (for example, OWASP ZAP). |
| **Deterministic guardrail** | An automated, non-AI check (lint, type check, test, scan) that gives the same result every run. |
| **Error budget** | The amount of unreliability an SLO allows over a period; spending it fast pauses feature work. |
| **Ephemeral environment** | A short-lived, isolated environment created for a test run and destroyed afterwards. |
| **Eval** | An automated test of an AI system's output quality, usually against a golden dataset. |
| **Excessive agency** | An AI agent holding more permissions or autonomy than its task needs. |
| **Faithfulness (groundedness)** | Whether an answer's claims are supported by the retrieved context. |
| **Feature flag** | A runtime switch that turns a feature on or off without a new deployment. |
| **Flaky test** | A test that passes and fails on the same code without changes. |
| **Golden dataset** | A versioned set of curated inputs with expected outcomes or criteria used to evaluate an AI system. |
| **HITL** | Human-in-the-loop: a person must approve high-risk actions. |
| **Jailbreak** | A prompt crafted to bypass a model's safety rules. |
| **LLM-as-a-judge** | Using one LLM to grade another LLM's output against a rubric. |
| **MCP** | Model Context Protocol: a standard way for AI assistants to access tools and data. |
| **Mutation testing** | Deliberately changing code to check whether your tests fail; a measure of assertion strength. |
| **NFR** | Non-Functional Requirement: performance, reliability, security, and similar qualities. |
| **p95 / p99** | The latency under which 95% / 99% of requests complete; measures the slow tail. |
| **Prompt injection** | Untrusted text that makes a model follow attacker instructions instead of the developer's. |
| **RAG** | Retrieval-Augmented Generation: fetching relevant documents and giving them to an LLM as context. |
| **Red-teaming** | Systematically attacking a system to find weaknesses before real attackers do. |
| **SAST** | Static Application Security Testing: scanning source code for vulnerabilities (for example, Semgrep). |
| **SCA** | Software Composition Analysis: scanning dependencies and images for known vulnerabilities. |
| **SDET** | Software Development Engineer in Test: an engineer who builds test infrastructure and automation. |
| **SLI / SLO / SLA** | Service Level Indicator (what you measure) / Objective (internal target) / Agreement (external commitment). |
| **Test Pyramid** | A strategy with many fast unit tests, fewer integration/API tests, and few end-to-end tests. |
| **Testcontainers** | A library that starts real throwaway containers (databases, queues) inside your tests. |
| **Trace (LLM)** | A recorded tree of one AI request: prompt, retrieval, tool calls, response, and scores. |
| **Trajectory** | The sequence of steps and tool calls an agent takes to complete a task. |
| **Vector store** | A database that stores embeddings so similar text can be retrieved by meaning. |

---

## Maintainer & Connect

Maintained by **Dimpy Adhikary**, Quality Architect.
- **Blog:** [DTestHive (blog.dtesthive.in)](https://blog.dtesthive.in)
- **LinkedIn:** [linkedin.com/in/dimpy-adhikary](https://www.linkedin.com/in/dimpy-adhikary/)

*Found this useful? Consider giving the repo a ⭐ or opening an issue to suggest improvements.*
