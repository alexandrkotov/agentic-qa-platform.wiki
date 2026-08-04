# Module 3: The Generate Agent

Project: Agentic QA Platform
Files this module is about:
- [`agent-service/src/agents/generate/contract.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/contract.ts)
- [`agent-service/src/agents/generate/group.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/group.ts)
- [`agent-service/src/agents/generate/budget.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/budget.ts)
- [`agent-service/src/agents/generate/spec.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/spec.ts)
- [`agent-service/src/agents/generate/verify.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/verify.ts)
- [`agent-service/src/agents/generate/merge.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/merge.ts)
- [`agent-service/src/agents/generate/render.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/render.ts)
- [`agent-service/src/agents/generate/corrections.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/corrections.ts)
- [`agent-service/src/agents/generate/reportSchema.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/reportSchema.ts)
- [`agent-service/src/bootstrap/generateGroup.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/generateGroup.ts), [`generateSpec.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/generateSpec.ts), [`generateRender.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/generateRender.ts)

*(This module replaces an earlier version. The Generate Agent originally worked from one hardcoded list of domains and scenario names, written by hand for this one app. It was redesigned into the general, multi-stage pipeline described below — this document describes the current design, not the old one.)*

---

## 1. What problem this solves, now

The old Generate Agent had one hardcoded TypeScript array listing, by hand, exactly which scenarios belonged to which file — written specifically for this app, OrderFlow. That's gone. The new pipeline reads *any* discovery report and works out a sensible file structure on its own — but it never does this silently. Every meaningful decision gets written down as a proposal, a human looks at it, and only an explicitly **approved** version moves on to the next step. Nothing gets generated, and nothing gets written to disk, without a person saying "yes, this."

## 2. The whole pipeline, at a glance

Four pieces, alternating between "code decides" and "human decides":

1. **Stage 1 — grouping** (`group.ts`): plain code, no AI, reads the discovery report and *proposes* a way to split scenarios into files.
2. **A human approves** (or edits) that proposal.
3. A **mechanical token-budget split** (`budget.ts`): plain code, no AI, no human review needed either — this is just packing boxes to a size limit, not a meaningful decision.
4. **Stage 2 — generation** (`spec.ts`): one real Claude call *per file*, writing actual, working `.feature` and `.steps.ts` content — checked by a deterministic verifier before it's even shown to anyone.
5. **A human approves** (or edits) the generated code.
6. **Stage 3 — render** (`render.ts` + `merge.ts`): plain code, no AI — writes the approved content to disk, stitching any split pieces back into one file per group.

This is the "propose → approve → propose → approve → execute" shape, applied twice in a row — the same pattern Module 5 will show you already exists in the E2E Agent (diagnose → human approval → apply a fix), just used one step earlier in the pipeline here.

