# Enterprise AI Agentic Architecture: Deep Dive — Part 2

> Continuation from Part 1 (Sections 1–4). This document covers Sections 5–9.

---

# Section 5: Architecture Approaches — Pros and Cons

---

## 5.1 ELI5

Should we build:
- **One big building** with every room inside (Monolith)?
- **A campus of small buildings** that talk to each other by mail (Microservices)?
- **A factory assembly line** where each station does one thing and passes it on (Event-Driven)?
- **A magic building** that only appears when someone walks in and vanishes when they leave (Serverless)?

Each design makes some things easy and other things hard. The buildings aren't just about the agent "brain" — they're about the entire system: APIs, tools, databases, security, and observability.

---

## 5.2 Architecture Landscape

### 5.2.1 High-Level Decision Matrix

| Architecture | Build Speed | Scalability | Operational Cost | Debugging | Best For |
|---|---|---|---|---|---|
| **Monolith** | ⚡ Fast | 🟡 Limited | 🟢 Low initially | 🟢 Easy | MVP, <5 users, proof of concept |
| **Modular Monolith** | ⚡ Fast | 🟡 Moderate | 🟢 Low | 🟢 Easy | Early-stage product, small team |
| **Microservices** | 🔴 Slow | 🟢 Excellent | 🔴 High | 🔴 Hard | Large org, multiple teams, 100+ users |
| **Event-Driven** | 🟡 Moderate | 🟢 Excellent | 🟡 Moderate | 🟡 Moderate | Reactive workflows, real-time |
| **Serverless** | ⚡ Fast | 🟢 Excellent (auto) | 🟢 Pay-per-use | 🔴 Hard | Bursty workloads, cost-sensitive |
| **Hybrid (Recommended)** | 🟡 Moderate | 🟢 Excellent | 🟡 Moderate | 🟡 Moderate | Enterprise production systems |

---

## 5.3 Approach A: Monolithic Architecture

### Architecture Diagram

```mermaid
graph TB
    subgraph "Single Application Process"
        API[API Layer<br/>FastAPI Routes]
        AGENT[Agent Engine<br/>LangGraph Runner]
        TOOLS[Tool Executor<br/>Jira, GitHub, Slack wrappers]
        MEM[Memory Manager<br/>Vector + Graph queries]
        SEC[Security Layer<br/>Auth, guardrails, PII]
        DB[(PostgreSQL + pgvector)]
    end
    
    CLIENT[Clients<br/>Slack, Web, API] --> API
    API --> SEC --> AGENT
    AGENT --> TOOLS
    AGENT --> MEM
    MEM --> DB
    TOOLS --> EXT[External APIs]
```

### Deep Analysis

**Pros**:
- **Simplest to build**: One codebase, one deployment, one database
- **Easiest to debug**: Stack traces are linear; no network hops to trace
- **No inter-service communication overhead**: Function calls instead of HTTP/gRPC
- **Fast iteration**: Change anything, redeploy everything
- **Shared memory**: Agent state, tool results, and knowledge are all in-process

**Cons**:
- **Scaling ceiling**: Can only scale vertically (bigger machine) or by cloning the entire application horizontally
- **Single point of failure**: If the agent engine has a memory leak, the entire API goes down
- **Deploy blast radius**: A prompt change requires redeploying the entire application
- **Technology coupling**: Entire system must use the same language, runtime, and dependency set
- **Team bottleneck**: Multiple developers working on one codebase causes merge conflicts and coordination overhead

**When to Use**:
- Proof of concept or MVP phase (Month 1–2)
- Team of 1–3 developers
- < 10 concurrent users
- Single-tenant (one team or project)

**When to Abandon**:
- When you need independent scaling of components (tool execution vs. LLM calls)
- When deployment frequency differs across components (prompts change daily, tools change weekly)
- When multiple teams need to own different subsystems

---

## 5.4 Approach B: Modular Monolith (Stepping Stone)

### Architecture Diagram

```mermaid
graph TB
    subgraph "Single Process — Modular Boundaries"
        API[API Module]
        
        subgraph "Agent Module"
            ORCH[Orchestrator]
            PLAN[Planner]
            EXEC[Executor]
        end
        
        subgraph "Tool Module"
            T_JIRA[Jira Adapter]
            T_GH[GitHub Adapter]
            T_SLACK[Slack Adapter]
        end
        
        subgraph "Memory Module"
            VEC[Vector Store Client]
            GRAPH[Graph Store Client]
            CACHE[Cache Client]
        end
        
        subgraph "Security Module"
            AUTH[Auth Middleware]
            GUARD[Guardrails]
            PII[PII Scrubber]
        end
    end
    
    API --> AUTH
    AUTH --> ORCH
    ORCH --> PLAN --> EXEC
    EXEC --> T_JIRA & T_GH & T_SLACK
    ORCH --> VEC & GRAPH & CACHE
    EXEC --> GUARD
```

**Key Distinction from Monolith**: Internal module boundaries enforce separation of concerns via well-defined interfaces. Each module has its own directory, its own models, and communicates via typed function calls — **not** by importing internal classes from other modules.

**Pros**:
- All monolith advantages (simple deployment, debugging)
- **Enforced boundaries** prepare for future microservice extraction
- Each module can be tested independently with mocked interfaces
- Easier to onboard new developers (clear ownership per module)

**Cons**:
- Still a single deployment unit (single blast radius)
- Still requires vertical scaling
- Discipline required to maintain module boundaries (easy to "cheat" and import across boundaries)

**When to Use**:
- Early product with a clear path to microservices (Month 2–4)
- Team of 3–6 developers
- You want monolith simplicity now, but know you'll need to scale later

> [!TIP]
> **The Modular Monolith is the best starting point for most enterprise agent projects.** It gives you the speed of a monolith with the clean boundaries you'll need when you eventually extract microservices. Start here unless you have a team of 10+ engineers from Day 1.

---

## 5.5 Approach C: Microservices Architecture

### Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        SL[Slack Bot]
        WEB[Web Dashboard]
        WH[Webhook Receiver]
    end
    
    subgraph "API Gateway"
        GW[Kong / Envoy]
        AUTH[Auth Service<br/>OAuth + RBAC]
    end
    
    subgraph "Agent Services"
        ORCH[Agent Orchestrator<br/>LangGraph + Temporal]
        ROUTER[Model Router<br/>LiteLLM]
    end
    
    subgraph "Tool Services"
        T_JIRA[Jira Integration Service]
        T_GH[GitHub Integration Service]
        T_SLACK[Slack Integration Service]
        T_CONF[Confluence Integration Service]
        T_DD[Datadog Integration Service]
    end
    
    subgraph "Data Services"
        MEM_SVC[Memory Service<br/>Vector + Episodic]
        KG_SVC[Knowledge Graph Service<br/>Neo4j]
        CACHE_SVC[Cache Service<br/>Redis]
    end
    
    subgraph "Security Services"
        GUARD[Guardrail Service]
        PII_SVC[PII Scrubbing Service]
    end
    
    subgraph "Observability"
        TRACE[Tracing Service]
        METRICS[Metrics Collector]
    end
    
    SL & WEB & WH --> GW
    GW --> AUTH --> ORCH
    ORCH --> ROUTER
    ORCH --> T_JIRA & T_GH & T_SLACK & T_CONF & T_DD
    ORCH --> MEM_SVC & KG_SVC & CACHE_SVC
    ORCH --> GUARD & PII_SVC
    ORCH & T_JIRA & T_GH --> TRACE & METRICS
```

### Deep Analysis

**Pros**:
- **Independent scaling**: Scale tool services separately from agent orchestration. If Jira calls spike, scale only the Jira service.
- **Independent deployment**: Update the Jira integration without touching the agent or knowledge graph.
- **Technology heterogeneity**: Agent orchestrator in Python, tool integrations in Go (for performance), dashboard in TypeScript.
- **Fault isolation**: Jira service crashing doesn't take down the GitHub service or the agent.
- **Team ownership**: Team A owns Agent Orchestration, Team B owns Integrations, Team C owns Knowledge Graph.

**Cons**:
- **Distributed systems complexity**: Network partitions, eventual consistency, distributed tracing required.
- **Operational overhead**: Each service needs its own CI/CD pipeline, monitoring, logging, and alerting.
- **Latency overhead**: Every inter-service call adds 1-10ms network latency. An agent loop with 10 tool calls adds up.
- **Data consistency challenges**: Knowledge graph, vector DB, and relational DB can be temporarily inconsistent.
- **Debugging difficulty**: A single user request touches 5-10 services. Requires distributed tracing (OpenTelemetry) to follow the flow.

**When to Use**:
- Production system with 100+ users across multiple teams
- Engineering team of 8+ developers who need independent ownership
- Different scaling characteristics per component (bursty tool calls vs. steady LLM traffic)
- Regulatory requirements for service-level isolation (e.g., PII service runs in its own compliance boundary)

**Critical Implementation Details**:

1. **Service Communication**: Use **gRPC** for synchronous inter-service calls (fast, typed contracts). Use **message queues** (Kafka, RabbitMQ) for asynchronous events.

2. **Service Mesh**: Deploy Istio or Linkerd for mTLS, automatic retries, circuit breaking, and observability without modifying application code.

3. **API Contracts**: Every service publishes an OpenAPI/gRPC schema. Breaking changes require versioned endpoints (v1/v2).

4. **Distributed Transaction Patterns**:
   | Pattern | Use Case | Example |
   |---|---|---|
   | **Saga** | Multi-step operations that may fail mid-way | Creating a Jira ticket → linking to PR → notifying Slack (if Slack fails, compensate) |
   | **Outbox** | Ensure database writes and event publishing are atomic | Agent writes decision to DB and publishes event in same transaction |
   | **Idempotency Keys** | Handle retries without side effects | Jira ticket creation with idempotency key prevents duplicates |

---

## 5.6 Approach D: Event-Driven Architecture

### Architecture Diagram

```mermaid
graph TB
    subgraph "Event Sources"
        JS[Jira Webhooks]
        GHS[GitHub Webhooks]
        SLS[Slack Events]
        CRS[Cron Scheduler]
    end
    
    subgraph "Event Bus (Kafka / EventBridge)"
        EB[Event Stream<br/>Topics: jira.*, github.*, agent.*]
    end
    
    subgraph "Event Processors"
        ING[Ingestion Processor<br/>Normalize events → Knowledge Graph]
        TRIG[Trigger Evaluator<br/>Should agent be activated?]
        AGENT[Agent Processor<br/>Run agent workflow]
        NOTIF[Notification Processor<br/>Deliver results to users]
    end
    
    subgraph "State Store"
        KG[(Knowledge Graph)]
        VDB[(Vector DB)]
        PG[(PostgreSQL)]
    end
    
    JS & GHS & SLS & CRS --> EB
    EB --> ING --> KG & VDB
    EB --> TRIG
    TRIG -->|activate| AGENT
    AGENT --> EB
    EB --> NOTIF
    AGENT --> PG
