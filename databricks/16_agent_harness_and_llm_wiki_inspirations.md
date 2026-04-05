# Agent Harness And LLM Wiki Inspirations

## Why This Doc Exists
- This is a companion note for two forward-looking ideas you can talk about in interviews or use as design inspiration at a future company:
  - building a production-grade agent harness inspired by the public discussion around Claude Code's architecture
  - building a Karpathy-style persistent LLM wiki instead of relying only on classic query-time RAG
- These are useful because they show you are thinking beyond isolated prompts and toward long-lived AI systems:
  - agent runtime architecture
  - memory and context management
  - persistent knowledge systems
  - enterprise-safe operations

## Important Framing Note
- For interviews and professional conversations, do **not** center this around using leaked proprietary code.
- The safe and strong framing is:
  - you studied the publicly discussed architecture patterns of modern production agent harnesses
  - you were interested in how orchestration, context assembly, memory, guardrails, and tool use come together in a system that actually ships
  - you want to apply those lessons to build powerful but governed internal agents at your next company
- That framing is stronger anyway because it emphasizes systems thinking, not access to someone else's code.

---

## Part 1: Production-Grade Agent Harness Inspiration

### The Big Idea
- The interesting lesson from Claude Code is not hidden features or local inference hacks.
- The real lesson is what a serious autonomous agent harness looks like when it is built to operate reliably:
  - orchestration
  - context management
  - memory layers
  - tool routing
  - guardrails
  - background processing
  - observability
  - recovery and iteration loops

### How To Talk About It
- Strong version:
  - "I became interested in production-grade agent harnesses because they show how LLMs become real software systems rather than isolated chatbot calls. I studied the public architecture patterns behind tools like Claude Code to understand how context, tools, memory, and control flow need to work together in a system designed to ship."
- Weak version:
  - "I downloaded a leaked codebase."

### What An Agent Harness Actually Is
- An agent harness is the runtime system around the model.
- The model is only one component.
- The harness is what makes the system useful, safe, and scalable.

### Core Components

#### 1. Session / Conversation Orchestrator
- Owns the main control loop.
- Decides:
  - what the agent currently knows
  - which tools it can use
  - what step comes next
  - when to stop, retry, escalate, or ask for clarification
- Senior talking point:
  - "The harness is the control plane for the agent."

#### 2. Context Assembly Layer
- Builds the prompt window from multiple sources:
  - user request
  - recent conversation state
  - repo or workspace context
  - tool results
  - memory summaries
  - system policies
- This is where real context engineering lives.
- Senior talking point:
  - "Context quality usually matters more than prompt cleverness."

#### 3. Tooling Layer
- Exposes actions in structured, permissioned ways:
  - shell
  - file edit
  - search
  - browser
  - API calls
  - database lookups
  - git operations
- Good tool design means:
  - narrow schemas
  - predictable behavior
  - clear error surfaces
  - auditability

#### 4. Memory Layer
- Usually split into:
  - short-term working memory
  - persistent summaries
  - retrieval memory
  - task / user preferences
- Background consolidation is often the hidden superpower:
  - compress conversation history
  - extract reusable learnings
  - preserve task continuity without bloating context windows

#### 5. Evaluator / Guardrail Layer
- Checks:
  - policy violations
  - bad tool choices
  - low-confidence results
  - formatting or schema failures
  - hallucination risk in sensitive workflows
- This is where production discipline beats demo quality.

#### 6. Background Agents Or Maintenance Loops
- These are not always visible to the user.
- Useful for:
  - memory consolidation
  - long-running tasks
  - index refresh
  - follow-up planning
  - environment monitoring
- This is the architectural idea behind "always-on" helpers.

#### 7. Observability And Recovery
- Traces
- logs
- action history
- retries
- checkpointing
- resumability
- Senior talking point:
  - "If I cannot explain what the agent did, I cannot operate it in production."

### A Good Mental Model
- Input comes in.
- Harness builds context.
- Model decides between respond vs tool.
- Tool results flow back in.
- Evaluator checks quality and safety.
- Memory updates.
- System either stops, asks a question, retries, or schedules follow-up work.

