# Part 9: The Workbench

Project: Agentic QA Platform
Files this part is about:
- [`agent-service/src/admin/server.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/server.ts)
- [`agent-service/src/admin/static/index.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/index.html) (Discovery)
- [`agent-service/src/admin/static/visualize.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/visualize.html) (Analysis)
- [`agent-service/src/admin/static/generate.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/generate.html) (Test Suite — Part 3)
- [`agent-service/src/admin/static/e2e.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/e2e.html) (E2E — Part 5)
- [`agent-service/Dockerfile.workbench`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/Dockerfile.workbench)
- [`agent-service/docker-entrypoint.sh`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/docker-entrypoint.sh)
- [`docker-compose.yml`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/docker-compose.yml) (the `workbench` service)
- [`agent-service/src/bootstrap/deployTarget.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/deployTarget.ts) (Deploy target)
- [`agent-service/src/bootstrap/probeTarget.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/probeTarget.ts) (Propose components)

---

## 1. What problem this solves

The Workbench looks like five separate tools — Discovery, Analysis, Test Suite, E2E, Load — sharing one nav bar. Three of them really are the same "browser drives the exact same CLI code" pattern, applied three times: take something that already works from the command line, and let a browser drive it, with live progress, instead of duplicating that logic in a second place. Parts 3 and 5 already covered the Test Suite and E2E tabs in real depth — this part is about that pattern itself, the one CLI-backed tab that hasn't been covered yet (Discovery), plus Analysis and Load — two tabs with no CLI equivalent at all, reachable only through this page — and the container that ships all five.

## 2. The browser calls the same functions the CLI calls — not a rewrite

Discovery's "Run discovery" button doesn't reimplement discovery. `POST /api/discovery/run` in `server.ts` reads the descriptor, does one browser-specific adjustment (rewriting internal service hostnames for the container network — Part 2's own territory), and then calls `runDiscoveryForDescriptor()` — the identical function `pnpm discovery` calls from the terminal. The CLI and the browser are two different doors into the same place.

**That has a real, honest consequence: a long agent call needs live progress, or the browser just sits there.** Discovery is one long tool-using loop — real browser actions, real database queries — that can run for minutes. `server.ts` streams NDJSON instead of buffering one response: `res.setHeader('Content-Type', 'application/x-ndjson')`, then a `progress`/`done`/`error` line written as each happens. Once that first line is written, the HTTP status is already sent — from that point on, a failure has to become an `{"type":"error"}` line, not a status code, because it's too late to send a different one.

**The exact same streaming helper is duplicated, on purpose, across every tab.** `index.html`'s `streamNdjson()` and `generate.html`'s own copy are identical — and the code says so directly, in a comment explaining why that's fine: this project has no shared JS module between its static pages, no bundler, no build step for two small files. Duplicating one 15-line helper across pages is a smaller cost than adding a build pipeline to a project whose entire admin UI is otherwise just static HTML. `api()`, the plain-JSON-request equivalent, is duplicated the same way.

## 3. The Analysis tab: some diagrams are free, some cost money — and the UI says so

Analysis renders six things from an approved discovery report. Three are deterministic and instant: **Architecture**, **Entity relationships**, and **API Inventory**, all plain synchronous functions (`renderArchitectureDiagram()` et al.) that turn the report's own data into Mermaid diagram text — no model call, no waiting, no cost. Three call Claude for real: **UI Inventory**, **Sequence flow**, and **Business workflow** — and the UI's own subtitle says exactly that next to each one: *"(calls Claude — costs money)"*, not left for the user to discover by watching a bill. The actual prompts and models behind those three are Part 10's territory, not this one — what matters here is that its own labels are honest about which of its six buttons are free and which aren't.

## 4. The image bakes in `src/`; only data directories are mounted

`Dockerfile.workbench` runs `COPY src/ src/` and `npm install` from the real `package.json`. The whole tree gets copied, not a hand-picked file or package list. The comment explains why directly: a hand-maintained list silently drifts out of sync with what the code actually imports. Avoiding exactly that class of drift is the entire reason this repo's Generate Agent got redesigned in the first place (Part 3). The same principle applies to a Dockerfile, not just to generated test code.

**What *is* mounted is the data, not the code.** `docker-compose.yml`'s `workbench.volumes` bind-mounts `descriptors/`, `reports/`, and `tests/`, plus `/var/run/docker.sock`. Those are the things Discovery/Generate/E2E actually read and write. Editing `agent-service/src` requires a real rebuild (`docker compose build workbench`). Editing a descriptor or a generated test doesn't.

**The container talks to Docker itself through that mounted socket.** This is "Docker-outside-of-Docker" — the same pattern the Kafka MCP server already uses. The image's first build stage exists for exactly one purpose: copy the plain `docker` CLI binary out of `docker:27-cli`. No daemon, just the client. That's what lets "Run tests" and "Render" run real `docker compose`/`docker exec` commands against the *host's* Docker daemon — the same one running every other service in this project. This mirrors `descriptor/components/kafka.ts`'s own `docker run --network=host ...` call for the Kafka MCP server almost exactly, just used for a different purpose.

**The base image is Debian, not Alpine.** That's a compatibility requirement, not a size choice. Playwright's browser builds aren't supported on musl libc, which is what Alpine uses instead of glibc. And once the admin UI runs Discovery against a descriptor with a `web-ui` component (`orderflow.json` has one), a real Chromium install is unavoidable either way. Debian is the base that lets that actually work.

## 5. A real bug: two different Playwright installs, one version mismatch

`agent-service` and `tests/` are two separate packages, each with their own `@playwright/test` (or `@playwright/mcp`) dependency — and, it turns out, not necessarily the same Chromium build. `tests/` isn't part of the image at all (it's bind-mounted, not baked in), so its own browser was never installed at build time to begin with.

**Confirmed live: "Run tests" failed every single scenario with `chrome-headless-shell-1228 doesn't exist`, while the image only had build 1232** — whatever `agent-service`'s own install had pulled in, from a completely different `package.json`. Two packages, two independently-resolved Playwright versions, two different Chromium builds expected on disk.

The fix reinstalls both browsers at container *start*, not build time: `docker-compose.yml`'s `command:` override runs `npx playwright install chromium` twice — once for `agent-service`, once `cd`'d into `tests/` — before finally starting the server. A named volume, `playwright-browsers`, is mounted at the same path Playwright caches to by default. The first install after a fresh start actually downloads the browser. Every install after that is a no-op instead of a fresh multi-hundred-megabyte download on every single container restart.

**That volume mounts under `/home/node`, not `/root`.** That's a direct consequence of Section 6's fix.

Playwright caches its files to `$HOME`. The container now runs as the non-root `node` user, whose home directory is `/home/node`.

But the image's own build-time Chromium install, done as root during the build, still lands at `/root/.cache/ms-playwright`. The running, unprivileged process can't even read that path, let alone use it.

This isn't the volume "shadowing" the image's own install — shadowing would mean both paths pointed at the same place. Here, the image's own install is just permanently unreachable under the new user. It becomes dead weight from the moment the container starts.

The real browser this container uses — for both `agent-service` and `tests/` — comes from the container-start reinstall, specifically. That's not a fallback for an edge case. It's the *only* path that ever gets used at runtime.

The `--with-deps` flag doesn't need to run again. The OS-level packages it installs live outside the cache path entirely. The Dockerfile's own build-time `--with-deps` already covers both packages' browsers. Only the browser binary itself needs to land in the volume.

## 6. Fixed live: the container no longer runs as root

The Workbench container used to run entirely as root. That was a real, named gap, and for a while nobody actually closed it. `docker-entrypoint.sh` closes it now. The container still starts as root — but only long enough to fix one thing. Then it drops to the base image's built-in, non-root `node` user (uid/gid 1000). That happens before the real process ever runs.

**A plain `USER node` line in the Dockerfile wouldn't have been enough.** But there's a real complication here. The container needs group access to `/var/run/docker.sock`, so it can spawn `docker run --network=host ...` for the Kafka MCP server during a real Discovery call (Section 4 covers why the socket is mounted at all).

That socket's group id isn't the same on every machine that might clone this repo. And it's only inspectable once the socket is actually mounted — at container *start*, not at image build time. A hardcoded gid would work on this one machine. And silently break on someone else's.

**So the entrypoint does the group setup at runtime.** Then it hands off via `setpriv`, not a wrapper process. First it reads the real gid off the mounted socket. If a matching group doesn't already exist, it creates one. Then, via exec, it starts the actual server process as `node`, with that group already attached.

`setpriv` replaces the current process entirely — the same way `exec` does in a shell script. No extra process is left running as root. And signal handling reaches the real process exactly as if it had started unprivileged in the first place.

**All of this was verified live, not just built and assumed to work.** `docker exec`-ing into the container and running `id` still reports root. That's expected — not a sign the fix failed.

Here's why: `docker exec` runs a *new* process. That process runs as whatever user the image's exec defaults to — root, since there's no `USER` line in the Dockerfile. That's completely independent of what the container's actual PID 1 dropped to.

Checking `/proc/1`'s own owner directly showed something different: `node`, uid 1000. A real `docker ps` run with that exact reduced privilege succeeded against the host daemon. And a file written through the descriptor API came back owned by the host's own user on disk, not root.

**There's one thing an already-existing setup hits exactly once: an old volume created back when the container ran as root.** The Playwright browser cache lives in a named volume. The volume that already existed from before this fix had root-owned contents inside it. It didn't fix itself just because the container's own user changed underneath it.

It needed one manual `chown` — the first time only. A volume created fresh under the new setup never hits this at all.

## 7. Deploy target and Propose components — bringing in a system this platform has never seen

Every earlier part used **OrderFlow**, the app this project ships with. Writing a System Descriptor by hand for a brand-new target is real work, though. Discovery's Deploy target button removes almost all of that work, for one specific case: a target that already ships its own `docker-compose.yml`.

**Deploy target clones that repo and runs its compose file for real.** It goes through the same Docker socket the Kafka MCP server already uses (Part 4). It reuses whatever host ports the target's own compose file asks for. It only picks a different port when the one it wants is already taken. `bootstrap/deployTarget.ts` does the actual work. The button itself is just a thin NDJSON-streamed wrapper over it — the same "browser calls the same code the CLI would" pattern from Section 2.

**Once a deploy is up, Propose components looks at what's actually running and drafts a descriptor from it.** This step makes no AI call. It reads the same port map the deploy already wrote to disk. It also makes a handful of real HTTP requests. From those two sources, it proposes `web-ui`/`rest-api`/`sqlite`/`postgres` components wherever it finds something that matches.

A database with no port published to the host comes back honestly labeled "couldn't auto-detect." So does an engine this platform has no component type for yet. Nothing here gets guessed at. A human still reviews and saves every proposal — the same propose-then-confirm shape every other agent output in this project already uses.

**A real, useful side effect of this design: several targets can run at the same time, with zero conflict.** Each deploy gets its own Docker network. Each deploy also gets its own set of host ports, picked independently of any other target's. Nothing in the design assumes only one target is ever live.

This wasn't planned — it was confirmed by accident. wger, a 7-service Django app, and Uptime Kuma stayed fully deployed at once for real stretches of this project's own development. Neither one was ever told to coexist deliberately. It just worked, because nothing stops it from working.

## 8. Key files at a glance

| File | Role |
|---|---|
| [`agent-service/src/admin/server.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/server.ts) | One Express server behind all five tabs — thin NDJSON-streaming routes over the same functions the CLI calls (Discovery/Test Suite/E2E) or a browser-only capability with none (Analysis/Load) |
| [`agent-service/src/admin/static/index.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/index.html) | Discovery — descriptor CRUD, "Run discovery" from the browser |
| [`agent-service/src/admin/static/visualize.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/visualize.html) | Analysis — 2 free/instant diagrams, 3 paid Claude-generated models |
| [`agent-service/src/admin/static/generate.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/generate.html) | Test Suite (Part 3) |
| [`agent-service/src/admin/static/e2e.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/e2e.html) | E2E (Part 5) |
| [`agent-service/Dockerfile.workbench`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/Dockerfile.workbench) | Bakes in `src/`, Debian base for Playwright, Docker-outside-of-Docker via the `docker` CLI |
| [`agent-service/docker-entrypoint.sh`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/docker-entrypoint.sh) | Starts as root just long enough to fix docker.sock group access, then drops to `node` via `setpriv` |
| [`docker-compose.yml`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/docker-compose.yml) | The `workbench` service — data-only bind mounts, the `playwright-browsers` volume (now under `/home/node`), the container-start browser reinstall |
| [`agent-service/src/bootstrap/deployTarget.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/deployTarget.ts) | Clones a target's own `docker-compose.yml` and runs it for real, remapping only the ports that actually conflict |
| [`agent-service/src/bootstrap/probeTarget.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/probeTarget.ts) | Mechanically probes a live deploy and drafts descriptor components from what it finds — no AI call |

---

*Next part: Analysis Agent — the actual AI behind UI-inventory, sequence-flow, and business-workflow generation.*
