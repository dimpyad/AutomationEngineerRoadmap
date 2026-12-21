# Track 03: Performance NFRs, Reliability & App Security

> **Goal:** Validate how your system behaves under load and failure, connecting non-functional testing directly to production SLIs/SLOs, error budgets, and CI/CD security gates.

- **Target Role:** SDET, Performance Engineer, Quality Architect, AppSec-Aware QA
- **Estimated Time:** ~6 weeks (~27 hours at 4–5 hours/week; about 3 weeks at 8–10 hours/week)
- **Prerequisite:** Completed **[Track 02: Cloud, CI/CD & Quality Gates](cloud-cicd-quality-gates.md)** (a CI pipeline with block/warn/quarantine gates running against your sample web + backend repo)
- **Core Deliverable:** Your Track 01/02 GitHub repository upgraded with automated performance baseline checks, a concise SLI/SLO & observability brief, and CI-integrated security scans (SAST, secret/dependency checks, and a baseline DAST run).

> **Assistant-first habit:** Use your coding assistant (Copilot / Claude Code) to scaffold k6/Locust scripts, OpenTelemetry config, and Semgrep/ZAP workflows, but never trust an assistant's default load profile, and never ignore a security finding without verifying the actual endpoint, threshold, and exploitability.

> **Pacing tip:** Do the track in three blocks: performance (about 2 weeks), reliability/SLOs (about 1 week), security (about 3 weeks). Pick **one** tool per category to start with.

---

## 1. Performance Testing & NFRs

Averages hide real user pain. Define measurable Non-Functional Requirements (NFRs) upfront and test against tail latency, error rates, and saturation limits.

- [ ] **Define NFRs:** Specify target throughput (RPS), concurrency, acceptable error rate (for example, `< 1%`), and latency budgets, focusing on **p95 and p99 tail latency**, not just averages.
- [ ] **Workload modeling & test types:**
  - **Smoke:** Minimal load to confirm the script and environment work cleanly.
  - **Load:** Expected peak production traffic to validate steady-state NFRs.
  - **Stress / Spike:** Ramp past normal peak (or surge suddenly) to find breaking points, queueing behavior, and recovery time.
  - **Soak (Endurance):** Sustained load over time to catch memory leaks, connection pool exhaustion, and disk/log growth.
- [ ] **Tooling (pick one primary):** **k6** (JS/TS, CI-friendly thresholds), **Locust** (Python, readable user behavior), or **JMeter** (legacy/protocol breadth).
- [ ] **CI thresholds & regression checks:** Encode pass/fail thresholds directly in code (for example, k6 `thresholds` for `http_req_duration: ['p(95)<400', 'p(99)<800']`) and gate releases on meaningful regressions rather than noisy single-run spikes.
- [ ] **Bottleneck analysis:** Correlate slow requests with CPU/memory saturation, database query plans, lock contention, or external dependency timeouts.
- [ ] **(Stretch) Resilience checks:** Inject a simple failure (kill a dependency container, add latency) and observe retries, timeouts, and recovery.

---

## 2. Reliability & Observability (SLIs, SLOs, SLAs & Error Budgets)

Quality doesn't end at "pass rate." Connect your test strategy to the metrics the business actually feels in production.

- [ ] **SLI vs. SLO vs. SLA:**
  - **SLI (Indicator):** What you measure (for example, the % of checkout requests returning `< 500` within `p95 < 400ms`).
  - **SLO (Objective):** Your internal reliability target (for example, `99.9%` over 30 days).
  - **SLA (Agreement):** The external contractual commitment, with consequences if missed.
- [ ] **Error budgets:** Understand how the remaining error budget governs release velocity. When the budget burns fast, pause feature work and prioritize reliability/test hardening.
- [ ] **The three pillars:** Know when to inspect **Logs** (discrete events), **Metrics** (trends/rates/latency percentiles), and **Traces** (distributed request paths via **OpenTelemetry**).

---

## 3. Application Security (AppSec) Basics

Shift security checks into the same CI pipeline as your functional tests, focusing on automated hygiene first and targeted API/web risks second.

