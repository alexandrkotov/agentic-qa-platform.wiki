# Part 8: Reporting

Project: Agentic QA Platform
Files this part is about:
- [`agent-service/src/usageLog.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/usageLog.ts)
- [`agent-service/src/providers/ClaudeProvider.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/providers/ClaudeProvider.ts) (where `recordUsage()` is actually called)
- [`tests/support/generate-html-report.mjs`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/generate-html-report.mjs) (covered in depth in Part 4)
- [`report-nginx.conf`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/report-nginx.conf)
- [`docker-compose.yml`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/docker-compose.yml) (the `report` service)
- [`hub/index.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/hub/index.html)

---

## 1. What problem this solves

This project has two completely independent sources of reports. The first is the test suite: every run updates the Cucumber HTML report. The second is the AI agents themselves: any real discovery, generation, or E2E-diagnosis call appends to the AI usage/cost log. Both reports end up served by the same one small nginx container — alongside a third page that ties everything together.

The Cucumber HTML report says *what happened* the last time the test suite ran. Part 4 already covered its own two real bugs in detail — a self-XSS from the suite's own security-test payload, and unlabeled hook steps. This part doesn't repeat that.

This part covers the second report — the usage log — in depth. It also covers the nginx that actually serves both reports: it turned out to have its own real bugs, confirmed the hard way, with nothing to do with Cucumber at all.

## 2. The AI usage log — what each call actually cost

The Cucumber report answers "did the tests pass." It says nothing about what this run actually cost. `usageLog.ts` answers that second question — it's a genuinely different kind of report. It's append-only, and it never turns off. It updates on *every single* real Claude or OpenAI call across discovery, generation, and E2E diagnosis. Not just at the end of a run — on every individual call.

**Logging happens in a `finally` block, on purpose.** `ClaudeProvider.ts`'s whole agentic loop — the same one Part 2 covered — wraps its token-usage bookkeeping in a `finally`. So `recordUsage()` fires either way: whether the loop finished cleanly, or threw partway through.

`usageLog.ts`'s own render logic actually leans on that fact. A "0 input tokens and 0 output tokens" entry is a specific, meaningful signal. That's how a call that errored before any real response came back gets marked. It still gets logged. But it's hidden from the default view, since it never cost anything and isn't interesting for "what did this cost."

**The report re-renders itself completely, every single time.** That's a real, honest simplicity trade-off, not an oversight. `recordUsage()` doesn't patch one row into an existing HTML file. Instead it does two things: it appends one line to `usage-log.jsonl`, then calls `regenerateUsageHtml()`. That function reads every line ever logged and rebuilds the entire report from scratch.

For a personal project's real usage volume, that's cheap enough not to matter. It wouldn't scale to a log with millions of entries without changing — and that's worth naming plainly, not glossing over.

**Two details in the render logic solve the same problem: a still-unused feature shouldn't show up as confusing, permanent zeros.** Neither the Claude nor the OpenAI provider sets a prompt-caching breakpoint today. So cache-write and cache-read token counts are always exactly `0`.

The report hides those two columns entirely — not deleted from the data, just not shown — until at least one real entry actually has nonzero cache activity. The day caching gets wired up, the columns reappear on their own.

Failed (0-token) calls get the same honest treatment, from a different angle. They're hidden by default behind a toggle. The toggle's state is persisted in `localStorage`, so the choice survives the page's own live refresh.

**The page updates itself every 5 seconds without ever fully reloading.** A small inline script fetches the same URL and parses the response. Then it swaps just the regions that can actually change into the live DOM: `subtitle`, `summary`, `note`, `controls`, `results`.

That's the whole point: something with real client-side state — like the failed-calls toggle — needs to survive a refresh. A full page reload would wipe that state out.

## 3. One nginx container serves three completely different things

![One nginx container, two ports, three destinations: the report service's two server blocks, their routes, and the two real gotchas found fixing the /usage redirect and the try_files empty-directory trap](https://github.com/user-attachments/assets/0aeef4d4-018e-4efc-aee2-3df6ac01c09b)

`docker-compose.yml`'s `report` service serves three different things: the Cucumber HTML report, the AI usage log, and a hub page linking out to every service in the project. It's one plain `nginx:alpine` image. But it mounts three unrelated directories read-only. And it maps two different host ports to two different internal ports: `8080:80` for the reports, `80:8000` for the hub page.

That hub page is a landing page linking out to every other local service: frontend, Swagger, the Cucumber report, Kafka UI, the Workbench. The hub deliberately gets the plain, default HTTP port. Its URL is just `localhost`, no port number to remember. It's meant to be the actual front door.

**The Cucumber report and the usage report can't share one mount.** The reason is a real constraint, not a style choice. The Cucumber HTML report is bind-mounted read-only at `/usr/share/nginx/html`.

The usage report was first tried as a subdirectory of that same mount. That failed outright: Docker can't create a new mountpoint *inside* an already read-only bind mount.

The fix was structural, not cosmetic. `usage-html` is its own separate, sibling bind mount (`/usr/share/nginx/usage-html`). It's wired together in `report-nginx.conf` with an `alias`, not nested under the read-only report directory at all.

**A bare `/usage` (no trailing slash) silently served a 404 from the wrong place.** The real fix needed two separate corrections. nginx's `location /usage/` block only matches paths that actually end in that slash. A bare `/usage` falls through to the catch-all `location /` instead, serving a 404 out of the Cucumber report's own root — which has nothing to do with usage at all.

The first fix was an explicit redirect: `location = /usage { return 301 ...; }`. But its first version used nginx's `$host` variable and sent every visitor to the wrong port. `$host` silently drops the `:8080` the browser actually needs — something only visible by clicking the link for real and watching where it lands.

The actual fix was `$http_host`, which preserves the port. Found the same way — live, by clicking the link.

**`try_files` treated an empty directory as a finished result.** So it served an error instead of the placeholder — for every new user, every time, until the very first real usage entry ever got logged.

The natural way to write "serve `index.html`, or fall back to a placeholder page if there isn't one yet" is `try_files $uri/ @usage_empty`. That's wrong here specifically. nginx treats an *existing* directory as a match for `$uri/`. From there it falls into normal directory-listing handling — a bare 403, autoindex off — without ever reaching the fallback. It doesn't matter whether that directory actually has anything in it.

And the bind-mounted `usage-html` directory always exists the moment the container starts. That's long before `recordUsage()` ever writes a real file into it. The fix checks for the *file* specifically: `try_files $uri/index.html @usage_empty`.

## 4. Key files at a glance

| File | Role |
|---|---|
| [`agent-service/src/usageLog.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/usageLog.ts) | The AI usage/cost log — JSONL append log + full HTML re-render, live-polled every 5s |
| [`agent-service/src/providers/ClaudeProvider.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/providers/ClaudeProvider.ts) | Where `recordUsage()` is actually called, inside a `finally` around the whole agentic loop |
| [`tests/support/generate-html-report.mjs`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/generate-html-report.mjs) | The Cucumber HTML report's own sanitization + hidden-hook-labeling pass (Part 4) |
| [`report-nginx.conf`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/report-nginx.conf) | Two server blocks, three mounted directories, and the real gotchas that shaped both |
| [`docker-compose.yml`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/docker-compose.yml) | The `report` service — one nginx container, two host ports, three read-only bind mounts |
| [`hub/index.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/hub/index.html) | The actual front door — links out to every other local service, served on the plain default port |

---

*Next part: Workbench — the 4-tab web app and its "run it from the browser" pattern.*