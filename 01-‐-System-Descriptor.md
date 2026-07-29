# Module 1: The System Descriptor and the Registry/Builder Pattern

Files this module is about:
- [`agent-service/src/descriptor/schema.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/descriptor/schema.ts)
- [`agent-service/src/descriptor/registry.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/descriptor/registry.ts)
- [`agent-service/src/descriptor/components/*.ts`](https://github.com/alexandrkotov/agentic-qa-platform/tree/main/agent-service/src/descriptor/components)
- [`agent-service/descriptors/orderflow.json`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/descriptors/orderflow.json)
- [`agent-service/descriptors/kafka-demo.json`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/descriptors/kafka-demo.json)

---

## 1. What problem does this solve?

This project has an AI agent whose job is to explore a system under test (a website, its database, its API, maybe a Kafka message queue) and figure out how it works, on its own — no human writing down "here's how the database is structured" by hand.

But an AI agent can't just guess what exists. It needs to be told, in a work order, what pieces exist and given tools to look at each one. The **System Descriptor** is that work order.

Analogy: imagine hiring a home inspector. You wouldn't send them into a house with zero information. You'd say: "there's a kitchen, a basement, and a detached garage — here are the keys to each." The System Descriptor is that note: a JSON file that lists the "rooms" (called **components**) of the system under test, plus the basic facts needed to access each one.

Look at the real example: `orderflow.json`. It lists three components:
- a Postgres database (with a connection string)
- a REST API (with a link to its Swagger/OpenAPI spec)
- a web UI (with a base URL and a list of pages to visit)

## 2. The four component types

Right now the project understands four kinds of components:

| Type | What it represents | Example field |
|---|---|---|
| `postgres` | A database | `connectionString` |
| `rest-api` | A backend API with a Swagger/OpenAPI spec | `swaggerUrl` |
| `kafka` | A Kafka message broker | `brokers` (list) |
| `web-ui` | A website | `baseUrl` + `routes` |

Each type needs different information, and — this is the important part — needs a **different way for the AI agent to actually interact with it**.

## 3. The Registry/Builder pattern

For each of the four component types, there is one small, dedicated file:

- `components/postgres.ts`
- `components/restApi.ts`
- `components/kafka.ts`
- `components/webUi.ts`

Each file answers three questions for its component type, through up to three functions:

1. `mcpServers()` — what separate helper program(s) does the AI agent need, to look at this thing?
2. `tools()` — what simple, built-in function(s) does the AI agent need instead?
3. `promptSection()` — plain-English instructions telling the agent what to do with those tools, and where to write down what it finds. (Every builder must define this one — it's the only required piece.)

All four files get collected into one lookup table in `registry.ts`:

```ts
export const componentRegistry = {
  postgres: postgresBuilder,
  'rest-api': restApiBuilder,
  kafka: kafkaBuilder,
  'web-ui': webUiBuilder,
};
```

One function, `assembleDiscovery()`, reads the descriptor and, for every component listed in it, looks up the matching entry in this table and asks it for its tools and its instructions. It stacks everything into one package — a list of tools, plus a list of instruction blocks — which gets handed to the AI agent that does the actual exploring (that agent is Module 2, "Discovery Agent" — this module only covers how its toolbox gets built).

### Why this pattern, and not one big file?

Imagine instead one giant function with a long if/else chain: "if it's postgres, do X; if it's kafka, do Y; if it's web-ui, do Z." That function grows every time someone adds a new component type, and a bug in the kafka branch risks breaking the postgres branch too, because everything lives in the same place.

With the registry/builder pattern, adding a brand-new component type (say, GraphQL API support) means: write one new small file, add one line to the lookup table. Nothing else needs to change. This is sometimes called the "open/closed" idea in software design: the system stays **open** to new additions, but **closed** to needing edits in code that already works and is already tested.

## 4. Two ways to give the agent a "tool"

This needs a bit of background if you haven't worked with AI agents before.

An AI agent doesn't inherently know how to query a database or click a button on a website. It has to be given specific abilities, called **tools** — these are just functions the agent is allowed to call, similar to how a mobile app can only do what the phone's operating system allows through its APIs. This project gives the agent abilities in two different ways:

**1. MCP server** ("Model Context Protocol" server) — a separate small program that runs alongside the agent and is good at one job (e.g. "talk to a Postgres database" or "drive a web browser"). The agent talks to it over a standard protocol designed for exactly this. Analogy: hiring an outside contractor. You don't need to know how a plumber does plumbing — you just need an agreed way to ask them for something and get a result back.

This project uses **existing, publicly available** MCP servers for:
- Postgres — `@modelcontextprotocol/server-postgres`, run via `npx`
- Kafka — a Go program (`kafka-mcp-server`), run as a Docker container since it isn't distributed as an npm package
- Web browsing — `playwright-mcp`, a local program installed as part of the project's dependencies

Someone already built and published these — so the project reuses them instead of writing that code from scratch.

**2. Custom tool** — a plain function, written directly in this project's own code, running in the very same process as the agent (no separate program at all). Used for the **REST API** component: all it needs to do is one `fetch()` call to download a Swagger/OpenAPI JSON file. Spinning up a whole separate helper program for that one HTTP call would be overkill.

**So: this is a deliberate inconsistency, not an oversight.** Postgres, Kafka, and web-ui each launch a separate MCP server process; rest-api instead defines one small in-process function. The project picked whichever approach was cheaper for each specific case, rather than forcing one uniform style everywhere. Worth saying exactly this in an interview if asked "why isn't this consistent?" — it's a pragmatic trade-off, made deliberately, not an accident.

## 5. Small details worth knowing

**`componentKey()`.** Every component gets a short "key" name — either an explicit `name` from the JSON, or the `type` if there's only one of that type. This key becomes a prefix on every tool name the agent sees, e.g. `postgres__query`. The function strips out hyphens, because the underlying AI SDK used in this project doesn't allow hyphens in that specific prefix — even though a component's `type` value itself can contain one (`rest-api`, `web-ui`). This is a small technical bridge between two different naming rules in two different libraries, not a design decision with any deeper meaning.

**Validation catches naming conflicts early.** The schema file (`schema.ts`) has a rule: if a descriptor lists two components of the same type (say, two Postgres databases), each one **must** have an explicit, distinct `name`. Forget this, and the whole descriptor is rejected immediately, with a clear error — before the agent ever starts running and wastes time being confused about which database is which.

Right — two `postgres` components, each with its own distinct `name`, so `componentKey()` has something to tell them apart with:
```json
{
  "name": "orderflow",
  "components": [
    { "name": "postgres1", "type": "postgres", "connectionString": "postgresql://user:pass@localhost:5432/testdb" },
    { "name": "postgres2", "type": "postgres", "connectionString": "postgresql://user:pass@localhost:5432/testdb" },
    { "type": "rest-api", "swaggerUrl": "http://localhost:3000/docs-json" },
    { "type": "web-ui", "baseUrl": "http://localhost:5173", "routes": ["/", "/customers", "/products", "/orders"] }
  ]
}
```

Wrong — same two `postgres` components, but neither has a `name`. Validation rejects this with an error before the agent ever runs, because there's no way to tell the two databases apart:
```json
{
  "name": "orderflow",
  "components": [
    { "type": "postgres", "connectionString": "postgresql://user:pass@localhost:5432/testdb" },
    { "type": "postgres", "connectionString": "postgresql://user:pass@localhost:5432/testdb" },
    { "type": "rest-api", "swaggerUrl": "http://localhost:3000/docs-json" },
    { "type": "web-ui", "baseUrl": "http://localhost:5173", "routes": ["/", "/customers", "/products", "/orders"] }
  ]
}
```
This is exactly the mistake reproduced in the "Try it yourself" exercise below.

**The escape hatch: `extraInstructions`.** Some checks don't fit neatly into "instructions for one component type" — for example: "create a customer, then a product, then an order, then check exactly how the order's status history changes in the database afterward." That's specific to *this one system's* business rules, not something that generalizes to "any Postgres database" or "any web UI." So the descriptor schema has one free-text field, `extraInstructions`, pasted directly into the agent's instructions after everything else. It's used exactly once, in `orderflow.json`.

This is a **known, admitted compromise**, not a clean abstraction — the code comment says outright that it's meant to stay confined to the one descriptor that actually needs it, instead of growing into a general-purpose mechanism. Good to remember for an interview: not every part of a working system is "elegant," and it's fine — even a sign of maturity — to say so about your own code.

## 6. Try it yourself

1. Open `orderflow.json` and `kafka-demo.json` side by side. `kafka-demo.json` has just one component — the smallest possible valid descriptor.
2. Open `components/kafka.ts` and `components/restApi.ts`. Confirm: kafka.ts defines `mcpServers()` (spins up a separate process); restApi.ts defines `tools()` (a plain function). Neither file defines both.
3. Break something on purpose. Copy `orderflow.json`, duplicate the `postgres` component so there are two, both *without* a `name` field, and run this from the `agent-service` folder:
   ```bash
   cd agent-service && npx tsx -e "import {parseSystemDescriptor} from './src/descriptor/schema.ts'; import {readFileSync} from 'fs'; parseSystemDescriptor(JSON.parse(readFileSync('descriptors/orderflow.json','utf-8')))"
   ```
   You should see a validation error pointing at the duplicate-name rule described above.

### Check-in questions (answers below — try to answer first before reading them)

**Q1.** If you added a *second* `web-ui` component to `orderflow.json` with `name: "admin-ui"`, what would the tool names for navigating it look like in the agent's prompt?

**Q2.** Why does this project *not* write its own small Kafka client function (the way it did for the REST API), and instead runs someone else's Kafka MCP server in Docker? What's the trade-off?

**Q3.** In the builder type, `mcpServers()` and `tools()` are both optional, but `promptSection()` is required. Which of the four component types uses *neither* `mcpServers()` nor `tools()` — if any? Why would that even be allowed?

<details>
<summary>Answers — click to expand</summary>

**A1.** The key would become `admin_ui` (hyphen stripped by `componentKey()`), so tool names would look like `admin_ui__navigate`, `admin_ui__snapshot`, etc. — same pattern as the existing `web_ui__*` tools, just with the new prefix.

**A2.** Trade-off: writing your own Kafka client means more code to write, test, and keep working as the Kafka protocol/library changes — but it runs in-process, no Docker needed, and startup is instant. Reusing the existing MCP server means no Kafka-specific code to maintain in this project at all, but it costs container startup time on every run, and you're depending on a third party to keep that server working and secure. This project chose "reuse" for Kafka, the same as Postgres and web browsing, because a solid community MCP server already existed — same reasoning as the general MCP-vs-custom-tool trade-off in section 4.

**A3.** Check `postgresBuilder`, `restApiBuilder`, `kafkaBuilder`, and `webUiBuilder` yourself — as of this writing, every one of the four *does* define either `mcpServers()` or `tools()`, so none is prompt-only today. The type allows both to be optional because nothing stops a future component type from being pure documentation/instructions with no new tool at all (e.g. a component that just tells the agent "here are some general notes about this environment" without granting any new ability) — the type system leaves room for that case even though no current builder uses it.

</details>

## 7. Key files at a glance

| File | Role |
|---|---|
| [`agent-service/src/descriptor/schema.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/descriptor/schema.ts) | Defines and validates the JSON shape of a System Descriptor |
| [`agent-service/src/descriptor/registry.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/descriptor/registry.ts) | The lookup table + `assembleDiscovery()` that ties components to their builders |
| [`agent-service/src/descriptor/components/*.ts`](https://github.com/alexandrkotov/agentic-qa-platform/tree/main/agent-service/src/descriptor/components) | One file per component type: its tools + its instructions |
| [`agent-service/descriptors/*.json`](https://github.com/alexandrkotov/agentic-qa-platform/tree/main/agent-service/descriptors) | Actual descriptor files describing real target systems |

## 8. 30-second interview answer

*"The System Descriptor is a JSON file that lists what's in the system we're testing — a database, an API, a website, maybe Kafka. Each type has its own small file that tells the AI agent what tools it needs and what to do with them. Adding a new type means adding one file — nothing else changes. Some types use a separate helper program, if one already existed; others just use a simple function. That's not fully consistent, but it's a deliberate trade-off — whatever was cheapest for each case."*

---

## 9. Practice extension: adding a fifth component type

After finishing this module, as extra hands-on practice, a new component type — `kafka-consumer` — was added to the real codebase, following exactly the pattern from section 3: a new branch in the schema, a new small builder file, one new line in the registry table. Unlike the existing `kafka` component (which explores an entire broker — all topics, all consumer groups), `kafka-consumer` is narrow on purpose: it watches one specific topic and reports what's actually flowing through it.

It was wired into the real `orderflow.json` descriptor, pointed at the app's `orders.status-changed` Kafka topic — and it immediately surfaced something nobody had noticed before: **the app publishes a Kafka event not only when an order's status changes, but also when the order is first created.** That fact had never been captured anywhere — not in the existing tests, not in any documentation. This is exactly what the System Descriptor pattern is for: giving the AI agent a way to look at one more part of the system so it can report back real, current facts instead of assumptions.

**A real bug, found and fixed along the way.** Testing this for real (not just reading the code) surfaced a genuine problem: `orderflow.json` already had a "write scenario" that creates a test customer, product, and order, submits it, and is then supposed to clean up after itself. That cleanup silently failed, every time. Two separate, both intentional, design choices were colliding:
- the discovery agent's Postgres connection is deliberately **read-only** (a safety property — an agent exploring a system should never be able to change it by accident)
- the application deliberately **forbids deleting or reverting a submitted order** (a real business rule — once an order is submitted, that's final)

Neither of those was wrong on its own. The fix wasn't to weaken either rule — it was to stop asking the AI agent to do something it structurally could not do, and instead add a small, separate, fully deterministic cleanup step in plain code (not AI-driven) that runs *after* the agent finishes, using its own direct, write-capable database connection the agent itself never sees.

**Why this is worth remembering for an interview:** it's a small, concrete example of a judgment call that comes up constantly when building with AI agents — deciding which steps should be left to the LLM's judgment, and which steps should be deterministic code instead, specifically *because* they touch something safety-sensitive (write access) or need to be 100% reliable every time (cleanup). Letting the agent keep retrying a doomed action wastes both money and trust in the system.

---

*Next module: Discovery Agent — how the AI agent actually uses this toolbox to explore a system and produce a report.*
