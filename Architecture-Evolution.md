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

## 8. Deploying an external target: a `docker-compose` component

**What it was.** No way to point this platform at a system it didn't already know how to run. Every existing target either ran through this project's own `docker-compose.yml`, or had to be started by hand, outside the platform entirely.

**What changed.** A new `docker-compose` component type. A descriptor names a target's own compose repo — its own deploy manifest, not this project's. The Workbench's "Deploy target" action clones that repo and runs its own compose file for real, through the same Docker socket the Kafka MCP server already used.

**Why.** Reusing the target's own compose file, instead of hand-writing a new one, means the platform never has to reverse-engineer how a system wants to run. It just runs it the way its own maintainers already documented.

**How verified.** Live, repeatedly, against wger — a real 7-service Django app, cloned straight from its own repo. `include:`-flattening worked against wger's real, multi-file compose setup. A real port conflict (wger's own nginx wanted port 80, already taken by this project's own report service) was caught and remapped automatically, not by hand.

---

## 9. Four new database engines, each built only once a real target needed it

**What it was.** Only `postgres` had a component type. A target using any other database engine simply couldn't be explored — the same trust question ("does a real MCP server exist for this?") had never been asked for anything but Postgres.

**What changed.** Four new component types. Each was added only once a real target using that engine was actually deployed — never built blind. Each one needed a different answer to "how do you even talk to it":

- **`sqlite`** — no MCP server exists for SQLite the way one exists for Postgres. A hand-written tool shells out to the real `sqlite3 -json` CLI instead. Proven against Uptime Kuma, whose database is a plain file, not a separate service.
- **`mysql`** — no official MCP server exists either (checked live: the package name 404s on npm). Another hand-written tool, shelling to the real `mysql` CLI this time, with `SET SESSION TRANSACTION READ ONLY` enforcing read-only access on the server itself, not just as a prompt-level courtesy. Proven against Snipe-IT.
- **`mongo`** — the one case with a genuinely official MCP server, published by MongoDB itself. Wired the same way `postgres`'s own MCP server already was. `--readOnly` strips every write-shaped tool out of the list entirely, confirmed live, not just disabled at call time. Proven against Wekan.
- **`mssql`** — no official MCP server either. A hand-written tool using the real `mssql` npm package, the standard Node driver, not a toy. T-SQL has no session-level read-only mode the way Postgres and MySQL do, so the best available guard is a strict allow-list plus a scan for smuggled write keywords — documented honestly, in the code itself, as a weaker guarantee than the other three engines get. Proven against nopCommerce.

**Why.** Building any of these blind, without a real target already running, would have meant guessing. Every one of the four was built only once a real, live instance of that engine existed to test against — the same discipline this project already applies to every other agent output.

**How verified.** Each engine against its own real, independent target, not one target standing in for all four. Real queries, real results — and for mysql and mongo, a real rejected write, confirming the read-only guard holds under an actual attempt, not just in theory.

---

## 10. Multiple targets can run at the same time — discovered, not designed

**What it was.** Nothing ever said, one way or the other, whether more than one deployed target could run at the same time. Nobody had tried.

**What changed.** Nothing, really — that's the interesting part. Each deploy already got its own Compose project, its own Docker network, its own independently allocated host ports. Running several targets at once was never designed in on purpose. It was confirmed by accident: wger, a real 7-service app, and Uptime Kuma both stayed fully deployed at the same time, for real stretches of ordinary development, neither one ever told to coexist deliberately.

**Why.** Once noticed, it was worth stating plainly instead of leaving it implicit. It's a genuine, demonstrable platform capability, not a lucky coincidence that happened to hold once.

**How verified.** Live, by direct observation — and confirmed again by reading the code. `assignPorts()`'s own remap-on-conflict logic already guarantees no two targets' ports collide, with no coordination between them needed. Written up afterward in the README, the course, and this wiki.

---

## 11. Propose components: reading a deploy's own leftovers instead of asking a human to retype them

**What it was.** After deploying a new target, every remaining component — which database, which API, which UI — still had to be worked out and typed in by hand.

