# LLM Evaluation And Optimization

## Synopsis
- Evaluation is where senior AI engineering judgment shows up.
- The goal is not to ask, "Is the model smart?"
- The goal is to ask, "Does this system perform the task reliably, safely, quickly, and cheaply enough for this workflow?"

## Evaluation Layers

### Component-Level
- retrieval quality
- classifier accuracy
- tool success rate

### End-To-End
- task completion
- factuality
- groundedness
- latency
- cost
- user satisfaction

### Business-Level
- time saved
- ticket deflection
- resolution quality
- adoption and retention

## Good Eval Design
- use real tasks from users
- include hard edge cases
- separate training/tuning examples from holdout evaluation
- review failures, not just averages
- compare against a non-AI baseline where possible

## Offline Vs Online Evaluation

### Offline
- faster iteration
- safer
- useful early

### Online
- captures real user behavior
- necessary for true confidence
- must be controlled carefully

### Senior point
- You need both. Offline gets you to launch; online tells you whether the system actually works in context.

## What To Measure For RAG
- recall of relevant context
- precision of retrieved chunks
- groundedness of answer
- citation quality if applicable
- answer completeness
- hallucination rate

## What To Measure For Agents
- task completion rate
- tool call success
- number of unnecessary steps
- loop frequency
- escalation rate
- safety and policy adherence

## Optimization Levers
- better data and chunking
- prompt changes
- tool schema improvements
- retrieval tuning
- model selection
- caching
- latency budgeting
- workflow simplification

## Cost / Latency / Quality Triangle
- higher quality often raises cost or latency
- lower latency may reduce reasoning depth or retrieval breadth
- the right target depends on the workflow

## Failure Modes
- evaluating on synthetic happy-path prompts only
- no SME input
- optimizing for benchmark scores unrelated to the task
- no stable eval set
- changing multiple variables at once and learning nothing

## Senior Talking Points
- "I optimize the whole system, not just the model."
- "A cheaper model with better retrieval and tighter prompts often wins over a larger model with weak context."
- "Evaluation should be tied to failure cost. The stricter the workflow, the stricter the gate."
- "Good evals are operational assets, not one-time launch artifacts."

## Databricks Angle
- Databricks emphasizes agent evaluation and production lifecycle management, so discuss evals as continuous platform capability rather than a one-off notebook exercise.

## Connect To Your Experience
- `Text2BDD`
  - search relevance metrics and scenario validation
- `ONCL Buddy`
  - operational trust and failure classification
- `LLM course notes`
  - strong model selection and benchmark skepticism story

## Visual
```mermaid
flowchart TD
    taskData[RealTaskDataset]
    system[AIApplication]
    offline[OfflineEvaluation]
    pilot[OnlinePilot]
    metrics[QualityLatencyCost]
    optimize[OptimizationLoop]

    taskData --> system
    system --> offline
    offline --> pilot
    pilot --> metrics
    metrics --> optimize
    optimize --> system
```
