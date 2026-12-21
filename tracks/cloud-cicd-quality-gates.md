# Track 02: Cloud, CI/CD & Quality Gates

> **Goal:** Transform the Track 01 test suite into automated, trustworthy CI/CD pipelines with real quality gates, cross-browser/device execution, and safe deployment practices.

- **Target Role:** SDET, AI-Enabled SDET, Quality Architect, DevOps/Platform QA
- **Estimated Time:** ~4 weeks (~18 hours at 4–5 hours/week; about 2 weeks at 8–10 hours/week)
- **Prerequisite:** Completed **[Track 01: Modern SDET Foundations](sdet-foundations.md)** (a runnable web + backend sample repo with unit, integration, contract, and Playwright tests)
- **Core Deliverable:** The same Track 01 repository upgraded with GitHub Actions quality gates (*block / warn / quarantine*), a cross-browser/device configuration, and a short deployment and rollback brief.

> **Assistant-first habit:** Use your coding assistant (Copilot / Claude Code) to draft GitHub Actions YAML, IAM policies, and Terraform/AWS snippets, but review every secret, permission scope, and CI trigger before merging.

> **Pacing tip:** You do not need a paid AWS or cloud-grid account to finish this track. Free tiers, trial accounts, and documented dry-runs are accepted (see the deliverable).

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

- [ ] **Block (hard gate):** Unit tests, linting/type checks, contract tests, critical-path API tests, and Playwright smoke tests must pass to merge. (Security scans join this gate in Track 03.)
- [ ] **Warn (soft gate):** Non-blocking signals that post PR comments or annotations (for example, coverage delta drops, bundle size increases, non-critical accessibility warnings, or mutation score trends).
- [ ] **Quarantine (isolate & track):** Move chronic flaky tests into a separate non-blocking workflow with an owner, ticket link, and SLA to fix or delete, so flakiness never trains the team to click "Merge anyway."
- [ ] **Branch protection rules:** Enforce required status checks, PR reviews, and up-to-date branches on `main`.

---

## 3. Cloud Cross-Browser & Real-Device Testing

Local headless Chromium catches most wiring bugs, but real user risk lives across Safari/iOS WebKit, Android Chrome, slow networks, and OS-specific rendering quirks.

- [ ] **Cloud grid execution:** Wire the Playwright suite (and an Appium suite if testing native mobile) into a cloud provider (**BrowserStack**, **LambdaTest**, or **Sauce Labs**). A free trial or a documented dry-run config is enough for the deliverable.
- [ ] **Risk-based device matrix:** Pick 3 representative browser/OS/device targets based on actual user traffic rather than blindly running every version.
- [ ] **Network & geo conditions:** Verify critical flows under throttled latency, offline transitions, and viewport shifts.

---

## 4. Deployment Practices & Safe Rollouts

Testing doesn't stop at merge. Modern teams reduce blast radius by separating **deployment** (putting code in production) from **release** (exposing it to users).

- [ ] **Progressive delivery:** Understand **Blue/Green**, **Canary**, and **Rolling** deployments and how health checks gate traffic shifts.
- [ ] **Feature flags:** Decouple deploys from launches, test flag-on vs. flag-off states in CI, and define clean flag-retirement habits.
- [ ] **Rollback readiness:** Verify that every deployment has a tested, fast rollback path (including backward-compatible database migrations using the expand-and-contract pattern).
- [ ] **Post-deploy smoke checks:** Run a tiny, read-only synthetic check against staging/production immediately after rollout to catch config or environment drift.

---

## 5. AWS Fundamentals

Understand how the system is hosted so you can inspect logs and spot misconfigurations during testing. This section is **reading and a checklist**; you do not need to deploy to AWS to complete the track.

- [ ] **Core compute & storage:** Understand **ECS/Fargate** (containers), **Lambda** (serverless), **S3** (artifacts/static assets), and **RDS/DynamoDB** basics.
- [ ] **IAM & Secrets Manager:** Least-privilege roles, temporary credentials (OIDC for GitHub Actions), and never storing DB passwords or API keys in plain env files.
- [ ] **CloudWatch:** Read application logs, set basic metric alarms, and trace 5xx spikes or cold-start latency during test runs.
- [ ] **Environment parity:** Identify where staging/ephemeral environments differ from production (scaling limits, VPC/timeouts, managed queues) so performance or auth tests don't mislead you.

---

## Track 02 Deliverable (Definition of Done)

1. **One GitHub Actions workflow** (or a small set) with clear **Block / Warn / Quarantine** stages:
   - **Block:** Lint, type checks, unit tests, Testcontainers integration tests, contract tests, and a lean Playwright smoke suite.
   - **Warn:** At least one soft signal (for example, a coverage summary or PR annotation).
   - **Quarantine:** A separate non-blocking job or tag demonstrating how flaky tests are isolated.
2. **Failure artifacts:** Playwright traces/HTML reports and JUnit test summaries uploaded on CI failure.
3. **Cloud cross-browser config (or documented dry-run):** A Playwright config ready for BrowserStack, LambdaTest, or Sauce Labs with a justified 3-target device matrix.
4. **One-page deployment brief (`docs/release.md`):** Your chosen deployment strategy (for example, Canary or Blue/Green), the rollback plan, and one post-deploy smoke check.
5. **AI Assistance Note:** One CI/YAML or IAM mistake the assistant suggested (or a rule you caught) and how you verified the pipeline safely.

*(Stretch: add a Terraform or CloudFormation snippet for one least-privilege IAM role.)*

---

## Recommended Sources

**Docs**
- [GitHub Actions documentation](https://docs.github.com/en/actions): workflows, caching, concurrency, artifacts.
- [GitHub — OpenID Connect hardening](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect): keyless cloud auth from Actions.
- [AWS IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html).
- [BrowserStack — Playwright docs](https://www.browserstack.com/docs/automate/playwright) (or the LambdaTest / Sauce Labs equivalents).

**Reading**
- [Feature Toggles — Martin Fowler](https://martinfowler.com/articles/feature-toggles.html): toggle types and retirement.
- [DORA research](https://dora.dev/): delivery performance metrics (deployment frequency, lead time, change failure rate, recovery time).

**Practice**
- Break your own pipeline on purpose (a failing test, a missing secret, a flaky test) and confirm each gate reacts the way you documented.

---

## FAQ

**Do I need a paid AWS or BrowserStack account?**
>- No. Use free tiers or trials, or deliver a documented dry-run config. What matters is that the config is correct and the device matrix is justified.

**What is the difference between Block and Quarantine?**
>- Block gates stop a merge. Quarantine isolates *known* flaky tests so they stop blocking merges, but they stay visible, owned, and time-boxed.

**How many retries are acceptable in CI?**
>- One or two, used for observability. If a test needs retries to pass, it belongs on the quarantine list.

**Canary or Blue/Green?**
>- Canary suits services where you can shift a small percentage of real traffic. Blue/Green suits cases where you want an instant full switch and a fast rollback. Pick one and justify it in `docs/release.md`.

**Where do SLIs and SLOs fit?**
>- They are covered in Track 03, where they connect to performance tests and error budgets.

**Is it safe to let the assistant write IAM policies?**
>- Only after review. Assistants often grant `*` actions or resources; always narrow them and test with the least privilege that works.

---

## Next Track

Proceed to **[Track 03: Performance NFRs, Reliability & App Security](performance-and-security.md)** to add k6/Locust load and tail-latency (`p95`/`p99`) testing, SLIs/SLOs and observability, SAST/DAST scans, and API security checks to this same CI pipeline.
