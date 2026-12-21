# Track 02: Cloud, CI/CD & Quality Gates

> **Goal:** Transform the Track 01 test suite into automated, trustworthy CI/CD pipelines with real quality gates,  cross-browser/device execution and safe deployment practices.

- **Target Role:** SDET, AI-Enabled SDET, Quality Architect, DevOps/Platform QA
- **Estimated Time:** 1-2 weeks (at ~1 hour/day or 4–5 focused hours/week)
- **Prerequisite:** Completed **[Track 01: Modern SDET Foundations](sdet-foundations.md)** (a runnable web + backend sample repo with unit, integration, contract, and Playwright tests)
- **Core Deliverable:** The same Track 01 repository upgraded with GitHub Actions quality gates (*block / warn / quarantine*), cross-browser/device execution, deployment rollback strategy, and a concise SLI/SLO reliability brief.

> **Assistant-first habit:** Use your coding assistant (Copilot / Claude Code) to draft GitHub Actions YAML, IAM policies, and Terraform/AWS snippets but review every secret, permission scope, and CI trigger before merging.

---

## 1. GitHub Actions & CI Pipelines

Automate the Test Pyramid in layers so fast feedback lands in minutes and heavier checks don't block everyday commits.

- [ ] **Workflow anatomy:** Understand triggers (`pull_request`, `push`, `schedule`, `workflow_dispatch`), jobs, steps, runners, and matrix builds.
- [ ] **Pipeline speed:** Dependency caching (`npm`/`pip`/`uv`), Playwright browser caching, parallel sharding, and canceling superseded PR runs (`concurrency`).
- [ ] **Artifacts & observability:** Upload Playwright HTML reports, traces, screenshots, and JUnit XML results on failure (`if: failure()`).
- [ ] **Secrets & security hygiene:** Store tokens in GitHub Secrets/OIDC (never hardcoded in YAML) and apply least-privilege `permissions:`.

---

## 2. Quality Gates (Block / Warn / Quarantine)

A green checkmark only matters if the team trusts what it enforces. Design explicit merge policies instead of treating every failing test the same way.

- [ ] **Block (hard gate):** Unit tests, linting/type checks, contract tests, critical-path API, Playwright smoke tests, and high-severity secret/dependency scans must pass to merge.
- [ ] **Warn (soft gate):** Non-blocking signals that post PR comments or annotations (e.g., coverage delta drops, bundle size increases, non-critical accessibility warnings, mutation score trends).
- [ ] **Quarantine (isolate & track):** Move chronic flaky tests into a separate non-blocking workflow with an owner, ticket link, and SLA to fix or delete—so flakiness never trains the team to click "Merge anyway."
- [ ] **Branch protection rules:** Enforce required status checks, PR reviews, and up-to-date branches on `main`.

---

## 3. Cloud Cross-Browser & Real-Device Testing

Local headless Chromium catches most wiring bugs, but real user risk lives across Safari/iOS WebKit, Android Chrome, slow networks, and OS-specific rendering quirks.

- [ ] **Cloud grid execution:** Wire the Playwright suite (and Appium suite if testing native mobile) into a cloud provider (**BrowserStack**, **LambdaTest**, or **Sauce Labs**).
- [ ] **Risk-based device matrix:** Pick 3–5 representative browser/OS/device targets based on actual user traffic rather than blindly running every version.
- [ ] **Network & geo conditions:** Verify critical flows under throttled latency, offline transitions, and viewport shifts.

---

## 4. Deployment Practices & Safe Rollouts

Testing doesn't stop at merge. Modern teams reduce blast radius by separating **deployment** (putting code in prod) from **release** (exposing it to users).

- [ ] **Progressive delivery:** Understand **Blue/Green**, **Canary**, and **Rolling** deployments and how health checks gate traffic shifts.
- [ ] **Feature flags:** Decouple deploys from launches, test flag-on vs. flag-off states in CI, and define clean flag-retirement habits.
- [ ] **Rollback readiness:** Verify that every deployment has a tested, fast rollback path (including backward-compatible database migrations / expand-and-contract pattern).
- [ ] **Post-deploy smoke checks:** Run a tiny, read-only synthetic check against staging/prod immediately after rollout to catch config or env drift.

---

## 5. AWS Fundamentals 

Understanding how the system is hosted, inspect logs, and spot misconfigurations during testing.

- [ ] **Core compute & storage:** Understand **ECS/Fargate** (containers), **Lambda** (serverless), **S3** (artifacts/static assets), and **RDS/DynamoDB** basics.
- [ ] **IAM & Secrets Manager:** Least-privilege roles, temporary credentials (OIDC for GitHub Actions), and never storing DB passwords or API keys in plain env files.
- [ ] **CloudWatch:** Read application logs, set basic metric alarms, and trace 5xx spikes or cold-start latency during test runs.
- [ ] **Environment parity:** Identify where staging/ephemeral environments differ from production (scaling limits, VPC/timeouts, managed queues) so performance or auth tests don't mislead you.

---

## Track 02 Deliverable (Definition of Done)

1. **GitHub Actions workflow(s)** with clear **Block / Warn / Quarantine** stages:
   - **Block:** Lint, type checks, unit tests, Testcontainers integration tests, contract tests, and lean Playwright smoke suite.
   - **Warn:** At least one soft signal (e.g., coverage summary or PR annotation).
   - **Quarantine:** A separate non-blocking job or tag demonstrating how flaky tests are isolated.
2. **Failure artifacts:** Uploaded Playwright traces/HTML reports and JUnit test summaries on CI failure.
3. **Cloud cross-browser config (or documented dry-run):** Playwright config ready for BrowserStack / LambdaTest / Sauce Labs with a justified 3-target device matrix.
4. **Deployment brief (`docs/release.md`):**
   - Your chosen deployment strategy (e.g., Canary or Blue/Green) + rollback plan.
5. **AI Assistance Note update:** One CI/YAML or IAM mistake the assistant suggested (or a rule you caught) and how you verified the pipeline safely.

---

## Next Track

Proceed to **[Track 03: Performance NFRs, Reliability & App Security](performance-and-security.md)** to add k6/Locust load & tail-latency (`p95`/`p99`) testing, SLIs/SLOs & observability, SAST/DAST scans, and API security checks to this same CI pipeline.
