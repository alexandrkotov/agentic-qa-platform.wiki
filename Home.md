# Agentic QA Platform — Wiki

A piece-by-piece technical write-up of how this project's AI agents actually work — the System Descriptor, the Discovery Agent, the Generate Agent, the E2E Agent, the Analysis Agent, and the supporting pieces around them (Kafka integration, CI, reporting, the Workbench).

Each page covers one part: what it does, why it's built that way, the trade-offs, and what to actually read in the code to verify it. See the main [repository README](https://github.com/alexandrkotov/agentic-qa-platform) for the project overview and how to run it locally.

[![Agentic QA Platform, end to end — Discovery (wizard → descriptor → deploy → propose → run), branching into Analysis (free/instant diagrams, and Claude-proposed ones a human approves), then Test Suite (grouping → spec → write & run) and E2E (diagnose → human approves → guarded patch → re-verify, closing the loop)](https://github.com/user-attachments/assets/99a7a5ea-c400-4f70-bcd0-858ff79fdf3b)](https://github.com/user-attachments/assets/99a7a5ea-c400-4f70-bcd0-858ff79fdf3b)

## Parts

1. [System Descriptor](01-System-Descriptor) — the JSON descriptor and registry/builder pattern that tells agents what to explore
2. [Discovery Agent](02-Discovery-Agent) — the agentic tool-use loop that explores a live system and writes a report
3. [Generate Agent](03-Generate-Agent) — a 3-stage pipeline (deterministic grouping → LLM-written Gherkin/step code → deterministic render/merge), plus a deterministic checker that verifies the generated code without AI
4. [Test suite](04-Test-Suite) — playwright-bdd, locators, stability, real bugs found running it for real
5. [E2E Agent and guardrails](05-E2E-Agent-and-Guardrails) — Suggest mode / Execute-with-approval
6. [Kafka integration](06-Kafka-Integration) — best-effort publish, what happens if the broker is down
7. [CI](07-CI) — GitHub Actions, what's actually verified on a real runner
8. [Reporting](08-Reporting) — Cucumber JSON to HTML, served over nginx, and two real reporting bugs
9. [Workbench](09-Workbench) — the 4-tab web app (Discovery/Analysis/Test Suite/E2E) and its "run it from the browser" pattern
10. [Analysis Agent](10-Analysis-Agent) — six diagrams from one discovery report: three built mechanically, three from Claude's structured proposals rendered by a separate, LLM-free step

## Beyond the parts

- [Architecture Evolution](Architecture-Evolution) — how key parts of this system actually changed shape over time, and why
