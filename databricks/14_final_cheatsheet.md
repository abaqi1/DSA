# Final Cheatsheet For Databricks AI FDE

## 10 Things To Sound Crisp On
- Databricks is selling a governed data plus ML plus GenAI platform, not just model endpoints.
- Start simple: retrieval-first, bounded autonomy, measurable rollout.
- RAG is usually the first enterprise customization lever; fine-tuning is more selective.
- Spark performance intuition: partitions, shuffles, skew, join strategy, lazy evaluation.
- Governance is a product requirement for enterprise AI.
- Offline evals are necessary; online feedback is decisive.
- Multi-agent systems are justified by task decomposition, not hype.
- The best AI architecture is the one a customer can operate and trust.
- Platform-native solutions win when governance and operational simplicity matter more than niche flexibility.
- Your biggest strengths are production stories, platform enablement, and stakeholder communication.

## One-Line Definitions
- `Lakehouse`: unified data architecture combining lake flexibility with warehouse reliability.
- `Delta Lake`: table/storage layer adding ACID, schema control, and reliability to open data storage.
- `Unity Catalog`: centralized governance, permissions, and lineage for data and AI assets.
- `MLflow`: experiment tracking and model lifecycle tooling.
- `Mosaic AI`: Databricks GenAI layer for building, evaluating, and serving AI applications.
- `Vector Search`: embedding-based retrieval index for RAG and semantic search.
- `Agent Evaluation`: measuring quality and safety of agentic application behavior.

## Interview Positioning
- "I build production AI systems, not just demos."
- "I care about retrieval quality, observability, and adoption as much as model choice."
- "My background fits well with FDE because I have repeatedly turned internal pain points into reusable AI-enabled platforms."

## Your Best Stories
- `Text2BDD`
  - production RAG, hybrid search, multi-agent workflow, validation, org-wide adoption
- `ONCL Buddy`
  - operational AI, trust, and impact
- `LIGO`
  - observability and productization
- `Terminal-UI-Tools MCP`
  - agent tooling abstraction
- `Dell patents`
  - deep applied ML credibility

## Strong Senior Soundbites
- "I choose the simplest architecture that can be evaluated, governed, and rolled out safely."
- "In enterprise AI, bad permissions are often a bigger production issue than bad prompts."
- "A multi-agent system is only worth it if specialization measurably beats a simpler workflow."
- "I treat prompt, retrieval, and evaluation configuration as deployable artifacts."

## Fast Trade-Off Reminders
- `RAG vs fine-tuning`
  - freshness and grounding vs behavioral adaptation
- `single agent vs multi-agent`
  - simplicity and speed vs modularity and specialization
- `batch vs streaming`
  - simpler operations vs fresher data
- `platform-native vs best-of-breed`
  - operational simplicity and governance vs edge flexibility

## Last-Minute Review Order
1. `15_master_revision_guide.md`
2. `01_role_strategy.md`
3. `06_genai_mosaic_ai.md`
4. `12_customer_fde_playbook.md`
5. `13_behavioral_story_bank.md`
6. `02_platform_lakehouse.md`
7. `03_spark_distributed_systems.md`

## Visual
```mermaid
flowchart TD
    role[RoleStrategy]
    platform[PlatformAndSpark]
    genai[GenAIAndEvals]
    customer[FDEExecution]
    stories[StoryBank]
    interview[InterviewReadiness]

    role --> interview
    platform --> interview
    genai --> interview
    customer --> interview
    stories --> interview
```
