# Architecture Evolution

Project: Agentic QA Platform

This isn't one of the numbered parts — it's a running record of how key pieces of this system actually changed shape over time, and why. Each entry follows the same shape: what it was, what changed, why, and how the change was actually verified — not just built and assumed to work.

---

## 1. Generate Agent: one hardcoded list → a general pipeline

**What it was.** The original Generate Agent was a single hardcoded array of test scenarios, written by hand for this one app. Adding a new scenario, or pointing the same code at a different system, meant editing that array directly. There was no path from "here's a running system" to "here's a test suite" that didn't go through a person writing scenarios by hand first.

**What changed.** A general, 3-stage pipeline, covered in full in [Part 3](03-Generate-Agent):
1. A deterministic step groups scenarios by matching them against the target system's own REST paths and database tables — no AI, no LLM call, just pattern-matching real discovery data. A human approves the grouping.
2. One Claude call per group writes real Gherkin and real Playwright step code directly — not a template filled in, not an intermediate DSL. A human approves that too.
3. A final deterministic step renders and merges everything to disk.

A separate, fully deterministic checker (`verify.ts`) parses the generated code with the real TypeScript compiler. It matches step patterns with the real Cucumber-expression library — the same libraries the test framework itself uses at runtime. It rejects anything that wouldn't actually run correctly, before a human ever reviews it.

**Why.** The old hardcoded array couldn't generalize past the one app it was written for.

Going freeform on code generation — real Gherkin/Playwright text instead of a constrained template — also introduced a real risk the old design never had. Nothing guaranteed a generated step's text still matched its own step definition. `verify.ts` exists specifically to close that gap with real tools, not a second LLM call grading the first one's work.

**How verified.** Not just a passing typecheck.

A real multi-round debugging pass against the actual generated suite surfaced and fixed six distinct real bugs:
- a locator misused for an absence-assertion
- two unlabeled `<select>` elements
- native-`<select>` interaction needing Playwright's own `selectOption()` instead of click-based interaction
- a hardcoded `localhost` API URL that broke inside the containerized test browser
- the Chrome/`.app`-gTLD HSTS collision

That last one is a browser-only quirk. It was independently rediscovered twice in this repo before someone noticed it had already been solved once elsewhere.

All six were confirmed together with a full, real "Run tests" pass: 29/29 scenarios green.

A separate bug turned up after that: duplicate `Before`/`After` hook registrations after merging budget-split pieces back together. The user spotted it themselves, noticing "Before" appear 2-3× per scenario in the real Cucumber HTML report. It was root-caused and fixed in `merge.ts`, confirmed with a synthetic two-piece test, then confirmed again with a real report inspection.

---

## 2. The Workbench: a JSON editor → a 4-tab app with live progress

**What it was.** A plain descriptor-JSON editor at `:4400` — create/edit/delete a descriptor, nothing else. Discovery, test generation, and the E2E agent were all CLI-only.

**What changed.** Covered in full in [Part 9](09-Workbench): a 4-tab app — Discovery, Analysis, Test Suite, E2E. Each tab lets a browser drive the exact same functions the CLI already calls, not a reimplementation. Long-running agent calls stream live progress over NDJSON instead of leaving the browser sitting on a blank screen for minutes.

**Why.** The underlying agents — Discovery, Generate, E2E — were already real and already worked from the terminal. The gap was that using them meant SSH-ing in or running commands locally, not something a browser-only reviewer could do.

The `ClaudeProvider`/`runDiscoveryForDescriptor()`/etc. functions the CLI calls were already the right shape to reuse. The Workbench's job was exposing them, not rebuilding them.

**How verified.** Live, repeatedly, against the real Docker/Playwright/Claude stack — not a mocked backend.

The E2E tab specifically required a real backend refactor: `apply.ts` split into a thin CLI wrapper plus a shared `applyCore.ts`, reused by both the CLI and the new `/api/e2e/*` routes. That split was checked for CLI-vs-web behavioral equivalence directly, not assumed identical just because the code was shared.

Several rounds of real user-driven UX fixes followed initial delivery, each one caught by actually using the tool, not by re-reading the code:
- a live "N of total" run counter
- a friendlier message when a fix's target text was already gone, because a sibling scenario's shared step had already fixed it
- Results clearing between runs instead of silently accumulating

---

## 3. The Workbench container: running as root → a real non-root fix

