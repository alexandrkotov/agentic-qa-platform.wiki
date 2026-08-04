# Module 2: The Discovery Agent

Project: Agentic QA Platform
Files this module is about:
- [`agent-service/src/bootstrap/discovery.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/discovery.ts)
- [`agent-service/src/providers/ClaudeProvider.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/providers/ClaudeProvider.ts)
- [`agent-service/src/providers/AgentProvider.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/providers/AgentProvider.ts)
- [`agent-service/src/mcp/McpManager.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/mcp/McpManager.ts)

---

## 1. What problem does this solve?

Module 1 built the toolbox: the System Descriptor tells the code which tools and instructions to hand an AI agent (`assembleDiscovery()` collects them from whichever components a target system has). Module 2 is the thing that actually **uses** that toolbox — the AI agent that explores a real, running system and writes a report about what it found.

## 2. The core idea: a loop, not one prompt

A common misconception about "AI agents" is imagining one big prompt that produces one big answer, like asking a search engine a question. That's not what happens here.

Look inside `ClaudeProvider.run()` — there's a `for` loop that keeps calling Claude over and over, up to 60 times for discovery (`maxIterations: 60`, set in `discovery.ts`). Each pass through the loop:

1. Claude receives the full conversation so far (system prompt + everything said and done up to now) and decides what to do next.
2. Claude either **(a)** writes a final text answer and stops, or **(b)** asks to call one or more tools.
3. If it asked for tools, the code actually runs them — a real database query, a real HTTP call, a real click in a browser — and puts the results back into the conversation as a new message.
4. The loop repeats. Now Claude sees the tool results and decides the next step based on what it actually found.

This is called an **agentic tool-use loop**. Analogy: it's less like asking a librarian one question and getting an answer back, and more like sending an inspector into a building with a set of keys (the tools) and telling them "come back with a full report once you've actually checked every room." They go room to room, and what they find in one room shapes which room they check next.

**What actually grows on each iteration.** The code keeps one array, `messages`, and only ever adds to it — line 85 in `ClaudeProvider.ts`, `messages.push(...)`, runs once for Claude's response and again for each batch of tool results. Concretely, over the first few iterations of a discovery run:

| Iteration | `messages` sent INTO this call | What Claude does with it |
|---|---|---|
| 1 | `[user: "start discovery"]` | Reads the task, asks to run `postgres__query` |
| 2 | `[user, assistant (asked for the query), user (the query's real result)]` | Now sees the actual schema, asks to run `fetch_swagger_spec` next |
| 3 | `[user, assistant, user, assistant (asked for the swagger fetch), user (the real spec)]` | Now sees both results, writes the final JSON report — loop ends |

Every iteration re-sends everything from every iteration before it, plus whatever got added most recently. Nothing is ever removed from `messages` mid-run — the array only ever grows, which is exactly why a long discovery run (many components, many tool calls) means a longer and longer conversation gets resent, in full, on every single turn.

**Why a loop instead of one shot.** A single prompt can't say "go query the database, then, based on what's actually in it, decide whether to also check the API for something related." The agent doesn't know what it'll find in the Postgres schema until it queries it — and what it finds shapes the next question it asks. That adaptiveness is the entire reason to give an agent tools instead of just handing it a wall of data upfront.

**The whole thing, as a flowchart.** Everything above is really just this logic, repeated. Almost every element in the diagram carries a small badge in its top-right corner — the exact line(s) in `ClaudeProvider.ts` where that step actually happens, so you can jump straight to the real code behind each box instead of taking the picture's word for it:

<img width="900" height="1010" alt="claude-provider-flow-en" src="https://github.com/user-attachments/assets/8cacfda9-4b69-4145-86c6-229574cf9b6e" />

## 3. MCP tools and custom tools, seen from inside the loop

Module 1 explained two ways of giving the agent an ability: an MCP server (a separate helper program) or a custom tool (a plain function in the same process). From `ClaudeProvider`'s point of view, during the loop, there is **no difference** between them — both just show up in one flat list of tools Claude can see and ask for:

```ts
const anthropicTools: Anthropic.Tool[] = [
  ...mcpTools.map((t) => ({ name: t.name, description: t.description, ... })),
  ...tools.map((t) => ({ name: t.name, description: t.description, ... })),
];
```

The distinction only matters one step later, when a requested tool actually needs to run: `McpManager.callTool()` handles MCP-backed tools, `customTool.execute()` handles the in-process ones. Claude itself never knows or cares which kind of tool it just called — it just sees a name and a result. This is a clean separation of concerns: Module 1's job was deciding *what* tools exist; the loop's job is calling whatever's in the list, without caring *how* each one is implemented underneath.