**What changed.** A "Propose components" button. It mechanically inspects the freshly deployed stack — the same flattened compose config and port map the deploy step already wrote to disk, plus a handful of real HTTP requests — and drops candidate components straight into the descriptor editor, pre-filled. No Claude call anywhere in this step. A database whose port was never published, or an engine this platform has no component type for, is reported honestly as "couldn't auto-detect" rather than guessed at. A human still reviews and saves every candidate — the same propose-then-confirm shape used everywhere else in this app.

**Why.** The deploy step already produces everything this needs to know: which images are running, which ports go where. Making a human retype all of that by hand would have been pure friction, with no real decision behind it.

**How verified.** Live, against wger and Uptime Kuma. Real candidates proposed; real, honest "unclassified" notes where nothing could safely be inferred. Extended again shortly after: mysql and mongo images went from "unclassified" to real, working candidates too — mongo deliberately proposed even with no auth configured at all, since that's how a real mongo deployment commonly runs.

---

## 12. MSSQL: from a hardcoded host to joining the target's own network on demand

**What it was.** Every other DB component reached its target through `host.docker.internal` and a published port — the same mechanism, working the same way, for postgres, mysql, mongo, and sqlite alike. MSSQL used the identical approach and simply failed. The TDS login handshake breaks on this specific Docker Desktop/WSL2 network path — confirmed not a code bug, by reproducing the exact same failure with a plain `sqlcmd` client, entirely outside this project.

**What changed.** Instead of ever routing through a published port, `mssql.ts` now joins `workbench` onto the target's own Docker network, on demand, right before each query — reading the real network name fresh from the deploy's own resolved config, never assumed from a naming convention — and disconnects again right after.

**Why.** This turned out to be a genuine simplification, not a workaround bolted on to route around a broken path. nopCommerce's own official compose file never publishes MSSQL's port to the host at all. The new approach needs no port-publish patch, ever, for this or any future MSSQL target.

**How verified.** Live, against a real nopCommerce redeploy: a real query returned all 128 real tables. A crash mid-query was simulated on purpose, confirming a new defensive disconnect step keeps a later redeploy from failing with "network has active endpoints." Uptime Kuma's own, unrelated redeploy path was re-confirmed clean afterward, since the same cleanup code now runs for every target, not just MSSQL ones.

---

## 13. The hub page: Platform vs. Demo, and a naming problem hiding in plain sight

**What it was.** The hub's "Local services" grid listed OrderFlow's own Frontend and Backend cards with the exact same visual weight as genuine platform infrastructure — the Cucumber report, the AI usage log, Kafka UI, the Workbench itself. Nothing distinguished "this is the platform" from "this is one example app the platform happens to ship with."

Separately, and unrelated on the surface: every deployed target's Docker Compose project was prefixed `aqap-target-*`. That acronym, it turned out, already means something else entirely — a designated terrorist organization — a collision nobody had checked for.

**What changed.** Two real fixes landed together. The hub now has two clearly labeled sections, **Platform** and **Demo**, with OrderFlow moved into its own separate Compose project (`bdd-target-demo-orderflow`) instead of being folded into the platform's own containers. And every project prefix — this project's own containers included — was renamed `aqap-target-*` → `bdd-target-*`, with Uptime Kuma's demo password rotated alongside it as the same underlying precaution.

**Why.** The hub's flat layout was quietly misrepresenting the architecture — implying OrderFlow *is* the product, rather than a bundled proof case the real product (the platform) happens to test first. The naming collision was a separate, purely defensive fix — not a functional bug, just a name nobody wants a portfolio project associated with by accident.

**How verified.** Live, including real readiness races caught and fixed during verification — the kind of timing bug that only shows up by actually clicking through the new Deploy/Undeploy flow repeatedly, not by reading the code. Both fixes, and why they landed together, are written up in a dedicated plan document outside the repo.

---

## 14. Test suite snapshots: overwrite-in-place → a point-in-time archive with its own browse/restore UI

