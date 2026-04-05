# Databricks AI FDE Topic Map

## How To Use This Pack
- Start with `15_master_revision_guide.md` if you want one continuous walkthrough of the whole role and GenAI pipeline.
- Read `P0` topics first. These are the highest-probability areas for an `AI Engineer - FDE` interview.
- Use each topic file in two passes:
  - `Synopsis` for a fast scan.
  - `Deep dive` for internals, trade-offs, and senior talking points.
- Your existing notes already cover a lot of generic LLM and agent basics. Spend extra time on the Databricks-native, distributed systems, and customer-delivery modules.

## Priority Grid

### `P0` Must Know
- `15_master_revision_guide.md`
  - Why this matters: This is the single best revision-first document if you want one coherent walkthrough instead of jumping between files.
- `01_role_strategy.md`
  - Why this matters: Frames the role correctly. The interviewer wants a customer-facing AI builder, not just an LLM tinkerer.
- `06_genai_mosaic_ai.md`
  - Why this matters: Direct overlap with the role description: RAG, agents, evaluation, production rollout.
- `12_customer_fde_playbook.md`
  - Why this matters: FDE success is as much about discovery, rollout, and influence as pure engineering.
- `13_behavioral_story_bank.md`
  - Why this matters: You already have strong Bloomberg/Dell stories; this turns them into role-matched proof.
- `02_platform_lakehouse.md`
  - Why this matters: You need to speak Databricks platform language, not just generic cloud AI language.
- `03_spark_distributed_systems.md`
  - Why this matters: Spark is the clearest likely technical gap versus your current notes.

### `P1` Strongly Recommended
- `05_mlops_ml_platform.md`
  - Covers MLflow, experimentation, deployment lifecycle, and operational reasoning.
- `08_evals_optimization.md`
  - Helps you talk like a senior engineer about quality, latency, cost, guardrails, and rollout.
- `10_cloud_prod_architecture.md`
  - Important for production-grade AI system design on AWS, Azure, or GCP.
- `11_security_governance.md`
  - Important because enterprise AI adoption fails without governance, permissioning, and auditability.
- `04_data_engineering_patterns.md`
  - Needed to connect GenAI applications to the underlying data platform reality.

### `P2` Useful Depth
- `07_agentic_systems.md`
  - You already know much of this, but this version sharpens production trade-offs.
- `09_finetuning_customization.md`
  - Helps answer when not to fine-tune, which is often more impressive than overusing it.
- `14_final_cheatsheet.md`
  - Final cram sheet for the night before or hour before the interview.

## Suggested 6-Day Revision Order

### Day 1
- `15_master_revision_guide.md`
- `01_role_strategy.md`
- `06_genai_mosaic_ai.md`
- `13_behavioral_story_bank.md`

### Day 2
- `12_customer_fde_playbook.md`
- `02_platform_lakehouse.md`

### Day 3
- `03_spark_distributed_systems.md`
- `04_data_engineering_patterns.md`

### Day 4
- `05_mlops_ml_platform.md`
- `08_evals_optimization.md`

### Day 5
- `10_cloud_prod_architecture.md`
- `11_security_governance.md`

### Day 6
- `07_agentic_systems.md`
- `09_finetuning_customization.md`
- `14_final_cheatsheet.md`

## Gap Map Versus Your Current Notes

### Already Strong
- RAG fundamentals
- tool calling
- agent orchestration
- evaluation mindset
- open-source model ecosystem
- presenting technical systems to broad audiences
- production stories with measurable impact

### Highest Gaps To Close
- Databricks platform vocabulary: Lakehouse, Delta, Unity Catalog, Model Serving, Mosaic AI
- Spark execution model: partitions, shuffles, lazy evaluation, skew, caching, join strategies
- Enterprise data governance and lineage
- AI rollout inside large organizations
- customer-facing architecture decision-making
- large-scale production serving and operational trade-offs

## Per-Topic Template
Every topic file is organized as:
- `Synopsis`
- `How it works`
- `Architecture patterns`
- `Libraries / platform components`
- `Trade-offs and failure modes`
- `Senior talking points`
- `Databricks angle`
- `Connect to your experience`
- `Visual`

## Interview North Star
The strongest version of you in this loop is:
- A senior engineer who can build GenAI systems end to end.
- A credible architect who understands the data platform underneath the AI layer.
- A customer-facing technical lead who can shape scope, de-risk rollouts, and drive adoption.
- A pragmatic evaluator who chooses the simplest architecture that meets reliability, governance, and business goals.

```mermaid
flowchart TD
    roleStrategy[RoleStrategy]
    mosaicAI[MosaicAIGenAI]
    fdePlaybook[FDEPlaybook]
    storyBank[BehavioralStoryBank]
    platform[LakehousePlatform]
    spark[SparkDistributedSystems]
    mlops[MLPlatformMLOps]
    cloud[CloudProdArchitecture]
    security[SecurityGovernance]
    finalSheet[FinalCheatsheet]

    roleStrategy --> mosaicAI
    roleStrategy --> fdePlaybook
    roleStrategy --> storyBank
    platform --> spark
    platform --> mlops
    mosaicAI --> mlops
    spark --> cloud
    mlops --> security
    fdePlaybook --> finalSheet
    storyBank --> finalSheet
    security --> finalSheet
```