**Tool name prefixing.** Every MCP tool gets renamed to `serverName__toolName` before Claude ever sees it (inside `McpManager.listAllTools()`). This is exactly the `componentKey()` idea from Module 1, applied to actual tool calls — it's the reason two components of the same type need distinct `name`s: otherwise their tools would collide as `postgres__query` vs. `postgres__query`, and Claude (and the code) couldn't tell them apart.

## 4. The system prompt is assembled, not "written by AI"

`buildSystemPrompt()` in `discovery.ts` is a plain template-string function. It stitches together the component prompt sections that came from Module 1's builders, plus a fixed report-format contract at the bottom, telling the agent exactly what JSON shape to return. Nothing here is generated by AI — it's ordinary string concatenation, written and version-controlled like any other code.

In this project, "prompt engineering" isn't some separate mystical artifact living outside the codebase — it's TypeScript functions, in `.ts` files, that build a string.

## 5. Small details worth knowing

**How the loop actually ends.** There are three ways, and one of them is a sharp edge:
1. Claude decides it's done and returns plain text — hopefully valid JSON, per the report contract in the prompt. This is the normal, successful ending.
2. The loop hits `maxIterations` (60) without Claude ever finishing. The function just gives up and returns a plain "Agent reached max iterations without a final response" message.
3. A single response gets cut off mid-generation because it hit the token limit for one API call (`max_tokens: 8096`). The code treats this the same as a successful finish and grabs whatever text exists so far. This means a genuinely too-long final report could get silently truncated and still be treated as "done" — a real, known rough edge, not something to gloss over.

**JSON extraction is defensive, not certain.** The code in `discovery.ts` doesn't trust that Claude's raw text output is valid JSON. It searches the text for something that looks like a `{ ... }` block, tries to parse it, and only replaces the raw text with the neatly formatted version if parsing actually succeeds — otherwise it just saves whatever text came back, unparsed. The code never throws an error just because the report doesn't match the schema it asked for. That's a pragmatic choice, not a "clean" one: it accepts that an LLM's output is a best effort, not a guarantee.

**Cost tracking always runs, no matter what.** In `ClaudeProvider.run()`, token usage gets logged and the MCP server connections get shut down inside a `finally` block — meaning it happens whether the loop finishes normally, gives up at the iteration limit, or crashes with an error. That's why the usage/cost dashboard (`localhost:8080/usage/`) never has a run that silently "disappears" without being recorded.

**One engine, three different jobs.** `ClaudeProvider` isn't specific to discovery — the exact same class is reused by the Generate Agent and the E2E Agent (later modules), just called with a different system prompt, a different tool list, and a different `operation` label each time. Discovery is simply the first caller, and the one with the most tools attached and the highest `maxIterations`, because exploring an unfamiliar system genuinely needs more back-and-forth than the narrower tasks later agents do.

```
                          ClaudeProvider.run()
                   (exact same tool-use loop code, every time)
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
  Discovery Agent             Generate Agent              E2E Agent (diagnose)
  (this module)               (Module 3)                  (Module 5)

  tools: many                 tools: none                 tools: none
  (every MCP server +          mcpServers: []               mcpServers: []
   custom tool the             tools: []                    tools: []
   descriptor assembles)

  maxIterations: 60           maxIterations: 5             maxIterations: 5

  operation: "discovery"      operation:                  operation:
                              "generate:<group>"          "e2e-diagnose:<scenario>"
```

Generate and the diagnose step both call `provider.run()` with zero tools — with nothing to call, Claude just answers on the very first iteration, every time. The loop exists in the code for all three callers equally; only Discovery actually exercises it, because only Discovery has anything to call.

## 6. Key files at a glance

| File | Role |
|---|---|
| [`agent-service/src/bootstrap/discovery.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/bootstrap/discovery.ts) | Builds the system prompt from Module 1's pieces, runs the agent, saves the report, triggers cleanup |
| [`agent-service/src/providers/ClaudeProvider.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/providers/ClaudeProvider.ts) | The actual agentic tool-use loop — calls Claude repeatedly, executes tool requests, tracks cost |
| [`agent-service/src/providers/AgentProvider.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/providers/AgentProvider.ts) | The shared interface both Claude and OpenAI providers implement |
| [`agent-service/src/mcp/McpManager.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/mcp/McpManager.ts) | Connects to MCP servers, lists their tools with prefixed names, routes tool calls to the right server |

---

*Next module: Generate Agent — how the discovery report turns into an actual, runnable BDD test suite.*