### Tech Stack Pointers
- Languages:
  - TypeScript for developer-tooling ecosystems
  - Python for rapid ML and agent experimentation
- Model access:
  - OpenAI-compatible APIs
  - local inference for cost/privacy experiments
- Orchestration:
  - custom loop
  - LangGraph
  - OpenAI Agents SDK
  - MCP for tool surfaces
- Memory:
  - SQLite / Postgres
  - vector store if needed
  - summary files / state snapshots
- Safety and ops:
  - tracing
  - structured logs
  - sandboxes
  - approval gates
  - retry policies
- Product surfaces:
  - terminal agent
  - IDE integration
  - chat UI
  - background worker

### What Makes A Harness Powerful
- bounded autonomy
- great tool design
- context layering
- resumability
- memory that compounds
- strong observability
- explicit safety boundaries

### Common Failure Modes
- giant monolithic prompt with no state discipline
- over-broad tools
- no memory compaction
- no approval or permission boundaries
- no tracing
- tool loops and runaway behavior
- hidden background jobs that mutate state unpredictably

### How This Maps To Your Existing Experience
- `Text2BDD`
  - orchestrator, search, generator, fixer
- `Terminal-UI-Tools MCP`
  - tool surface design for agent execution
- `ONCL Buddy`
  - multi-step operational reasoning
- `skill_notes/agents_course_consolidated_notes.md`
  - strong grounding in orchestration patterns, tools, guardrails, and tracing

### Best Senior Talking Points
- "The model is not the system; the harness is the system."
- "Production agent quality comes from context management, tool boundaries, and evaluation, not just better prompting."
- "Memory should be treated like state management, not magic."
- "I want an agent that is inspectable, interruptible, and resumable."

---

## Part 2: Karpathy-Style LLM Wiki

### The Big Idea
- Classic RAG retrieves raw chunks at query time and synthesizes answers on demand.
- A persistent LLM wiki adds a middle layer:
  - raw sources remain the source of truth
  - the LLM continuously compiles them into a living wiki
  - the wiki becomes the working knowledge layer
- This means knowledge is not re-derived from scratch on every question.

### The Core Difference From Classic RAG
- Classic RAG:
  - retrieve relevant chunks every time
  - synthesize from scratch every time
  - little accumulation
- LLM wiki:
  - synthesize once
  - update incrementally
  - maintain cross-links
  - flag contradictions
  - let knowledge compound over time

### The Three Layers

#### 1. Raw Sources
- immutable source documents
- meeting notes
- articles
- transcripts
- specs
- data exports
- images if useful

#### 2. The Wiki
- markdown pages the LLM owns and maintains
- examples:
  - concept pages
  - entity pages
  - topic summaries
  - comparisons
  - open questions
  - synthesis pages

#### 3. The Schema
- the instruction layer that tells the LLM how to maintain the wiki
- examples:
  - page naming conventions
  - how ingest works
  - how links are formed
  - when to create a new page
  - how to log updates
  - how to answer and file new findings

### Core Operations

#### Ingest
- add a new source
- have the LLM:
  - summarize it
  - create or update relevant pages
  - add cross-links
  - log what changed
- This is not just indexing.
- This is knowledge compilation.

#### Query
- ask questions against the wiki, not just raw docs
- the LLM reads the relevant synthesized pages first
- a good answer can then be written back into the wiki as a new page

#### Lint
- periodically inspect the wiki for:
  - contradictions
  - stale claims
  - orphan pages
  - missing concept pages
  - gaps worth researching

### Why This Pattern Is Powerful
- Maintenance is the part humans hate.
- Cross-linking, updating, and reconciling pages is exactly the kind of repetitive cognition LLMs are good at.
- This turns the knowledge base into a compounding artifact rather than a static upload folder.

### Tech Stack Pointers
- Storage:
  - git repo of markdown files
  - local folders for raw and wiki layers
- Wiki browser:
  - Obsidian
- Search:
  - index.md at small scale
  - `qmd` or simple local search at larger scale
