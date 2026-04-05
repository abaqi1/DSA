# Security, Governance, And Enterprise Readiness

## Synopsis
- Enterprise AI fails fast when it ignores governance.
- The main categories to discuss are:
  - identity and permissions
  - data boundaries
  - PII and sensitive content
  - lineage and auditability
  - safe tool access
  - human oversight where risk is high

## Security Questions To Always Ask
- What data can this system read?
- What actions can it take?
- What should be logged?
- What must never leave the boundary?
- Who can see retrieved context and outputs?

## Governance Principles

### Least Privilege
- give users, services, and tools only the access they need

### Lineage
- know where the answer came from
- know which data and configuration produced it

### Auditability
- record access, actions, outputs, and changes

### Segmentation
- do not mix data across tenants, business domains, or permission scopes

## AI-Specific Security Concerns
- prompt injection through retrieved content
- exfiltration via tools or over-broad outputs
- unsafe action execution
- secret leakage in prompts, logs, or traces
- model misuse on sensitive data

## Retrieval Security
- permission-aware indexing and retrieval
- chunk-level or document-level access inheritance
- avoid retrieval systems that bypass source-of-truth access controls

## Tool Security
- narrow tool schemas
- require explicit parameters
- avoid broad free-form execution when not necessary
- log every action and result

## Human-In-The-Loop
- useful when:
  - consequences are high
  - action execution affects real systems
  - regulatory or contractual controls require review

## Trade-Offs

### Convenience Vs Control
- broad access speeds prototyping
- narrow access preserves trust and reduces blast radius

### Full Automation Vs Assisted Workflows
- full automation may reduce labor
- assisted workflows may be the only safe option initially

## Failure Modes
- indexing sensitive content without proper scope control
- using logs or traces that accidentally store secrets
- allowing agents to execute powerful tools without approval
- weak separation between environments
- missing audit trails for retrieval and action paths

## Senior Talking Points
- "Security and governance are part of product correctness for enterprise AI."
- "A retrieval system that ignores permissions is not a retrieval system I would ship."
- "I like to start with read-only copilots, then add controlled actions after trust is earned."
- "The safest architecture is often the one with the clearest boundaries and simplest runtime permissions."

## Databricks Angle
- Unity Catalog is important here because governance should span tables, files, models, and AI assets.
- Use Databricks language around governed access, lineage, and auditability.

## Connect To Your Experience
- `Bloomberg enterprise environment`
  - good credibility for working in controlled, high-trust settings
- `Text2BDD` and internal tooling
  - useful to talk about platform access boundaries and safe enablement

## Visual
```mermaid
flowchart TD
    user[AuthorizedUser]
    policy[PolicyAndPermissions]
    data[GovernedData]
    retrieval[PermissionAwareRetrieval]
    agent[AgentOrApp]
    tools[BoundedTools]
    audit[AuditAndLineage]

    user --> policy
    policy --> data
    data --> retrieval
    retrieval --> agent
    agent --> tools
    retrieval --> audit
    agent --> audit
    tools --> audit
```