```

### Deep Analysis

**Pros**:
- **Highly reactive**: Agent responds to real-time events (ticket created, PR merged, build failed) without polling
- **Natural decoupling**: Producers and consumers don't know about each other; new capabilities are added by adding new consumers
- **Event sourcing**: Complete audit trail by design — every event is persisted
- **Scalability**: Each consumer group scales independently based on event volume
- **Enables proactive agency**: Agent can detect patterns and intervene before users ask (e.g., "Sprint 42 has 3 blocked tickets — notifying Scrum Master")

**Cons**:
- **Eventual consistency**: There's always a delay between an event occurring and the Knowledge Graph being updated
- **Event ordering**: Crucial for correctness — what if "ticket closed" arrives before "ticket created"?
- **Debugging complexity**: Events are asynchronous; tracing a flow requires correlating events by correlation IDs
- **Schema evolution**: Changing event formats requires careful versioning to avoid breaking consumers
- **Testing difficulty**: End-to-end tests require event bus infrastructure; harder to run locally

**When to Use**:
- When proactive agent behavior is a core requirement
- When real-time responsiveness to enterprise events (Jira, GitHub, CI/CD) is critical
- When you need a complete, auditable event history
- When the system needs to integrate many data sources with different update frequencies

**Production Detail: Event Schema Design**

Every event MUST have a standardized envelope:

```
EventEnvelope:
  event_id:        UUID (unique, idempotent)
  event_type:      "jira.ticket.created" | "github.pr.merged" | ...
  source:          "jira-webhook-handler"
  timestamp:       ISO-8601 with timezone
  correlation_id:  UUID (links related events across the flow)
  actor:           { user_id, email, role }
  payload:         { ... event-specific data ... }
  metadata:        { schema_version: "1.2", environment: "prod" }
```

---

## 5.7 Approach E: Serverless Architecture

### Architecture Diagram

```mermaid
graph TB
    subgraph "Entry Points"
        APIGW[API Gateway<br/>AWS API Gateway / Cloud Run]
        EVENTS[Event Sources<br/>EventBridge / Cloud Events]
    end
    
    subgraph "Serverless Functions"
        FN1[Request Handler<br/>Lambda / Cloud Function]
        FN2[Agent Step Executor<br/>Lambda w/ 15min timeout]
        FN3[Tool Caller<br/>Lambda per tool]
        FN4[Guardrail Checker<br/>Lambda]
    end
    
    subgraph "Orchestration"
        SF[Step Functions / Cloud Workflows<br/>Manages agent loop as state machine]
    end
    
    subgraph "Managed Services"
        DB[(Aurora Serverless / Cloud SQL)]
        VDB[(Pinecone Serverless)]
        CACHE[(ElastiCache / Momento)]
        S3[(S3 / GCS)]
    end
    
    APIGW --> FN1 --> SF
    EVENTS --> SF
    SF --> FN2 & FN3 & FN4
    FN2 & FN3 --> DB & VDB & CACHE
```

### Deep Analysis

**Pros**:
- **Zero idle cost**: Pay only when agent is executing — no running servers when no one's using it
- **Automatic scaling**: Handles spikes (Monday morning sprint review rush) without capacity planning
- **No server management**: No patching, no OS updates, no capacity planning
- **Fast deployment**: Deploy individual functions without affecting others

**Cons**:
- **Cold start latency**: First invocation after idle period can add 1-10 seconds, terrible for real-time chat
- **Execution time limits**: Lambda = 15 minutes max. Agent loops for complex analysis can exceed this.
- **State management**: Functions are stateless. All state must live in external stores (DynamoDB, Redis).
- **Vendor lock-in**: Heavy reliance on AWS Step Functions / GCP Workflows ties architecture to a cloud provider
- **Debugging**: Cloud debugging is harder than local debugging. CloudWatch logs are less ergonomic than local logs.
- **Cost unpredictability**: At high volume, per-invocation pricing can exceed dedicated infrastructure costs

**When to Use**:
- Small team that can't operate infrastructure
- Highly variable workload (quiet on weekends, busy on Monday mornings)
- Cost-sensitive deployments where idle cost must be near zero
- Simple agent workflows (< 15 minutes execution time)

**When to Avoid**:
- High-volume, sustained workloads (cost exceeds dedicated compute)
- Agent workflows that run > 15 minutes
- When cold start latency is unacceptable for your UX

---

## 5.8 Approach F: Hybrid Architecture (RECOMMENDED)

### The Recommended Enterprise Architecture

Combine the strengths of multiple approaches based on component characteristics:

```mermaid
graph TB
    subgraph "Always-On Services (Microservices/Containers)"
        API[API Gateway Pods]
        ORCH[Agent Orchestrator<br/>LangGraph + Temporal Workers]
        KG_SVC[Knowledge Graph Service]
        AUTH_SVC[Auth + Guardrails Service]
    end
    
    subgraph "Event-Driven Layer"
        KAFKA[Kafka / EventBridge]
        ING[Ingestion Workers<br/>Process webhooks → KG updates]
        REACT_W[Reactive Agent Workers<br/>Proactive analysis on events]
    end
    
    subgraph "Burst/Batch Layer (Serverless)"
        FN_REPORT[Report Generator<br/>Lambda / Cloud Run Job]
        FN_EMBED[Embedding Generator<br/>Batch embed new documents]
        FN_EVAL[Eval Runner<br/>Run golden dataset tests]
    end
    
    subgraph "Managed Data Layer"
        NEO[(Neo4j Aura<br/>Knowledge Graph)]
        QDR[(Qdrant Cloud<br/>Vector DB)]
        PG[(RDS PostgreSQL<br/>Relational)]
        REDIS[(ElastiCache Redis<br/>Cache + Sessions)]
    end
    
    API --> AUTH_SVC --> ORCH
    ORCH --> KG_SVC
    ORCH --> QDR & PG & REDIS
    
    KAFKA --> ING --> NEO & QDR
    KAFKA --> REACT_W --> ORCH
    
    FN_REPORT --> QDR & NEO
    FN_EMBED --> QDR
    FN_EVAL --> PG
```

### Component Placement Rationale

| Component | Deployment Style | Reasoning |
|---|---|---|
| **API Gateway** | Always-on containers | Must be available 24/7 with low latency for Slack/Web clients |
| **Agent Orchestrator** | Always-on containers (via Temporal workers) | Core processing path; needs persistent connections, warm LLM connections, no cold starts |
| **Knowledge Graph Service** | Always-on containers | Stateful connections to Neo4j; complex query patterns; needs warm caches |
| **Auth + Guardrails** | Always-on containers | Security layer MUST have zero additional latency or cold-start risk |
| **Event Ingestion Workers** | Event-driven (Kafka consumers) | React to external webhooks; scale with event volume; natural event consumer pattern |
| **Proactive Analysis** | Event-driven | Triggered by event patterns (3 tickets blocked → trigger analysis); no need to run when no events |
| **Report Generation** | Serverless batch | Runs nightly/weekly; doesn't need persistent compute; ideal for burst execution |
| **Embedding Generation** | Serverless batch | Triggered when new documents are indexed; compute-intensive, burst workload |
| **Evaluation Suite** | Serverless batch | Runs in CI/CD; doesn't need persistent compute |

> [!IMPORTANT]
> **The hybrid approach is not "pick one and add some of the others." It is a deliberate architectural decision where each component is placed in the deployment model that best fits its operational characteristics.** The always-on core handles real-time interactive workloads. The event-driven layer handles reactive, data-processing workloads. The serverless layer handles burst, batch, and utility workloads.

---

## 5.9 Architecture Decision Records (ADRs)

For enterprise projects, document every architectural decision formally:

| ADR # | Decision | Context | Options Considered | Chosen | Rationale |
|---|---|---|---|---|---|
| ADR-001 | Agent orchestration framework | Need stateful, long-running agent workflows | LangChain, CrewAI, LangGraph, Custom | LangGraph | Native state persistence, human-in-the-loop support, deterministic workflow graphs with LLM nodes |
| ADR-002 | Durable execution engine | Agent workflows run 5s–20min; need resumability | Celery, Temporal, Inngest | Temporal.io | Durable state across failures, built-in retry, native visibility dashboard, workflow versioning |
| ADR-003 | Knowledge graph database | Need relationship-heavy queries across artifacts | Neo4j, Amazon Neptune, TypeDB | Neo4j | Largest community, Cypher query language, mature vector search (since 5.11), AuraDS managed service |
| ADR-004 | LLM provider strategy | Need multi-model, multi-provider for resilience | Single vendor, Multi-vendor | Multi-vendor via LiteLLM | Prevents vendor lock-in, enables model routing, automatic fallback |
| ADR-005 | Primary deployment model | Need to balance cost, scale, and operational simplicity | Pure microservices, Pure serverless, Hybrid | Hybrid | Each component deployed in its optimal model (see 5.8) |

---

## 5.10 Patterns & Anti-Patterns Summary for Section 5

### Patterns

| Pattern | Description |
|---|---|
| **Start Modular Monolith, Extract Later** | Begin with clean module boundaries in a single deployment; extract to microservices only when scaling demands it |
| **Hybrid Deployment** | Place each component in the deployment model (always-on, event-driven, serverless) that best fits its operational profile |
| **Strangler Fig for Migration** | When migrating from monolith to microservices, progressively route traffic from old to new service while keeping both running |
| **Event Sourcing for Audit** | Store all state changes as immutable events; derive current state by replaying events; built-in compliance audit trail |
| **API Contract First** | Define OpenAPI/gRPC contracts before implementation; generate clients and servers from specs |
| **Architecture Decision Records** | Document every non-trivial decision with context, options, and rationale. Future team members will thank you. |
| **Sidecar Pattern** | Attach security (guardrails, PII scrubbing) and observability (tracing, metrics) as sidecars, not inline in business logic |

### Anti-Patterns

| Anti-Pattern | Why It Fails |
|---|---|
| **Premature Microservices** | Splitting into 15 services on Day 1 with a 3-person team. Operational overhead > development speed. |
| **Distributed Monolith** | Services that are deployed separately but tightly coupled (service A can't function without service B responding in < 100ms). Worst of both worlds. |
| **Shared Database** | Multiple services reading/writing the same database tables. No service can change its schema without coordinating with all others. |
| **Event Spaghetti** | Dozens of event types flowing in all directions with no schema registry, no versioning, and no ownership. |
| **Serverless for Everything** | Using Lambda for the always-on, latency-sensitive agent orchestrator. Cold starts destroy UX. |
| **"We'll Refactor Later"** | Starting with a spaghetti monolith and planning to "clean it up later." The refactor never happens; technical debt compounds. |

---

# Section 6: Contextual Knowledge Graphs

---

## 6.1 ELI5

Imagine you're a detective with a huge evidence board. You have photos of people, documents, code repositories, bug reports, and customer complaints — all connected with colored strings:
- Red string: "depends on"
- Blue string: "owned by"
- Green string: "tested by"
- Yellow string: "blocked by"

When someone asks "Why is the payment feature delayed?", you follow the strings: Payment Feature → blocked by → Auth Service Refactor → assigned to → Team Beta → current sprint → has 5 other high-priority stories → QA team → capacity at 80%.

A Knowledge Graph is this evidence board, digitized. A Vector Database can only tell you "here's a document that mentions payments." A Knowledge Graph tells you the full **chain of causation**.

---

## 6.2 Conceptual Foundation: Why Vector DBs Aren't Enough

### The Retrieval Quality Problem

| Question | Vector DB Response | Knowledge Graph Response |
|---|---|---|
| "What depends on the Auth service?" | Returns documents that mention "Auth service" (may include unrelated mentions) | Traverses all `DEPENDS_ON` edges TO the Auth service node. Returns exact list of dependent services/features. |
| "Who is blocking Sprint 42?" | Returns documents mentioning "blocked" + "Sprint 42" | Traverses `BLOCKED_BY` edges from Sprint 42 tickets. Returns people + teams who own blocking dependencies. |
| "What's the blast radius if we delay Feature X?" | Retrieves documents about Feature X | Traverses `DEPENDS_ON` transitively from Feature X. Returns all downstream features, teams, and deadlines affected. |
| "Which developer has the most context on the billing module?" | Returns documents about billing | Traverses `(Developer)-[COMMITTED_TO]->(PRs)-[MODIFIES]->(Files)-[PART_OF]->(billing-module)`. Ranks by contribution volume. |

**Key Insight**: Vector search finds **topically similar** text. Knowledge Graphs find **structurally connected** entities. Enterprise questions are almost always about connections, not similarity.

---

## 6.3 The Enterprise Ontology

### 6.3.1 Core Entity Model

```mermaid
graph TB
    subgraph "Strategic Layer"
        INIT[Initiative]
        EPIC[Epic]
    end
    
    subgraph "Execution Layer"
        STORY[User Story]
        TASK[Task]
        BUG[Bug]
        SPRINT[Sprint]
    end
    
    subgraph "Engineering Layer"
        REPO[Repository]
        FILE[Code File]
        PR[Pull Request]
        COMMIT[Commit]
        TEST[Test Suite]
        BUILD[CI Build]
        DEPLOY[Deployment]
    end
    
    subgraph "People Layer"
        PERSON[Person]
        TEAM[Team]
        ORG[Organization]
    end
    
    subgraph "Operational Layer"
        SERVICE[Service / Microservice]
        INCIDENT[Incident]
        METRIC[Metric/SLA]
    end
    
    INIT -->|contains| EPIC
    EPIC -->|contains| STORY
    STORY -->|has_subtask| TASK
    STORY -->|has_bug| BUG
    STORY -->|in_sprint| SPRINT
    
    STORY -->|implemented_by| PR
    PR -->|contains| COMMIT
    COMMIT -->|modifies| FILE
    FILE -->|part_of| REPO
    FILE -->|tested_by| TEST
    PR -->|triggers| BUILD
    BUILD -->|produces| DEPLOY
    
    PERSON -->|member_of| TEAM
    TEAM -->|part_of| ORG
    PERSON -->|assigned_to| STORY & TASK & BUG
    PERSON -->|authored| PR & COMMIT
    PERSON -->|reviews| PR
    
    SERVICE -->|owned_by| TEAM
    REPO -->|implements| SERVICE
    SERVICE -->|depends_on| SERVICE
    INCIDENT -->|affects| SERVICE
    INCIDENT -->|caused_by| DEPLOY
    METRIC -->|measures| SERVICE
