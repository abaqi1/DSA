# GenAI On Databricks And Mosaic AI

## Synopsis
- Databricks wants GenAI applications to live inside the same governed data and ML platform as the rest of the enterprise stack.
- The core pitch is:
  - enterprise data in the lakehouse
  - governed access with Unity Catalog
  - retrieval and agent application development with Mosaic AI
  - evaluation, deployment, and serving on-platform
- For this role, you should be able to explain when this integrated approach is better than stitching together many separate vendors.

## What Mosaic AI Is Trying To Solve
- Production GenAI is rarely blocked by the LLM alone.
- The real problems are:
  - data access and freshness
  - permissions and governance
  - evaluation and debugging
  - deployment and cost control
  - integration with existing ML and data workflows
- Mosaic AI packages these concerns into a platform workflow rather than leaving them as custom glue code.

## Main Building Blocks To Know

### Vector Search
- Purpose: index embeddings over enterprise documents or records for retrieval.
- Why it matters: supports RAG with governed enterprise data.
- Talking point:
  - Better than a standalone vector database when the company already wants unified governance and platform operations.

### Agent Framework
- Purpose: define agentic or retrieval applications with clearer structure than ad hoc scripts.
- Why it matters: encourages repeatable lifecycle management, observability, and deployment.
- Talking point:
  - A framework is useful when it standardizes control flow, tooling, evaluation, and deployment. It is not useful if it hides too much or locks you into a brittle abstraction.

### Agent Evaluation
- Purpose: score responses for quality dimensions such as factuality, safety, groundedness, and task success.
- Why it matters: agent demos can look good while failing in production.
- Talking point:
  - Enterprise AI teams need both human review and automated judges; neither is sufficient alone.

### Model Serving
- Purpose: expose models or application endpoints reliably in production.
- Why it matters: production systems need scaling, auth, latency management, and observability.

### MLflow Integration
- Purpose: experiment tracking, model packaging, reproducibility, and evaluation lifecycle.
- Why it matters: keeps GenAI development from becoming untraceable prompt spaghetti.

## How A Typical Databricks RAG System Works
1. Ingest source data into the lakehouse.
2. Clean and govern it with Delta and Unity Catalog.
3. Chunk and embed relevant content.
4. Index embeddings in Vector Search.
5. At query time, retrieve relevant chunks under governed access.
6. Pass grounded context into a model or agent workflow.
7. Evaluate quality with offline evals, human review, and runtime signals.
8. Deploy through serving and monitor cost, latency, and failure modes.

## Architecture Patterns

### Pattern 1: Plain RAG
- Best when:
  - task is mostly answer generation over private knowledge
  - action-taking is limited
  - reliability matters more than autonomy
- Strengths:
  - simpler
  - easier to evaluate
  - lower latency
- Weaknesses:
  - limited ability to take actions or coordinate tools

### Pattern 2: Retrieval Agent
- Best when:
  - retrieval plus tool usage is needed
  - workflow may involve synthesis, lookup, and constrained actions
- Strengths:
  - more flexible than plain RAG
  - can coordinate external systems
- Weaknesses:
  - harder to debug
  - more expensive
  - requires tighter evaluation and guardrails

### Pattern 3: Multi-Agent Workflow
- Best when:
  - subproblems are genuinely separable
  - specialized evaluators or planners add measurable value
- Strengths:
  - modularity
  - specialization
  - clearer ownership of substeps
- Weaknesses:
  - orchestration overhead
  - more state to manage
  - more failure surfaces
- Senior point:
  - Use only when single-agent or retrieval-first designs are insufficient.

## Trade-Offs You Should Be Ready To Discuss

### Platform-Native Vs Best-Of-Breed
- Platform-native pros:
  - tighter governance
  - less integration glue
  - simpler operations
  - unified lineage and permissions
- Platform-native cons:
  - less flexibility at the edges
  - may lag best-in-class point tools in niche features

### RAG Vs Fine-Tuning
- Use RAG when:
  - knowledge changes often
  - citation and grounding matter
  - permission-aware retrieval is required
- Use fine-tuning when:
  - output style or behavior needs adaptation
  - task is repetitive and stable
  - retrieval alone cannot encode the behavior
- Senior point:
  - Retrieval and prompt discipline usually come before fine-tuning in enterprise rollouts.

### Single Agent Vs Multi-Agent
- Single agent:
  - simpler and faster
  - easier evals
- Multi-agent:
  - useful when tasks really decompose
  - dangerous when added only because it sounds advanced

## Failure Modes
- stale or low-quality retrieval corpus
- bad chunking strategy
- permissions mismatch between source data and retrieved context
- over-retrieval that floods the prompt with noise
- under-retrieval that misses key context
- tool loops and unbounded agent behavior
- evals that do not reflect real user tasks
- no fallback when retrieval confidence is weak

## Senior Talking Points
- "The most important GenAI architecture decision is often not model choice but how you govern, retrieve, and evaluate enterprise context."
- "I prefer a retrieval-first approach because it keeps knowledge fresh and auditable."
- "For agents, I want bounded autonomy, clear stop conditions, and visible traces before I trust them in production."
- "A high-performing GenAI system should be debuggable by humans. If we cannot explain why it answered the way it did, operating it becomes expensive."
- "Evaluation has to mirror the real business task, not just generic benchmark scores."

## Databricks-Specific Vocabulary To Use
- Lakehouse
- Delta Lake
- Unity Catalog
- Mosaic AI
- Vector Search
- Agent Framework
- Agent Evaluation
- Model Serving
- MLflow

## Connect To Your Experience
- `Text2BDD`
  - strong retrieval-grounded generation story
  - hybrid search and validation loops map well to retrieval agent architecture
- `ONCL Buddy`
  - strong example of operational RAG with real business value
- `LIGO`
  - use as an observability analogy for why GenAI systems need traces and runtime feedback

## Visual
```mermaid
flowchart TD
    enterpriseData[EnterpriseData]
    delta[DeltaLake]
    catalog[UnityCatalog]
    chunkEmbed[ChunkAndEmbed]
    vectorSearch[VectorSearch]
    app[AgentOrRAGApp]
    eval[AgentEvaluation]
    serving[ModelServing]

    enterpriseData --> delta
    delta --> catalog
    catalog --> chunkEmbed
    chunkEmbed --> vectorSearch
    vectorSearch --> app
    app --> eval
    eval --> serving
```
