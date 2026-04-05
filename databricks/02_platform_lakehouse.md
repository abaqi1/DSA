# Databricks Platform Basics: Lakehouse, Delta, Unity Catalog

## Synopsis
- Databricks' core value is unifying data engineering, analytics, ML, and GenAI on a single governed platform.
- The lakehouse combines:
  - data lake flexibility
  - warehouse-style reliability and governance
- The platform concepts you should be fluent in are:
  - `Lakehouse`
  - `Delta Lake`
  - `Unity Catalog`
  - `Jobs / Workflows`
  - `Serving`
  - `MLflow`
  - `Mosaic AI`

## What The Lakehouse Is
- Traditional data lake:
  - flexible storage
  - cheap and scalable
  - weak governance and reliability by default
- Traditional warehouse:
  - strong performance and management
  - often less flexible for raw and ML-heavy workloads
- Lakehouse:
  - open storage plus table reliability features
  - supports BI, ETL, ML, and AI from shared governed data

## Delta Lake
- Delta Lake is the storage layer that adds database-like guarantees on top of open storage.
- Core ideas:
  - ACID transactions
  - schema enforcement and evolution
  - time travel
  - reliable batch and streaming behavior
- Senior talking point:
  - Delta matters because AI systems are only as trustworthy as the data lifecycle beneath them.

## Unity Catalog
- Unity Catalog is the governance layer for data and AI assets.
- It centralizes:
  - permissions
  - lineage
  - discovery
  - auditability
- Why it matters for GenAI:
  - retrieval must respect the same access rules as source data
  - models, endpoints, tables, and files need consistent governance

## Jobs And Workflows
- Used to operationalize notebooks, pipelines, model tasks, and scheduled processing.
- Talking point:
  - production success depends less on whether you can build a notebook and more on whether you can operationalize the full workflow reliably.

## Model Serving
- Lets teams deploy models or AI application endpoints with production behavior:
  - scaling
  - auth
  - endpoint lifecycle
  - monitoring

## Why This Platform Story Matters For AI FDE
- Databricks is not pitching an isolated LLM app builder.
- It is pitching an enterprise system where:
  - data is governed
  - pipelines are operationalized
  - models are tracked
  - GenAI apps are evaluated and served
- Your answers should reflect that integrated worldview.

## Common Architecture Patterns

### Pattern 1: Governed Analytics To ML To GenAI
- raw data lands in the lakehouse
- data is transformed and governed
- features, datasets, and documents become available to ML and GenAI teams
- applications and models are served from the same platform

### Pattern 2: Enterprise RAG On The Lakehouse
- ingest enterprise documents
- clean and permission them
- chunk, embed, and index
- retrieve under governance
- answer or act through an app endpoint

### Pattern 3: Feedback Loop Back Into The Platform
- runtime usage, quality signals, and human feedback flow back into evaluation and iteration

## Trade-Offs

### Unified Platform Vs Separate Tools
- Unified platform pros:
  - fewer integration seams
  - simpler governance
  - better lineage
  - lower operational sprawl
- Unified platform cons:
  - less freedom to swap every component
  - may not be perfect for every niche requirement

### Open Data Lake Vs Managed Tables
- Open lake alone:
  - flexible
  - easy to become messy
- Delta-managed tables:
  - more reliable
  - better for production reasoning

## Failure Modes
- weak schema discipline
- unclear ownership of source truth
- governance applied late instead of early
- retrieval pipeline that bypasses source permissions
- treating notebooks as production systems without workflow hardening

## Senior Talking Points
- "I like platforms that reduce accidental complexity around permissions, lineage, and deployment."
- "A lakehouse is compelling when it lets analytics, ML, and GenAI share the same governed data foundation."
- "For enterprise AI, the retrieval path has to inherit the same governance posture as the storage path."

## Connect To Your Experience
- `Text2BDD` maps to governed enterprise retrieval and operational AI workflows.
- `LIGO` maps to observability and platform usage.
- `Bloomberg framework work` maps to the idea of reusable internal platform primitives.

## Visual
```mermaid
flowchart TD
    raw[RawData]
    delta[DeltaLakeTables]
    catalog[UnityCatalog]
    pipelines[JobsAndPipelines]
    ml[MLAndMLflow]
    genai[MosaicAIApps]
    serving[ServingEndpoints]

    raw --> delta
    delta --> catalog
    catalog --> pipelines
    pipelines --> ml
    pipelines --> genai
    ml --> serving
    genai --> serving
```