- Logging:
  - `log.md`
  - append-only ingest / query / lint history
- Metadata:
  - YAML frontmatter
  - Dataview if using Obsidian
- Optional outputs:
  - markdown notes
  - comparison tables
  - Marp slides
  - charts

### Enterprise Version Of This Idea
- This is not only a personal knowledge base idea.
- In a company, the same pattern could power:
  - internal wiki maintenance
  - customer intelligence
  - due diligence research
  - competitive analysis
  - project memory
  - meeting and decision synthesis
- Strong framing:
  - "Instead of querying raw enterprise content every time, we can maintain a persistent synthesized knowledge layer that compounds over time and remains governed."

### Common Failure Modes
- wiki becomes too noisy
- poor schema discipline
- no source citations
- stale pages after new ingests
- no clear separation between source truth and synthesized pages
- too much unsupervised ingestion in sensitive domains

### How This Maps To Your Existing Experience
- `Text2BDD`
  - already has the ingredients:
    - parsing
    - embedding
    - retrieval
    - synthesis
    - updating shared knowledge structures
- `skill_notes/llm_engineering_course_notes.md`
  - supports your ability to talk about RAG vs more persistent compiled knowledge layers
- `skill_notes/agents_course_consolidated_notes.md`
  - supports your framing around context engineering, tools, and long-lived agent systems

### Best Senior Talking Points
- "Classic RAG rediscovers knowledge at query time; a persistent wiki compiles knowledge into an artifact that gets better over time."
- "The wiki becomes the working memory of the organization."
- "The hard part is not page creation; it is maintaining coherence, links, contradictions, and freshness. That is where LLMs create leverage."
- "A persistent knowledge layer is especially useful when the same synthesis questions come up repeatedly."

---

## Part 3: How The Two Ideas Fit Together

### Combined System
- The agent harness is the runtime brain.
- The LLM wiki is the persistent memory and knowledge artifact.
- Together they form a stronger enterprise AI system:
  - harness handles orchestration, tools, and interaction
  - wiki handles accumulation, synthesis, and knowledge continuity

### Example Combined Flow
1. New source arrives.
2. Background ingest agent reads it.
3. Wiki pages are updated.
4. Index and log are refreshed.
5. User asks a question.
6. Agent first reads the wiki.
7. If needed, it drills into raw sources or external tools.
8. Answer is returned with citations.
9. Useful new synthesis is written back into the wiki.

### Why This Is Strong At A New Company
- It shows you are thinking beyond "chat with docs."
- It shows you understand:
  - persistent artifacts
  - enterprise memory
  - operational agent design
  - maintainability
  - governance
- This is exactly the kind of systems thinking that separates AI engineering from prompt tinkering.

## Interview-Safe One-Minute Positioning
- "One area I’ve been especially interested in is the difference between demo agents and production agent harnesses. I’ve been studying how strong systems handle orchestration, context assembly, memory, guardrails, and tools as one runtime. In parallel, I’m also interested in moving beyond classic RAG toward persistent knowledge systems, inspired by the idea of an LLM-maintained wiki that continuously compiles and updates knowledge over time. Put together, those two ideas point toward agents that are not only powerful in the moment, but also improve as durable organizational systems."

## Deeper Reads
- `15_master_revision_guide.md`
- `06_genai_mosaic_ai.md`
- `07_agentic_systems.md`
- `08_evals_optimization.md`
- `10_cloud_prod_architecture.md`
- `11_security_governance.md`
- `skill_notes/agents_course_consolidated_notes.md`
- `skill_notes/llm_engineering_course_notes.md`

## Visual
```mermaid
flowchart TD
    raw[RawSources]
    wiki[PersistentLLMWiki]
    harness[AgentHarness]
    tools[ToolLayer]
    eval[GuardrailsAndEvals]
    answer[UserAnswer]
    log[IndexAndLog]

    raw --> wiki
    wiki --> harness
    harness --> tools
    tools --> eval
    eval --> answer
    answer --> wiki
    wiki --> log
```
