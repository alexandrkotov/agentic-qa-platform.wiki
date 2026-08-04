# Module 4: The test suite

Project: Agentic QA Platform
Files this module is about:
- [`tests/playwright.config.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/playwright.config.ts)
- [`tests/features/*.feature`](https://github.com/alexandrkotov/agentic-qa-platform/tree/main/tests/features)
- [`tests/steps/*.steps.ts`](https://github.com/alexandrkotov/agentic-qa-platform/tree/main/tests/steps)
- [`tests/support/db.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/db.ts)
- [`tests/support/kafka.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/kafka.ts)
- [`tests/support/ui.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/ui.ts)
- [`tests/support/cleanup.mjs`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/cleanup.mjs)
- [`tests/support/generate-html-report.mjs`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/generate-html-report.mjs)
- [`docker-compose.yml`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/docker-compose.yml)
- [`frontend/src/api/client.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/frontend/src/api/client.ts)
- [`agent-service/src/admin/server.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/server.ts)

---

## 1. What problem this solves, now

Modules 1–3 built a pipeline that writes real Gherkin and real Playwright/TypeScript code. This module is about the thing that pipeline's output actually becomes: a real, running test suite, checked against a real backend, a real database, a real Kafka broker, and a real browser — not a sandbox. `verify.ts` (Module 3) only guarantees the generated code is *internally consistent* (step text matches, no ambiguity, no cross-file collisions). It says nothing about whether the suite actually passes when it runs for real, against real infrastructure, with real timing and real leftover data from previous runs. That gap — "compiles and matches" vs. "actually works" — is where this module's real bugs come from.

## 2. The stack, at a glance

`playwright-bdd` is the bridge between Gherkin and Playwright: `bddgen` reads every `tests/features/*.feature` file plus every `tests/steps/*.steps.ts` file and generates real Playwright test files from them (`tests/package.json`'s `test` script is literally `bddgen && playwright test`). Nothing hand-written talks to Playwright's test runner directly — the `.feature`/`.steps.ts` pair *is* the source of truth, and the generated test files are a build artifact.

A step definition can reach into three completely different places to make an assertion, and the suite uses all three, often within the same scenario:
1. **HTTP**, via Playwright's `request` fixture — call the real backend API directly, check the response.
2. **The real browser (`page`)** — navigate, click, read what's actually rendered.
3. **Direct reads on the real infrastructure** — `tests/support/db.ts` opens a real `pg` connection to assert on rows Postgres actually holds; `tests/support/kafka.ts` runs a real Kafka consumer to assert a message was actually published, not just that an HTTP call returned 200.

`orders.feature`'s "Verify Kafka event on order submission" scenario uses all three in one scenario: it submits via HTTP, then asserts against the database *and* against a real consumed Kafka message. This is a scenario mixing black-box and white-box testing on purpose — checking that the visible behavior (HTTP 200) and the actual internal side effects (a DB row, a Kafka message) all agree with each other, not just checking one and assuming the rest followed.

## 3. Locators — the parts that look easy until they aren't

Most steps use a plain `page.getByRole(role, { name })` — Playwright's own recommended, accessibility-based way to find an element. Two real situations broke that simple approach, both fixed for real reasons, not defensively:

**The same role+label repeats more than once on a page.** An orders page with several order cards each has its own "Delete" button — `page.getByRole('button', { name: 'Delete' })` alone would match all of them, ambiguously. `tests/support/ui.ts`'s `findScopedLocator()` handles this generally: given some text that's unique to one row/card (an order's own id, say), it climbs up the DOM from the first match of that text, trying `getByRole(role, { name: label })` scoped to each ancestor in turn, until it finds exactly one match. It doesn't know or guess the target app's markup — it just climbs until scoping narrows the match count to exactly one.

**But `findScopedLocator()` is the wrong tool for proving something is *absent*.** It throws when it finds zero matches — useful when you expect exactly one, wrong when the point of the assertion is that there should be zero. `orders.steps.ts`'s "the submitted order should not have a Delete button" step needed a scoped-but-absence check, so it scopes directly to the one order card (`page.locator('div.rounded-lg', { hasText: ... })`) and asserts `toHaveCount(0)` on the Delete button within it — no helper, just a direct scoped locator, because the generic helper's own "throw on zero" behavior would fire before the absence check ever got a chance to run.

**Native `<select>` elements don't behave like custom dropdowns.** Several steps originally tried `click()` to open a `<select>`, then `getByRole('option').click()` to pick one — a pattern that works fine for a custom-built dropdown widget, but doesn't reliably surface real `<option>` elements in headless Chromium for a native `<select>`. The fix is Playwright's own purpose-built API for this exact element type, `selectOption({ value })` — and selecting *by value* (the product or customer's real id), not by the option's visible label text, since that label often has extra text baked in (`"Order Test Product ($15.99)"`, not just the plain name a step receives as a parameter).

**Accumulated, non-unique test data can make even a correct locator ambiguous.** `customers.steps.ts`'s "new customer should appear in the table" step originally matched by the customer's name text alone. That's fine on a clean database — but the name used across repeated scenario runs is a fixed literal (`"Test Customer"`), so after the suite has run several times without cleanup, several rows share that exact name, and `exact: true` doesn't help since *all* of them match exactly. The fix: scope to the one `<tr>` containing the scenario's own genuinely-unique value (its generated email) first, then assert the name *within* that row — robust regardless of how much old test data has piled up.

## 4. Same suite, two different networks

The exact same `tests/` directory runs in two genuinely different network environments, and this difference has caused real, hard-to-diagnose failures.

Run on the host (a developer's own machine), `BACKEND_URL`/`FRONTEND_URL` default to `localhost` — the app and frontend containers publish their ports there, so that's correct. Run from inside the Workbench container (`agent-service/src/admin/server.ts`'s "Run tests" button), `localhost` would mean the *workbench* container's own loopback, not the app container — so the admin server overrides both, plus `DATABASE_URL` and `KAFKA_BROKERS`, to this compose network's own internal service names (`http://app:3000`, `http://frontend:5173`, `db`, `kafka:9092`) before spawning `bddgen && playwright test`. Without this override, every scenario fails immediately with `ECONNREFUSED`.

**The sharpest real bug this environment difference caused wasn't a hostname typo — it was Chrome itself.** `app` is this compose network's internal service name for the backend — but `.app` is also a real, Google-owned top-level domain with mandatory HTTPS, HSTS-preloaded at the registry level. Chrome silently applies that same enforcement to the *bare hostname* `app`, even though it's not actually a real internet domain here — it tried to upgrade `http://app:3000` to HTTPS and failed outright, with no fallback. This only affects requests made *from inside the browser Playwright drives* (`frontend/src/api/client.ts`'s own in-page `fetch()` calls) — Node-side HTTP clients, including Playwright's own `request` fixture, curl, or anything else outside the browser sandbox, are completely unaffected, since gTLD/HSTS enforcement is a browser policy, not a DNS or network-level rule. The fix has two parts: a `backend` network alias for the `app` service in `docker-compose.yml`, and `client.ts` deriving which host to call at runtime — `window.location.hostname === 'frontend' ? 'backend' : 'localhost'` — rather than a hardcoded value that only worked for a human's own browser on the host.

**This exact bug was independently diagnosed and fixed twice in this repo, for two different code paths, before anyone noticed the first fix already existed.** The Discovery Agent's own browser session hit it first (Module 2), fixed on 2026-07-30 with an IP-based rewrite. Just three days later, on 2026-08-02, the test suite's browser hit the *identical* symptom on a completely different code path and was re-diagnosed from scratch, at real cost in time, before the existing comment explaining the first fix was noticed. The lesson isn't really about Chrome — it's that a genuinely subtle, non-obvious infrastructure gotcha like this is easy to lose if it isn't written down somewhere a future search will actually find it.

## 5. Cleanup — synthetic test data has to coexist with real seed data

The same tables the suite writes into (`Customer`, `Product`, `Order`) also hold real seed/demo data (`"Jane Doe"`, `"Wireless Mouse"`) — so a blind `TRUNCATE` between runs isn't safe. `tests/support/cleanup.mjs` uses two complementary strategies instead, neither alone sufficient:

1. **Naming-pattern matching** — each domain's step files use a recognizable prefix for synthetic data (`order-test-%`, `cust_%`, `xss_%`, `sqltest%`, and so on), so cleanup can `LIKE`-match those directly.
2. **A `--since <timestamp>` cutoff** (default: just after the last real seed row, confirmed against the actual database rather than guessed) — this catches anything created at or after that point *regardless of its name*, including the one case pattern-matching can never reach: a test order placed against a *real* seed customer, where the order itself is synthetic but the customer it's attached to isn't.

**A real finding: one of `cleanup.mjs`'s own comments is stale, and it's a useful example of what documentation rot looks like after an architecture rewrite.** The comment explaining the `--since` strategy still says it exists to catch data from `tests/support/generateRuntime.ts` — "the Generate Agent pipeline's runtime... fills unique-value placeholders with a model-chosen literal prefix + a random suffix." That file doesn't exist anymore; it was deleted during the Module 3 rewrite when Stage 2 stopped emitting a templated JSON DSL and started writing real Gherkin/TypeScript directly (uniqueness is now baked into each generated step, like `${Date.now()}` calls, not filled in by a shared runtime afterward). The `--since` cutoff itself is still correct and still necessary — real seed data attached to synthetic orders is still a real case — but the comment's specific explanation of *why* is describing an architecture that no longer exists. Nobody updates every comment across a whole codebase the moment one file gets deleted elsewhere; noticing this kind of drift on read, rather than trusting a comment at face value, is a real code-reading skill, not a one-off gotcha.

## 6. The HTML report has its own bugs — genuinely, not hypothetically

`tests/support/generate-html-report.mjs` turns the raw Cucumber JSON (`playwright-bdd`'s own `cucumberReporter('json', ...)` output) into the browsable HTML report, via the `multiple-cucumber-html-reporter` package. Two real bugs were found in that step, both in the *vendored package's* behavior, both fixed by transforming a copy of the JSON at this boundary rather than patching `node_modules`:

**The report could XSS itself, using the suite's own security-test payload.** `multiple-cucumber-html-reporter` embeds step-argument content straight into an inline `<script>` data blob without escaping it — it does have its own HTML-escaping helper, but that only fires for a `doc_string` field, and `playwright-bdd`'s JSON formatter emits `arguments` instead, so the escaping path never actually ran. The security suite's own XSS payload (`<script>alert('XSS-{{unique}}')</script>`, there specifically to prove the *application* escapes it) broke out of the *reporter's* own `<script>` tag instead — a browser's HTML parser treats the first `</script>` it finds as the real closing tag, no matter where it sits inside a string, so everything before it ran as real JavaScript (a real alert popup) and everything after rendered as raw, garbled text. Fixed by HTML-entity-escaping a copy of the JSON before handing it to the reporter — the real `report.json` test-run record is left completely untouched.

**Every hidden `Before`/`After` hook rendered as a bare, unlabeled "Before"/"After," with no way to tell what it actually did.** `playwright-bdd`'s JSON formatter marks every hook step `hidden: true` and never writes its own `name` field — a hook's registered `name:` option only reaches a different internal message type this JSON formatter doesn't use. The report template *does* generically render `step.name` next to `step.keyword` for every step — there's just nothing upstream ever supplying it for a hook. Fixed pragmatically, not by chasing the library's internals further: a small hardcoded `keyword → name` map, safe today because there's exactly one hook per keyword across the whole suite (every `Before` resets the shared `ctx` object; the only `After` disconnects the Kafka consumer), injected onto every hidden hook step in the same JSON-transform pass that already existed for the XSS fix.

## 7. Key files at a glance

| File | Role |
|---|---|
| [`tests/playwright.config.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/playwright.config.ts) | Wires `playwright-bdd`'s `defineBddConfig()` to the real feature/step files, sets `baseURL`, configures the Cucumber JSON reporter |
| [`tests/features/*.feature`](https://github.com/alexandrkotov/agentic-qa-platform/tree/main/tests/features) | The source of truth — Gherkin scenarios, one file per domain |
| [`tests/steps/*.steps.ts`](https://github.com/alexandrkotov/agentic-qa-platform/tree/main/tests/steps) | Step implementations — HTTP via `request`, UI via `page`, DB via `db.ts`, Kafka via `kafka.ts` |
| [`tests/support/db.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/db.ts) | A single shared `pg` connection, lazily connected on first use |
| [`tests/support/kafka.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/kafka.ts) | A real Kafka consumer with a fresh per-run group id; buffers messages in memory for steps to poll |
| [`tests/support/ui.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/ui.ts) | `findScopedLocator()` — the shared helper for a repeated role+label, not for absence checks |
| [`tests/support/cleanup.mjs`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/cleanup.mjs) | Deletes synthetic test data by naming pattern + a `createdAt` cutoff, never a blind `TRUNCATE` |
| [`tests/support/generate-html-report.mjs`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/generate-html-report.mjs) | Sanitizes a copy of the Cucumber JSON (XSS fix) and labels hidden hook steps before rendering the HTML report |
| [`docker-compose.yml`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/docker-compose.yml) | The `backend` network alias that works around Chrome's `.app`-hostname HSTS behavior |
| [`frontend/src/api/client.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/frontend/src/api/client.ts) | Derives which backend host to call at runtime, based on `window.location.hostname` |
| [`agent-service/src/admin/server.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/server.ts) | `TEST_RUN_ENV` — overrides `BACKEND_URL`/`FRONTEND_URL`/`DATABASE_URL`/`KAFKA_BROKERS` for a suite run spawned from inside the Workbench container |

---

*Next module: E2E Agent and guardrails — Suggest mode / Execute-with-approval, and how the agent runs a failing scenario, diagnoses it, and only ever changes code once a human explicitly approves.*