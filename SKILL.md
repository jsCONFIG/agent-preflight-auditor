---
name: agent-preflight-auditor
description: Perform code-based pre-run audits for Agent applications and infer runtime decision flow from system prompts, tool definitions, MCP integrations, routing code, memory/state handling, and user test prompts. Use when Codex needs to review Agent logic before running it, check whether decision flow is correct, verify workflow connectivity or missing steps, simulate the Agent's internal execution graph for a given input prompt, or produce an Agent code diagnosis report with recommendations.
---

# Agent Preflight Auditor

## Overview

Use this skill to statically inspect Agent code before runtime and simulate how the Agent would decide, route, call tools, handle state, and produce an answer for a concrete user request. Treat the output as an engineering audit: evidence-based, tied to code locations, and explicit about assumptions.

## Workflow

1. Map the Agent implementation.
2. Collect or clarify the test input prompt.
3. Identify missing information and confirm with the user when needed.
4. Simulate runtime decision and flow logic.
5. Report the inferred internal run graph, diagnosis, and recommendations.

Do not execute external tools, MCP calls, or production side effects unless the user explicitly asks for live execution. Prefer static code reading plus clearly marked inference.

## 1. Map the Agent Implementation

Start by locating the Agent entrypoint and the files that define runtime behavior. Inspect only as broadly as needed, but include every code path that can affect the simulated request.

Look for:

- Agent entrypoints, request handlers, runners, graph builders, chain definitions, planners, routers, and loop controllers.
- System/developer prompts, prompt templates, tool selection instructions, output schemas, guardrails, and stop conditions.
- Tool definitions, function schemas, MCP server configuration, capability registries, permission checks, retry policies, and fallback logic.
- Memory, session state, scratchpad, conversation history, RAG retrieval, caches, context compression, and persistence.
- Error handling, timeout handling, max-iteration limits, validation, structured output parsing, and human handoff paths.
- Model selection, temperature, reasoning settings, streaming behavior, and framework-specific abstractions.

For common frameworks, inspect the framework-native constructs instead of only following raw function calls:

- LangGraph: graph nodes, edges, conditional edges, state reducers, checkpointers, interrupts.
- LangChain: agents, tools, prompts, runnables, memory, callbacks, output parsers.
- OpenAI Agents SDK or Responses API: instructions, tools, handoffs, tracing, schemas, tool choice.
- AutoGen, CrewAI, Semantic Kernel, custom orchestration: roles, delegation rules, termination criteria, shared state.

Record a concise implementation inventory:

```text
Entrypoint:
Agent roles/prompts:
Decision/router logic:
Tools/MCP capabilities:
State and memory:
Termination and error paths:
Observed gaps or unknowns:
```

## 2. Collect the Test Prompt

Use the user's provided test prompt when available. If no concrete prompt is supplied, ask for one before simulating detailed runtime behavior.

If the user wants a quick audit without a test prompt, proceed with a structural audit only and state that no request-specific flow simulation was performed. You may create 1-2 clearly labeled sample prompts only to illustrate likely behavior, not as a substitute for the user's test case.

Normalize the test input before simulation:

- User goal and explicit constraints.
- Required artifacts or response format.
- Implied tool needs.
- Ambiguities the Agent should clarify.
- Safety, permission, or side-effect constraints.

## 3. Identify Missing Information

After reading the relevant code and normalizing the test prompt, evaluate what cannot be reliably inferred but would materially affect the audit. Ask the user only for information that changes the simulated flow, diagnosis, or recommendations.

Common confirmation points:

- Intended Agent behavior when code and prompt instructions appear inconsistent.
- Runtime configuration not present in the repository, such as environment variables, model names, feature flags, MCP server availability, or deployment-specific tool permissions.
- Business rules, safety constraints, approval requirements, or side-effect boundaries that the code references but does not define.
- Expected tool outputs or external system behavior when those systems cannot be called safely.
- Whether the user wants a structural audit only or a request-specific runtime simulation when the supplied prompt is incomplete.

