# Module 5: The E2E Agent and its guardrails

Project: Agentic QA Platform
Files this module is about:
- [`agent-service/src/agents/e2e/scenarios.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/scenarios.ts)
- [`agent-service/src/agents/e2e/runner.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/runner.ts)
- [`agent-service/src/agents/e2e/evidence.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/evidence.ts)
- [`agent-service/src/agents/e2e/diagnose.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/diagnose.ts)
- [`agent-service/src/agents/e2e/contract.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/contract.ts)
- [`agent-service/src/agents/e2e/applyCore.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/applyCore.ts)
- [`agent-service/src/agents/e2e/apply.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/apply.ts)
- [`agent-service/src/agents/e2e/index.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/index.ts)
- [`agent-service/src/admin/server.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/server.ts) (the `/api/e2e/*` routes)
- [`agent-service/src/admin/static/e2e.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/e2e.html)

---

## 1. What problem this solves, now

Module 4 covered the test suite that produces a pass/fail result. This module is about what happens the moment one of those scenarios actually **fails**: something has to figure out *why*, and something has to decide whether — and how — to fix it. The E2E Agent does both, but splits them into two clearly separate steps with a human gate in between: **Suggest mode** runs a scenario for real and asks Claude to diagnose a failure (never to fix it outright), and a completely separate **Execute-with-approval** step is the only thing that ever actually writes a code change — and only after a human has explicitly seen the exact diff and said yes.

## 2. Suggest mode: run for real, diagnose only on failure

`runOneScenario()` (`index.ts`) is the whole loop for one scenario: run it for real, then — only if it failed — spend one Claude call figuring out why.

**The run itself reuses Module 4's own suite — just scoped to one scenario.** `runScenario()` (`runner.ts`) calls the exact same pair of commands, `bddgen` + `playwright test --grep <scenario title>`, a human would run by hand. Around that sits the same pre-run and post-run cleanup sweep (`support/cleanup.mjs`) Module 4 covered. So a stale row from a previous crashed run doesn't poison this run, and this run, if it fails, doesn't poison whatever runs next.

There's an honest cost to this approach. `runE2EAgent()` warns explicitly: run *every* scenario this way instead of filtering, and each one pays its own `bddgen`+cleanup overhead — roughly 3-4 seconds each. That's slower than the one shared, parallel `pnpm test` invocation Module 4 described. But diagnosing scenarios one at a time needs each one's own isolated evidence, so this is a deliberate trade, not an oversight.

**Evidence is deterministic data, not another model call.** `collectEvidence()` (`evidence.ts`) reads the same Cucumber JSON report Module 4's HTML reporter reads. It finds the one scenario that actually ran. From it, it pulls the per-step pass/fail, error messages, and — if Playwright captured them — paths to a trace file, a screenshot, and an error-context file.

One detail worth noticing: Playwright makes up its own hashed folder name for each test (long scenario titles get SHA1-truncated in that name), and the code doesn't even try to reconstruct it. Instead it just scans `test-results/` and takes whatever's actually there. That works reliably because `test-results/` is wiped at the start of every run, and `--grep` scopes the run to exactly one scenario — so there's almost always exactly one folder to find.

**Diagnosis only happens on failure — a real cost decision, not an afterthought.** `runOneScenario()`'s own log line says it directly: `"Scenario passed — skipping diagnosis (no model call, no cost)"`. A passing scenario never reaches Claude at all. Only on failure does `diagnoseFailure()` (`diagnose.ts`) get called — one Claude call, given the scenario's own `.feature` and `.steps.ts` source plus the deterministic evidence bundle, asked to classify the failure into exactly one of six categories (`application_bug`, `test_bug`, `environment_issue`, `test_data_issue`, `tool_error`, `unknown`) and, where it can, propose a fix.

**A real finding, the same category of bug as Module 4's stale `cleanup.mjs` comment.** `scenarios.ts`'s `slugify()` function has a comment claiming: *"Verified empirically against all 35 real scenario titles: zero collisions."* The suite has **29** scenarios today (confirmed in Module 4), not 35. The comment is left over from before the Generate Agent redesign regenerated the suite from scratch.

The function itself is completely unaffected. `discoverScenarios()` parses the real `.feature` files fresh on every single invocation and re-checks for id collisions at runtime, regardless of what any comment claims. So there's no actual bug here — just a stale number in a comment nobody happened to touch when the scenario count changed elsewhere. Worth noticing as the same lesson twice in two modules: a comment describing "how many" or "which file" doesn't get updated automatically just because the code near it still works correctly.

## 3. The guardrail that actually matters: `application_bug` can never be auto-fixed

The system prompt tells the model: if you classify something as `application_bug`, both `proposedPatch` and `structuredFix` must be null. Put your analysis in `recommendedAction` instead — a human acts on it from there. But one instruction in a prompt is only a suggestion, not a guarantee. **So the code enforces the same rule again, after the fact, regardless of what the model actually returned:**

```
if (parsed.classification === 'application_bug') {
  if (parsed.proposedPatch) parsed.proposedPatch = null;
  parsed.structuredFix = null;
}
```

This is the same pattern as before: never trust that the model followed the prompt's rules perfectly. Module 3 already showed it — `verify.ts` re-checked generated test code the same way. Here the stakes are higher: this is about whether the *application itself* is wrong, not a test file. If the model somehow returned a patch alongside an `application_bug` classification anyway, the code silently discards it — before the diagnosis ever reaches a report or a human. A real application defect always gets reported and explained, never silently patched around.

**A second, independent check runs even when a fix *is* allowed.** `sanitizeStructuredFix()` doesn't just trust the shape of the JSON — it re-validates a model-proposed fix against real constraints. The target `filePath` must resolve to exactly one of the scenario's own known files: its `.feature` file, or one of its `.steps.ts` files — never an arbitrary path the model might have invented. `oldText` can't be empty. And `oldText` can't equal `newText`, since that would be a no-op fix. Anything that fails one of these checks doesn't crash the run — it just quietly becomes "no machine-applicable fix," and the human-readable `proposedPatch`/`recommendedAction` is used instead.

## 4. Execute-with-approval: one shared core, two approval surfaces

![Applying a fix: one shared core, two approval surfaces — CLI and Workbench both funnel through loadApplyPreview(), branch for human approval, then converge again through performApply()'s write, typecheck gate, and real re-run](https://github.com/user-attachments/assets/76e54c7c-e80e-48da-bd1a-8abae5f0f62d)

Applying a fix is a *separate* command, not part of diagnosing one: `pnpm apply-fix --report <path>`, or the Workbench's own Apply button. It's never automatic, and never bundled into the same run that found the failure. Both surfaces — the CLI and the web UI — share exactly one implementation, `applyCore.ts`'s `loadApplyPreview()` + `performApply()`. So a fix is validated identically no matter which of the two you use.

**`loadApplyPreview()` re-checks everything from scratch, every single time it's called — it never trusts an old report's diagnosis at face value.** It refuses, returning a reason instead of a fix, if any of these is true:
- the report's scenario id isn't a currently-known scenario;
- the run wasn't actually a failure;
- there's no diagnosis at all;
- the diagnosis is `application_bug`;
- there's no `structuredFix`;
- the fix's file isn't one of the scenario's allowed files;
- or — the sharpest check — `oldText` doesn't appear in the file's *current* contents **exactly once**.

That last one matters in practice. The file may have already changed since the diagnosis was written — someone else's edit, say, or this exact fix already applied once before. In that case `oldText` might now match zero times or several. The code explicitly refuses to guess which one you meant, rather than picking one.

**The CLI and the web UI ask for approval in different shapes, but neither one skips it.** The CLI (`apply.ts`) prints the exact before/after text and the diagnosis reasoning. Then it blocks on a real `readline` prompt. Only `y`/`yes` (case-insensitive) counts as approval — anything else, including just pressing enter, aborts with nothing written.

The Workbench's `/api/e2e/apply/preview` and `/api/e2e/apply/confirm` routes split this into two HTTP calls instead of one blocking prompt. But `/apply/confirm` doesn't just trust whatever `/apply/preview` showed the browser a moment earlier — it calls `loadApplyPreview()` again, from scratch, immediately before writing anything. The server-side comment says exactly why: *"never trust a client-held preview... the report or the target file could have changed... since that preview was fetched."* It's the same guarantee, just reached two different ways for two different interaction models.

**Applying is not the last check. A fast gate runs before the expensive one.** Once a fix is written to disk, `performApply()` runs `tsc --noEmit` first. That's cheap, and it catches a fix that doesn't even compile before spending the time — and, if a Claude call is needed somewhere downstream, the money too — to re-run the full scenario.

Only once typecheck passes does the code actually re-run the scenario for real. It then writes a final `ApplyFixReport` with one of five honest outcomes: `applied_and_passed`, `applied_but_still_failed` (the fix didn't work, but it's there to inspect), `applied_but_typecheck_failed` (left on disk deliberately, for a human to `git diff` and decide), `aborted_by_user`, or `refused_not_applicable`. Nothing here ever auto-commits. Every successful CLI run ends with the same reminder: *"No commit was made — review the change with `git diff` and commit yourself if satisfied."*

## 5. Key files at a glance

| File | Role |
|---|---|
| [`agent-service/src/agents/e2e/scenarios.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/scenarios.ts) | Discovers scenarios by parsing `.feature` files fresh every run; resolves `--scenario` selectors (id, title, or tag) |
| [`agent-service/src/agents/e2e/runner.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/runner.ts) | Spawns the real `bddgen`/`playwright`/cleanup processes, scoped to one scenario via `--grep` |
| [`agent-service/src/agents/e2e/evidence.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/evidence.ts) | Reads the real Cucumber JSON + `test-results/` artifacts into a deterministic evidence bundle |
| [`agent-service/src/agents/e2e/diagnose.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/diagnose.ts) | The one Claude call per failure; enforces the `application_bug` → no-auto-fix guardrail in code |
| [`agent-service/src/agents/e2e/contract.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/contract.ts) | The shared types — `Diagnosis`, `StructuredFix`, `E2ERunReport`, `ApplyFixReport`, the 5-outcome taxonomy |
| [`agent-service/src/agents/e2e/applyCore.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/applyCore.ts) | `loadApplyPreview()`/`performApply()` — the one shared, re-validated apply implementation |
| [`agent-service/src/agents/e2e/apply.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/apply.ts) | CLI wrapper — a real `y`/`yes` `readline` prompt before anything is written |
| [`agent-service/src/agents/e2e/index.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/agents/e2e/index.ts) | `runOneScenario()`/`runE2EAgent()` — Suggest mode's own entry points, reused by both the CLI and the Workbench |
| [`agent-service/src/admin/server.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/server.ts) | `/api/e2e/*` routes — same core, browser-shaped: NDJSON-streamed run/apply, a `preview` → `confirm` two-step apply flow |
| [`agent-service/src/admin/static/e2e.html`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/admin/static/e2e.html) | The Workbench's E2E tab — scenario checklist, live run log, result cards, before/after diff, a guarded "Apply & re-run" |

---

*Next module: Kafka integration — best-effort publish, and what actually happens if the broker is down.*