# Agentic QA Platform — Wiki

A module-by-module technical write-up of how this project's AI agents actually work — the System Descriptor, the Discovery Agent, the Generate Agent, the E2E Agent, and the supporting pieces around them (Kafka integration, CI, reporting, the admin UI).

Each page covers one part: what it does, why it's built that way, the trade-offs, and what to actually read in the code to verify it. See the main [repository README](https://github.com/alexandrkotov/agentic-qa-platform) for the project overview, architecture diagram, and how to run it locally.

## Modules

1. [System Descriptor](01-System-Descriptor) — the JSON descriptor and registry/builder pattern that tells agents what to explore
2. [Discovery Agent](02-Discovery-Agent) — the agentic tool-use loop that explores a live system and writes a report
3. Generate Agent — turns a discovery report into a runnable Playwright/BDD suite *(coming soon)*
4. Test suite — playwright-bdd, locators, stability *(coming soon)*
5. E2E Agent and guardrails — Suggest mode / Execute-with-approval *(coming soon)*
6. Kafka integration — best-effort publish, what happens if the broker is down *(coming soon)*
7. CI — GitHub Actions, what's actually verified on a real runner *(coming soon)*
8. Reporting — Cucumber JSON to HTML, served over nginx *(coming soon)*
9. Admin and Hub — the descriptor-editor UI, the usage/cost log, the hub landing page *(coming soon)*
