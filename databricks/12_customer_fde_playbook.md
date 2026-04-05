# Customer-Facing FDE Playbook

## Synopsis
- An FDE succeeds by reducing ambiguity and delivery risk for the customer.
- The job is to move from vague demand like "we want an AI copilot" to a production plan with:
  - clear use case boundaries
  - measurable success metrics
  - realistic architecture
  - phased rollout
  - ownership and feedback loops
- The strongest signal in this role is judgment, not just implementation speed.

## How A Strong FDE Engagement Works

### Phase 1: Discovery
- Identify the actual business problem.
- Find the workflow owner and subject matter experts.
- Clarify:
  - who uses the system
  - what decision or task it supports
  - what source systems contain the truth
  - what "good" looks like

### Phase 2: Feasibility And Risk Scoping
- Ask:
  - Is this a retrieval problem, classification problem, generation problem, or action-taking workflow?
  - What are the failure costs?
  - Is there enough data and process stability?
  - What governance constraints apply?
- Senior point:
  - Many "agent" problems are really search, workflow, or UX problems with a small AI layer.

### Phase 3: Architecture Shaping
- Choose the simplest architecture that satisfies:
  - quality
  - latency
  - cost
  - observability
  - governance
- Typical sequence:
  - baseline non-agent workflow
  - retrieval-first design
  - add tools
  - add bounded agent loops only if needed

### Phase 4: Validation
- Define offline eval set from real customer tasks.
- Include SME review early.
- Measure:
  - answer quality
  - groundedness
  - completion rate
  - latency
  - token or serving cost

### Phase 5: Rollout
- Start narrow:
  - pilot team
  - scoped permissions
  - human-in-the-loop for risky paths
- Add monitoring, feedback capture, and fallback behavior.

### Phase 6: Expansion
- Turn pilot lessons into:
  - reusable patterns
  - product feedback
  - stronger governance defaults
  - rollout playbooks

## What Customers Usually Get Wrong
- asking for an agent before defining the task
- assuming the model is the main risk instead of data quality or permissions
- treating proof-of-concept success as production readiness
- ignoring change management and user trust
- underestimating integration and observability work

## Architecture Decision Heuristics

### Start With Plain RAG When
- users need answers over enterprise knowledge
- the workflow is read-heavy
- precision and auditability matter

### Add Tool Use When
- the system must query structured systems or perform actions
- the actions can be permissioned and audited

### Add Multi-Step Agents When
- the task genuinely requires planning, iteration, or decomposition
- you can evaluate the chain and bound the control flow

### Avoid Agentic Overreach When
- the task is deterministic
- a workflow engine or traditional service is enough
- the organization cannot support complex runtime operations yet

## Delivery Talking Points
- "I prefer to build confidence in layers: deterministic baseline, grounded retrieval, then carefully bounded autonomy."
- "The best AI solution is usually the one the customer can actually operate six months later."
- "I want an observable architecture from day one: traces, feedback, failure capture, and clear ownership."
- "For enterprise use cases, permissions and lineage are product features, not backend afterthoughts."

## Senior Talking Points
- Push back on vague requests:
  - "What exact decision gets faster or better if this works?"
- Reframe scope:
  - "Before we talk about agents, let us validate the data pathway and evaluation target."
- Align on risk:
  - "A copilot that is 80 percent right may be fine for brainstorming and unacceptable for regulated workflows."
- Build trust:
  - "I would rather launch a narrow workflow that users trust than a broad one they abandon."

## Connect To Your Experience
- `Text2BDD`
  - customer-style internal enablement across 60+ teams
  - good example of turning a common pain point into a reusable AI platform workflow
- `ONCL Buddy`
  - good example of high-value operational assistance where wrong answers have real costs
- `Bloomberg demos and roadmap conversations`
  - strong signal for cross-functional communication and adoption work

## A Strong FDE Answer Pattern
- `Problem`
  - what business workflow was broken?
- `Constraint`
  - what data, latency, or governance limits existed?
- `Decision`
  - why this architecture over the alternatives?
- `Rollout`
  - how did you de-risk adoption?
- `Result`
  - what changed for users or the business?

## Visual
```mermaid
flowchart TD
    request[CustomerRequest]
    discovery[Discovery]
    risk[RiskAndFeasibility]
    design[ArchitectureDesign]
    eval[Evaluation]
    pilot[PilotRollout]
    scale[ScaleAndProductFeedback]

    request --> discovery
    discovery --> risk
    risk --> design
    design --> eval
    eval --> pilot
    pilot --> scale
```
