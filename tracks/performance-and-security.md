# Track 03: Performance NFRs, Reliability & App Security

> **Goal:** Validate how your system behaves under load and failure connecting non-functional testing directly to production SLIs/SLOs, error budgets, and CI/CD security gates.

- **Target Role:** SDET, Performance Engineer, Quality Architect, AppSec-Aware QA
- **Estimated Time:** 3–4 weeks (at ~1 hour/day or 4–5 focused hours/week)
- **Prerequisite:** Completed **[Track 02: Cloud, CI/CD & Quality Gates](cloud-cicd-quality-gates.md)** (CI pipeline with block/warn/quarantine gates running against your sample web + backend repo)
- **Core Deliverable:** Your Track 01/02 GitHub repository upgraded with automated performance baseline checks, a concise SLI/SLO & observability brief, and CI-integrated security scans (SAST, secret/dependency checks, and a baseline DAST run).

> **Assistant-first habit:** Use your coding assistant (Copilot / Claude Code) to scaffold k6/Locust scripts, OpenTelemetry config, and Semgrep/ZAP workflows but never trust an assistant's default load profile or ignore a security finding without verifying the actual endpoint, threshold, and exploitability.

---

## 1. Performance Testing & NFRs

Averages hide real user pain. Define measurable Non-Functional Requirements (NFRs) upfront and test against tail latency, error rates, and saturation limits.

- [ ] **Define NFRs:** Specify target throughput (RPS), concurrency, acceptable error rate (e.g., `< 1%`), and latency budgets—focusing on **p95 and p99 tail latency**, not just averages.
- [ ] **Workload modeling & test types:**
  - **Smoke:** Minimal load to confirm the script and environment work cleanly.
  - **Load:** Expected peak production traffic to validate steady-state NFRs.
  - **Stress / Spike:** Ramp past normal peak (or surge suddenly) to find breaking points, queueing behavior, and recovery time.
  - **Soak (Endurance):** Sustained load over time to catch memory leaks, connection pool exhaustion, and disk/log growth.
- [ ] **Tooling (pick one primary):** **k6** (JS/TS, CI-friendly thresholds), **Locust** (Python, readable user behavior), or **JMeter** (legacy/protocol breadth).
- [ ] **CI thresholds & regression checks:** Encode pass/fail thresholds directly in code (e.g., k6 `thresholds` for `http_req_duration: ['p(95)<400', 'p(99)<800']`) and gate releases on meaningful regressions rather than noisy single-run spikes.
- [ ] **Bottleneck analysis:** Correlate slow requests with CPU/memory saturation, database query plans, lock contention, or external dependency timeouts.

---

## 2. Reliability & Observability (SLIs, SLOs, SLAs & Error Budgets)

Quality doesn't end at "pass rate." Connect your test strategy to the metrics the business actually feels in production.

- [ ] **SLI vs. SLO vs. SLA:**
  - **SLI (Indicator):** What you measure (e.g., % of checkout requests returning `< 500` within `p95 < 400ms`).
  - **SLO (Objective):** Your internal reliability target (e.g., `99.9%` over 30 days).
  - **SLA (Agreement):** The external contractual commitment with consequences if missed.
- [ ] **Error budgets:** Understand how remaining error budget governs release velocity—when the budget burns fast, pause feature work and prioritize reliability/test hardening.
- [ ] **The three pillars:** Know when to inspect **Logs** (discrete events), **Metrics** (trends/rates/latency percentiles), and **Traces** (distributed request paths via **OpenTelemetry**).

---

## 3. Application Security (AppSec) Basics

Shift security checks into the same CI pipeline as your functional tests—focusing on automated hygiene first and targeted API/web risks second.

- [ ] **Secret scanning:** Catch leaked API keys, tokens, and credentials before merge using **Gitleaks** or **GitHub Secret Scanning** (pre-commit + CI).
- [ ] **Dependency & container scanning (SCA):** Flag vulnerable packages and base images using **Dependabot**, **Trivy**, or `npm audit` / `pip-audit`.
- [ ] **SAST (Static Application Security Testing):** Catch unsafe patterns, injection sinks, and hardcoded config in source code with **Semgrep** or **CodeQL**.
- [ ] **DAST (Dynamic Application Security Testing):** Run baseline scans against your running local/ephemeral app using **OWASP ZAP** (baseline scan in CI against non-production endpoints only).
- [ ] **API & OWASP Top 10 essentials:** Hands-on verification of high-impact risks:
  - **Broken Object Level Authorization (BOLA/IDOR):** Confirm User A cannot read or mutate User B's resources.
  - **Auth & session flaws:** Expired/tampered tokens, missing auth middleware on secondary routes, weak rate limiting (`429`).
  - **Injection & input validation:** SQL/command injection checks, oversized payloads, and unsafe deserialization.
  - **Pentesting basics:** Think like an attacker during exploratory testing—never run active scans or fuzzers against production or third-party systems without written authorization.

---

## Track 03 Deliverable (Definition of Done)

1. **Performance suite (`perf/`):** At least one runnable **k6** or **Locust** script targeting your sample API with explicit **p95/p99 latency** and error-rate thresholds, plus a brief summary of a load or spike run in the README (bottleneck observed + takeaway).
2. **Reliability & Observability brief (`docs/reliability-and-slo.md`):**
   - **2–3 concrete SLIs and SLOs** for your sample app (availability, latency, error rate) and an error-budget burn trigger.
   - How you would correlate a failing request across **logs, metrics, and traces** (OpenTelemetry) and which 1–2 flows you'd run as synthetic checks.
3. **CI Security Gates:**
   - **Secret scanning** (Gitleaks or GitHub native) and **dependency scanning** (Trivy / Dependabot / `pip-audit` / `npm audit`).
   - **SAST** (Semgrep or CodeQL) wired into GitHub Actions.
   - **DAST baseline** (OWASP ZAP against your ephemeral local/CI app) + at least **2 manual/automated API security tests** (e.g., BOLA/IDOR and missing/invalid auth).
4. **AI Assistance Note update:** One performance threshold, observability detail, or security finding the assistant missed or misconfigured, and how you caught/fixed it.

---

## Next Track

Proceed to **[Track 04: AI-Assisted QA Workflows](ai-assisted-qa-workflows.md)** to move from ad-hoc prompting to governed context engineering, MCP workflows, AI-assisted coverage gap analysis, and PR review guardrails.
