# Part 10: The Analysis Agent

Project: Agentic QA Platform
Files this part is about:
- [`agent-service/src/agents/workflow/contract.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/contract.ts)
- [`agent-service/src/agents/workflow/propose.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/propose.ts)
- [`agent-service/src/agents/workflow/proposeUiFlow.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/proposeUiFlow.ts)
- [`agent-service/src/agents/workflow/proposeSequenceFlow.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/proposeSequenceFlow.ts)
- [`agent-service/src/agents/workflow/render.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/render.ts)
- [`agent-service/src/admin/server.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/server.ts) (the `/api/workflow/*` routes)
- [`agent-service/src/descriptor/components/restApi.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/descriptor/components/restApi.ts) (why API Inventory doesn't need a Claude call — see below)

---

## 1. What problem this solves

A discovery report is real data, but it's JSON — nobody reads a 500-line JSON file to understand how a system actually works. The Analysis tab (Part 9's own territory for the tab itself) turns one discovery report into six different diagrams, each answering a different question: what talks to what (Architecture), what does the REST API surface actually look like (API Inventory), what's actually in the database (Entity relationships), what can a user click and where does it go (UI Inventory), what happens step by step for one real scenario (Sequence flow), and what are the actual rules governing an entity's lifecycle (Business workflow). This part is about how those six get built — three of them instantly and for free, three of them through a real Claude call. Those three — Business workflow, UI Inventory, Sequence flow — all share one architectural pattern this project already leaned on twice before (Parts 3 and 5).

## 2. Structure, not prose — the same idea Part 3 already used

`propose.ts`, `proposeUiFlow.ts`, and `proposeSequenceFlow.ts` each make exactly one Claude call, with zero tools attached, asking the model to turn part of a discovery report into structured JSON — not a written explanation. `contract.ts`'s own comment says so directly: this is "the same idea as `agents/generate`'s Action/Assertion discriminated union: the LLM proposes structure, not prose, so a later step can render it deterministically instead of trying to parse free-text on the fly." A completely separate file, `render.ts`, then turns that structure into an actual diagram — on the Mermaid engine. Mermaid is a library that draws a diagram not by dragging shapes around, but from a plain text description: one line of text is one node or one connection, and the library turns that text into an SVG picture on its own. Everything `render.ts` does is pure functions that assemble that text from structured data — no LLM involved anywhere in that step.

**Business workflow's own `Rule` type is a discriminated union of four kinds, and the prompt is explicit about when to use which.** `state_transition` (with `from: null` meaning "created directly into this state, no prior state to invent"), `forbidden_transition` (a transition the report explicitly disallows), `guard` (a condition on a non-transition action, like "only DRAFT orders can be deleted"), and `invariant` (a data rule that isn't a transition at all, like "a snapshot value never changes after creation"). The prompt tells the model plainly: never invent a state, transition, or guard the report doesn't state or clearly imply — if unsure, omit it rather than guess.

**Sequence flow adds one more real constraint: the model can't invent participants.** Its prompt hands over the exact list of real component keys from the report (plus the reserved name `"User"`) and says directly: "Never invent a participant name outside this list — if a step doesn't clearly involve one of these, leave it out rather than guess."

## 3. Three of the six diagrams are entirely mechanical

All six diagrams — the three below and the three covered in the next two sections — read from one shared report selector at the top of the Analysis tab, not six independent ones. Earlier, each block had its own dropdown, which meant nothing stopped one block from quietly pointing at a different report than the others, even though the whole tab exists to look at one system from six angles. Switching the shared selector now resets whatever's expanded for the previous report, so every diagram on screen always describes the same one:

![The one shared report selector at the top of the Analysis tab — every one of the six diagram sections below reads from this single dropdown, not six independent ones](https://github.com/user-attachments/assets/8d1006fb-727d-4b71-99f4-8888b2bbde89)

**Architecture needs no LLM call at all, but it makes one honest, stated assumption.** `renderArchitectureDiagram()` looks at which components have `.uiPages`/`.endpoints`/`.tables`/`.topic(s)` and draws a generic three-layer shape — UI → API → DB, API → Kafka — for whichever of those actually exist. The comment says exactly what this is: "a standard-architecture assumption, not a claim the report verified," the same kind of inference two of the other mechanical diagrams below make in their own way. Look closely at the real rendered diagram for orderflow and you can see that assumption in action — the Kafka component here is a `kafka-consumer` type, meant for *watching* a topic, not producing to it — yet the arrow still points API → Kafka, the same direction the code always draws regardless of which specific Kafka component type it's looking at:

![The real, live-rendered architecture diagram for orderflow — Web UI, REST API, Postgres, and a kafka-consumer component, with the API-to-Kafka edge drawn from the same standard-shape assumption every architecture diagram gets, not a fact the report itself verified](https://github.com/user-attachments/assets/caf7fcad-946d-48bb-8bf2-b3c230abd636)

**API Inventory needs no LLM call either — the underlying data arrives already fully structured, not something Claude has to piece together.** `renderApiInventoryDiagram()` reads every component's `.endpoints[]` directly and groups them by resource — the path's first segment, so `/orders/{id}/status` groups under `/orders` alongside every other `/orders*` endpoint. This is only mechanical because of what the discovery agent already did: `descriptor/components/restApi.ts`'s own prompt has it fetch the real, live OpenAPI/Swagger spec and report each endpoint as `{method, path, description}` directly — real data pulled from a real spec, not the agent's own free-form exploration notes. That's the real reason this diagram is free and UI Inventory isn't: endpoints don't have any relationship to each other that needs inferring, unlike pages, where Claude has to work out which action actually navigates to which other page. Here's the real result for orderflow — every resource, every method, every description, straight from the report:

![The real, live-rendered API inventory for orderflow — endpoints grouped by resource (/, /customers, /products, /orders), each box listing every real method, path, and description straight from the discovery report's own structured data](https://github.com/user-attachments/assets/b8d07e5f-806e-4434-8448-3c493518e0b1)

**Entity relationships needs no LLM call either.** `renderErDiagram()` reads every component's `.tables[]` directly and infers foreign keys by a naming convention this system's schema happens to follow: a column named `customerId` is assumed to reference a `Customer` table, checked against the table names actually present in the same report. This is the exact database structure Part 3 already traced by hand — `Order`, `OrderItem`, `OrderStatusHistory`, `Customer`, `Product` — now drawn automatically:

![The real, live-rendered entity-relationship diagram for orderflow — five tables, foreign keys inferred by naming convention, matching the OrderItem/OrderStatusHistory structure Part 3 traced by hand](https://github.com/user-attachments/assets/afc673ef-3a3f-456d-ad33-c3cc4f5a47c1)

## 4. Three real design decisions in `render.ts`, worth knowing about Mermaid itself

**A forbidden transition still needs to be a real edge, because Mermaid's `stateDiagram-v2` has no way to draw a "crossed-out" edge.** `renderStateDiagram()` draws it as a normal transition between the two already-existing states, with the label prefixed `✗ Forbidden — <reason>` to carry the meaning Mermaid itself has no syntax for. Guards and invariants don't become graph edges at all — a guard isn't necessarily tied to one state, and forcing it into the diagram would be more misleading than useful — so they come back as plain text lists the caller renders alongside the diagram instead. The real, live-rendered result for orderflow's `Order` entity shows both at once:

![The real, live-rendered business workflow diagram for orderflow's Order entity — a forbidden transition drawn as a real, labeled edge (Mermaid has no other way to express it), with guards and invariants rendered as separate text lists below the diagram itself](https://github.com/user-attachments/assets/a70edcc5-745a-4ca7-abf8-616809f5ac5c)

**UI Inventory's in-place actions hit a real Mermaid layout limit, discovered the hard way.** The first attempt rendered each `in_place_action` as a self-loop edge on its own page node. That broke silently: Mermaid's flowchart layout only keeps the *last* self-loop when a node has more than one, dropping every earlier one with no warning. The fix lists every in-place action directly inside its page's own node label instead — no edges at all for these, just text — which has no such limit and scales to any number of actions:

![The real, live-rendered UI navigation flow for orderflow — in-place actions listed inside each page's own node label, not as self-loop edges, because Mermaid silently drops every self-loop but the last one on a node](https://github.com/user-attachments/assets/e1892826-1812-488d-9ca1-167ed9b68b03)

## 5. The same propose → approve pattern for Business workflow, UI flow, and Sequence flow — with one real gap compared to Parts 3 and 5

Business workflow, UI flow, and Sequence flow all follow the exact same shape already established twice in this project: `/api/workflow/propose*` calls Claude and returns a structured proposal; a human reviews it; `/api/workflow/approve*` writes the approved version to disk and renders it. Reopening the same discovery report later reuses whatever was already approved (`/api/workflow/*-for-report`) instead of proposing again for free — the same "don't silently lose an approved decision" instinct Part 3's Corrections file and Part 5's guardrails both already show.

Here's the real result for Sequence flow — the "Submit DRAFT order" scenario's trace for orderflow:

![The real, live-rendered sequence diagram for the "Submit DRAFT order" scenario in orderflow — a full UI → API → DB → Kafka trace for one real scenario](https://github.com/user-attachments/assets/da98ee04-006a-472c-844d-80229e2ddf63)

Each participant — `User`, `Web ui`, `Rest api`, and so on — gets drawn twice, one box at the top and one at the bottom, connected by a single vertical lifeline. That's not this project's own choice; it's Mermaid's own default behavior for `sequenceDiagram`, so the diagram stays readable from either end without scrolling back up — which matters most on a long diagram.

**Here's the real difference worth noticing: nothing re-validates the model's output against the report it came from.** Generate Agent's `verify.ts` (Part 3) parses generated code with the real TypeScript compiler and checks step patterns with the real Cucumber-expression library. The E2E Agent's `sanitizeStructuredFix()` (Part 5) re-checks a proposed fix's target file and text against real constraints, in code, regardless of what the prompt asked for. Here, the only check is `contract.ts`'s zod schemas — and those validate *shape* (is `"kind"` one of the four allowed strings, is `"states"` an array of strings) but not *substance*: nothing confirms a `state_transition`'s `"from"`/`"to"` values actually appear in that same entity's own `"states"` array, and nothing confirms a sequence step's `"from"`/`"to"` is really one of the report's real component keys, the way the prompt asks for but doesn't enforce. The prompts are careful and explicit about not inventing things — but unlike Parts 3 and 5, nothing in the code double-checks that they didn't.

## 6. Key files at a glance

| File | Role |
|---|---|
| [`agent-service/src/agents/workflow/contract.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/contract.ts) | The shared structured types — `Rule`, `UiTransition`, `SequenceStep` — and their zod schemas |
| [`agent-service/src/agents/workflow/propose.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/propose.ts) | One Claude call, discovery report → structured business-rule model |
| [`agent-service/src/agents/workflow/proposeUiFlow.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/proposeUiFlow.ts) | One Claude call, `uiPages[]` → structured navigation model |
| [`agent-service/src/agents/workflow/proposeSequenceFlow.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/proposeSequenceFlow.ts) | One Claude call, `testScenarios[]` → a handful of ordered, cross-component traces |
| [`agent-service/src/agents/workflow/render.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/workflow/render.ts) | Pure functions, no LLM — structured data → real Mermaid diagram text, for all six diagram types |
| [`agent-service/src/admin/server.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/server.ts) | The `/api/workflow/*` routes — propose/approve for three, plus the three free instant-render routes |