```

### 6.3.2 Core Relationship Types

| Relationship | From | To | Properties | Example |
|---|---|---|---|---|
| `CONTAINS` | Epic | Story | priority, order | Epic "Auth Overhaul" contains Story "Implement OAuth2" |
| `ASSIGNED_TO` | Story/Task | Person | since, role | ALPHA-201 assigned to Alice since April 1 |
| `DEPENDS_ON` | Story | Story | type (hard/soft), reason | "Payment Flow" hard-depends on "Auth Service" |
| `BLOCKED_BY` | Story | Story/ExternalDep | since, reason | ALPHA-201 blocked by external API since April 5 |
| `IMPLEMENTED_BY` | Story | PR | completion_pct | Story "OAuth2" implemented by PR #342 |
| `MODIFIES` | Commit | File | lines_added, lines_deleted | Commit abc123 modifies auth/handler.py (+50, -12) |
| `TESTED_BY` | File | TestSuite | coverage_pct, last_run | auth/handler.py tested by tests/test_auth.py (87% coverage) |
| `OWNS` | Team | Service | since, SLA | Team Alpha owns Auth Service (99.9% SLA) |
| `DEPENDS_ON` | Service | Service | type, protocol, criticality | Payment Service depends on Auth Service via gRPC (critical) |
| `CAUSED_BY` | Incident | Deployment | confidence | INC-789 caused by deploy v3.4.2 (high confidence) |
| `REVIEWS` | Person | PR | status, timestamp | Bob reviews PR #342 (approved, April 10) |

### 6.3.3 Property Modeling

Nodes and edges aren't just identifiers — they carry rich properties:

**Example: Person Node**
```
Person {
  id: "alice-dev-001"
  name: "Alice Chen"
  email: "alice@acme.com"
  role: "Senior Developer"
  team: "Team Alpha"
  skills: ["Python", "Go", "Kubernetes"]
  timezone: "US/Pacific"
  availability_status: "active"           // updated in real-time
  avg_review_turnaround_hours: 4.2        // computed metric
  embedding: [0.12, -0.34, ...]           // vector embedding for semantic search
}
```

**Example: DEPENDS_ON Edge**
```
(Story: "Payment Flow") -[DEPENDS_ON]-> (Story: "Auth Service Refactor")
{
  dependency_type: "hard"                  // hard = cannot proceed; soft = can work around
  reason: "Payment requires new OAuth2 token validation"
  created_by: "bob-pm-002"
  created_at: "2026-03-15T10:00:00Z"
  validated: true                          // PM confirmed this dependency
  impact_if_delayed: "Payment feature slips by 2 weeks"
}
```

---

## 6.4 GraphRAG Implementation

### 6.4.1 The GraphRAG Pipeline

```mermaid
graph LR
    A[User Query] --> B[Query Analyzer<br/>Extract entities + intent]
    B --> C[Graph Traversal<br/>Find relevant sub-graph]
    C --> D[Vector Search<br/>Augment with similar documents]
    D --> E[Context Assembler<br/>Merge graph + vector results]
    E --> F[LLM<br/>Generate answer grounded in context]
```

**Step-by-Step**:

| Step | What Happens | Example |
|---|---|---|
| **1. Query Analysis** | LLM or NER model extracts entities and intent from the user's question | Query: "Why is the Auth service refactor delayed?" → Entities: [Auth Service, refactor], Intent: causal_analysis |
| **2. Graph Traversal** | Use extracted entities to anchor graph queries; traverse relevant relationships | Start at node `Service:Auth`, traverse `IMPLEMENTED_BY → Stories`, traverse `BLOCKED_BY`, `ASSIGNED_TO`, `IN_SPRINT` |
| **3. Vector Search** | Search vector DB for documents semantically related to the query that the graph might have missed | Find Confluence pages, Slack threads, or PR comments mentioning auth delays |
| **4. Context Assembly** | Merge structured graph results with unstructured vector results into a coherent context block | Graph context: "Auth Service refactor (ALPHA-200) is blocked by ALPHA-201 (assigned to Bob, waiting for external API vendor)." Vector context: "Slack thread from April 8: Bob mentioned vendor promised update by April 15." |
| **5. LLM Generation** | LLM generates answer grounded in the assembled context | "The Auth Service refactor is delayed because story ALPHA-201, assigned to Bob, is blocked by an external API dependency. Bob reported on April 8 that the vendor promised an update by April 15." |

### 6.4.2 Graph Query Patterns (Cypher Examples)

**Pattern 1: Dependency Impact Analysis**
```cypher
// "What is the blast radius of delaying the Auth service?"
MATCH (s:Service {name: "Auth Service"})
      <-[:DEPENDS_ON*1..3]-(dependent)
RETURN dependent.name, dependent.type, dependent.priority,
       length(shortestPath((s)<-[:DEPENDS_ON*]-(dependent))) as dependency_depth
ORDER BY dependency_depth, dependent.priority DESC
```

**Pattern 2: Sprint Health with Blockers**
```cypher
// "Show me Sprint 42 health with blocker details"
MATCH (sprint:Sprint {name: "Sprint 42"})<-[:IN_SPRINT]-(story:Story)
OPTIONAL MATCH (story)-[:BLOCKED_BY]->(blocker)
OPTIONAL MATCH (story)-[:ASSIGNED_TO]->(assignee:Person)
RETURN story.key, story.summary, story.status,
       assignee.name, blocker.key, blocker.summary
ORDER BY story.priority DESC
```

**Pattern 3: Developer Context (Who knows most about X?)**
```cypher
// "Who has the most context on the billing module?"
MATCH (f:File)-[:PART_OF]->(repo:Repository {name: "billing-service"})
MATCH (c:Commit)-[:MODIFIES]->(f)
MATCH (p:Person)-[:AUTHORED]->(c)
WITH p, count(c) as commit_count, sum(c.lines_changed) as total_changes
RETURN p.name, commit_count, total_changes
ORDER BY total_changes DESC
LIMIT 5
```

**Pattern 4: Cross-Team Dependency Map**
```cypher
// "What cross-team dependencies exist for Release 5.0?"
MATCH (init:Initiative {name: "Release 5.0"})-[:CONTAINS]->(epic)-[:CONTAINS]->(story)
MATCH (story)-[:ASSIGNED_TO]->(person)-[:MEMBER_OF]->(team)
MATCH (story)-[:DEPENDS_ON]->(dep_story)-[:ASSIGNED_TO]->(dep_person)-[:MEMBER_OF]->(dep_team)
WHERE team <> dep_team
RETURN team.name as source_team, dep_team.name as dependency_team,
       count(story) as num_dependencies,
       collect(story.key) as story_keys
ORDER BY num_dependencies DESC
```

---

## 6.5 Knowledge Graph Ingestion Pipeline

### 6.5.1 Real-Time Event Ingestion

```mermaid
graph LR
    subgraph "Event Sources"
        J[Jira Webhooks]
        G[GitHub Webhooks]
        S[Slack Events]
        C[Confluence Webhooks]
        D[Datadog Alerts]
    end
    
    subgraph "Ingestion Pipeline"
        WH[Webhook Handler<br/>Validate + normalize]
        KAFKA[Event Stream<br/>Kafka]
        PROC[Event Processor<br/>Map to graph operations]
        ENR[Entity Resolver<br/>Deduplicate + merge]
    end
    
    subgraph "Knowledge Graph"
        NEO[(Neo4j)]
    end
    
    J & G & S & C & D --> WH --> KAFKA --> PROC --> ENR --> NEO