**What it was.** The `workbench` container ran entirely as root. This was a known, named gap for a while before anyone closed it. Anything the container wrote to a bind-mounted host directory — descriptors, reports, generated tests — came back owned by root on the host, breaking normal host-side CLI use of those same files.

**What changed.** `docker-entrypoint.sh` starts the container as root only long enough to do one thing.

First it reads the real group id of the bind-mounted `/var/run/docker.sock`. That id varies by host and is only inspectable once the socket is actually mounted, at container start — it can't be hardcoded once and forgotten. Then it creates a matching group if one doesn't already exist. Then it hands off via `setpriv` to the base image's built-in, non-root `node` user.

No wrapper process is left running as root. Signal handling reaches the real process exactly as if it had started unprivileged in the first place.

**Why.** The container genuinely needs group access to the Docker socket. It needs that to spawn `docker run` for the Kafka MCP server during a real Discovery call.

That's the actual reason the socket is mounted at all. And the actual reason a plain `USER node` line in the Dockerfile wasn't enough on its own.

**How verified.** Live — and in a way that caught a real, easy-to-get-wrong gotcha.

`docker exec ... id` still reports root after the fix, which looks like a failure at first. It isn't: that's just `docker exec`'s own default exec user (root, absent a `USER` line in the Dockerfile). It's completely independent of what the container's actual PID 1 process dropped to.

Checking `/proc/1`'s own owner directly showed the real answer: `node`, uid 1000. A real `docker ps` succeeded through the new group against the host daemon. A file written through the descriptor API came back owned by the real host user, not root.

There was one migration-only snag. A named volume that already existed from before the fix — the Playwright browser cache — had root-owned contents. Those didn't fix themselves just because the container's own user changed underneath it. It needed one manual `chown`, a one-time cost that a volume created fresh under the new setup never hits.

---

## 4. Analysis tab: an independent report picker per block → one shared selector