![The Generate Agent pipeline, six steps, color-coded by who decides: deterministic code (blue), a real LLM call (purple, the only step that costs money), or a human (green)](https://github.com/user-attachments/assets/41ceedf0-237f-4069-8bda-a6b7c7038b7d)

## 3. Stage 1 — deterministic grouping, no AI

`group.ts`'s `proposeGrouping()` never calls an LLM. It works in two steps:

1. **Cross-functional types split off first.** Anything whose `type` is in a small configured list (today just `security`) becomes its own group immediately, regardless of which part of the system it touches.
2. **Everything else gets matched to an "entity."** `extractEntities()` builds a list of candidate entities from whatever the discovery report actually contains — REST path segments become entities first (`/orders` → entity `orders`), then Postgres table names either merge into an existing entity if their words overlap (`OrderItem` → words `{order, item}` → overlaps `orders`'s `{order}` → merges in) or become their own fallback entity — useful for a database-only system with no REST API at all. Then, for each remaining scenario, the code tokenizes its name and description and checks: does it match **exactly one** entity's words? If yes, it joins that group. If it matches zero entities, or more than one, it goes into an `ungrouped` list instead — the code refuses to guess.

**A flag for "this proposal might not be trustworthy" — but never a silent data transform.** If too many scenarios end up ungrouped (more than 30% by default), the response is marked `flatFallback: true`. Both the real per-entity groups *and* the full ungrouped list are still returned exactly as computed either way. An earlier version of this collapsed everything into one opaque "all" group whenever that threshold was crossed — which actually threw away the one thing a human would need to fix it by hand. The code comment says this outright: a real correction made along the way, not something that was right on the first attempt.

## 4. Token-budget splitting — mechanical, never reviewed

`budget.ts` runs right after grouping is approved, before Stage 2. It slices any group bigger than a configured ceiling (6 scenarios, by default) into `<key>-1`, `<key>-2`, and so on. No human ever sees this step — it isn't a meaningful decision, just packing.

Worth knowing honestly: "6 scenarios" is a **stand-in** for a real token budget, not an actual token count. A scenario with a long description or many steps costs far more to generate than a terse one, and this number is not kept in sync with the real hard limit (`max_tokens: 8096`, set inside `ClaudeProvider.ts`) automatically — the code comment says so directly. This is a currently-accepted approximation, not a precise system.

**Why not skip batching entirely — one Claude call per scenario?** It would remove this whole file. Here's the honest trade, side by side:

| | Batch of 6 (today's default) | 1 scenario per call |
|---|---|---|
| Calls needed for 29 scenarios | 5 | 29 |
| Scenarios lost if one call fails | up to 6 | 1 |
| Duplicate-wording risk | lower — `spec.ts` explicitly tells the model not to reuse a sibling scenario's step phrasing within the same call | higher — every call sees only its own scenario, nothing warns it about a sibling file's wording |
| Total token cost | lower — the shared context (schema, tools, discovery report) is sent 5 times | higher — the same shared context is resent on all 29 calls |
| Wall-clock time | faster — `generateGeneration()` makes its calls one after another, so fewer calls means less waiting | slower — proportional to scenario count |

![How many Claude calls are needed, and how many scenarios are lost if one call fails, at each batch size](https://github.com/user-attachments/assets/76208b87-3c7d-4b64-88b5-05976feb66bd)

Neither side is free. Bigger batches are cheaper and faster but riskier per call; smaller batches are safer but slower and pricier. 6 is a compromise, not a proven optimum — and as the chart shows, past a batch size of about 5–6 the calls-needed curve is already flattening out, while the scenarios-lost line keeps climbing in a straight line. That's the real argument for staying near the current default rather than pushing batches much larger.

## 5. Stage 2 — the interesting part: real code, and a real safety net

This is where the design went further than a first sketch of "propose a structured spec, then template it into code" might suggest. Instead of a JSON specification that a deterministic template turns into code, Stage 2 has the LLM write the **actual, final** `.feature` and `.steps.ts` text directly — real Gherkin, real Playwright calls, real database queries — one call per file, with zero tools attached (the same `mcpServers: []` / `tools: []` / `maxIterations: 5` shape from Module 2).

**The cost of going freeform.** An earlier, template-based design had a *structural* guarantee: a Gherkin step's text could never fail to match its own step definition, because both were built from the same source data. Free-form generation loses that guarantee completely — nothing stops the model from writing a Gherkin line that matches no step definition in the same file, or two step definitions that ambiguously both match the same text.

**`verify.ts` is the deterministic replacement — and it's genuinely solid engineering.** It doesn't guess with a hand-written pattern. It parses the generated `.steps.ts` file using the real **TypeScript compiler API** (walking the actual syntax tree for `Given`/`When`/`Then` calls), and checks each step's pattern using the real **`@cucumber/cucumber-expressions`** library — the exact same library Cucumber and `playwright-bdd` use internally to match steps at runtime, not an approximation of it. Four checks, all real:

1. Every scenario name in the generated Gherkin exactly matches one of the requested scenario names — nothing missing, nothing extra.
2. Every Gherkin step matches **exactly one** compiled step pattern. Zero matches is an "Undefined step"; more than one is the classic ambiguity where, say, a pattern expecting a whole number and a pattern expecting a decimal both match the literal text `"0"`.
3. The one matched step definition's handler function declares exactly as many parameters as the pattern will actually capture for that step.
4. No step-pattern text collides with a pattern already claimed by a **different** file — because step text in this framework is global across every `.steps.ts` file the suite loads, not scoped to one file or tag. Two different files independently writing the same wording would silently interfere with each other at runtime.

A file that fails any of these checks is skipped and reported as a failure — the same fail-soft handling the pipeline already used before this rewrite, just checking real things now instead of trusting the model's output blindly.

## 6. Corrections — survives regrouping, by design

A small, separate JSON file sits next to each descriptor (`orderflow.json` → `orderflow.corrections.json`), keyed by the *exact scenario name* — read directly into Stage 2's prompt. This means a correction stays attached to its scenario no matter how the grouping turns out on a later run. Real examples from the actual file, worth reading as a lesson in how a discovery report's first guess can be wrong:

- *"The report's own description ('verify it succeeds') is OUTDATED... Correct behavior: ...MUST return 409 Conflict"* — a stale fact from the discovery report, overridden with what the application actually does.
- *"PATCH /orders/{id}/status returns a JSON ARRAY of two objects... NOT a single order object. Do not assert a body field against its top-level response"* — a real API-shape detail a human caught by testing, not something a report could infer from endpoint metadata alone.
- *"This is ONE scenario covering TWO cases (zero and negative)... price=0 is VALID... a negative price is INVALID"* — found by reading the real application's validation code directly, not guessed.

## 7. Merge — reconciling split pieces, and a real bug it caused

When a group got split by the token budget, each piece is generated and verified independently — but the files that finally land on disk should be one `.feature`/`.steps.ts` pair per Stage-1 group, not one per split piece. `merge.ts` clusters pieces back together and stitches them into a single file.

The step-text safety part of this is safe **by construction** — `verify.ts` already forbids any two pieces from having colliding step patterns, so gluing together already-verified pieces can't create a new ambiguity there. The real work is deduplicating boilerplate: imports, the shared setup call, a shared piece of per-scenario state.

**A genuine bug this exact merging caused, worth knowing as a real story:** each split piece independently writes its own setup hook, tagged to its own piece name, with no visibility into its sibling pieces. Once every piece's tag gets renamed to the shared group name during merging, those hooks become **identical** registrations — and the test framework runs every hook matching a tag, so the setup step silently ran two or three times per scenario. This wasn't a compile error (nothing was declared twice at the type level) — it was a real *runtime* duplication, only visible by actually running the suite and reading the report closely. Fixed by deduplicating those hook registrations the same way repeated boilerplate already was.

## 8. The approval checkpoints, in practice

Everything is file-based underneath, whether it's driven from the command line or from the Workbench web UI: a grouping proposal file → (approved) → an approved-grouping file → a generation-proposal file → (approved) → an approved-generation file → render writes the real files. The web UI's API routes are a thin layer over exactly this same file flow — nothing happens in the browser that the command line can't also do.

**One real operational lesson from using this for real work:** the web UI's "just generated" result lives only in the browser's own memory until the moment you click Approve — nothing is saved to disk before that. Running "Generate" a second time (say, with a different selection of groups) **replaces** that in-memory result entirely; an unapproved-but-successful result from the previous call is simply gone, not merged with the new one. This cost a real, paid regeneration when it happened. The lesson: approve immediately after a batch finishes, before touching anything else.

## 9. Try it yourself

1. Open `group.ts`'s `extractEntities()` and trace by hand what entities it would build from `orderflow.json`'s discovery report — you already know the REST endpoints and Postgres tables from modules 1–2. Does `OrderItem` really merge into `orders`?
2. Run Stage 1 for real. Without a `--report` flag, this always uses whichever `discovery-*.json` file is newest by filename — not necessarily the system you actually meant, if you've generated a discovery report for something else more recently (a small Kafka-only demo, for instance). To target a specific report explicitly:
   ```bash
   cd agent-service
   ls reports/discovery-*orderflow*.json          # find the exact filename on your disk
   npx tsx src/index.ts generate-group --report reports/discovery-2026-07-30T15-21-48-438Z-orderflow.json
   ```
   (use whichever `orderflow`-tagged filename the `ls` above actually shows you — the timestamp will differ). Read the printed groups and their rationale. Does `security` show up as its own group, independent of which entity each security scenario happens to touch?

   If you see `flatFallback: true` and a non-empty `ungrouped` list, that's expected, not a bug — and it'll show up **every single time** you run this command against the same report, even after you've already reviewed and approved a grouping for it (in the Workbench UI or otherwise). `generate-group` always recomputes Stage 1 from scratch and has no memory of any earlier approval; reassigning ungrouped scenarios by hand is the human-review step's job, not something Stage 1 itself remembers between runs.
3. Break something on purpose: open a generated `.steps.ts` file, duplicate one step definition's pattern string verbatim (byte-for-byte identical to another one already in the same file), and re-run verification for that group. Confirm you get a "collides with an identical step already defined" error, not a silent success.
4. Check-in question: the default of 6 scenarios per group is explicitly described, in its own code comment, as a stand-in for a token budget — not a real token count. What's a concrete situation where this stand-in would be wrong in a way that actually causes a failure?
5. Check-in question: why does the verifier need to parse the generated `.steps.ts` file with the real TypeScript compiler API instead of a hand-written pattern, when the file mostly just contains simple-looking function calls?
6. Check-in question: corrections are keyed by scenario name, not by group key. Given that Stage 1's grouping is only a *proposal* a human can edit or that can come out differently on a later run, why does keying by name specifically matter here?

**Real finding from live use, a new failure mode Module 2 didn't cover.** Running `generate-group` for real against a `kafka-consumer-demo` discovery report threw `SyntaxError: Unexpected token 'B', "Based on m"... is not valid JSON` — the report file itself wasn't valid JSON, starting with plain prose ("Based on my exploration of the Kafka topic..."). Tracing it: Module 2 already covers `discovery.ts`'s defensive JSON extraction (find a `{...}` block with a greedy regex, try to parse it, fall back to the raw text if parsing fails) — this is that exact fallback path, live. What's new here: the cause wasn't truncation (the case Module 2 discusses). Claude's raw response had written the **entire report twice** — once inside a fenced code block, then restated again immediately after, outside any fence. The greedy regex grabbed from the first `{` in the *first* copy all the way to the last `}` in the *second* copy, spanning both objects plus the fence markers and text between them — not valid JSON as one document. `JSON.parse` failed exactly at the boundary between the two copies, right after the first object's own closing `]}`, so the code fell back to saving the whole unparsed response, prose intro included. The pipeline has no protection today against a model that literally restates its own JSON a second time — fixed pragmatically here by just re-running discovery for a fresh report, not by a code change.

<details>
<summary>Answers — click to expand</summary>

**A1.** Yes — traced against the real `orderflow.json` discovery report (`agent-service/reports/discovery-2026-07-30T15-21-48-438Z-orderflow.json`), step by step through `group.ts`:

The endpoints loop (lines 70–84) builds an `orders` entity from `/orders`, `/orders/{id}`, `/orders/{id}/status`, and `/orders/{id}/items`. `pathSegments()` (lines 43–48) drops the `{id}` placeholder, so the extra words collected are `status`/`statu` (from `/status`) and `items`/`item` (from `/items` — `singularize()`, lines 37–41, strips the trailing `s`). So before any table is even considered, the `orders` entity's word set is `{orders, order, status, statu, items, item}`.

Then the tables loop (lines 86–99) processes `OrderItem`. `splitWords()` (lines 28–35) turns it into `["order", "item"]` via the lowercase-to-uppercase boundary regex, and both words are already singular. The merge check (line 89) asks: does *any* existing entity's word set contain `"order"` or `"item"`? The `orders` entity has both — `"order"` from the REST paths themselves, and `"item"` specifically from `/orders/{id}/items`, not from another table. So yes, `OrderItem` merges into `orders` — and it would still merge even if the word `"order"` alone didn't overlap, purely because of that endpoint-derived `"item"`.

![Flowchart tracing how OrderItem and OrderStatusHistory both merge into the "orders" entity, with group.ts line references on each step](https://github.com/user-attachments/assets/7b170ca8-a201-4932-9722-1443de3a2619)

One honest bonus finding from doing this by hand: `OrderStatusHistory` also merges into `orders` (via `"order"` and the same mis-singularized `"statu"`), and `singularize("status")` actually produces `"statu"` — the function's own comment (line 37) admits it's "deliberately naive." That mistake is harmless here only because it's applied identically on both sides of every comparison (once to the endpoint-derived word, once to the table-derived word) — a wrong-but-consistent transformation still matches correctly, which is worth noticing rather than assuming every heuristic detail here is linguistically precise.

**A4.** A scenario that needs many steps, several assertions, or a long description costs far more output text to generate than a short happy-path scenario — even though both count as exactly "1" against the 6-scenario ceiling. If a group's 6 scenarios all happen to be unusually detailed ones (say, several from the same entity, each needing multiple database checks), the actual generated Gherkin and TypeScript for that one call could still exceed the real hard token limit and come back cut off. The failure wouldn't show up as a budget check catching it in advance — it would show up as Stage 2 receiving a truncated, unparseable response and failing that way instead, since nothing here actually measures token count, only scenario count.

**A5.** Generated `.steps.ts` content is real, arbitrary code — it can contain template literals with embedded expressions, nested quotes inside strings, and step patterns written as regular expressions. A hand-written pattern trying to spot "the first argument of a step-registration call" would be easy to fool by a quote or a brace sitting inside a template literal, silently grabbing the wrong text (or nothing) as the step's pattern. Since this file is the *only* thing checking for a step-mismatch before the suite actually runs for real, using the real compiler to read the code — the same way any other tool that actually understands TypeScript would — is what makes the check trustworthy instead of just usually-right.

**A6.** Because Stage 1's grouping is only ever a *proposal* — a human can rename a group, move a scenario into a different one, or the whole grouping can come out differently on a later run once the underlying report changes. If a correction were tied to a group's name instead, it would silently stop applying the moment that scenario's group changed — even though the fact being corrected (say, a stale claim about what a status change returns) has nothing to do with which file the scenario ends up written into. The scenario's own name, as it appears in the discovery report, is the one thing guaranteed to stay stable across any amount of regrouping.

</details>

## 10. Key files at a glance

| File | Role |
|---|---|
| [`agent-service/src/agents/generate/contract.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/contract.ts) | The shared types for every stage — proposed/approved grouping, render groups, generated groups, corrections |
| [`agent-service/src/agents/generate/group.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/group.ts) | Stage 1 — deterministic entity-matching heuristic, no AI |
| [`agent-service/src/agents/generate/budget.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/budget.ts) | Mechanical token-budget split, no AI, no human review |
| [`agent-service/src/agents/generate/spec.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/spec.ts) | Stage 2 — one real LLM call per file, writes real Gherkin + step code, triggers verification |
| [`agent-service/src/agents/generate/verify.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/verify.ts) | The deterministic, no-AI safety net — real TypeScript parsing + the real Cucumber expression-matching library |
| [`agent-service/src/agents/generate/merge.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/merge.ts) | Stitches token-budget-split pieces back into one file per group |
| [`agent-service/src/agents/generate/render.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/render.ts) | Stage 3 — writes the approved, merged content to disk, unchanged |
| [`agent-service/src/agents/generate/corrections.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/corrections.ts) | Loads/saves the per-scenario correction file next to a descriptor |
| [`agent-service/src/agents/generate/reportSchema.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/generate/reportSchema.ts) | The minimal, permissive schema the pipeline actually reads from a discovery report |

---

*Next module: Test suite — how the generated Playwright/BDD tests actually run, and the real bugs a full live run surfaced.*