```

### 6.5.2 Event-to-Graph Mapping

| Event | Graph Operation | Example |
|---|---|---|
| `jira.ticket.created` | Create Story node + ASSIGNED_TO edge + IN_SPRINT edge | Story "ALPHA-300" created, assigned to Alice, in Sprint 43 |
| `jira.ticket.updated` | Update Story node properties + conditional edge updates | Status changed to "In Review" → update Story.status, add IN_REVIEW_SINCE timestamp |
| `github.pr.opened` | Create PR node + AUTHORED edge + IMPLEMENTS edge (if linked to ticket) | PR #345 opened by Bob, implements ALPHA-300 |
| `github.pr.review_submitted` | Create REVIEWS edge from reviewer to PR | Carol approved PR #345 |
| `github.push` | Create Commit nodes + MODIFIES edges to File nodes | Commit abc123 modifies files: auth/handler.py, auth/middleware.py |
| `github.pr.merged` | Update PR.status to "merged" + Create DEPLOYED_VIA edge (if CD triggered) | PR #345 merged → triggers build → deploy to staging |
| `slack.message.posted` (in relevant channel) | Create Discussion node or append to existing thread node | Message in #team-alpha about ALPHA-300 workaround |
| `datadog.incident.triggered` | Create Incident node + AFFECTS edge to Service node | INC-100 triggered, affects Payment Service |

### 6.5.3 Entity Resolution

A single real-world entity may appear differently across systems:

| System | Identifier | Same Person? |
|---|---|---|
| Jira | `alice.chen` | ✅ Yes |
| GitHub | `achen-dev` | ✅ Yes |
| Slack | `U03MXYZ789` | ✅ Yes |
| Confluence | `alice.chen@acme.com` | ✅ Yes |

**Entity Resolution Strategy**:
1. **Deterministic matching**: Match by email address across all systems
2. **Fuzzy matching**: Use name similarity + team membership for systems without email
3. **Manual mapping table**: For edge cases, maintain a manually curated identity map
4. **Identity Service**: Centralized service that maps all system-specific IDs to a canonical internal ID

### 6.5.4 Graph Maintenance

| Operation | Frequency | Purpose |
|---|---|---|
| **Real-time updates** | Continuous (webhooks) | Keep graph current with latest events |
| **Full reconciliation** | Daily (batch) | Query all source systems and reconcile graph state; catch missed webhooks |
| **Stale node cleanup** | Weekly | Archive or mark as stale: tickets closed > 90 days, inactive users, old sprints |
| **Embedding refresh** | Weekly | Re-compute vector embeddings on node titles/descriptions for semantic search |
| **Relationship validation** | Monthly | Verify key relationships still hold (e.g., does Team Alpha still own the Auth service?) |
| **Ontology evolution** | As needed | Add new node types, relationship types, or properties when new integrations are added |

---

## 6.6 Patterns & Anti-Patterns Summary for Section 6

### Patterns

| Pattern | Description |
|---|---|
| **GraphRAG** | Combine graph traversals (for structured relationships) with vector search (for unstructured text) in every retrieval pipeline |
| **Strict Ontology** | Define node types, relationship types, and property schemas upfront; evolve via an explicit schema migration process |
| **Event-Driven Ingestion** | Use webhooks + event stream for real-time graph updates; batch reconciliation for consistency |
| **Entity Resolution Service** | Centralized identity mapping across all integrated systems |
| **Provenance Tracking** | Every node and edge records its source system, creation time, and last validation time |
| **Tiered Depth Traversal** | Simple questions → 1-hop traversal; complex questions → multi-hop with depth limits to prevent graph explosion |
| **Hybrid Node Properties** | Store both structured properties (status, type, assignee) and vector embeddings on the same node for hybrid queries |

### Anti-Patterns

| Anti-Pattern | Why It Fails |
|---|---|
| **Pure Vector RAG for Structured Data** | Vector search can't reliably find "all services that depend on Auth" — it finds documents that mention Auth |
| **Monolithic Graph (No Partitioning)** | One massive graph with everything — becomes slow, hard to manage, impossible to scope queries |
| **Stale Graph** | Building a beautiful graph and not maintaining it. Within weeks, it's out of date and agents give wrong answers |
| **No Entity Resolution** | Same person appears as 5 different nodes. Agent thinks 5 different people are working instead of 1. |
| **Unbounded Traversals** | Queries that traverse infinite depth without limits. A single query can load the entire graph into memory. |
| **Embedding Everything** | Generating embeddings for every node property including IDs and timestamps. Wastes storage, pollutes search. |
| **Ignoring Relationship Properties** | Modeling all edges as bare connections without properties. Losing critical context like "hard dependency" vs. "soft dependency" |

---

# Section 7: Tech Stack Needed

---

## 7.1 ELI5

Building an AI agent system is like building a factory. You need:
- **The brain** (LLM) — the smart worker
- **The manager** (orchestration framework) — tells the brain what to do next
- **The tools** (integrations) — the machines in the factory
- **The filing cabinet** (databases) — where everything is stored
- **The security system** (auth, guardrails) — keeps bad actors out
- **The control room** (observability) — monitors everything on screens

Picking the right parts matters. The wrong choice can cost you months of rework.

---

## 7.2 Tech Stack Evaluation Framework

For each category, components are evaluated across these dimensions:

| Dimension | What It Means |
|---|---|
| **Maturity** | How production-proven is this technology? |
| **Community & Ecosystem** | Size of community, quality of docs, availability of experts |
| **Enterprise Readiness** | SSO, RBAC, audit logging, compliance certifications (SOC2, HIPAA) |
| **Scalability** | Can it handle 100→10,000→100,000 users without re-architecture? |
| **Operational Complexity** | How hard is it to deploy, monitor, and maintain? |
| **Vendor Lock-in Risk** | How hard is it to switch to an alternative? |
| **Cost** | Licensing, infrastructure, and operational cost at various scales |

---

## 7.3 Layer 1: Large Language Models (LLMs)

### 7.3.1 Provider Comparison Matrix

| Provider | Models | Context Window | Strengths | Weaknesses | Pricing (per 1M tokens, input/output) |
|---|---|---|---|---|---|
| **Google Gemini** | Flash, Pro, Ultra | 1M–2M tokens | Massive context window (entire codebase), multi-modal, competitive pricing | Newer ecosystem, fewer fine-tuning options | $0.075/$0.30 (Flash) to $5/$15 (Ultra) |
| **OpenAI** | GPT-4o, GPT-4o-mini, o3 | 128K tokens | Best tooling ecosystem, strongest function calling, widest adoption | Smaller context window, premium pricing | $0.15/$0.60 (mini) to $2.50/$10 (4o) |
| **Anthropic** | Claude Haiku, Sonnet, Opus | 200K tokens | Excellent instruction following, strong safety, very long context | Fewer model tiers, limited fine-tuning | $0.25/$1.25 (Haiku) to $15/$75 (Opus) |
| **Open Source** | Llama 3.1, Mixtral, Qwen 2.5 | 32K–128K tokens | Full control, no data leaves your infrastructure, no per-token cost | Requires GPU infrastructure, lower capability ceiling | Self-hosted GPU cost |

### 7.3.2 Multi-Model Strategy (Recommended)

```mermaid
graph TB
    A[Incoming Request] --> B[Complexity Classifier]
    B -->|Simple| C[Tier 1: Gemini Flash / GPT-4o-mini<br/>~$0.15/M tokens]
    B -->|Moderate| D[Tier 2: Gemini Pro / GPT-4o<br/>~$3/M tokens]
    B -->|Complex| E[Tier 3: Claude Opus / o3<br/>~$15/M tokens]
    B -->|PII-Heavy| F[Tier 4: Self-Hosted Llama 3.1<br/>Fixed GPU cost]
    
    C --> G[LiteLLM Proxy<br/>Unified API, fallback routing, cost tracking]
    D --> G
    E --> G
    F --> G
```

### 7.3.3 LLM Abstraction Layer: LiteLLM

> [!IMPORTANT]
> **Never call LLM provider APIs directly from your application code.** Use an abstraction layer (LiteLLM) that provides: unified API across providers, automatic fallback if a provider has an outage, cost tracking per request, rate limiting, and model routing.

**LiteLLM provides**:
- Single API to call 100+ LLM models from any provider
- Automatic retry with fallback to alternative providers
- Per-key rate limiting and spend tracking
- Request/response logging for observability
- Caching layer (optional)

---

## 7.4 Layer 2: Agent Orchestration Frameworks

### 7.4.1 Framework Comparison

| Framework | Language | Architecture Style | State Management | HITL Support | Maturity | Best For |
|---|---|---|---|---|---|---|
| **LangGraph** | Python | State Graph (nodes + edges) | Built-in checkpointing | Native (interrupt nodes) | Production-ready | **Enterprise workflows** — deterministic flows with LLM nodes |
| **LlamaIndex Workflows** | Python | Event-driven steps | Custom (via context) | Manual | Maturing | RAG-heavy applications with complex retrieval |
| **CrewAI** | Python | Multi-Agent (role-based) | Limited | Limited | Early | Prototyping multi-agent interactions |
| **AutoGen** | Python | Multi-Agent (conversational) | Custom | Limited | Research-grade | Research, experimentation |
| **Semantic Kernel** | C#, Python, Java | Plugin-based | Custom | Manual | Production-ready | .NET/Java enterprise shops |
| **Custom** | Any | Whatever you design | Custom | Custom | Depends | When no framework fits your constraints |

### 7.4.2 Recommended: LangGraph

**Why LangGraph for Enterprise**:

1. **Deterministic + Intelligent**: You define the workflow as a graph (checkable, testable). LLMs make decisions at specific nodes. You get the reliability of a state machine with the intelligence of an LLM.

2. **Native State Persistence**: Every node execution is checkpointed. If the worker crashes, workflow resumes from the last checkpoint. Essential for long-running enterprise workflows.

3. **Human-in-the-Loop**: Mark any node as an "interrupt" point where the workflow pauses, sends an approval request to a human, and resumes when approved.

4. **Sub-graphs**: Compose complex workflows from reusable sub-graphs. A "Sprint Planning" workflow can reuse the "Story Estimation" sub-graph and the "Resource Availability" sub-graph.

5. **LangSmith Integration**: Native deep tracing of every node execution, LLM call, and tool invocation.

```mermaid
graph LR
    A[User Request] --> B[Parse Intent]
    B --> C{Route by Intent}
    C -->|sprint_health| D[Gather Sprint Data]
    C -->|reassign_ticket| E[Propose Reassignment]
    C -->|general_question| F[RAG Search + Answer]
    
    D --> G[Analyze Metrics]
    G --> H[Generate Report]
    H --> I[Deliver to User]
    
    E --> J[Check Permissions]
    J --> K[Draft Reassignment]
    K --> L{HITL: Approve?}
    L -->|Approved| M[Execute Reassignment]
    L -->|Rejected| N[Acknowledge Rejection]
    M --> I
    N --> I
    
    F --> I
