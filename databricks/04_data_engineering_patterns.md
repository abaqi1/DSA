# Data Engineering Patterns For AI Systems

## Synopsis
- Great AI applications are downstream of boring but essential data engineering.
- The key patterns to know are:
  - batch and streaming pipelines
  - medallion architecture
  - data quality and schema control
  - incremental processing
  - pipeline reliability and backfills

## Why This Matters For AI FDE
- RAG corpora, feature sets, event logs, evaluation datasets, and feedback loops all depend on good data engineering.
- If the data pipeline is sloppy:
  - retrieval quality drops
  - evaluations drift
  - user trust erodes

## Medallion Architecture

### Bronze
- raw ingested data
- minimal transformation
- keep fidelity

### Silver
- cleaned, standardized, deduplicated, joined
- better for downstream processing

### Gold
- curated business-ready datasets
- optimized for analytics, ML features, dashboards, or application-specific retrieval views

## Batch Vs Streaming

### Batch
- simpler
- easier to backfill and reason about
- often enough for many AI use cases

### Streaming
- needed when freshness matters
- more complex operationally
- requires checkpointing, late data handling, and stronger monitoring

### Senior point
- Do not choose streaming just because real-time sounds modern.

## Incremental Processing
- Recompute only what changed rather than the full corpus.
- Useful for:
  - embeddings refresh
  - retraining windows
  - daily evaluation set updates
- Trade-off:
  - more state tracking complexity

## Data Quality Concepts
- schema enforcement
- null handling
- deduplication
- primary key discipline
- freshness checks
- lineage

## Pipeline Reliability Patterns
- idempotent writes
- checkpointing
- retries with bounded semantics
- dead-letter or quarantine paths
- backfill strategy
- alerting on freshness and volume anomalies

## GenAI-Specific Data Patterns

### Retrieval Corpus Pipeline
- ingest documents
- normalize and permission them
- chunk
- embed
- index
- re-index on meaningful content change

### Feedback Data Pipeline
- collect user feedback and failure cases
- label and triage them
- feed into evals, prompt updates, or dataset refinement

### Tool / Action Logging
- record input, decision, tool result, and final output
- needed for debugging and auditability

## Failure Modes
- stale embeddings after source updates
- ungoverned document ingestion
- duplicated chunks or conflicting versions
- lack of lineage between source records and retrieved chunks
- streaming complexity with no real freshness need

## Senior Talking Points
- "The data pipeline is the hidden product behind every AI product."
- "I care a lot about freshness, lineage, and incremental update strategy because those directly affect retrieval quality."
- "Backfills and reprocessing plans are part of the architecture, not cleanup work."

## Databricks Angle
- Databricks is strong when the same platform supports ETL, streaming, governed tables, ML, and GenAI pipelines.
- That is useful for AI because the retrieval and evaluation assets can evolve with the rest of the data stack instead of living as a disconnected side system.

## Connect To Your Experience
- `Text2BDD`
  - ingestion, parsing, enriching, embedding, and indexing pipeline
- `LIGO`
  - observability and historical trend data
- `Dell dashboards and anomaly tooling`
  - data processing tied to operational outcomes

## Visual
```mermaid
flowchart TD
    bronze[BronzeRaw]
    silver[SilverCleaned]
    gold[GoldCurated]
    embeddings[EmbeddingsAndIndexes]
    app[AIApplication]
    feedback[FeedbackAndEvals]

    bronze --> silver
    silver --> gold
    gold --> embeddings
    embeddings --> app
    app --> feedback
    feedback --> gold
```