**What it was.** "Write files" (the render step of the Generate Agent's Stage 3, [Part 3](03-Generate-Agent)) overwrote `tests/features`/`tests/steps` in place, with zero history — the same problem the descriptor, corrections, and UAT notes had everywhere else in the app. Nothing preserved a prior state before the next edit replaced it.

**What changed.** Two rounds, close enough together to read as one arc.

The first gave "Write files" a "Save snapshot" step. Confirming bundles the outgoing suite files together with the descriptor, corrections, UAT notes, the discovery report, grouping, and approved spec that produced them, into a plain timestamped directory under `archive/`.

The second built a real Snapshots tab on top of that directory. Every past snapshot is browsable; one can be saved on demand, not just at write-time; exported as a `.zip` or imported from one (the point of this: moving a snapshot to or from a different machine); restored — either just the suite files, or "full context," which also restores the descriptor/corrections/UAT and adds back the discovery report/grouping/spec/analytics under `agent-service/reports/` if they're not already present locally; and deleted once no longer needed, except for the two snapshots this repo itself depends on (OrderFlow's and Uptime Kuma's), which stay undeletable from the tab no matter what.

**Why.** Overwrite-in-place with no history is a real loss, not a theoretical one — a prior suite, a prior correction, a prior UAT note is just gone the moment a newer one lands. A directory-only snapshot with no UI wasn't a real fix for that on its own, either: finding or restoring one meant knowing its exact folder name, there was no way to move one between machines, and nothing bounded how many accumulated over time.

**How verified.** Live, in several real rounds, catching real problems each time rather than shipping the first working version.

A genuine scoping bug turned up in the first pass: the on-demand "Save snapshot" control picked its provenance metadata from whichever grouping happened to be selected on a completely different tab, not from what was actually on disk — clicking it could silently attach the wrong descriptor's report/grouping to a snapshot of the current suite. Fixed by deriving the descriptor from `tests/.current-descriptor` itself instead.

Restoring "full context" surfaced a real architectural constraint: a target's own setup script lives under `agent-service/src/`, which is baked into the container image at build time, not bind-mounted — a write to it from inside the running container never reaches the host, even though it reads back as if it succeeded. The route now backs the script up for reference and says so honestly, rather than claiming a restore that can't actually happen.

Deleting a snapshot needed the container to ask git whether a given snapshot was one of the two protected ones — which meant mounting `.git` in for the first time, and immediately hitting git's own "dubious ownership" safety check, since the bind-mounted `.git` is host-owned while the container runs as its own non-root user.

Confirmed live end to end: a zip round-trips byte-identical through export and import; deleting real files from `agent-service/reports/` and then running a "full context" restore added them back byte-identical, and left them alone on a second run; and the two protected snapshots refused deletion both through the UI and a direct API call.

---

## 15. Recording a target's setup wizard moved from a human's own terminal into the app itself

**What it was.** Turning a human-recorded `playwright codegen` session into a working setup script already worked, but recording it at all meant leaving the app entirely — open a terminal, run codegen on your own machine, drive the wizard in your own browser window, then paste the result back in by hand. Testing the resulting script had a real gap too, invisible until someone actually hit it: codegen doesn't just record actions, it performs them for real. The moment a recording finished, the target was already configured, and there was no way left to re-test the fresh-install path the script exists to prove.

**What changed.** A small always-on container now runs a virtual display with its own browser inside it, and streams that display into an `<iframe>` right inside the app's own "Record setup" screen — a human drives the target's real wizard without ever leaving the browser tab, and the recorded code is pulled back automatically the moment they click Stop, no copying by hand. A second button, "Reset deployment & Run," sits next to the existing one (renamed "Run (as-is)" for contrast): it wipes and redeploys the target first, specifically to exercise the fresh-install path again, while "Run (as-is)" keeps testing against whatever state the target is actually in — the same thing a real CI run does.

**Why.** Recording and testing turned out to be two genuinely different needs, not one. Verifying the fresh-install path needs a clean target; verifying the idempotent "already configured, nothing to do" path needs the *opposite* — a target that stays configured. A single button that always reset first would have made the second case untestable, so both stayed as separate, deliberate actions instead of collapsing into one "smarter" one. Separately, a real, subtle bug turned up once the whole loop was actually watched end to end: the saved recording video kept cutting off mid-action instead of showing the page a run actually landed on — closing the recording immediately after the script's last step didn't give the browser time to finish rendering what that step had just triggered.

**How verified.** Live, repeatedly, not just read as plausible. The video-cutoff fix was confirmed by extracting the literal last frame of a saved recording and checking it actually showed the target's real post-setup page, not a half-typed form. A full pass through both buttons followed on a freshly wiped target: a genuine first-run install, the same script run again to confirm it correctly did nothing the second time, and the reset-and-rerun path together in one continuous log.

---

## 16. Kafka UI Multi-Cluster

**What it was.** Kafka UI only ever knew about one cluster — OrderFlow's own broker, hardcoded at `kafka:9092`. Any other target with its own Kafka broker had no way to show up there at all.

**What changed.** Two separate mechanisms, not one. The existing `kafka` descriptor component (used for Discovery's own exploration) already worked over the host network. Kafka UI itself needed something different: it lives on the Docker network, not the host, so it needs a persistent network join plus a collision-safe alias, not a published port. A new `kafkaUiSync()` step rewrites Kafka UI's own cluster config from scratch on every deploy/undeploy, force-recreates the container, then joins it onto every live target's own network that has a detected broker.

**Why.** A published-port approach — the same trick every DB component already uses — doesn't fit here. Kafka UI itself is a container, not something queried from outside. Reusing the DB-component playbook without checking would have quietly built the wrong mechanism.

**How verified.** Live, against a real second Kafka cluster — a throwaway public compose file, deployed as a local-only test descriptor. Confirmed via direct `docker inspect`/`exec`/curl to Kafka UI's own API, not just the browser: the alias resolved in DNS, the connection succeeded, both clusters showed up correctly server-side.

One real, separate finding along the way: the two clusters briefly looked confused in the browser. Traced to Kafka UI's own frontend not clearing stale state on a fetch error — not a bug in this project's own code, confirmed by a direct API check and a hard refresh.

---

## 17. Grafana k6 — a fourth pipeline stage, Load

**What it was.** Discovery → Generate → E2E was the whole pipeline. Nothing tested how a target behaved under real request volume, just correctness.

**What changed.** A new stage, Load, added after E2E — not a new descriptor component type, not a tool living outside the pipeline. k6 generates real HTTP traffic against a target's REST API. Results stream to InfluxDB. A Grafana dashboard shows them live.

Built in two deliberate steps. First the mechanical path — a hand-written k6 script, real infrastructure, a working dashboard — proven on its own before step two. Then one Claude call that writes the k6 script itself, straight from the same discovery report Generate already reads, through the identical propose-then-approve flow every other stage already uses.

**Why.** Sequencing mechanical-first mattered. It separated "does the infrastructure work" from "does the generated script work," instead of debugging both at once. InfluxDB v1, not Prometheus, was a deliberate choice too — it's built into k6 itself, so no custom k6 build was ever needed.

**How verified.** Live, repeatedly, including real bugs the first pass didn't catch. A hardcoded Grafana port collided with a completely unrelated target's own port. k6 flagged an intentionally-404 request as a failure until the prompt was fixed to require an explicit `responseCallback` for any non-2xx call by design. A fixed 15-minute dashboard window made an earlier target's real data look erased after switching targets, even though it was still sitting untouched in InfluxDB the whole time.

---

## 18. Workbench Swagger: documenting the platform, not the target

**What it was.** No catalog of the Workbench's own backend API existed anywhere — 74 real routes, grown one at a time, with nothing describing them as a set.

**What changed.** A hand-authored OpenAPI spec for the Workbench's own `server.ts`, rendered through swagger-ui, plus a small script that diffs the spec against the real route list so it can't silently drift. Worth distinguishing from the unrelated "API Inventory" diagram already covered in entry 7 — that one documents a *discovered target's* API. This one documents the platform's own tools.

**Why.** Two placement ideas got tried and rejected before this landed right. A sixth Workbench nav tab was the first instinct — wrong, because every existing tab (Discovery/Analysis/Test Suite/E2E/Load) is scoped to one chosen descriptor, and Swagger isn't about any target at all. A standalone hub section was the second attempt — also wrong, since the section heading just repeated its own single tile's name. It now lives inside the existing Platform section, the same promotion Kafka UI itself already got.

**How verified.** Live, through real Playwright: all 74 operations render, zero console errors, zero requests escaping to somewhere unexpected. "Try it out" on a real operation genuinely called the real route and got real data back, not a mocked response.

---

## 19. `GET /agent/status`: a backend built for hardware, not a browser

**What it was.** Nothing in the platform served a fixed, load-bearing JSON contract to a client outside its own control. Every existing route answered a browser, its own admin UI, or CI — all things this repo can redeploy at the same moment as any API change.

**What changed.** A new `GET /agent/status` route, aggregating three sections into one response. `bdd` — pass/fail counts straight from the last Cucumber JSON report. `k6` — a live 15-second window from InfluxDB, the same numbers the Grafana dashboard already graphs. `ci` — the GitHub Actions REST API for the default branch.

A physical device polls this route every ~7 seconds — an ESP32 with its own small screen, running firmware that can't be hot-patched the moment this repo's API changes.

**Why.** The route lives outside `/api/` on purpose. The device's own firmware hardcodes this exact path, so moving it would mean re-flashing hardware, not just redeploying software.

Each of the three sections degrades independently to a documented default on its own error, rather than failing the whole response. A GitHub API hiccup shouldn't blank out real k6 numbers the device could still show. The whole response is cached — 65 seconds unauthenticated, 15 seconds with a token — specifically to keep GitHub's own rate limit from ever being the reason the display goes stale.

**How verified.** Live: real InfluxDB queries, a real GitHub Actions API call, a hand-built Cucumber JSON fixture to exercise the pass/fail counting path on purpose, a path-traversal descriptor name rejected with a 400, cache-hit timing confirmed directly.

The real proof came after, on video. The physical device, cycling its own carousel, showing this project's real commit hash and a real PASS.

---

## 20. A gap between "approved" and "written" — closed

**What it was.** Two scenario groups, generated and approved through separate Claude calls — deliberately, to avoid an earlier problem where one call reusing another's step wording inside the same call went undetected — could still both claim the exact same step text as each other. Nothing caught it. The existing collision check only ever scanned the real `.steps.ts` files already on disk. An approved group isn't written there until a later, separate step.

**What changed.** A new function, `collectApprovedSpecPatterns`, that also scans every OTHER already-approved-but-not-yet-written spec file for the same grouping, not just what disk currently holds. Wired into both the generation call itself — so the model sees claimed wording up front — and the approval endpoint, so a human hand-edit that reintroduces a collision still gets caught, right before it's saved.

**Why.** The real gap here was a difference in *timing*, not in the collision-detection logic itself. The check already existed and already worked. It just couldn't see a sibling group that existed only as an approved-but-unwritten file.

Two groups approved in the same session, before "Write files" ever runs, could sail straight through undetected. The failure only surfaced later, when `bddgen` itself refused to build — confusing, and far from its actual cause.

**How verified.** By reproducing the exact scenario the bug came from: two groups approved separately, each independently valid, colliding only against each other. A stray local test-state file — an unrelated `tests/.current-descriptor` drift — was caught and reverted before this shipped, so it wouldn't ride along into the commit by accident.

---

## 21. Semantic Contract Validation: from shape to substance

**What it was.** The Analysis Agent's propose-models — business workflow, sequence flow, UI inventory — were checked only by `contract.ts`'s zod schemas. Those schemas validate shape: a `state_transition`'s `from`/`to` just had to be strings. Nothing checked that those strings were real values — members of that same entity's own `states` array, or real component keys from the discovery report.

**What changed.** A new `agent-service/src/agents/workflow/verify.ts`, three mechanical checks, no Claude involved. A workflow's `from`/`to` must be real states of the same entity (`from: null` is a documented exception — "created straight away," not flagged). A sequence-flow step's `from`/`to` must be `"User"` or a real component key from the report. A UI-flow page's `route` must be a real `uiPages[].route` from the report. Wired in twice: right after the model's own response in all three propose functions, and again in all three approve routes, so a hand-edit in the Workbench UI before Approve can't reintroduce the gap.

**Why.** The same class of gap `verify.ts` (Generate) and `sanitizeStructuredFix()` (E2E) already closed elsewhere in the pipeline — zod catches shape, not substance. The gap wasn't hidden; Part 10 of this wiki already said so, plainly, before the fix existed. An outside reviewer read that line and flagged it as worth closing. The critique was checked against the real code before agreeing with it, not taken on faith.

**How verified.** Live, against a real running Workbench. Every real historical approved model — uptime-kuma, orderflow, nocodb's own workflow and sequence models — still passes. One of them didn't, and hadn't been noticed: nocodb's approved UI-flow model referenced a page at `/signin`, a route that was never in that report's actual `uiPages` (`/`, `/signup`, `/forgot-password`). The new check rejected it, immediately, with a 400 — a real pre-existing bug this change caught by simply existing. Two synthetic negative cases (a broken workflow `to`, a broken sequence `from`) were rejected too, each with a readable message.

## 22. A target that isn't Docker: the `process` component

**What it was.** Every deployable target was a `docker-compose` component: clone the repo, `docker compose up`, read the published ports back. A system that has no compose file had only one way in — a hardcoded special case. OrderFlow was exactly that, and `tests.yml` carried a literal `!= 'orderflow'` branch for it. Electronic Catalog Maker (the author's own second project: a browser-only static site in a pnpm monorepo) didn't fit either shape.

**What changed.** A new `process` component type, a peer of `docker-compose` in the schema and registry. It records where a target came from: a repo URL, one install command, and a list of processes — each with an optional build command, a start command, a fixed port and a health path. `deployProcessTarget.ts` clones through the same shared clone code, installs once, builds, then starts each process detached in its own process group with a log file, and polls its health path. Ports are fixed in the descriptor and published one-to-one by the Workbench container, so the existing CI steps (`.ports[0].publishedPort`) work unchanged. A small state file keeps each PID together with a random token that lives in the process's environment; a PID is only killed if the token matches, so a recycled PID can never hit an unrelated program. A tiny dependency-free static server ships with the platform, so a built `site/` folder needs no extra tool at deploy time. The deploy, undeploy and status routes now pick `docker-compose` or `process` by what the descriptor contains, not by a name. One thing is easy to miss: a `process` target is **not a Docker container**. It runs as a plain process inside the Workbench container, so Docker Desktop shows nothing for it. The admin page says so in a highlighted note under the Deploy button and with an "in workbench" badge in the descriptor list.

**Why.** The platform's whole claim is that a new system is a new descriptor, not new code. A second hardcoded branch in the workflow would have been a small step backwards from that.

**How verified.** Live, in the Workbench container: deploy, redeploy (which cleans up stale processes first) and undeploy, and the site reachable from the host and from inside the container. Then the whole pipeline on a real target: discovery (3 pages, 16 business rules, 20 scenarios), generation, a real run — 18 scenarios, green three times in a row, with the Cucumber and Playwright reports. The first run was 0 of 20, and that is worth saying plainly. The causes were a wrong URL in the environment file, generated steps that never accepted a `prompt` dialog, a 1×1 test image, and one real platform bug — merging split step files silently dropped `import * as fs from 'fs'` lines. Testing a real target also showed that password-protected catalogs only open in a secure context, so the suite uses `localhost` for them and a second address for the one scenario about missing HTTPS. After the refactor of the shared deploy code, a real docker-compose target (Uptime Kuma) was deployed and undeployed again to confirm that path. Last, the same suite ran in GitHub Actions, started by hand on its own branch: a fresh runner cloned the target, installed it, built it, served it, and all 18 scenarios passed. The whole job took under three minutes.

---

*See the [Home](Home) page for the full list of parts.*