```

---

## 7.5 Layer 3: Durable Execution Engine

### 7.5.1 Why You Need Temporal.io

Agent workflows are fundamentally different from typical web requests:

| Characteristic | Web Request | Agent Workflow |
|---|---|---|
| Duration | < 1 second | 5 seconds to 20 minutes |
| External calls | 0-2 | 5-50 (LLM calls + tool calls) |
| Failure handling | Return error | Retry individual step, resume from checkpoint |
| State | Stateless | Highly stateful (conversation, plan, intermediate results) |
| Human interaction | None | May pause for human approval |
| Scheduling | Immediate | May schedule future steps (check back tomorrow, run weekly) |

**Temporal.io provides**:
- **Durable execution**: Workflows survive worker crashes, infrastructure failures, and deployments
- **Retry policies**: Per-activity configurable retry with exponential backoff
- **Timers and schedules**: "Wait 1 hour for HITL approval, then escalate" — natively supported
- **Workflow versioning**: Safely update workflow logic without disrupting in-flight workflows
- **Visibility dashboard**: See all running, completed, and failed workflows in real-time
- **Child workflows**: Compose complex flows from smaller, reusable workflow building blocks

### 7.5.2 Alternatives

| Engine | Pros | Cons | When to Use |
|---|---|---|---|
| **Temporal.io** | Most mature, strongest guarantees, excellent ecosystem | Operational complexity (requires Temporal cluster or Temporal Cloud) | **Default choice for enterprise** |
| **Inngest** | Simpler to operate, serverless-friendly, event-driven | Less mature, fewer guarantees than Temporal | Simpler workflows, serverless-heavy architectures |
| **AWS Step Functions** | Managed, integrates with AWS ecosystem | Vendor lock-in, limited expressiveness, AWS-only | All-in on AWS, simple state machines |
| **Celery + Redis** | Simple, widely known, Python-native | No durable execution, no built-in state persistence, no HITL support | Simple background task queues |

---

## 7.6 Layer 4: Data & Memory

### 7.6.1 Knowledge Graph — Neo4j

| Feature | Neo4j | Amazon Neptune | TypeDB |
|---|---|---|---|
| **Query Language** | Cypher (SQL-like, intuitive) | Gremlin / SPARQL (verbose) | TypeQL (powerful but niche) |
| **Vector Search** | Native (since 5.11) | Not native (use OpenSearch) | Not native |
| **Managed Service** | AuraDS (cloud) | Fully managed (AWS) | TypeDB Cloud |
| **Community** | Largest graph DB community | AWS ecosystem | Small |
| **Python SDK** | Excellent | Adequate | Adequate |
| **Cost** | Moderate | AWS pricing (can be expensive) | Contact sales |

**Recommendation**: **Neo4j AuraDS** (managed cloud) for most deployments. Self-hosted Neo4j Enterprise for strict data sovereignty requirements.

### 7.6.2 Vector Database

| Feature | Qdrant | Pinecone | Weaviate | pgvector |
|---|---|---|---|---|
| **Deployment** | Self-hosted or Cloud | Cloud only (managed) | Self-hosted or Cloud | PostgreSQL extension |
| **Performance** | Excellent | Excellent | Good | Good (at moderate scale) |
| **Filtering** | Advanced payload filters | Metadata filters | Hybrid search (BM25+vector) | SQL WHERE + vector |
| **Cost** | Free (self-hosted) / moderate (cloud) | Per-read/write pricing (can be expensive at scale) | Free (self-hosted) / moderate (cloud) | Near-zero (extension) |
| **Maturity** | Production-ready | Production-ready | Production-ready | Mature (PostgreSQL) |
| **Best For** | High-perf with filtering | Zero-ops managed service | Hybrid text+vector search | Small-medium scale, already using PostgreSQL |

**Recommendation**: 
- **Start with pgvector** if you already have PostgreSQL and < 1M vectors
- **Graduate to Qdrant** (self-hosted or cloud) when you need performance at scale
- **Use Pinecone** if you want zero ops overhead and can accept the pricing

### 7.6.3 Relational Database — PostgreSQL

For everything that isn't graph or vector data:
- User accounts, roles, permissions
- Agent configuration, tool registry
- Audit logs (raw)
- Prompt templates metadata
- Cost tracking and billing

**Why PostgreSQL**: Mature, reliable, excellent ecosystem, supports pgvector for starting vector search, JSONB for flexible schema properties.

### 7.6.4 Cache — Redis

- Session state (L2 memory)
- Semantic cache (query → response mapping with vector similarity)
- Rate limit counters
- Tool circuit breaker state
- Feature flags

---

## 7.7 Layer 5: Backend & Integration

### 7.7.1 API Framework — FastAPI

| Feature | Why It Matters for Agents |
|---|---|
| **Async-native** | Agent loops involve many async I/O calls (LLM APIs, tools, databases) |
| **Pydantic models** | Typed input/output schemas for every endpoint and tool |
| **Auto-generated OpenAPI docs** | Tool schemas are always documented and testable |
| **WebSocket support** | Stream agent progress updates to clients in real-time |
| **Dependency injection** | Clean injection of auth, rate limiting, observability |
| **Background tasks** | Enqueue agent runs without blocking HTTP responses |

### 7.7.2 Integration Connectors Architecture

```mermaid
graph TB
    subgraph "Tool Registry"
        REG[Tool Registry Service<br/>Dynamic discovery + schemas]
    end
    
    subgraph "Integration Adapters (One per system)"
        J[Jira Adapter<br/>REST API + Webhooks]
        G[GitHub Adapter<br/>GraphQL + Webhooks]
        S[Slack Adapter<br/>Events API + Web API]
        C[Confluence Adapter<br/>REST API + Webhooks]
        D[Datadog Adapter<br/>API + Events]
        AZ[Azure DevOps Adapter<br/>REST API + Service Hooks]
        GL[GitLab Adapter<br/>GraphQL + Webhooks]
        SQ[SonarQube Adapter<br/>API + Webhooks]
        CICD[CI/CD Adapter<br/>Jenkins / GitHub Actions / CircleCI]
    end
    
    subgraph "Common Interface"
        IF["AdapterInterface<br/>connect() | disconnect()<br/>read() | write() | subscribe()"]
    end
    
    REG --> IF
    J & G & S & C & D & AZ & GL & SQ & CICD --> IF
```

**Key Design Principle**: Every integration adapter implements the **same interface**. Adding a new tool (e.g., Linear instead of Jira) means writing one new adapter, registering it in the tool registry, and the agent can immediately use it.

### 7.7.3 Auth & Security Stack

| Component | Technology | Purpose |
|---|---|---|
| **Identity Provider** | Okta, Auth0, Azure AD | SSO, user authentication |
| **OAuth 2.0 Flow** | Authorization Code + PKCE | User-to-agent delegation |
| **Token Management** | Vault, AWS Secrets Manager | Storage and rotation of API tokens |
| **Guardrail Models** | Llama Guard, NeMo Guardrails | Input/output safety scanning |
| **PII Detection** | Microsoft Presidio | PII identification and tokenization |
| **Secrets Detection** | GitLeaks, TruffleHog | Detect leaked secrets in content |

---

## 7.8 Layer 6: Observability

### 7.8.1 Observability Stack

```mermaid
graph TB
    subgraph "Collection"
        OTEL[OpenTelemetry SDK<br/>Traces + Metrics + Logs]
        LANGSMITH[LangSmith SDK<br/>Agent-specific tracing]
    end
    
    subgraph "Processing & Storage"
        JAEGER[Jaeger / Tempo<br/>Distributed Traces]
        PROM[Prometheus<br/>Metrics]
        ES[Elasticsearch<br/>Logs]
    end
    
    subgraph "Visualization"
        GRAF[Grafana<br/>Dashboards]
        LS_UI[LangSmith UI<br/>Agent trace explorer]
    end
    
    subgraph "Alerting"
        AM[Alert Manager / PagerDuty<br/>Incident alerts]
    end
    
    OTEL --> JAEGER & PROM & ES
    LANGSMITH --> LS_UI
    JAEGER & PROM & ES --> GRAF
    PROM --> AM
```

**Alternatively, use Datadog for an all-in-one solution** (Datadog LLM Observability covers traces, metrics, logs, and alerts in one platform).

### 7.8.2 Key Dashboards

| Dashboard | Metrics | Purpose |
|---|---|---|
| **Agent Health** | Request rate, success rate, latency p50/p95/p99, active workflows | Primary operational dashboard |
| **LLM Performance** | Token usage (input/output), model latency, error rate by provider | Cost and performance monitoring |
| **Tool Reliability** | Per-tool success rate, latency, error types | Identify failing integrations |
| **Security** | Prompt injection detection rate, PII detection rate, auth failures | Security posture monitoring |
| **Cost** | Daily/weekly/monthly spend by model, team, use case | Budget tracking and optimization |
| **User Experience** | Conversation length, user satisfaction (thumbs up/down), HITL approval rate | Product quality monitoring |

---

## 7.9 Layer 7: Infrastructure

### 7.9.1 Compute Platform — Kubernetes

| Component | K8s Resource | Configuration |
|---|---|---|
| API Gateway | Deployment + Service + Ingress | 2-4 replicas, HPA on CPU |
| Agent Workers (Temporal) | Deployment | HPA on Temporal queue depth |
| Event Processors | Deployment | HPA on Kafka consumer lag |
| Knowledge Graph Service | Deployment | 2 replicas minimum (stateless client to Neo4j) |
| Redis | StatefulSet or managed (ElastiCache) | HA with replicas |
| PostgreSQL | Managed (RDS / Cloud SQL) | Multi-AZ for HA |
| Neo4j | Managed (AuraDS) or StatefulSet | Cluster mode for HA |

### 7.9.2 CI/CD Pipeline

```mermaid
graph LR
    A[Git Push] --> B[Lint + Type Check]
    B --> C[Unit Tests]
    C --> D[Integration Tests<br/>Sandboxed tool tests]
    D --> E[Prompt Regression Tests<br/>Golden dataset eval]
    E --> F[Security Scan<br/>Snyk, GitLeaks]
    F --> G[Build Container Image]
    G --> H[Deploy to Staging]
    H --> I[Smoke Tests<br/>End-to-end agent flow]
    I --> J[Shadow Deployment<br/>Parallel execution, logged only]
    J --> K[Human Evaluation<br/>Spot-check shadow outputs]
    K --> L[Canary Deployment<br/>5% → 25% → 100% traffic]
```

---

## 7.10 Full Stack Summary

| Layer | Recommended Primary | Alternative | Purpose |
|---|---|---|---|
| **LLM** | Google Gemini Pro (balanced) | GPT-4o, Claude Sonnet | Primary reasoning engine |
| **LLM (fast)** | Gemini Flash | GPT-4o-mini, Claude Haiku | Simple tasks, high volume |
| **LLM (heavy)** | Claude Opus | o3, Gemini Ultra | Complex reasoning, planning |
| **LLM (on-prem)** | Llama 3.1 70B | Mixtral 8x22B | PII-heavy contexts |
| **LLM Proxy** | LiteLLM | Custom | Unified API, routing, fallback |
| **Agent Framework** | LangGraph | LlamaIndex Workflows | Workflow orchestration |
| **Durable Execution** | Temporal.io | Inngest | Long-running workflow resilience |
| **Knowledge Graph** | Neo4j AuraDS | Amazon Neptune | Relationship queries |
| **Vector DB** | Qdrant (scale) / pgvector (start) | Pinecone, Weaviate | Semantic search |
| **Relational DB** | PostgreSQL | CockroachDB | Structured data, configs |
| **Cache** | Redis | Momento, Memcached | Sessions, semantic cache |
| **API Framework** | FastAPI | Django (if full-stack web needed) | Backend API |
| **Event Stream** | Kafka (scale) / Redis Streams (start) | AWS EventBridge | Async event processing |
| **Auth** | Okta / Auth0 | Azure AD, Keycloak | SSO, OAuth 2.0 |
| **Guardrails** | Llama Guard + NeMo Guardrails | Custom classifier | Safety + compliance |
| **PII** | Microsoft Presidio | Custom NER | PII detection |
| **Container Platform** | Kubernetes (EKS/GKE) | Cloud Run, ECS | Compute orchestration |
| **CI/CD** | GitHub Actions | GitLab CI, CircleCI | Build and deploy |
| **Observability** | Datadog (all-in-one) | Grafana + LangSmith | Monitoring + tracing |
| **Alerting** | PagerDuty | OpsGenie | Incident management |
| **Secrets** | HashiCorp Vault | AWS Secrets Manager | Credential management |

---

## 7.11 Patterns & Anti-Patterns Summary for Section 7

### Patterns

| Pattern | Description |
|---|---|
| **Multi-Model Strategy** | Use different models for different task complexities; route dynamically |
| **LLM Abstraction Layer** | Never call provider APIs directly; use LiteLLM or equivalent proxy |
| **Start Small, Graduate Up** | Begin with pgvector → graduate to Qdrant; begin with Redis Streams → graduate to Kafka |
| **Managed Services First** | Use managed databases (AuraDS, RDS, ElastiCache) unless you have a dedicated platform team |
| **Adapter Pattern for Integrations** | Every external tool behind a common interface; swappable without changing agent logic |
| **Observability from Day 1** | Instrument everything from the start; don't bolt it on later |

### Anti-Patterns

| Anti-Pattern | Why It Fails |
|---|---|
| **Single LLM Provider** | Provider outage = total system failure. Always have a fallback. |
| **Direct Provider API Calls** | Scattered across codebase; no unified monitoring, no fallback, no cost tracking |
| **Over-Provisioning on Day 1** | Running Kafka, Neo4j cluster, Temporal cluster, Kubernetes for 5 users. Use simpler options first. |
| **Building Custom Everything** | Building your own vector DB, your own agent framework, your own observability. Use proven tools. |
| **Ignoring Managed Services** | Running self-hosted PostgreSQL and Neo4j without a DBA. Managed services exist for a reason. |
| **Framework Lock-in** | Building business logic tightly coupled to LangChain's specific abstractions. Isolate framework usage behind your own interfaces. |

---

# Section 8: Roadmap

---

## 8.1 ELI5

You don't build a skyscraper by starting at the top. You dig the foundation, pour concrete, build the frame, add walls, then finally paint and furnish. Each phase is complete and useful on its own, and each phase makes the next phase possible.

Our roadmap follows the same principle: **Crawl → Walk → Run → Fly**.

---

## 8.2 Roadmap Overview

```mermaid
gantt
    title AI Agent System Roadmap
    dateFormat  YYYY-MM
    axisFormat  %b %Y
    
    section Phase 1: Observer
    Foundation & Data Ingestion      :p1a, 2026-05, 2026-06
    Read-Only Agent (Summarizer)     :p1b, 2026-06, 2026-07
    
    section Phase 2: Advisor
    Knowledge Graph (v1)             :p2a, 2026-07, 2026-08
    Interactive Analysis Agent       :p2b, 2026-08, 2026-09
    
    section Phase 3: Co-Pilot
    Write Capabilities (HITL)        :p3a, 2026-09, 2026-10
    Multi-Agent Orchestration        :p3b, 2026-10, 2026-11
    
    section Phase 4: Autonomous
    Progressive Autonomy             :p4a, 2026-11, 2026-12
    Cross-Team Orchestration         :p4b, 2026-12, 2027-01
    
    section Phase 5: Platform
    Multi-Tenant Platform            :p5a, 2027-01, 2027-03
    Self-Improving Agent Loop        :p5b, 2027-03, 2027-05
