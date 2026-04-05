# Apache Spark And Distributed Systems Fundamentals

## Synopsis
- You do not need to sound like a Spark committer.
- You do need to show that you understand how distributed data processing behaves:
  - data is partitioned
  - execution is lazy
  - shuffles are expensive
  - skew breaks performance
  - joins and caching are trade-offs, not defaults

## What Spark Is
- Spark is a distributed compute engine for large-scale data processing.
- It lets you express transformations on data while the engine plans and executes work across a cluster.
- For interview purposes, the mental model is:
  - driver coordinates
  - executors do the work
  - data is split into partitions
  - transformations build a DAG
  - actions trigger execution

## How It Works

### Driver
- Builds the logical plan and coordinates execution.

### Executors
- Run tasks on partitions of data.

### Partitions
- Units of parallelism.
- Too few:
  - underutilized cluster
- Too many:
  - overhead and scheduling cost

### Lazy Evaluation
- Transformations like `select`, `filter`, or `join` build plans.
- Actions like `count` or `write` trigger execution.
- Senior point:
  - This is why Spark can optimize across chains of transformations.

### DAG And Stages
- Spark breaks work into stages separated by shuffles.
- Narrow transformations:
  - can often stay within partition boundaries
- Wide transformations:
  - require data movement across the network

## The Most Important Performance Concept: Shuffle
- A shuffle happens when data needs to be redistributed across partitions.
- Common triggers:
  - joins
  - group by
  - distinct
  - order by
- Why it hurts:
  - network I/O
  - disk spill
  - skew amplification

## Join Strategy Intuition

### Broadcast Join
- Best when one side is small enough to send to all executors.
- Benefit:
  - avoids large shuffle on both sides

### Shuffle Join
- Needed when both sides are large.
- Cost:
  - expensive data movement

### Senior point
- The best join strategy depends on data size, cardinality, and skew, not habit.

## Data Skew
- Some keys are much heavier than others.
- Symptoms:
  - one stage straggles
  - a few tasks take much longer
  - poor cluster utilization
- Mitigations:
  - salting
  - filtering early
  - repartitioning carefully
  - changing join strategy

## Caching
- Useful when the same expensive intermediate result is reused.
- Bad when:
  - data is only used once
  - memory pressure causes spills
- Senior point:
  - Cache because profiling showed reuse, not because caching sounds fast.

## Structured Streaming High-Level View
- Spark can process incremental data continuously in micro-batches.
- Useful ideas to mention:
  - checkpointing
  - stateful operations
  - watermarking for late data

## Failure Modes
- too many wide transformations
- bad partition sizing
- joining before filtering
- skewed keys
- caching large datasets with low reuse
- confusing local notebook performance with distributed production performance

## Senior Talking Points
- "At scale, the expensive thing is usually moving data, not writing one more transformation."
- "I look for shuffles, skew, and unnecessary scans first."
- "Distributed systems tuning starts with data layout and execution behavior, not magic config changes."
- "A clean Spark design usually filters early, keeps transformations composable, and only materializes when necessary."

## Databricks Angle
- Databricks adds platform ergonomics, governance, and workflow integration around Spark, but Spark execution principles still matter.
- Even if the role is AI-heavy, understanding Spark makes you more credible when discussing data prep, batch ingestion, feature generation, and retrieval corpora construction.

## Connect To Your Experience
- You can connect Spark ideas to your existing intuition around:
  - large-scale indexing pipelines
  - observability systems
  - distributed processing trade-offs
- Be honest that Spark is a focus area you have studied deliberately for this role, then show strong conceptual clarity.

## Visual
```mermaid
flowchart TD
    driver[DriverBuildsPlan]
    partitions[PartitionedData]
    narrow[NarrowTransforms]
    shuffle[ShuffleBoundary]
    wide[WideTransforms]
    action[ActionTriggersExecution]
    executors[ExecutorsRunTasks]

    driver --> partitions
    partitions --> narrow
    narrow --> shuffle
    shuffle --> wide
    wide --> action
    action --> executors
```
