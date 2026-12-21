# Track 01: Modern SDET Foundations

> **Goal:** Build the engineering foundation required to design reliable, fast, deterministic test suites before adding cloud scale (Track 02) or AI capabilities (Tracks 04–06).

- **Target Role:** SDET, AI-Enabled SDET
- **Estimated Time:** ~6 weeks (~27 hours at 4–5 hours/week; about 3 weeks at 8–10 hours/week)
- **Prerequisite:** Basic Git, command line, and the ability to read code in at least one language
- **Core Deliverable:** A single runnable GitHub repository with a small web + backend sample app covering the Test Pyramid, Testcontainers isolation, deterministic guardrails, and a focused Playwright desktop + mobile web suite.

> **Pacing tip:** Items marked **(Stretch)** are optional. Skip them on the first pass and return after Track 02 if time allows.

---

## 0. AI-First Dev Setup (Pick One)

New to working with AI? Skim one of these **AI Fluency** starters first (free and beginner-friendly) before configuring your IDE:

- [Anthropic — AI Fluency: Framework & Foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations/introduction-to-ai-fluency) *(4D framework: Delegation, Description, Discernment, Diligence)*
- [Microsoft Learn — AI Fluency Path](https://learn.microsoft.com/en-us/training/paths/ai-fluency/) *(AI fundamentals, prompt engineering, critical thinking & responsible AI)*

Then set up **one** coding assistant with a project rules file.

| Setup | Best For | Quick Setup | Project Rules File |
| :--- | :--- | :--- | :--- |
| **VS Code + GitHub Copilot** | Inline diffs and Agent mode inside the editor | [GitHub Copilot Setup Guide](https://docs.github.com/en/copilot/getting-started-with-github-copilot) | `.github/copilot-instructions.md` |
| **Claude Code (CLI / Desktop)** | Terminal-driven loops (explore → write → run → fix) | [Claude Code Quickstart](https://docs.anthropic.com/en/docs/claude-code/quickstart) | `CLAUDE.md` |

---

## 1. Python & TypeScript Essentials

Pick **one** primary language for your suite (or pair **TypeScript** for Playwright web UI with **Python** for APIs/data/AI evals). Avoid writing heavy OOP frameworks just to mimic legacy Java patterns.

- [ ] **Modern syntax & typing:** Type hints in Python (`pydantic`, `dataclasses`, `typing`) or strict TypeScript interfaces (`tsconfig.json` with `strict: true`).
- [ ] **Async/await fundamentals:** Understand non-blocking I/O, promises/coroutines, timeouts, and race conditions in test execution.
- [ ] **Clean test architecture:** Fixtures (`pytest` fixtures / Playwright fixtures), parametrization, test data builders/factories, and strict separation between test intent and helper utilities.
- [ ] **Dependency management:** Virtual environments (`uv` or `poetry`/`venv`) for Python; `npm`/`pnpm` with lockfiles for TypeScript.

---

## 2. System Design Fundamentals

You cannot test what you cannot reason about. Before automating an endpoint or UI flow, be able to sketch how the system behaves under normal and failure conditions.

- [ ] **APIs & protocols:** REST semantics (idempotency, status codes, pagination), OpenAPI/Swagger specs, GraphQL basics, and WebSockets/gRPC.
- [ ] **Microservices & distributed flows:** Synchronous vs. asynchronous communication, retries, timeouts, and circuit breakers.
- [ ] **Queues & event-driven systems:** Message brokers (Kafka/RabbitMQ/SQS basics), dead-letter queues (DLQs), duplicate delivery, and out-of-order events.
- [ ] **Storage & caching:** Relational (SQL joins, transactions, indexing) vs. NoSQL (document/key-value) vs. caching (Redis TTLs, stale reads).
- [ ] **Failure-mode thinking:** Identify single points of failure, state corruption risks, and boundary conditions *before* writing test cases.

---

## 3. The Test Automation Pyramid

Shift verification down to the fastest layer that can catch problems early.

- [ ] **Unit tests:** Pure business logic, edge cases, and validation rules (fast, zero network/DB).
- [ ] **Integration tests:** Verify real interactions between your service and its database, cache, or queue.
- [ ] **Contract tests:** Prevent breaking API changes across teams without spinning up the whole environment. Use **Pact** (consumer-driven) **or** strict **OpenAPI schema validation**; pick one.
- [ ] **API / Service tests:** End-to-end business workflows at the HTTP layer (`pytest` + `httpx`/`requests`, or Playwright's `APIRequestContext`).
- [ ] **Lean E2E tests:** Reserve browser automation strictly for critical user journeys, auth flows, and UI wiring, not for testing every permutation of a form rule.

---

## 4. Playwright (Desktop & Mobile Web)

Playwright is the primary browser automation standard for modern web apps due to built-in auto-waiting, network interception, and trace debugging.

- [ ] **Resilient locators:** Prioritize user-facing locators (`getByRole`, `getByLabel`, `getByText`, `getByTestId`) over brittle XPath or CSS chains.
- [ ] **Fixtures & auth reuse:** Save and reuse authenticated state (`storageState`) instead of logging in through the UI before every test.
- [ ] **Desktop & mobile web:** Configure Playwright `projects` to run against Chromium (plus Firefox/WebKit if time allows) and one mobile viewport emulation (`Pixel 7` or `iPhone 15`).
- [ ] **Network control:** Use `page.route()` to stub flaky third-party calls, simulate 500s/timeouts, and verify loading/error UI states.
- [ ] **Debugging artifacts:** Enable `trace: 'on-first-retry'`, screenshots, and video on failure so CI failures are diagnosable without re-running locally.

> **Note on Native Mobile Testing:** Playwright covers **desktop web and mobile web (responsive viewports)**. If your product requires testing **native or hybrid iOS/Android apps**, pair this foundation with **Appium** (and run real-device suites on cloud grids covered in Track 02).

---

## 5. Deterministic Guardrails

Before trusting any test suite, especially tests generated with AI coding assistants, enforce automated, non-negotiable checks locally and in pre-commit hooks.

- [ ] **Linting & formatting:** **Ruff** (Python) or **ESLint + Prettier** (TypeScript) to enforce consistency and catch unused variables/dead code.
- [ ] **Static analysis & type checking:** `mypy` / `pyright` (Python) or `tsc --noEmit` (TypeScript). Add **Semgrep** or **SonarQube** security/code-smell rules as a **(Stretch)**; Track 03 covers them in CI.
- [ ] **Mutation testing (signal check):** Run **mutmut** (Python) or **Stryker** (JS/TS) on one small core module to verify your assertions actually fail when logic changes, catching "green tests that assert nothing."
- [ ] **Pre-commit hooks:** Wire linters and formatters so broken style or obvious errors never reach a pull request.

---

## 6. Testcontainers & Ephemeral Environments

Shared staging environments cause hidden state pollution and flaky builds. Build isolated, reproducible environments instead.

- [ ] **Docker basics:** Write a clean `Dockerfile` and `docker-compose.yml` to spin up an app alongside its database/queue dependencies.
- [ ] **Testcontainers:** Start a real, ephemeral Postgres (or Redis/Kafka) container inside your test lifecycle (`testcontainers-python` or `@testcontainers/core`), seed minimal fixture data, and tear it down automatically.
- [ ] **Test data isolation:** Generate unique records per test, clean up or roll back state cleanly, and never depend on execution order between tests.

---

## 7. Advanced Mocking (WireMock & Floci) — Stretch

When external dependencies (payment gateways, third-party APIs, cloud services) are slow, rate-limited, or expensive, mock at the **boundary** rather than mocking internal code. For the Track 01 deliverable, Playwright route/API mocking is enough; return here once Track 02 is done.

- [ ] **(Stretch) HTTP mocking with WireMock:** Run WireMock in Docker to stub external REST APIs, verify request payloads/headers, and simulate latency spikes, rate limits (`429`), and server errors (`5xx`).
- [ ] **(Stretch) Cloud/service mocking with Floci:** Emulate cloud service dependencies locally so integration tests can verify IAM/storage/queue behavior without hitting live cloud accounts. LocalStack is the more widely documented alternative; use whichever fits your stack.
- [ ] **Boundary discipline:** Know when *not* to mock. Mock third parties and slow external boundaries, not your own database when Testcontainers can give you the real thing.

---

## 8. Flaky Test Management

A flaky suite is an opportunity to learn what can go wrong. Treat flakiness as an engineering problem, not just a test problem.

- [ ] **Common root causes:** Hard-coded `sleep()` / `waitForTimeout()`, shared mutable test data, race conditions, time/timezone drift, and brittle selectors.
- [ ] **Retry strategy:** Use limited retries (`retries: 1` or `2` in CI) purely for *observability*. A test that fails once and passes on retry is **flaky**, not "green."
- [ ] **Quarantine workflow:** Tag and isolate chronic flaky tests into a non-blocking lane with an owner and SLA to fix or delete. Never leave them silently failing.
- [ ] **Reliability metrics:** Track **first-pass pass rate**, **top flaky tests**, and **suite execution duration**.

---

## Track 01 Deliverable (Definition of Done)

1. A **small self-contained sample app (web + backend)** in the same repository (for example, a lightweight REST API with a minimal frontend), a clear `README.md`, and one-command local startup. AI-assisted scaffolding is allowed; you must be able to explain every endpoint.
2. **Test Pyramid coverage** mapped to the app:
    - **Unit tests** for core business logic and validation rules.
    - **One Testcontainers integration test** against a real database.
    - **Contract tests** using **either** Pact **or** OpenAPI schema validation.
    - **API / boundary tests** verifying status codes and error payloads, with external responses stubbed via Playwright's network interception or your HTTP client.
3. A **focused Playwright E2E suite** (3 critical journeys) with a desktop project and one mobile project, trace-on-failure enabled.
4. Working **linting and static type checks**, plus **one mutation test run** on a single module, documented in the README.
5. A short **"Flakiness & Isolation Notes"** section explaining how test data is isolated per run and how you would quarantine or resolve flaky tests.
6. **AI Assistance Note:** One thing your coding assistant got wrong or over-engineered (for example, a brittle locator or an over-mocked test) and how you caught it.

---

## Recommended Sources

**Docs**
- [Playwright documentation](https://playwright.dev/docs/intro): locators, fixtures, projects, trace viewer.
- [Testcontainers guides](https://testcontainers.com/guides/): language-specific walkthroughs.
- [Pact documentation](https://docs.pact.io/): consumer-driven contract testing.
- [WireMock documentation](https://wiremock.org/docs/) *(Stretch)*.
- [Ruff](https://docs.astral.sh/ruff/) and [uv](https://docs.astral.sh/uv/): modern Python linting and dependency management.
- [mutmut](https://mutmut.readthedocs.io/) (Python) or [Stryker](https://stryker-mutator.io/docs/) (JS/TS) mutation testing.

**Reading**
- [The Practical Test Pyramid — Martin Fowler](https://martinfowler.com/articles/practical-test-pyramid.html): the clearest explanation of what belongs at each layer.
- [Software Engineering at Google — Testing chapters](https://abseil.io/resources/swe-book): flakiness, test size, and test doubles at scale.

**Practice**
- Build the sample app first, then add one test layer per week. Commit after each layer so your history shows the progression.

---

## FAQ

**Python or TypeScript?**
>- Pick the language your target employers use. If undecided, use TypeScript for Playwright UI tests and Python for API/eval work, but keep the Track 01 repo to one language to finish on time.

**Do I need the whole system design section before I write tests?**
>- No. Read it once, then use it as a checklist when you design test cases. You do not need to implement Kafka or microservices; a single API plus a database is enough.

**Pact or OpenAPI validation?**
>- Use OpenAPI schema validation if you own both sides or have one consumer. Use Pact when several teams consume your API and need to evolve independently.

**When should I not use Testcontainers?**
>- For pure unit tests (no I/O) and for third-party services you cannot run locally. Mock those at the boundary instead.

**Is a test that passes on retry "green"?**
>- No. It is flaky. Count it in your reliability metrics and quarantine it if it repeats.

**Can I let AI write the sample app?**
>- Yes, but review it like a junior engineer's code. The learning goal is the test design, not the app itself.

---

## Next Track

Proceed to **[Track 02: Cloud, CI/CD & Quality Gates](cloud-cicd-quality-gates.md)** to wire this suite into GitHub Actions, add cloud cross-browser runs, and cover safe deployment and AWS basics.