```

---

## 8.3 Phase 1: The Observer (Months 1–2)

### Goal
Build the foundation infrastructure and deliver a **read-only agent** that passively ingests data, summarizes information, and answers questions. Zero risk — the agent cannot modify any system.

### ELI5
The robot just watches and takes notes. It can tell you what it sees, but it can't touch anything.

### Deliverables

| Deliverable | Description | Success Metric |
|---|---|---|
| **Data Ingestion Pipeline** | Webhooks from Jira, GitHub integrated. Events normalized and stored. | > 95% event capture rate (verified by reconciliation) |
| **Basic RAG System** | Confluence docs and code repos indexed in vector DB | Retrieval relevance > 70% on test queries |
| **Summarization Agent** | Answers questions about sprint status, ticket details, PR summaries | User satisfaction > 3.5/5 in pilot group feedback |
| **Slack Bot Interface** | Users interact via Slack commands | < 5s average response time for simple queries |
| **Observability Foundation** | Tracing, metrics, cost tracking deployed | All agent runs have full traces in LangSmith |
| **Auth Foundation** | SSO integration, per-user OAuth delegation to Jira/GitHub | Zero unauthorized access incidents |

### Architecture (Phase 1)

```mermaid
graph TB
    subgraph "Client"
        SLACK[Slack Bot]
    end
    
    subgraph "Backend (Modular Monolith)"
        API[FastAPI]
        AGENT[LangGraph Agent<br/>Read-only tools only]
        RAG[RAG Pipeline<br/>Vector search]
    end
    
    subgraph "Data"
        PG[(PostgreSQL + pgvector)]
        REDIS[(Redis<br/>Cache + Sessions)]
    end
    
    subgraph "Integrations (Read-Only)"
        JIRA_R[Jira API<br/>Read-only]
        GH_R[GitHub API<br/>Read-only]
        CONF_R[Confluence API<br/>Read-only]
    end
    
    SLACK --> API --> AGENT --> RAG --> PG
    AGENT --> REDIS
    AGENT --> JIRA_R & GH_R & CONF_R
```

### What You Learn in Phase 1
- How users actually want to interact with the agent (real usage patterns vs. assumptions)
- Which questions are asked most frequently (drives Phase 2 priorities)
- LLM quality baselines (response quality, latency, cost)
- Data quality issues (missing webhooks, inconsistent naming, identity resolution gaps)
- Infrastructure sizing (actual load, token consumption patterns)

### Team Composition
| Role | Count | Focus |
|---|---|---|
| Backend Engineer | 2 | API, integration adapters, data pipeline |
| ML/AI Engineer | 1 | RAG pipeline, prompt engineering, evaluation |
| DevOps/Platform | 0.5 | Infrastructure, CI/CD, observability |
| Product Manager | 0.5 | User research, prioritization, pilot management |

### Key Risks & Mitigations
| Risk | Mitigation |
|---|---|
| Poor LLM response quality | Invest in prompt engineering; maintain golden dataset; use heavy model for pilot |
| Low user adoption | Start with 1 willing pilot team; focus on solving their specific pain points |
| Webhook reliability | Implement daily batch reconciliation to catch missed events |
| Cost overruns | Implement per-user token budgets from Day 1; use lightweight models for simple queries |

---

## 8.4 Phase 2: The Advisor (Months 3–4)

### Goal
Build the Knowledge Graph, implement GraphRAG, and deliver an agent that provides **deep, contextual analysis** — identifying bottlenecks, dependencies, and risks that humans might miss.

### ELI5
The robot now connects the dots. Instead of just reading individual notes, it sees how everything is linked: which teams depend on each other, which code changes affect which features, and where trouble is brewing.

### Deliverables

| Deliverable | Description | Success Metric |
|---|---|---|
| **Knowledge Graph v1** | Core ontology deployed (Teams, Stories, PRs, Services, Dependencies) | > 90% of entities from Jira/GitHub represented |
| **GraphRAG Pipeline** | Hybrid graph traversal + vector search for retrieval | 40% improvement in retrieval relevance vs. pure vector RAG |
| **Dependency Analysis** | Agent identifies cross-team, cross-service dependencies | Correctly identifies > 80% of known dependencies |
| **Sprint Health Dashboard** | Visual dashboard showing KG-powered sprint insights | Pilot team uses dashboard weekly |
| **Proactive Alerts** | Agent detects and alerts on emerging risks (3+ blocked tickets, etc.) | > 50% of alerts are deemed actionable by users |
| **Semantic Cache** | Common queries cached with event-driven invalidation | 30% reduction in LLM API costs |

### New Architecture Components (Phase 2 adds)

```mermaid
graph TB
    subgraph "New in Phase 2"
        NEO[(Neo4j<br/>Knowledge Graph)]
        GRAPHRAG[GraphRAG Pipeline<br/>Graph + Vector hybrid retrieval]
        DASHBOARD[Web Dashboard<br/>Next.js]
        PROACTIVE[Proactive Alert Worker<br/>Event-driven]
        KAFKA[Kafka<br/>Event streaming]
    end
    
    KAFKA --> PROACTIVE
    PROACTIVE --> NEO
    GRAPHRAG --> NEO
    DASHBOARD --> API[API]
```

### What You Learn in Phase 2
- Which Knowledge Graph queries are most valuable (dependency mapping? bottleneck detection? resource planning?)
- Graph data quality issues (missing relationships, stale entities)
- Whether proactive alerts are welcomed or generate alert fatigue
- Performance characteristics of GraphRAG at scale

---

## 8.5 Phase 3: The Co-Pilot (Months 5–6)

### Goal
Enable **write capabilities with Human-in-the-Loop (HITL) approval**. The agent proposes actions and humans approve them. This phase also introduces multi-agent orchestration.

### ELI5
The robot can now reach out and touch things — but only after asking permission. It prepares a ticket reassignment, shows you the plan, and waits for you to click "Approve" before doing it.

### Deliverables

| Deliverable | Description | Success Metric |
|---|---|---|
| **HITL Approval Workflow** | Agent proposes actions; users approve/reject via Slack/Dashboard | HITL approval flow works end-to-end with < 5% system errors |
| **Write Tools (Low Risk)** | Post comments, create drafts, suggest assignments | > 80% of proposed actions are approved by users |
| **Temporal Integration** | Durable workflows for multi-step agent operations | Zero lost workflows (even under failure injection) |
| **Multi-Agent Foundation** | Sprint Analyst + Impediment Resolver as separate agents | Correct routing > 90% of requests to appropriate sub-agent |
| **Ceremony Automation** | Auto-generated standup summaries, retro facilitation | Team finds generated summaries useful (> 4/5 rating) |
| **Guardrail System** | Input/output safety scanning deployed | 0 prompt injection successful in red team exercise |

### Critical Design Decision: HITL UX

```mermaid
sequenceDiagram
    participant User
    participant Slack
    participant Agent
    participant Dashboard
    
    User->>Slack: "Reassign ALPHA-201 to Bob"
    Slack->>Agent: Process request
    Agent->>Agent: Check permissions, analyze impact
    Agent->>Slack: "I propose reassigning ALPHA-201 from Alice to Bob.<br/>Reason: Alice has 8 tickets, Bob has 3.<br/>Impact: Story completion ETA unchanged.<br/>[✅ Approve] [❌ Reject] [📝 Modify]"
    
    alt User clicks Approve
        User->>Slack: Clicks ✅ Approve
        Slack->>Agent: Approval received
        Agent->>Agent: Execute reassignment via Jira API
        Agent->>Slack: "Done! ALPHA-201 reassigned to Bob."
    else User clicks Reject
        User->>Slack: Clicks ❌ Reject
        Agent->>Slack: "Understood. No changes made."
    else User clicks Modify
        User->>Slack: Clicks 📝 Modify
        Agent->>Slack: "What would you like to change?"
        User->>Slack: "Reassign to Carol instead"
        Agent->>Slack: Updated proposal with Carol...
    end
```

---

## 8.6 Phase 4: The Autonomous Agent (Months 7–8)

### Goal
Enable **autonomous execution for proven low-risk workflows**. Agent handles routine operations independently, escalating only for high-risk or ambiguous situations.

### ELI5
The robot has proven itself trustworthy with small tasks. Now it can handle routine chores on its own — but it still asks a human before doing anything big.

### Deliverables

| Deliverable | Description | Success Metric |
|---|---|---|
| **Progressive Autonomy** | Configurable per-action autonomy levels based on risk and proven reliability | System supports 4 autonomy levels (manual, suggest, auto+log, full auto) |
| **Auto-Sprint Management** | Routine ticket status updates, standup summary posting, burndown tracking without human approval | Time saved per Scrum Master > 5 hours/week |
| **Story Generation** | Agent drafts user stories from requirements discussions with acceptance criteria | > 60% of generated stories accepted with minor edits |
| **Cross-Agent Workflows** | Scrum Master Agent → Developer Agent → QA Agent pipeline | End-to-end workflow completes without human intervention for low-risk changes |
| **Auto-Rollback** | If an autonomous action causes a detected negative outcome, automatically undo it | 100% of rolled-back actions leave system in clean state |
| **Advanced Security** | Red team exercises, chaos testing, fault injection | System passes quarterly security audit |

### Autonomy Configuration

```
autonomy_config:
  team: "alpha"
  rules:
    - action: "post_standup_summary"
      level: "full_auto"
      condition: "always"
      
    - action: "add_comment_to_ticket"
      level: "auto_with_logging"
      condition: "always"
      
    - action: "reassign_ticket"
      level: "require_approval"
      condition: "always"
      approvers: ["scrum_master", "tech_lead"]
      
    - action: "create_user_story"
      level: "suggest_only"
      condition: "always"
      
    - action: "close_sprint"
      level: "require_approval"
      condition: "always"
      approvers: ["scrum_master", "product_owner"]
      min_approvals: 2
      
    - action: "deploy_to_production"
      level: "blocked"
      reason: "Agent cannot trigger production deployments"