When asking, keep questions short and grouped by impact. If missing information is non-critical, proceed and list it under `Assumptions` instead of blocking the audit.

## 4. Simulate Runtime Flow

Infer the Agent's behavior from the code, prompts, schemas, and framework semantics. Keep the simulation deterministic and explain where multiple branches are possible.

Simulate at these levels:

1. Input ingestion: how the request enters the Agent and what context is attached.
2. Prompt assembly: system prompt, developer instructions, history, memory, retrieved context, and tool specs.
3. Initial decision: whether the Agent answers directly, asks a question, plans, routes, retrieves, or calls a tool.
4. Tool/MCP path: which tool is selected, with what arguments, and what preconditions must hold.
5. State updates: how observations, intermediate results, memory, graph state, or scratchpad are updated.
6. Looping and branching: retries, reflection, validators, conditional edges, planner-executor cycles, and exit checks.
7. Final response: how the answer is composed and whether it satisfies the request.

Flag issues when the inferred flow shows:

- A missing edge, missing handler, unreachable node, or router branch that cannot resolve.
- A tool exists but is not visible to the Agent prompt/runtime, has schema mismatch, or lacks required permissions.
- The prompt instructs behavior the code cannot perform, or code exposes behavior the prompt forbids.
- Context needed for a decision is never loaded, or memory/history can override intended instructions.
- A loop can terminate too early, fail to terminate, or swallow tool errors.
- Structured output contracts are under-specified, invalidated, or not parsed safely.
- A fallback path hides failure instead of surfacing an actionable error.
- The final answer can be produced without required evidence, validation, or user confirmation.

## 5. Build the Internal Run Graph

Provide a graph-style representation that a developer can inspect quickly. Use Mermaid when helpful.

Use this shape:

```mermaid
flowchart TD
  A["User test prompt"] --> B["Entrypoint / request handler"]
  B --> C["Prompt + context assembly"]
  C --> D{"Planner/router decision"}
  D -->|tool needed| E["Tool or MCP call"]
  E --> F["Observation/state update"]
  F --> D
  D -->|ready| G["Final response"]
```

For each node, include the responsible code location when known. Mark inferred nodes with `(inferred)` and uncertain branches with `(uncertain)`.

## 6. Report Format

Lead with findings, then show the simulated flow. Keep the report concise but concrete.

Use this structure:

```markdown
**Conclusion**
One short paragraph on whether the Agent flow is likely correct, partially broken, or structurally risky for the supplied prompt.

**Internal Run Graph**
Mermaid graph or numbered flow with code locations.

**Simulated Execution**
1. Step-by-step runtime narrative.
2. Important branch conditions and inferred tool arguments.
3. Expected final response behavior.

**Diagnosis**
- [Severity] Issue title: code location, evidence, impact.

**Recommendations**
- Specific code or prompt changes, ordered by impact.

**Assumptions**
- Explicitly list missing code, missing prompt, unavailable framework details, user-confirmed assumptions, or branches that could not be proven.
```

Severity labels:

- `Critical`: the Agent cannot complete the requested flow, can call the wrong side-effecting action, or can violate a hard safety/permission boundary.
- `High`: a common request path is broken, unreachable, or likely to produce materially wrong output.
- `Medium`: the flow works only under fragile assumptions, has weak validation, or mishandles recoverable errors.
- `Low`: clarity, observability, maintainability, or prompt quality issue with limited runtime impact.

## Output Rules

- Tie claims to code, prompt text, tool schemas, or framework behavior.
- Separate observed facts from inferred behavior.
- Ask for missing test prompts or critical missing files instead of inventing the main scenario.
- Do not present the simulated graph as a trace from live execution unless live execution was actually run.
- Prefer actionable engineering recommendations over generic Agent design advice.