**What it was.** Each block on the Analysis tab had its own independent report dropdown — Architecture, Entity relationships, UI Inventory, Sequence flow, Business workflow (API Inventory didn't exist yet at this point). Nothing stopped one block from quietly pointing at a different discovery report than the others. The whole tab's premise, covered in [Part 10](10-Analysis-Agent), is looking at one system from several angles.

**What changed.** One shared `#report-select` at the top of the page. Every block's render/show logic reads from it.

Switching the selector resets whatever was expanded for the previous report — the same collapse behavior each block already had on its own select, just wired to the one shared element instead of several separate ones.

When API Inventory was added later (a 6th block, its own entry below), it plugged straight into this same shared selector. No new decision was needed for that part at all.

**Why.** The independent-select-per-block design looked like flexibility. It was actually a real, silent correctness trap.

It looked like it let you compare different reports across blocks. But the UI never actually displayed diagrams side by side, so that comparison was never really possible. In practice the only realistic outcome was an accidental mismatch nobody noticed.

A deliberate side-by-side comparison of the *same* diagram type across *two different* reports needed its own purpose-built UI instead — covered next.

**How verified.** Live, via Playwright. First: selecting a report once and confirming every block renders — or reuses its already-approved model — for that same report. Then: switching the shared report and confirming every block collapses back to its pre-render state instead of showing stale output.

---

## 5. Analysis tab: no way to compare two reports → per-block side-by-side comparison

**What it was.** No way to compare two reports at all. The entry above closes the door on doing this by accident through independent selects. But the real, useful version of the idea — add a component to a descriptor, re-run discovery, see what actually changed in a diagram — still had no UI path once that door closed.

**What changed.** A "Compare with another report…" toggle on each diagram block. It opens a second, fully independent panel next to the primary one — its own report select, its own render/show call, its own status line.

Architecture, API Inventory, and Entity relationships render the comparison report directly — the same free, instant call the primary panel already makes. UI Inventory, Sequence flow, and Business workflow work differently: in compare mode they only ever load an already-approved model for the comparison report. There's no propose/Generate button inside the compare panel at all.

**Why.** The obvious version of this feature would add a "Generate" button inside the compare panel too. But then opening a comparison could quietly trigger a second real Claude call, on top of whatever the primary panel already did.

That's exactly the kind of unexpected cost this UI is otherwise careful to guard behind an explicit confirm-with-cost-warning step everywhere else it calls Claude.

Comparison here is read-only by design: it shows what's already been reviewed and approved, not something new. That sidesteps the risk entirely, instead of adding yet another confirmation dialog to defend against it.

**How verified.** Live. Architecture and Entity relationships rendered two genuinely different real discovery reports side by side.

A real, visible schema-drift example turned up along the way: a Postgres enum type's name differed between two snapshots of the same system, visible directly in the ER diagram's own column-type text.

The three paid panels correctly reported "no approved model yet" for a report that had none. They loaded the right approved model as soon as one existed for the comparison report.

---

## 6. Diagram zoom: two independent views → one synced dual-pane view

**What it was.** Clicking either diagram in a comparison opened the same single-diagram zoom modal used everywhere else. One diagram at a time — panned and zoomed completely independently of the other.

Actually comparing two diagrams meant manually zooming and scrolling each one to roughly the same spot. And holding that alignment in your head.

**What changed.** Clicking a diagram while its block's comparison is open now opens a two-pane version of the same modal. Primary is always on the left, compare always on the right, regardless of which one was actually clicked.

Zoom is shared: one zoom level, applied to both panes' own natural size, so they always scale by the same proportion.

Panning is deliberately **one-directional**, not mutual. Dragging or scrolling the primary pane carries the compare pane along by the same pixel delta. The compare pane itself is never watched, so it stays completely free to drag on its own.

**Why.** The obvious version of synced panning — both panes always drag each other — runs into two real problems.

First: two differently-shaped diagrams don't have a meaningful "same absolute position" to sync to — different entity counts, different column-name widths. Keeping them in lockstep would need percentage-of-scroll-range math that only approximately lines up real content.

Second: two containers each driving the other risks a straightforward feedback loop.

One-directional sync sidesteps both. The human manually drags the compare pane to whatever region actually corresponds to what they want to look at — establishing the correspondence themselves, which no algorithm could guess correctly for two genuinely different reports. From that point on, moving the primary pane just carries that same manual alignment forward instead of resetting it.

![Two real ER diagrams open side by side in the compare zoom modal — dragging the compare pane to a different region, then panning the primary pane, carries the compare pane along by the same delta while keeping the manually-chosen alignment](https://github.com/user-attachments/assets/f7497f2e-c504-4f74-b2b3-c179216bdd18)

**How verified.** Live, with real mouse-drag simulation, not just reading the code.

Dragging the primary pane moves the compare pane by an identical delta. Dragging the compare pane afterward leaves the primary untouched, and the compare pane's new position holds. Dragging the primary again continues from the compare pane's own manually-offset position rather than snapping it back.

A real bug surfaced along the way and got fixed before this shipped. The two panes first rendered at genuinely different sizes for the same zoom percentage. It traced to a CSS flex-basis issue: the pane's `flex: 1 1 auto` let each side's own content set its preferred width before the split happened, and Mermaid's SVGs render at `width: 100%` of their container — so a lopsided initial split silently became a lopsided "natural size" baseline for the zoom math.

Fixed with `flex: 1 1 0`, forcing a true 50/50 split independent of content. Confirmed live that both panes measure identical natural widths and stay identical through six zoom-in steps.

---

## 7. Analysis tab: a sixth diagram, and a second mechanical one — API Inventory

**What it was.** There was no complete list of REST endpoints anywhere on the tab. Architecture showed only a count — "17 endpoints," say. Sequence flow showed 1-3 endpoints per scenario, not the full surface.

**What changed.** A 6th diagram, API Inventory. `renderApiInventoryDiagram()` groups endpoints by resource — the path's first segment, so `/orders/{id}/status` lands in the same group as any other `/orders*`. Each group lists every endpoint's method, path, and description. There are no edges between groups: unlike UI Inventory's pages, endpoints don't have a "leads to" relationship with each other.

**Why.** This is the real reason the diagram is free, not paid like UI Inventory.

`.endpoints[]` in the report already arrives fully structured — `{method, path, description}` — straight from a real, live Swagger spec the Discovery agent fetches during its own step (see `restApi.ts`). There's nothing to infer.

UI Inventory is different: Claude has to work out which action leads to which page. API Inventory has no equivalent task, so it stayed mechanical — joining Architecture and Entity relationships' category instead of UI Inventory's.

**How verified.** Live. The diagram built real grouped boxes for a real report — `/`, `/customers`, `/products`, `/orders` — with real methods and descriptions.

Compare mode was checked too: a second real report rendered alongside it, correctly aligned thanks to the fix in entry 6. A genuine content difference even turned up between the two reports — the root endpoint's description text differed word for word.

---

*See the [Home](Home) page for the full list of parts.*