```

---

## 8.7 Phase 5: The Platform (Months 9–12+)

### Goal
Transform the single-team agent into a **multi-tenant enterprise platform** that serves the entire organization with cross-team orchestration, self-improvement capabilities, and predictive analytics.

### ELI5
The robot is no longer just one helper — it's a whole team of specialized robots working together across the company, learning from their mistakes, and predicting problems before they happen.

### Deliverables

| Deliverable | Description | Success Metric |
|---|---|---|
| **Multi-Tenant Architecture** | Teams can independently configure their agents, prompts, and autonomy levels | > 10 teams onboarded with team-specific configurations |
| **Cross-Team Orchestration** | Agent identifies and resolves cross-team dependencies and blockers | > 50% of identified cross-team blockers resolved faster than manual process |
| **Predictive Analytics** | Agent predicts sprint completion probability, delay risks, resource bottlenecks | Prediction accuracy > 70% (measured against actual outcomes) |
| **Self-Improvement Pipeline** | Agent automatically identifies low-quality responses and triggers prompt improvement | Month-over-month response quality improvement (measured by user feedback) |
| **Role-Specific Agents** | Dev Agent, QA Agent, BA Agent, PO Agent, DevOps Agent as first-class personas | Each persona agent has > 80% task success rate in its domain |
| **Admin Console** | Enterprise admin dashboard for configuration, monitoring, cost management | Admins can onboard new teams without engineering involvement |
| **Plugin Marketplace** | Custom tool adapters can be developed and shared across teams | > 5 community-developed tool adapters in use |

### Self-Improvement Pipeline

```mermaid
graph LR
    A[Agent Runs<br/>in Production] --> B[User Feedback<br/>👍 / 👎 / corrections]
    B --> C[Quality Scorer<br/>Aggregate metrics per prompt/tool]
    C --> D{Quality Below<br/>Threshold?}
    D -->|Yes| E[Auto-Generate<br/>Prompt Variants]
    E --> F[Evaluate Variants<br/>on Golden Dataset]
    F --> G{Variant Better?}
    G -->|Yes| H[Create PR<br/>with new prompt]
    H --> I[Human Review<br/>+ Shadow Deploy]
    G -->|No| J[Alert Team<br/>for manual investigation]
    D -->|No| K[Continue monitoring]
```

---

## 8.8 Phase Transition Criteria

> [!IMPORTANT]
> Do NOT advance to the next phase until the current phase's criteria are met. Premature advancement compounds technical debt and erodes user trust.

| Transition | Must Have | Should Have |
|---|---|---|
| **Phase 1 → 2** | Stable data pipeline, > 90% event capture, pilot users actively using the agent daily | User satisfaction > 3.5/5, response latency < 10s for read queries |
| **Phase 2 → 3** | Knowledge Graph with > 90% entity coverage, GraphRAG showing measurable improvement over pure RAG | Proactive alerts with > 50% actionable rate |
| **Phase 3 → 4** | HITL workflow operational, > 80% action approval rate, guardrail system blocking injections | Multi-agent routing > 90% accuracy, zero security incidents |
| **Phase 4 → 5** | Autonomous actions with < 2% error rate, auto-rollback working, quarterly security audit passed | Cross-agent pipeline functional, > 5 hours/week saved per user |

---

## 8.9 Patterns & Anti-Patterns Summary for Section 8

### Patterns

| Pattern | Description |
|---|---|
| **Crawl-Walk-Run-Fly** | Progressive capability rollout, each phase building on the proven foundation of the previous |
| **Pilot-First** | Every phase starts with a single willing pilot team; learn from their usage before expanding |
| **Metrics-Gated Transitions** | Advance to next phase only when current phase metrics meet defined thresholds |
| **Trust Ramp** | Start read-only, earn write-with-approval, earn autonomy for proven workflows |
| **Self-Improvement Loop** | Production user feedback drives automatic prompt improvement proposals |
| **Feature Flags for New Capabilities** | Roll out new agent capabilities to specific teams via feature flags before broad rollout |

### Anti-Patterns

| Anti-Pattern | Why It Fails |
|---|---|
| **Big Bang Launch** | Deploying autonomous agents across all teams on Day 1. Quality issues surface at scale, trust is destroyed. |
| **Skipping Phases** | Jumping from Observer to Autonomous without the HITL phase. Insufficient guardrails, no trust established. |
| **Ignoring User Feedback** | Building based on assumptions without incorporating actual usage data from pilots |
| **No Rollback Plan** | Each phase should have a documented rollback to the previous phase if quality degrades |
| **Premature Multi-Tenancy** | Building multi-tenant infrastructure before you've validated the product with a single team |

---

# Section 9: Master Patterns & Anti-Patterns Compendium

---

## 9.1 ELI5

This is the cheat sheet. If you only read one section, read this. It's every lesson learned condensed into a table you can reference during every design decision.

---

## 9.2 Master Pattern Catalog

### 9.2.1 Agent Design Patterns

| # | Pattern | Category | Description | When to Use | Maturity Level |
|---|---|---|---|---|---|
| P-AD-01 | **State Graph Orchestration** | Agent Design | Use deterministic state machines with LLM-powered nodes instead of free-form ReAct | Default for all enterprise workflows | ✅ Proven |
| P-AD-02 | **Decompose by Capability** | Agent Design | Split complex roles into specialized sub-agents | When a role has > 5 distinct capabilities | ✅ Proven |
| P-AD-03 | **Hierarchical Memory** | Agent Design | Use tiered memory (working → short-term → episodic → semantic → procedural) | Always | ✅ Proven |
| P-AD-04 | **Contract-First Tools** | Agent Design | Define tool schemas (JSON/OpenAPI) before implementation | Always | ✅ Proven |
| P-AD-05 | **Risk-Tiered Execution** | Agent Design | Categorize tools by risk; escalating approval levels | Always for write operations | ✅ Proven |
| P-AD-06 | **Progressive Autonomy** | Agent Design | Start read-only; earn write access through reliability | Greenfield deployments | ✅ Proven |
| P-AD-07 | **Thought Logging** | Agent Design | Log reasoning traces alongside actions | Always (compliance + debugging) | ✅ Proven |
| P-AD-08 | **Plan-and-Execute** | Agent Design | Create plan first, execute steps, revise if needed | Structured multi-step tasks | ✅ Proven |
| P-AD-09 | **ReAct for Exploration** | Agent Design | Interleaved reasoning and acting for open-ended tasks | Ad-hoc queries, unknown domains | 🟡 Use with limits |

### 9.2.2 Production Operations Patterns

| # | Pattern | Category | Description | When to Use | Maturity Level |
|---|---|---|---|---|---|
| P-PO-01 | **Prompt-as-Code** | Prod Ops | Version control prompts; deploy via CI/CD | Always | ✅ Proven |
| P-PO-02 | **Golden Dataset Evaluation** | Prod Ops | Automated evaluation suite on every prompt change | Always | ✅ Proven |
| P-PO-03 | **Shadow Deployment** | Prod Ops | New version processes in parallel, outputs logged not delivered | Major version changes | ✅ Proven |
| P-PO-04 | **Canary Deployment** | Prod Ops | Route small traffic % to new version | Incremental updates | ✅ Proven |
| P-PO-05 | **Durable Execution** | Prod Ops | Temporal.io for resilient long-running workflows | Agent loops > 10 seconds | ✅ Proven |
| P-PO-06 | **Semantic Cache + Event Invalidation** | Prod Ops | Cache responses; invalidate when source data changes | Repeated queries with dynamic data | ✅ Proven |
| P-PO-07 | **Cost Attribution** | Prod Ops | Track LLM costs per team, per agent, per use case | Always | ✅ Proven |
| P-PO-08 | **Tiered Alerting** | Prod Ops | Different severity for different failure modes | Always | ✅ Proven |

### 9.2.3 Architecture Patterns

| # | Pattern | Category | Description | When to Use | Maturity Level |
|---|---|---|---|---|---|
| P-AR-01 | **Start Modular Monolith** | Architecture | Clean module boundaries in single deployment | Early phases (Month 1–4) | ✅ Proven |
| P-AR-02 | **Hybrid Deployment** | Architecture | Each component in its optimal deployment model | Production (Month 5+) | ✅ Proven |
| P-AR-03 | **Strangler Fig Migration** | Architecture | Progressively route from old to new service | Monolith → Microservice migration | ✅ Proven |
| P-AR-04 | **Event Sourcing** | Architecture | Store state changes as immutable events | When audit trail is critical | ✅ Proven |
| P-AR-05 | **API Contract First** | Architecture | Define specs before implementation | Always | ✅ Proven |
| P-AR-06 | **Sidecar Pattern** | Architecture | Security and observability as sidecars | Microservices deployments | ✅ Proven |
| P-AR-07 | **Architecture Decision Records** | Architecture | Document decisions with context and rationale | Always | ✅ Proven |

### 9.2.4 Knowledge Graph Patterns

| # | Pattern | Category | Description | When to Use | Maturity Level |
|---|---|---|---|---|---|
| P-KG-01 | **GraphRAG** | Knowledge | Hybrid graph traversal + vector search retrieval | Default for all retrieval in enterprise agents | ✅ Proven |
| P-KG-02 | **Strict Ontology** | Knowledge | Defined node/edge types with schema migration | From the start | ✅ Proven |
| P-KG-03 | **Event-Driven Ingestion** | Knowledge | Webhooks + event stream for real-time graph updates | Always | ✅ Proven |
| P-KG-04 | **Entity Resolution Service** | Knowledge | Centralized identity mapping across systems | When integrating 2+ systems | ✅ Proven |
| P-KG-05 | **Provenance Tracking** | Knowledge | Every node/edge records source and validation time | Always | ✅ Proven |
| P-KG-06 | **Tiered Depth Traversal** | Knowledge | Limit traversal depth based on query complexity | Always (prevent graph explosion) | ✅ Proven |

### 9.2.5 Security Patterns

| # | Pattern | Category | Description | When to Use | Maturity Level |
|---|---|---|---|---|---|
| P-SE-01 | **OAuth Delegation** | Security | Agent uses requesting user's credentials | Always | ✅ Proven |
| P-SE-02 | **Defense-in-Depth** | Security | Multiple overlapping security layers | Always | ✅ Proven |
| P-SE-03 | **Guardrail LLM** | Security | Dedicated model for safety scanning | Always for external-facing agents | ✅ Proven |
| P-SE-04 | **PII Tokenization** | Security | Replace PII with reversible tokens before external LLM | When using external LLM APIs | ✅ Proven |
| P-SE-05 | **Fail-Closed Security** | Security | Default to blocking if security check fails | Always | ✅ Proven |
| P-SE-06 | **Ephemeral Sandboxes** | Security | Disposable containers for code execution | When agent executes code | ✅ Proven |
| P-SE-07 | **Red Team Exercises** | Security | Regular adversarial testing | Quarterly minimum | ✅ Proven |

### 9.2.6 Tech Stack Patterns

| # | Pattern | Category | Description | When to Use | Maturity Level |
|---|---|---|---|---|---|
| P-TS-01 | **Multi-Model Strategy** | Tech Stack | Different models for different complexity tiers | Always | ✅ Proven |
| P-TS-02 | **LLM Abstraction Layer** | Tech Stack | LiteLLM or equivalent proxy | Always | ✅ Proven |
| P-TS-03 | **Start Small, Graduate** | Tech Stack | Begin simple (pgvector), move to specialized (Qdrant) when needed | Early phases | ✅ Proven |
| P-TS-04 | **Managed Services First** | Tech Stack | Use managed DBs unless you have a platform team | Teams < 10 engineers | ✅ Proven |
| P-TS-05 | **Adapter Pattern** | Tech Stack | Common interface for all external integrations | Always | ✅ Proven |
| P-TS-06 | **Observability from Day 1** | Tech Stack | Instrument everything from the start | Always | ✅ Proven |

---

## 9.3 Master Anti-Pattern Catalog

### 9.3.1 Agent Design Anti-Patterns

| # | Anti-Pattern | Category | Why It Fails | What to Do Instead |
|---|---|---|---|---|
| A-AD-01 | **Monolithic Agent** | Agent Design | One prompt handles all capabilities; exceeds context, hallucinations | Decompose into specialist sub-agents (P-AD-02) |
| A-AD-02 | **Unbounded ReAct Loops** | Agent Design | Infinite reasoning loops burning tokens | Max iteration limits + escalation to human |
| A-AD-03 | **God-Mode Permissions** | Agent Design | Single admin token; prompt injection = full access | OAuth delegation (P-SE-01) |
| A-AD-04 | **Memory-Free Design** | Agent Design | Agent forgets everything between messages | Implement hierarchical memory (P-AD-03) |
| A-AD-05 | **Hardcoded Tools** | Agent Design | Tools as inline code; impossible to test/version | Versioned tool registry with schemas (P-AD-04) |
| A-AD-06 | **Ignoring Tool Failures** | Agent Design | Agent proceeds as if failed tool succeeded | Explicit error-handling branches in state graph |
| A-AD-07 | **Chat-Only Interface** | Agent Design | All interaction via chat; no dashboards or approval UIs | Hybrid UI (P-AD-05) |
| A-AD-08 | **Megalithic Prompts** | Agent Design | One massive prompt for all behaviors | Modular prompt composition with versioning |

### 9.3.2 Production Operations Anti-Patterns

| # | Anti-Pattern | Category | Why It Fails | What to Do Instead |
|---|---|---|---|---|
| A-PO-01 | **Synchronous Agent Execution** | Prod Ops | Blocks HTTP requests; timeouts at 5-60s | Async execution with Temporal (P-PO-05) |
| A-PO-02 | **No Evaluation Pipeline** | Prod Ops | Can't measure quality; silent regression | Golden dataset evaluation (P-PO-02) |
| A-PO-03 | **Monolithic Deployment** | Prod Ops | Prompt change requires full redeploy | Prompt-as-Code with independent deployment (P-PO-01) |
| A-PO-04 | **"Works on My Laptop"** | Prod Ops | Behavior varies with model versions, temperatures | Shadow deployment + staging evaluation (P-PO-03) |
| A-PO-05 | **Ignoring Cost** | Prod Ops | Recursive loops can burn hundreds of dollars/hour | Cost attribution + budgets (P-PO-07) |
| A-PO-06 | **Alert Fatigue** | Prod Ops | Too many alerts; real issues missed | Tiered alerting (P-PO-08) |

### 9.3.3 Architecture Anti-Patterns

| # | Anti-Pattern | Category | Why It Fails | What to Do Instead |
|---|---|---|---|---|
| A-AR-01 | **Premature Microservices** | Architecture | 15 services with 3 developers; operational overhead kills velocity | Start modular monolith (P-AR-01) |
| A-AR-02 | **Distributed Monolith** | Architecture | Separately deployed but tightly coupled; worst of both worlds | True decoupling with API contracts (P-AR-05) |
| A-AR-03 | **Shared Database** | Architecture | Multiple services sharing tables; schema changes break everything | Database-per-service + event communication |
| A-AR-04 | **Event Spaghetti** | Architecture | Dozens of unversioned events flowing everywhere | Schema registry + event catalog |
| A-AR-05 | **Serverless for Everything** | Architecture | Cold starts for latency-sensitive agent core | Hybrid deployment (P-AR-02) |
| A-AR-06 | **"We'll Refactor Later"** | Architecture | Spaghetti monolith; refactor never happens | Clean boundaries from Day 1 (P-AR-01) |

### 9.3.4 Knowledge Graph Anti-Patterns

| # | Anti-Pattern | Category | Why It Fails | What to Do Instead |
|---|---|---|---|---|
| A-KG-01 | **Pure Vector RAG** | Knowledge | Can't answer relationship queries (dependencies, ownership) | GraphRAG (P-KG-01) |
| A-KG-02 | **Stale Graph** | Knowledge | Not maintained; agents give wrong answers within weeks | Event-driven ingestion + reconciliation (P-KG-03) |
| A-KG-03 | **No Entity Resolution** | Knowledge | Same person = 5 nodes; corrupts all analytics | Entity resolution service (P-KG-04) |
| A-KG-04 | **Unbounded Traversals** | Knowledge | Single query loads entire graph; crashes | Depth limits on all traversals (P-KG-06) |
| A-KG-05 | **No Relationship Properties** | Knowledge | Losing "hard" vs. "soft" dependency distinction | Rich edge properties with strict schema (P-KG-02) |

### 9.3.5 Security Anti-Patterns

| # | Anti-Pattern | Category | Why It Fails | What to Do Instead |
|---|---|---|---|---|
| A-SE-01 | **God-Mode Service Account** | Security | Any prompt injection = full system access | OAuth delegation (P-SE-01) |
| A-SE-02 | **Prompt Concatenation** | Security | `f"Do {task}"` in code; injection-prone, unversionable | Immutable prompt templates with CI/CD (P-PO-01) |
| A-SE-03 | **Trust-the-LLM-Output** | Security | LLM outputs invalid JSON, unsafe content, hallucinated data | Always validate outputs (P-SE-05) |
| A-SE-04 | **Security as Afterthought** | Security | Bolting on security after the agent is built; architectural gaps | Defense-in-depth from Day 1 (P-SE-02) |
| A-SE-05 | **Network Access in Sandboxes** | Security | Code execution can exfiltrate data | No-egress sandboxes (P-SE-06) |
| A-SE-06 | **Ignoring Indirect Injection** | Security | Malicious content in Jira tickets/PRs attacks agent | Scan all data sources with guardrail LLM (P-SE-03) |
| A-SE-07 | **PII in Logs** | Security | Full prompts logged without redaction; compliance violation | PII scrubbing in logging pipeline |

### 9.3.6 Tech Stack Anti-Patterns

| # | Anti-Pattern | Category | Why It Fails | What to Do Instead |
|---|---|---|---|---|
| A-TS-01 | **Single LLM Provider** | Tech Stack | Provider outage = total system failure | Multi-model with fallback (P-TS-01) |
| A-TS-02 | **Direct Provider API Calls** | Tech Stack | No unified monitoring, no fallback, no cost tracking | LLM abstraction layer (P-TS-02) |
| A-TS-03 | **Over-Provisioning Day 1** | Tech Stack | Kafka cluster for 5 users; massive waste | Start small, graduate (P-TS-03) |
| A-TS-04 | **Building Custom Everything** | Tech Stack | Custom vector DB, framework, observability; years of effort | Use proven open-source and managed tools |
| A-TS-05 | **Framework Lock-in** | Tech Stack | Business logic tightly coupled to LangChain internals | Isolate framework behind your own interfaces (P-TS-05) |
| A-TS-06 | **Fine-Tuning First** | Tech Stack | Expensive, slow, model-version locked | RAG first, fine-tune only when measured need exists |

---

## 9.4 Pattern Decision Flowchart

Use this flowchart when facing a design decision:

```mermaid
graph TD
    A["Design Decision<br/>Needed"] --> B{"Is this a<br/>security decision?"}
    B -->|Yes| C["Apply Defense-in-Depth (P-SE-02)<br/>Fail-Closed (P-SE-05)<br/>OAuth Delegation (P-SE-01)"]
    B -->|No| D{"Does it involve<br/>agent autonomy?"}
    D -->|Yes| E["Apply Risk-Tiered Execution (P-AD-05)<br/>Progressive Autonomy (P-AD-06)<br/>HITL for high-risk"]
    D -->|No| F{"Is it an<br/>architecture decision?"}
    F -->|Yes| G{"What phase<br/>are you in?"}
    G -->|Phase 1-2| H["Modular Monolith (P-AR-01)<br/>Start Small (P-TS-03)"]
    G -->|Phase 3+| I["Hybrid Deployment (P-AR-02)<br/>Extract as needed (P-AR-03)"]
    F -->|No| J{"Is it about<br/>data/retrieval?"}
    J -->|Yes| K["GraphRAG (P-KG-01)<br/>Strict Ontology (P-KG-02)<br/>Provenance (P-KG-05)"]
    J -->|No| L{"Is it about<br/>production ops?"}
    L -->|Yes| M["Prompt-as-Code (P-PO-01)<br/>Golden Dataset (P-PO-02)<br/>Durable Execution (P-PO-05)"]
    L -->|No| N["Document the decision<br/>in an ADR (P-AR-07)"]
