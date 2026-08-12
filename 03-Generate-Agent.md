# Part 3: The Generate Agent

Project: Agentic QA Platform
Files this part is about:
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

*(This part replaces an earlier version. The Generate Agent originally worked from one hardcoded list of domains and scenario names, written by hand for this one app. It was redesigned into the general, multi-stage pipeline described below — this document describes the current design, not the old one.)*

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

This is the "propose → approve → propose → approve → execute" shape, applied twice in a row — the same pattern Part 5 will show you already exists in the E2E Agent (diagnose → human approval → apply a fix), just used one step earlier in the pipeline here.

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

This is where the design went further than a first sketch of "propose a structured spec, then template it into code" might suggest. Instead of a JSON specification that a deterministic template turns into code, Stage 2 has the LLM write the **actual, final** `.feature` and `.steps.ts` text directly — real Gherkin, real Playwright calls, real database queries — one call per file, with zero tools attached (the same `mcpServers: []` / `tools: []` / `maxIterations: 5` shape from Part 2).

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

**A Correction is a different tool from the E2E Agent's own patch (Part 5) — the choice between them is a real trade-off, not just convenience.** The E2E Agent's `structuredFix` edits an already-rendered file directly. It's free, instant, and surgically precise — but it's a one-off change to that one file, nothing more. A Correction never touches a file at all. It's a fact that only takes effect the next time Stage 2 actually regenerates that scenario's group — a paid Claude call, one that can reshape the rest of that group's file too, not just the one line that was wrong. The two aren't interchangeable. A hand-applied E2E Agent patch leaves no record anywhere Stage 2 can see. If that group is ever regenerated later for an unrelated reason — say, a Correction added for a sibling scenario in the same group — the earlier patch is silently gone, overwritten by a fresh generation that never knew it existed. A Correction survives that same regeneration by design, since it's re-applied from scratch on every run. The real choice isn't which is more convenient right now. It's whether a fix is a one-time nuisance, or a fact durable enough to matter on every future generation.

Put differently: Corrections isn't where the iteration loop actually happens. It's a one-time input, consumed at one specific generation event. The real closed loop — diagnose, fix, retest, repeat — starts only *after* that. It's the E2E Agent's territory (Part 5), working directly on the file that's already been rendered.

## 7. Merge — reconciling split pieces, and a real bug it caused

When a group got split by the token budget, each piece is generated and verified independently — but the files that finally land on disk should be one `.feature`/`.steps.ts` pair per Stage-1 group, not one per split piece. `merge.ts` clusters pieces back together and stitches them into a single file.

The step-text safety part of this is safe **by construction** — `verify.ts` already forbids any two pieces from having colliding step patterns, so gluing together already-verified pieces can't create a new ambiguity there. The real work is deduplicating boilerplate: imports, the shared setup call, a shared piece of per-scenario state.

**A genuine bug this exact merging caused, worth knowing as a real story:** each split piece independently writes its own setup hook, tagged to its own piece name, with no visibility into its sibling pieces. Once every piece's tag gets renamed to the shared group name during merging, those hooks become **identical** registrations — and the test framework runs every hook matching a tag, so the setup step silently ran two or three times per scenario. This wasn't a compile error (nothing was declared twice at the type level) — it was a real *runtime* duplication, only visible by actually running the suite and reading the report closely. Fixed by deduplicating those hook registrations the same way repeated boilerplate already was.

## 8. The approval checkpoints, in practice

Everything is file-based underneath, whether it's driven from the command line or from the Workbench web UI: a grouping proposal file → (approved) → an approved-grouping file → a generation-proposal file → (approved) → an approved-generation file → render writes the real files. The web UI's API routes are a thin layer over exactly this same file flow — nothing happens in the browser that the command line can't also do.

**One real operational lesson from using this for real work:** the web UI's "just generated" result lives only in the browser's own memory until the moment you click Approve — nothing is saved to disk before that. Running "Generate" a second time (say, with a different selection of groups) **replaces** that in-memory result entirely; an unapproved-but-successful result from the previous call is simply gone, not merged with the new one. This cost a real, paid regeneration when it happened. The lesson: approve immediately after a batch finishes, before touching anything else.

## 9. A real walkthrough — generating Uptime Kuma's spec, and a UI bug that shipped along the way

Everything above was described in the abstract. Here's what actually happened running Stage 2 for real, against a system this project had never seen before: **Uptime Kuma**, a self-hosted uptime monitor (see Part 9 for how it got deployed). Its approved Stage 1 grouping came out as five groups — `status-and-maintenance`, `security`, `monitor-crud`, `monitor-validation`, `notifications-and-alerts` — each with real Gherkin and real Playwright/DB step code, exactly the same shape as OrderFlow's own suite, generated for a system built by someone else entirely.

**A real UI bug turned up while approving it, not while generating it.** The "Approve generation" button calls a free route — no LLM, just a write to disk — so nothing stops a second click mid-request. The first version re-enabled the button the instant that request resolved, with only a small status line, visually far from the button itself, signaling success. A click right after looked *identical* to a click before it. In real use this actually fooled the developer into clicking a few times in a row, leaving several duplicate `generate-spec-approved-*.json` files on disk — harmless content, real clutter, and exactly the kind of "did that even register?" moment that erodes trust in a UI.

**The fix is a small rule, worth remembering past this one button:** an action that changes real state — not just one that returns data — needs feedback that survives long after the response resolves, not a message easy to miss. Today, a successful approve relabels the button itself to **"Approved"** and keeps it disabled; a real failure re-enables it immediately, since there's genuinely something to retry. It only goes back to "Approve generation" when a *new*, unapproved generation actually lands — the one thing that makes clicking it meaningful again.

Both screenshots below are today's already-fixed UI — showing the button *before* and *after* a real click, not an old-vs-new code comparison (the old buggy state only existed on a *second* click, which today's code makes impossible to reach again):

| Before clicking Approve | After clicking Approve |
|---|---|
| [![Approve generation button, enabled, no status line yet](https://github.com/user-attachments/assets/0024226f-af3c-40a3-b236-1e191f92851c)](https://github.com/user-attachments/assets/0024226f-af3c-40a3-b236-1e191f92851c) | [![Approve button now reads "Approved" and stays disabled, with a clear status line right next to it confirming the write](https://github.com/user-attachments/assets/5c1895a1-0e8d-4715-99d2-4f4fe54d7469)](https://github.com/user-attachments/assets/5c1895a1-0e8d-4715-99d2-4f4fe54d7469) |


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

*Next part: Test suite — how the generated Playwright/BDD tests actually run, and the real bugs a full live run surfaced.*