- [ ] **Secret scanning:** Catch leaked API keys, tokens, and credentials before merge using **Gitleaks** or **GitHub Secret Scanning** (pre-commit + CI).
- [ ] **Dependency & container scanning (SCA):** Flag vulnerable packages and base images using **Dependabot**, **Trivy**, or `npm audit` / `pip-audit`. Pick one.
- [ ] **SAST (Static Application Security Testing):** Catch unsafe patterns, injection sinks, and hardcoded config in source code with **Semgrep** or **CodeQL**.
- [ ] **DAST (Dynamic Application Security Testing):** Run baseline scans against your running local/ephemeral app using **OWASP ZAP** (baseline scan in CI against non-production endpoints only).
- [ ] **API & OWASP Top 10 essentials:** Hands-on verification of high-impact risks:
  - **Broken Object Level Authorization (BOLA/IDOR):** Confirm User A cannot read or mutate User B's resources.
  - **Auth & session flaws:** Expired/tampered tokens, missing auth middleware on secondary routes, weak rate limiting (`429`).
  - **Injection & input validation:** SQL/command injection checks, oversized payloads, and unsafe deserialization.
  - **Pentesting basics:** Think like an attacker during exploratory testing. Never run active scans or fuzzers against production or third-party systems without written authorization.

---

## Track 03 Deliverable (Definition of Done)

1. **Performance suite (`perf/`):** One runnable **k6** or **Locust** script targeting your sample API with explicit **p95/p99 latency** and error-rate thresholds, plus a short README summary of one load or spike run (bottleneck observed and takeaway).
2. **Reliability & Observability brief (`docs/reliability-and-slo.md`, one page):**
   - **2 concrete SLIs and SLOs** for your sample app (for example, availability and latency) and an error-budget burn trigger.
   - How you would correlate a failing request across **logs, metrics, and traces** (OpenTelemetry) and which 1–2 flows you would run as synthetic checks. A written plan is enough; full instrumentation is a **(Stretch)**.
3. **CI Security Gates** in GitHub Actions:
   - **Secret scanning** (Gitleaks or GitHub native) and **one dependency scanner** (Trivy, Dependabot, `pip-audit`, or `npm audit`).
   - **SAST** (Semgrep or CodeQL).
   - **DAST baseline** (OWASP ZAP against your ephemeral local/CI app) plus **2 API security tests** (for example, BOLA/IDOR and missing/invalid auth).
4. **AI Assistance Note:** One performance threshold, observability detail, or security finding the assistant missed or misconfigured, and how you caught and fixed it.

---

## Recommended Sources

**Docs**
- [k6 documentation](https://grafana.com/docs/k6/latest/): scenarios, thresholds, CI usage.
- [Locust documentation](https://docs.locust.io/) (Python alternative).
- [OpenTelemetry documentation](https://opentelemetry.io/docs/): traces, metrics, logs.
- [OWASP ZAP documentation](https://www.zaproxy.org/docs/), [Semgrep documentation](https://semgrep.dev/docs/), and [Gitleaks](https://github.com/gitleaks/gitleaks).

**Reading**
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/) and [SRE Workbook](https://sre.google/workbook/table-of-contents/): the chapters on SLOs and error budgets.
- [OWASP Top 10](https://owasp.org/Top10/) and [OWASP API Security Top 10](https://owasp.org/API-Security/).

**Practice**
- [PortSwigger Web Security Academy](https://portswigger.net/web-security): free hands-on labs for injection, auth flaws, and access control.
- Run your k6/Locust script against your own app only, and always start with a smoke run.

---

## FAQ

**k6 or Locust?**
>- Use k6 if your team writes JS/TS and wants built-in thresholds. Use Locust if you prefer Python and readable user-behavior classes. Choose one and finish the track.

**Is it safe to load test my sample app locally?**
>- Yes. Never load test third-party APIs or production systems without written permission. Start with a smoke run before ramping up.

**Why p95/p99 instead of the average?**
>- Averages hide the slow tail that real users feel. A 200 ms average can still hide a 3 s p99.

**What is an error budget in one sentence?**
>- It is the amount of unreliability your SLO allows (for example, 0.1% of requests over 30 days), and spending it fast means shifting effort from features to reliability.

**Can I run ZAP against production?**
>- No. Run baseline scans against local or ephemeral environments. Active scanning of systems you don't own, or without authorization, can be illegal.

**What if a scanner reports dozens of findings?**
>- Triage by exploitability and exposure. Fix or suppress with a documented reason; never silence a finding without checking the actual endpoint.

---

## Next Track

Proceed to **[Track 04: AI-Assisted QA Workflows](ai-assisted-qa-workflows.md)** to move from ad-hoc prompting to governed context engineering, MCP workflows, AI-assisted coverage gap analysis, and PR review guardrails.