```

---

## 9.5 Cross-Cutting Concerns Matrix

Some patterns apply universally across all sections:

| Concern | Sections Affected | Key Patterns | Key Anti-Patterns |
|---|---|---|---|
| **Observability** | All | P-TS-06 (Day 1), P-PO-08 (Tiered Alerts), P-AD-07 (Thought Logging) | A-PO-06 (Alert Fatigue) |
| **Security** | All | P-SE-01 through P-SE-07 | A-SE-01 through A-SE-07 |
| **Cost** | Sections 2, 3, 7, 8 | P-PO-07 (Attribution), P-TS-01 (Multi-Model), P-PO-06 (Caching) | A-PO-05 (Ignoring Cost), A-TS-03 (Over-Provisioning) |
| **Reliability** | All | P-PO-05 (Durable Execution), P-AD-01 (State Graph), P-KG-03 (Event Ingestion) | A-PO-01 (Synchronous), A-AD-02 (Unbounded Loops) |
| **Scalability** | Sections 2, 5, 7 | P-AR-02 (Hybrid), P-TS-03 (Graduate Up), P-KG-06 (Tiered Depth) | A-AR-01 (Premature Microservices), A-TS-03 (Over-Provisioning Day 1) |
| **User Trust** | Sections 1, 3, 8 | P-AD-06 (Progressive Autonomy), P-AD-05 (Risk-Tiered), Phase gating (8.8) | A-AD-03 (God-Mode), Big Bang Launch |

---

## 9.6 Final Principles

> [!IMPORTANT]
> These are the non-negotiable principles that underpin every decision in this architecture:

1. **Reliability over autonomy**. A predictable agent that correctly handles 95% of defined workflows beats an unpredictable agent that "magically" handles 60% of arbitrary tasks.

2. **Security by design, not by afterthought**. Every data path, every tool call, every LLM interaction is secured from Day 1.

3. **Observable by default**. If you can't see what the agent is thinking and doing, you can't operate it in production.

4. **Progressive trust**. Start read-only. Earn write-with-approval. Earn autonomy. Never skip phases.

5. **Humans in the loop, not out of it**. The goal is to augment human decision-making, not replace it. The agent prepares; the human decides (until the decision is proven mechanical and low-risk).

6. **Measure everything, assume nothing**. Every parameter — model quality, response latency, cost per query, user satisfaction — is measured, not assumed.

7. **Start simple, evolve deliberately**. pgvector before Qdrant. Redis Streams before Kafka. Modular monolith before microservices. Feature flags before full rollouts.

8. **Own your abstractions**. Use frameworks (LangGraph, LiteLLM) but isolate them behind your own interfaces. You must be able to swap any component without rewriting your business logic.

9. **The agent serves the user, not the other way around**. If the agent creates more work than it saves, it has failed — regardless of how technically sophisticated it is.

---

*End of Enterprise AI Agentic Architecture Deep Dive.*

*Document Version: 1.0*
*Last Updated: April 2026*
*Applicable to: Scrum Master, Developer, QA, Business Analyst, Product Owner, DevOps Agent Personas*
