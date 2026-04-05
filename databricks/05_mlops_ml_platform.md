# ML Platform And MLOps

## Synopsis
- MLOps is the discipline that turns models and AI applications from experiments into repeatable production systems.
- The concepts to know here are:
  - experimentation
  - reproducibility
  - model and artifact tracking
  - deployment lifecycle
  - monitoring and rollback
  - lineage between data, code, prompts, and outputs

## Why This Matters
- Many AI teams can build demos.
- Fewer can answer:
  - which dataset produced this result?
  - which prompt or model version was deployed?
  - what changed when quality dropped?
  - how do we roll back safely?

## MLflow Mental Model
- MLflow is a system for tracking experiments, packaging models, and managing lifecycle.
- Interview shorthand:
  - runs track experiments
  - artifacts store outputs
  - models are logged and packaged
  - evaluation and serving connect research to production

## Core Lifecycle
1. collect and version data
2. run experiments
3. track metrics and artifacts
4. compare candidates
5. package and deploy
6. monitor runtime behavior
7. retrain, retune, or roll back

## What Changes For GenAI
- The "model" is only part of the system.
- You often need to track:
  - base model
  - prompt version
  - retrieval configuration
  - chunking strategy
  - eval set
  - guardrails
  - cost and latency

## Good MLOps Patterns

### Reproducible Experiments
- same data slice
- same prompt or training config
- same evaluation set
- same metric definitions

### Staged Rollout
- offline validation
- internal dogfood
- limited pilot
- broader release

### Runtime Monitoring
- latency
- failure rate
- token usage
- retrieval hit quality
- user feedback
- business outcome metrics

### Rollback Readiness
- keep prior prompt/config/model versions available
- make endpoint swaps reversible
- do not rely on tribal knowledge

## GenAI Evaluation Within MLOps
- Traditional model metrics are not enough.
- Need task-level metrics such as:
  - groundedness
  - hallucination rate
  - task success
  - safety
  - helpfulness
- Also need business metrics:
  - time saved
  - case resolution rate
  - adoption
  - deflection or completion rates

## Trade-Offs

### Fast Iteration Vs Strong Governance
- Fast iteration:
  - easier to move quickly
  - can create chaos if nothing is tracked
- Strong governance:
  - slower upfront
  - pays off in debugging and scale

### Manual Evaluation Vs Automated Judges
- Manual:
  - nuanced
  - expensive and slow
- Automated:
  - scalable
  - can miss domain nuance
- Best approach:
  - combine both

## Failure Modes
- untracked prompt changes
- no stable eval set
- shipping based on anecdotal demos
- no link between data versions and outputs
- production monitoring limited to uptime instead of quality

## Senior Talking Points
- "MLOps is really decision traceability for AI systems."
- "If we cannot reproduce why version B beat version A, we will lose confidence when production drifts."
- "For GenAI, I treat prompt and retrieval configuration as first-class deployment artifacts."
- "A deployment pipeline should include both quality gates and an operational rollback plan."

## Databricks Angle
- Databricks is attractive because MLflow, serving, data lineage, and GenAI evaluation can live inside one platform story.
- That makes it easier to explain and govern the full lifecycle from raw data to served AI behavior.

## Connect To Your Experience
- `Text2BDD`
  - evaluation of search quality and scenario validity
- `ONCL Buddy`
  - strong operational value framing
- `LIGO`
  - good analogy for runtime observability and feedback loops

## Visual
```mermaid
flowchart TD
    data[VersionedData]
    experiment[ExperimentsAndRuns]
    eval[Evaluation]
    register[PackagedArtifact]
    deploy[Deployment]
    monitor[RuntimeMonitoring]
    iterate[IterateOrRollback]

    data --> experiment
    experiment --> eval
    eval --> register
    register --> deploy
    deploy --> monitor
    monitor --> iterate
    iterate --> experiment
```
