# Agentic System Design

## Synopsis
- You already know agentic systems well. The interview edge is showing production discipline.
- Talk about agents as bounded control systems, not magical autonomous beings.
- The main dimensions are:
  - orchestration
  - state
  - tools
  - memory
  - evaluation
  - safety

## What An Agentic System Is
- An agentic system is one where model outputs influence the workflow rather than only generating text.
- In practice that means:
  - tool calling
  - iterative reasoning
  - multi-step plans
  - environment interaction
  - sometimes multiple specialized agents

## Core Building Blocks

### Planner / Orchestrator
- decides next step
- routes work
- enforces bounds

### Worker / Specialist
- executes a focused subtask
- retrieval, coding, validation, search, or action execution

### Tool Layer
- structured access to external systems
- should be explicit, permissioned, and auditable

### State Layer
- tracks messages, intermediate artifacts, retries, and control metadata

### Evaluator / Guardrail
- checks quality, validity, or policy conformance

## Common Patterns

### Single-Agent With Tools
- best default
- simpler to operate
- easiest to evaluate

### Planner-Executor
- useful when there is a meaningful decomposition between planning and execution

### Generator-Evaluator
- useful for tasks like code generation, scenario generation, or report refinement
- your `Text2BDD` fixer loop is a strong example

### Multi-Agent Team
- useful when the task naturally breaks into specialized roles
- dangerous if each agent is just prompt theater

## Memory Types
- `working memory`
  - current conversation or task state
- `retrieval memory`
  - external knowledge fetched on demand
- `long-term memory`
  - persistent learned preferences or prior artifacts

## Trade-Offs

### Agent Vs Workflow
- Workflow:
  - deterministic
  - easier to debug
  - better for repeated business processes
- Agent:
  - more flexible
  - more expensive and unpredictable
- Senior point:
  - If the path is known, use a workflow. Use an agent only where dynamic reasoning adds value.

### One Agent Vs Many
- One agent:
  - lower latency
  - fewer moving parts
- Many agents:
  - modularity and specialization
  - more coordination overhead

### Tool Breadth Vs Safety
- more tools create more power
- more tools also create more failure surfaces

## Failure Modes
- tool loops without stop conditions
- hidden state that makes debugging impossible
- over-broad tool permissions
- agent plans that drift from user intent
- no clear fallback when confidence is weak

## Senior Talking Points
- "The hardest part of agent systems is not the prompt. It is control flow, bounded autonomy, and debuggability."
- "I want visible traces, stop conditions, and role clarity before I trust a multi-agent design."
- "I use agents where ambiguity is real and workflows where determinism is available."
- "Tool design matters as much as agent design. Poor tool schemas create poor agent behavior."

## Databricks Angle
- Databricks is pushing agent framework and agent evaluation, so be ready to talk about lifecycle and governance, not just orchestration patterns.
- Field-ready agent systems should integrate with:
  - governed data
  - evaluation
  - serving
  - observability

## Connect To Your Experience
- `Text2BDD`
  - orchestrator, search, generator, fixer
- `Terminal-UI-Tools MCP`
  - tool design and agent interaction surface
- `ONCL Buddy`
  - multi-step diagnostic workflow

## Visual
```mermaid
flowchart TD
    request[UserRequest]
    orchestrator[Orchestrator]
    retrieval[RetrievalTool]
    worker[SpecialistWorker]
    action[ActionTool]
    evaluator[EvaluatorGuardrail]
    response[FinalResponse]

    request --> orchestrator
    orchestrator --> retrieval
    orchestrator --> worker
    worker --> action
    retrieval --> evaluator
    action --> evaluator
    evaluator --> response
```
