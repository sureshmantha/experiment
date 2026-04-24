# Agentic AI Implementation Runbook — Sessions 6–10

## Document Navigation

| Part | Sessions | Focus Area |
|---|---|---|
| Part 1 | 1–5 | Foundations: Transformers, LLMs, First Agent, MCP, Reasoning |
| **📍 This Document** | 6–10 | Core Architecture: Cognitive Design, Memory, Multi-Agent, Browser, Desktop |
| Part 3 | 11–15 | Integration: Channels, Safety, A2A, A2UI, Routing & Economics |
| Part 4 | 16–20 | Advanced: Event-Driven, Agentic Coding, Evaluation, Platform, Capstone |

---

# Session 6 — Cognitive Architecture & Adaptive Planning

> **Goal**: Design the 4-layer cognitive pipeline (Perception → Memory → Decision → Action) with strategy profiles and adaptive retry.

---

## 6.1 ELI5: The Agent's Brain Structure

Think of a human receiving a work request:
1. **Perception**: You read the email / hear the message (WHAT happened?)
2. **Memory**: You recall related projects, past decisions, team capacity (WHAT do I already know?)
3. **Decision**: You think about options, weigh trade-offs, pick a plan (WHAT should I do?)
4. **Action**: You type the reply, update the spreadsheet, send the Slack message (DO it)

An AI agent needs the same four layers, each as a distinct software component.

---

## 6.2 The 4-Layer Cognitive Pipeline

```mermaid
graph LR
    subgraph "Layer 1: Perception"
        P1[Input Normalization]
        P2[Intent Classification]
        P3[Entity Extraction]
        P4[Context Enrichment]
    end
    
    subgraph "Layer 2: Memory"
        M1[Working Memory<br/>Current context]
        M2[Episodic Retrieval<br/>Past interactions]
        M3[Semantic Retrieval<br/>Knowledge graph]
        M4[Procedural Lookup<br/>Available tools & workflows]
    end
    
    subgraph "Layer 3: Decision"
        D1[Strategy Selection<br/>Which approach to use?]
        D2[Plan Generation<br/>What steps to take?]
        D3[Risk Assessment<br/>What could go wrong?]
        D4[Confidence Scoring<br/>Am I sure enough to act?]
    end
    
    subgraph "Layer 4: Action"
        A1[Tool Execution<br/>Call APIs, run queries]
        A2[Response Generation<br/>Compose output]
        A3[Side Effects<br/>Notifications, logs, cache updates]
        A4[Feedback Collection<br/>Was this helpful?]
    end
    
    P1 --> P2 --> P3 --> P4 --> M1
    M1 --> M2 --> M3 --> M4 --> D1
    D1 --> D2 --> D3 --> D4 --> A1
    A1 --> A2 --> A3 --> A4
```

### Layer 1: Perception — Detailed Design

| Component | What It Does | Implementation |
|---|---|---|
| **Input Normalization** | Converts raw input (Slack message, API call, webhook) into canonical format | Parse multimodal inputs (text, images, files); strip formatting; extract metadata (user, channel, timestamp) |
| **Intent Classification** | Determines what the user wants (question, command, status update, complaint) | LLM-based classifier or fine-tuned small model; returns intent enum + confidence score |
| **Entity Extraction** | Identifies key entities: team names, ticket IDs, sprint numbers, people, dates | NER model or structured extraction prompt; returns typed entities |
| **Context Enrichment** | Adds background context the user didn't explicitly provide | Look up user's team, role, current sprint, recently viewed tickets; attach to request |

**Example walkthrough:**
```
Raw Input: "hey can u check if alpha-201 is blocked?" 
                 (from Slack, user: alice, channel: #team-alpha)

After Perception:
{
  "normalized_text": "Check if ALPHA-201 is blocked",
  "intent": "status_query",
  "confidence": 0.94,
  "entities": {
    "ticket_id": "ALPHA-201",
    "query_type": "blocker_status"
  },
  "context": {
    "user": "alice",
    "team": "Team Alpha",
    "role": "developer",
    "current_sprint": "Sprint 43",
    "source": "slack",
    "channel": "#team-alpha"
  }
}
```

### Layer 2: Memory — Detailed Design

The memory layer assembles relevant context from multiple sources:

```
Memory Assembly Algorithm:

1. Load WORKING MEMORY (current conversation history)
   → Token budget: 20% of context window

2. Query EPISODIC MEMORY (have we discussed ALPHA-201 before?)
   → Vector search: embed("ALPHA-201 blocked status") → top-5 results
   → Token budget: 10% of context window

3. Query SEMANTIC MEMORY (what do we know about ALPHA-201?)
   → Graph traversal: ALPHA-201 → ASSIGNED_TO, BLOCKED_BY, DEPENDS_ON
   → Token budget: 25% of context window

4. Load PROCEDURAL MEMORY (what tools can check blocker status?)
   → Lookup: tools matching intent "status_query" + entity "ticket"
   → Available: get_ticket_details, get_blockers, get_sprint_status
   → Token budget: 15% of context window

5. Reserve remaining 30% for LLM reasoning + output
```

### Layer 3: Decision — Detailed Design

#### Strategy Profiles

Define different strategies the agent can use depending on the situation:

| Strategy Profile | When to Use | How It Works | Token Cost |
|---|---|---|---|
| **Direct Response** | Simple factual questions, greetings | Single LLM call, no tools | Low |
| **Single Tool Lookup** | Status queries, simple data retrieval | One tool call → format result | Low |
| **ReAct Exploration** | Open-ended questions, debugging | Iterative think-act cycles | Medium |
| **Plan-and-Execute** | Multi-step tasks, report generation | Generate plan → execute steps | High |
| **Multi-Agent Delegation** | Complex tasks spanning multiple domains | Route to specialist sub-agents | High |
| **Human Escalation** | Low confidence, high risk, unclear intent | Escalate to human with context summary | Zero (LLM) |

**Strategy Selection Logic:**
```
def select_strategy(intent, confidence, entities, risk_level):
    if confidence < 0.5:
        return "human_escalation"
    
    if intent == "greeting" or intent == "simple_qa":
        return "direct_response"
    
    if intent == "status_query" and len(entities) == 1:
        return "single_tool_lookup"
    
    if intent in ["analysis", "debugging", "investigation"]:
        return "react_exploration"
    
    if intent in ["report_generation", "bulk_operation", "planning"]:
        return "plan_and_execute"
    
    if intent in ["cross_team_analysis", "dependency_mapping"]:
        return "multi_agent_delegation"
    
    # Default: moderate approach
    return "react_exploration"
```

### Layer 4: Action — Detailed Design

| Component | What It Does | Key Considerations |
|---|---|---|
| **Tool Execution** | Execute the decided tools with proper error handling | Timeouts, retries, circuit breakers, permission checks |
| **Response Generation** | Compose the final output from tool results and reasoning | Format for the target channel (Slack markdown, HTML, JSON) |
| **Side Effects** | Update memory, invalidate caches, send notifications | Must be idempotent; failure shouldn't block response delivery |
| **Feedback Collection** | Present thumbs up/down, track whether user asked follow-ups | Store feedback for prompt improvement pipeline |

---

## 6.3 Adaptive Retry and Error Recovery

### The Retry Cascade

When an action fails, don't just retry blindly. Adapt the strategy:

```
Retry Cascade:

Attempt 1: Execute with original strategy
  ↓ (failed)
Attempt 2: Retry with exponential backoff (tool might be temporarily down)
  ↓ (failed)
Attempt 3: Try alternative tool (if available)
  ↓ (failed)
Attempt 4: Simplify the request (use cached/approximate data)
  ↓ (failed)
Attempt 5: Graceful degradation (tell user what you CAN provide)
  ↓ (if all else fails)
Final: Escalate to human with full error context
```

### Adaptive Strategy Switching

```
If ReAct exploration exceeds 8 iterations without progress:
  → Switch to Plan-and-Execute (more structured approach)

If Plan-and-Execute fails at step 3 of 6:
  → Log partial results
  → Re-plan from step 3 with updated context
  → If re-plan fails, switch to Human Escalation with partial results

If tool consistently fails (3 failures in 5 minutes):
  → Circuit breaker: mark tool as unavailable
  → Inform user: "Jira integration is temporarily unavailable"
  → Offer alternatives: "I can answer from cached data (last updated 10 minutes ago)"
```

---

## 6.4 Patterns & Anti-Patterns — Session 6

| Pattern | Description |
|---|---|
| **4-Layer Separation** | Keep perception, memory, decision, and action as distinct layers with clear interfaces |
| **Strategy Profiles** | Pre-define named strategies; select based on intent, complexity, and confidence |
| **Adaptive Retry Cascade** | Escalate from simple retry → alternative tool → degraded response → human escalation |
| **Context Enrichment** | Automatically add user/team/project context even when not explicitly provided |
| **Confidence-Gated Actions** | Actions require minimum confidence threshold; below threshold → escalate |

| Anti-Pattern | Why It Fails |
|---|---|
| **Monolithic Processing** | All four layers in one function; impossible to test, debug, or swap components |
| **Blind Retry** | Retrying the exact same failing request 5 times; wastes tokens and time |
| **No Strategy Selection** | Using the same approach (e.g., ReAct) for every request regardless of complexity |
| **Ignoring Confidence** | Acting on low-confidence predictions without human verification |

---

# Session 7 — Memory Systems & Modern RAG

> **Goal**: Build 3-tier memory (preferences, episodic, factual) with hybrid retrieval and semantic chunking.

---

## 7.1 ELI5

Your phone has three types of memory:
1. **Settings** (preferences): Dark mode ON, language English, notification sounds OFF
2. **Photo album** (episodic): Memories of specific events — vacation in July, birthday party in March
3. **Wikipedia** (factual/semantic): General knowledge — what is the capital of France, how does gravity work

An AI agent needs the same three types.

---

## 7.2 The 3-Tier Memory Architecture

```mermaid
graph TB
    subgraph "Tier 1: Preference Memory (User Model)"
        P1[Communication Style<br/>detailed vs. brief]
        P2[Notification Preferences<br/>Slack DM vs. channel vs. email]
        P3[Report Format<br/>tables vs. prose vs. charts]
        P4[Autonomy Level<br/>ask-before-acting vs. just-do-it]
        P5[Working Hours<br/>timezone, availability]
    end
    
    subgraph "Tier 2: Episodic Memory (What Happened)"
        E1[Conversation History<br/>past interactions]
        E2[Decision Log<br/>what was decided and why]
        E3[Action History<br/>what the agent did and outcomes]
        E4[Feedback Signals<br/>thumbs up/down, corrections]
    end
    
    subgraph "Tier 3: Factual/Semantic Memory (What Is True)"
        F1[Knowledge Graph<br/>entities and relationships]
        F2[Documentation<br/>confluence, wikis, READMEs]
        F3[Code Knowledge<br/>repos, functions, dependencies]
        F4[Organizational Data<br/>teams, roles, processes]
    end
```

### Tier 1: Preference Memory — Implementation

Stored in a relational database (PostgreSQL) per user:

```
Table: user_preferences
  user_id:              VARCHAR PRIMARY KEY
  communication_style:  ENUM('concise', 'detailed', 'technical')
  response_format:      ENUM('markdown', 'plain_text', 'json')
  notification_channel: ENUM('slack_dm', 'slack_channel', 'email', 'dashboard')
  autonomy_level:       ENUM('ask_always', 'ask_high_risk', 'auto_low_risk', 'full_auto')
  timezone:             VARCHAR
  working_hours_start:  TIME
  working_hours_end:    TIME
  custom_preferences:   JSONB  -- extensible key-value store
  updated_at:           TIMESTAMP
```

**How the agent uses preferences:**
```
Prompt injection based on preferences:

If user.communication_style == 'concise':
  system_prompt += "Keep responses brief. Use bullet points. Max 3 sentences per topic."

If user.communication_style == 'detailed':
  system_prompt += "Provide thorough analysis with data points, reasoning, and recommendations."

If user.autonomy_level == 'ask_high_risk':
  agent_config.hitl_threshold = "high_risk_only"
```

**Learning preferences automatically:**
```
After each interaction:
  if user edited agent's response → learn preferred format
  if user said "too long" → set communication_style = 'concise'
  if user said "tell me more" → set communication_style = 'detailed'
  if user always approves low-risk actions → suggest increasing autonomy
```

### Tier 2: Episodic Memory — Implementation

Stored in a Vector Database (Qdrant/Pinecone) for semantic retrieval:

```
Each episode is stored as:
{
  "id": "ep_20260415_abc123",
  "user_id": "alice",
  "timestamp": "2026-04-15T10:30:00Z",
  "type": "conversation",        // conversation, decision, action, feedback
  "summary": "Discussed Sprint 42 velocity drop. Identified QA bottleneck. 
              Decided to add 1 QA resource for Sprint 43.",
  "entities": ["Sprint 42", "Sprint 43", "Team Alpha", "QA"],
  "outcome": "positive",         // positive, negative, neutral, pending
  "embedding": [0.12, -0.34, ...]  // vector embedding of summary
}
```

**Retrieval at query time:**
```
User asks: "What did we decide about the QA bottleneck?"

1. Embed query → vector
2. Search episodic memory: cosine_similarity(query_vector, episode_embeddings)
3. Filter: user_id = current_user OR team = current_team
4. Top-3 results injected into context:
   "Previous relevant interactions:
    - April 10: Discussed QA bottleneck in Sprint 42. Decided to add 1 QA resource.
    - April 5: First noticed QA delay affecting 3 stories.
    - March 28: QA team requested additional headcount for Q2."
```

### Tier 3: Factual Memory — Implementation

Hybrid storage: Knowledge Graph (Neo4j) + Vector Database + Document Store:

```
Factual knowledge sources:
├── Knowledge Graph (Neo4j)
│   ├── Teams, People, Services, Dependencies
│   ├── Sprint history, velocity trends
│   └── Code ownership, architecture relationships
│
├── Vector Database (Qdrant)
│   ├── Confluence documentation chunks
│   ├── README files and code comments
│   └── Slack thread summaries
│
└── Document Store (S3 / PostgreSQL)
    ├── Full documents (for reference, not retrieval)
    ├── Meeting transcripts
    └── Architecture decision records
```

---

## 7.3 Modern RAG — Beyond Basic Retrieval

### The RAG Evolution

```
Basic RAG (2023):
  Query → Embed → Search vector DB → Top-K results → LLM → Answer
  Problem: Low precision, misses relationships, no structure

Advanced RAG (2024):
  Query → Rewrite query → Search multiple sources → Re-rank → LLM → Answer
  Better: Higher precision, still misses structure

Hybrid RAG (2025-2026):
  Query → Analyze → Graph traversal + Vector search + Keyword search
  → Re-rank → Summarize context → LLM → Self-verify answer
  Best: Structured + unstructured, verified outputs
```

### Hybrid Retrieval Pipeline

```mermaid
graph TB
    Q[User Query] --> QA[Query Analyzer<br/>Extract entities, intent, type]
    
    QA --> V[Vector Search<br/>Semantic similarity<br/>Qdrant / Pinecone]
    QA --> K[Keyword Search<br/>BM25 / Full-text<br/>Elasticsearch]
    QA --> G[Graph Traversal<br/>Relationship queries<br/>Neo4j Cypher]
    
    V --> RR[Reciprocal Rank Fusion<br/>Merge and re-rank results]
    K --> RR
    G --> RR
    
    RR --> CTX[Context Assembly<br/>Deduplicate, format,<br/>respect token budget]
    CTX --> LLM[LLM Generation<br/>Answer grounded in context]
    LLM --> VER[Self-Verification<br/>Does the answer match the sources?]
    VER --> OUT[Final Response<br/>With source citations]
```

### Semantic Chunking — How to Split Documents

**The problem**: Documents must be split into chunks for embedding. Bad chunking = bad retrieval.

| Strategy | How It Works | Best For |
|---|---|---|
| **Fixed-size** | Split every 512 tokens | Simple, uniform; poor for structured docs |
| **Sentence-based** | Split on sentence boundaries | Paragraphs of prose |
| **Paragraph-based** | Split on double newlines | Well-formatted documents |
| **Semantic chunking** | Split when embedding similarity drops (meaning changes) | Mixed-content documents |
| **Hierarchical** | Parent chunks (whole section) + child chunks (paragraphs) | Long documents with sections |
| **Code-aware** | Split on function/class boundaries | Source code, config files |

**Recommended: Hierarchical Chunking**

```
Document: "Sprint 42 Retrospective"

Level 0 (Document): Entire retrospective (stored for reference, not embedded)

Level 1 (Sections):
  Chunk 1A: "What Went Well" section (full text)
  Chunk 1B: "What Didn't Go Well" section (full text)
  Chunk 1C: "Action Items" section (full text)

Level 2 (Paragraphs within sections):
  Chunk 2A-1: First paragraph of "What Went Well"
  Chunk 2A-2: Second paragraph of "What Went Well"
  ...

Search strategy:
  1. Search Level 2 chunks (fine-grained)
  2. If a Level 2 chunk matches, retrieve its parent Level 1 chunk for context
  3. Inject both the specific paragraph and the surrounding section
```

### Reciprocal Rank Fusion (RRF) — Merging Results

When you search across multiple sources (vector, keyword, graph), you get multiple ranked lists. RRF merges them:

```
RRF Score = Σ (1 / (k + rank_i))

Where:
  k = constant (typically 60)
  rank_i = position in result list i

Example:
  Document A: Vector rank #1, Keyword rank #5, Graph rank #3
  RRF = 1/(60+1) + 1/(60+5) + 1/(60+3) = 0.0164 + 0.0154 + 0.0159 = 0.0477

  Document B: Vector rank #3, Keyword rank #1, Graph rank not found
  RRF = 1/(60+3) + 1/(60+1) + 0 = 0.0159 + 0.0164 + 0 = 0.0323

  Result: Document A ranks higher (appears in all three sources)
```

---

## 7.4 Patterns & Anti-Patterns — Session 7

| Pattern | Description |
|---|---|
| **3-Tier Memory** | Separate preference, episodic, and factual memory with purpose-appropriate storage |
| **Hybrid Retrieval (RRF)** | Combine vector + keyword + graph search; merge with reciprocal rank fusion |
| **Hierarchical Chunking** | Multi-level chunks (document → section → paragraph) with parent-child retrieval |
| **Automatic Preference Learning** | Infer user preferences from behavior (edits, feedback, explicit settings) |
| **Memory Consolidation** | Periodically summarize episodic memories; promote patterns to factual knowledge |
| **Source Citations** | Always include references to source documents in RAG-generated answers |

| Anti-Pattern | Why It Fails |
|---|---|
| **Fixed-size Chunking for Everything** | Splits mid-sentence, breaks code blocks, loses section context |
| **Vector-Only Retrieval** | Misses keyword-exact matches and structured relationships |
| **Unlimited Memory Injection** | Stuffing all memory tiers into context; exceeds token budget |
| **No Memory Expiry** | Year-old episodic memories polluting retrieval; outdated decisions resurface |
| **Shared Memory Across Users** | Alice sees Bob's private conversation history in her retrieval results |

---

# Session 8 — Multi-Agent Systems & DAG Architecture

> **Goal**: Coordinate multiple agents using directed acyclic graphs with parallel execution and session persistence.

---

## 8.1 ELI5

Instead of one person doing everything (answering questions, writing reports, checking code, testing), you have a team. Each team member specializes in something. A manager assigns tasks, team members work in parallel when possible, and everything comes together at the end.

A DAG (Directed Acyclic Graph) is just a fancy name for a flowchart that never loops back on itself — tasks flow forward through defined paths.

---

## 8.2 Multi-Agent Coordination Models

### Model 1: Sequential Pipeline

```
Agent A → Agent B → Agent C → Output
```

```
Example: Story Generation Pipeline

[Requirements Agent]     → Extracts user needs from raw input
        ↓
[Story Writer Agent]     → Drafts user story with acceptance criteria
        ↓
[QA Review Agent]        → Reviews story for testability, edge cases
        ↓
[Estimation Agent]       → Estimates story points based on complexity
        ↓
Output: Complete, reviewed, estimated user story
```

### Model 2: Parallel Fan-Out / Fan-In

```
              ┌→ Agent B ─┐
Agent A →─────┤            ├──→ Agent D → Output
              └→ Agent C ─┘
```

```
Example: Sprint Health Analysis

[Data Gatherer]              → Triggers parallel data collection
    ├→ [Velocity Analyzer]   → Pulls velocity data, trends
    ├→ [Blocker Analyzer]    → Identifies all blocked stories
    ├→ [Code Quality Agent]  → Checks test coverage, PR size
    └→ [Team Capacity Agent] → Checks availability, workload
              ↓
[Synthesis Agent]            → Merges all analyses into coherent report
              ↓
Output: Comprehensive sprint health report
```

### Model 3: Conditional Branching (Router)

```
              ┌→ Agent B (if condition X)
Agent A → ────┤→ Agent C (if condition Y)
              └→ Agent D (if condition Z)
```

```
Example: Incoming Request Router

[Intent Classifier]       → Classifies user intent
    ├→ [Sprint Agent]     → (if sprint-related)
    ├→ [Code Agent]       → (if code-related)
    ├→ [Planning Agent]   → (if planning-related)
    └→ [General QA Agent] → (if unclear/general)
```

### Model 4: DAG (Directed Acyclic Graph) — The General Case

```mermaid
graph TD
    START[User Request] --> A[Parse & Classify]
    A --> B[Gather Sprint Data]
    A --> C[Gather Code Metrics]
    B --> D[Analyze Velocity]
    B --> E[Identify Blockers]
    C --> F[Code Quality Check]
    D --> G[Synthesize Report]
    E --> G
    F --> G
    G --> H{Risk Level?}
    H -->|Low| I[Auto-deliver Report]
    H -->|High| J[Flag for Human Review]
    J --> K[Human Reviews]
    K --> I
    I --> END[Deliver to User]
```

**Key properties of a DAG:**
- **Directed**: Data flows in one direction (no backward loops)
- **Acyclic**: No cycles (prevents infinite loops)
- **Parallel execution**: Independent branches run simultaneously
- **Deterministic**: Given the same inputs and conditions, produces the same flow

---

## 8.3 Implementing DAGs with LangGraph

### LangGraph State Graph Concepts

```
State Graph Components:

1. STATE: A typed dictionary shared across all nodes
   {
     "messages": [...],
     "sprint_data": null,
     "code_metrics": null,
     "analysis_complete": false,
     "final_report": null
   }

2. NODES: Functions that transform state
   def gather_sprint_data(state):
       data = jira_tool.get_sprint_status(...)
       return {"sprint_data": data}

3. EDGES: Connections between nodes
   - Normal edges: always follow this path
   - Conditional edges: follow path based on state

4. CHECKPOINTS: Automatic state persistence after each node
   - If worker crashes, resume from last checkpoint
   - If human approval needed, state persists while waiting
```

### Session Persistence

For long-running multi-agent workflows:

```
Session Persistence Architecture:

┌──────────────────────────────────────┐
│ Agent Session                        │
│                                      │
│ Session ID: sess_abc123              │
│ User: alice                          │
│ Created: 2026-04-15T10:00:00Z       │
│ Status: waiting_for_approval         │
│                                      │
│ State Snapshot (serialized):         │
│ {                                    │
│   "current_node": "human_review",    │
│   "completed_nodes": [              │
│     "parse", "gather_sprint",        │
│     "gather_code", "analyze"         │
│   ],                                 │
│   "intermediate_results": {         │
│     "sprint_data": {...},            │
│     "code_metrics": {...},           │
│     "analysis": {...}                │
│   }                                  │
│ }                                    │
│                                      │
│ Storage: PostgreSQL / Redis          │
│ TTL: 24 hours (configurable)         │
└──────────────────────────────────────┘

When human approves:
  → Load session state from storage
  → Resume graph execution from "human_review" node
  → Continue to completion
```

---

## 8.4 Parallel Execution Patterns

### Fan-Out with Independent Agents

```
Execution Timeline:

Time →→→→→→→→→→→→→→→→→→→→→→→→→→

Sequential (bad):
|--Agent A(3s)--|--Agent B(5s)--|--Agent C(2s)--|
Total: 10 seconds

Parallel (good):
|--Agent A(3s)--|
|------Agent B(5s)------|
|--Agent C(2s)--|
                        |--Merge(1s)--|
Total: 6 seconds (limited by slowest agent)
```

### Thread-Safe State Management

When agents run in parallel, they must not corrupt shared state:

```
Strategy 1: Isolated Sub-States (Recommended)
  Each parallel agent writes to its own key in the state dict:
  state["velocity_analysis"] = agent_1_result  (only Agent 1 writes here)
  state["blocker_analysis"]  = agent_2_result  (only Agent 2 writes here)
  state["code_analysis"]     = agent_3_result  (only Agent 3 writes here)

Strategy 2: Merge Function
  Each parallel agent returns its updates
  A merge function combines them after all agents complete:
  def merge_results(results_list):
      return {k: v for result in results_list for k, v in result.items()}
```

---

## 8.5 Patterns & Anti-Patterns — Session 8

| Pattern | Description |
|---|---|
| **DAG-Based Orchestration** | Model workflows as directed acyclic graphs; nodes are agents, edges are state transitions |
| **Fan-Out/Fan-In Parallelism** | Run independent agents concurrently; merge results when all complete |
| **Checkpoint-Based Persistence** | Save state after every node; support resume after crashes and human-in-the-loop pauses |
| **Isolated Write Keys** | Each parallel agent writes to its own state key; prevents race conditions |
| **Conditional Routing** | Branch execution path based on runtime state (intent, risk level, confidence) |
| **Timeout per Node** | Each agent in the graph has an independent timeout; prevents one agent from blocking the pipeline |

| Anti-Pattern | Why It Fails |
|---|---|
| **Cyclic Agent Graphs** | Agent A calls Agent B which calls Agent A; infinite loop, unbounded cost |
| **Shared Mutable State** | Multiple parallel agents writing to the same state key; race conditions, lost updates |
| **No Checkpointing** | 5-minute workflow crashes at minute 4; starts completely over |
| **Serial When Parallel Is Possible** | Running independent analyses one after another when they have no dependencies |
| **Unbounded Fan-Out** | Spawning 50 parallel agents; overwhelms LLM API rate limits and costs |

---

# Session 9 — Browser Agents & Autonomous Web

> **Goal**: Automate web browsing with Playwright, vision-capable navigation, and multi-source research pipelines.

---

## 9.1 ELI5

Imagine you need to research a topic, but instead of doing it yourself, you teach a robot to use a web browser. The robot can type in search bars, click links, read pages, fill out forms, and even look at screenshots to figure out what's on the screen — just like you would.

---

## 9.2 Browser Automation Architecture

```mermaid
graph TB
    subgraph "Agent Layer"
        AG[Browser Agent<br/>LLM-powered decision maker]
    end
    
    subgraph "Browser Control Layer"
        PW[Playwright Controller<br/>Browser automation API]
        SS[Screenshot Capturer<br/>Visual state capture]
        DOM[DOM Extractor<br/>Structured page content]
    end
    
    subgraph "Browser Instance"
        BR[Headless Chromium<br/>Real browser engine]
    end
    
    subgraph "Processing"
        VIS[Vision Model<br/>Screenshot → description]
        EXT[Content Extractor<br/>HTML → structured text]
        NAV[Navigation Planner<br/>What to click/type next]
    end
    
    AG --> PW
    PW --> BR
    BR --> SS --> VIS --> AG
    BR --> DOM --> EXT --> AG
    AG --> NAV --> PW
```

## 9.3 Two Approaches to Browser Agents

### Approach A: DOM-Based (Structured)

```
How it works:
1. Load page in Playwright
2. Extract DOM elements (links, buttons, inputs, text)
3. Convert to structured representation:
   [Link #1: "Sprint Board" → /boards/team-alpha]
   [Button #2: "Create Story" → onclick]
   [Input #3: "Search" → text field]
   [Text #4: "Sprint 42 - 14 stories"]
4. Send structured DOM to LLM
5. LLM decides: "Click Link #1"
6. Execute action via Playwright
7. Observe new page state → repeat
```

**Pros**: Token-efficient (structured text, not pixels), precise element targeting
**Cons**: Doesn't work on heavily dynamic SPAs, canvas-based UIs, or non-standard elements

### Approach B: Vision-Based (Screenshot)

```
How it works:
1. Load page in Playwright
2. Take screenshot (PNG)
3. Send screenshot to multi-modal LLM (Gemini, GPT-4V)
4. LLM describes what it sees and decides what to do:
   "I see a sprint board with 14 stories. 3 are marked red (blocked).
    I should click on the first blocked story to see details."
5. LLM outputs action: { "type": "click", "x": 342, "y": 256 }
6. Execute click via Playwright at coordinates
7. Take new screenshot → repeat
```

**Pros**: Works on ANY UI (canvas, images, complex layouts), understands visual hierarchy
**Cons**: Expensive (image tokens), slower, less precise (coordinate-based clicks can miss)

### Recommended: Hybrid Approach

```
Strategy:
1. First try DOM extraction → if clean structure available, use it (cheaper, faster)
2. If DOM is insufficient (SPA, canvas, dynamic content):
   → Fall back to screenshot + vision model
3. For verification: take screenshot after action to confirm it worked
```

---

## 9.4 Multi-Source Research Pipeline

### Architecture for Autonomous Web Research

```mermaid
graph TD
    Q[Research Question] --> P[Query Planner<br/>Break into sub-queries]
    
    P --> S1[Source 1: Web Search<br/>Google/Bing API]
    P --> S2[Source 2: Documentation<br/>Official docs sites]
    P --> S3[Source 3: Stack Overflow<br/>Community answers]
    P --> S4[Source 4: GitHub<br/>Code examples, issues]
    
    S1 --> E1[Extract & Summarize]
    S2 --> E2[Extract & Summarize]
    S3 --> E3[Extract & Summarize]
    S4 --> E4[Extract & Summarize]
    
    E1 & E2 & E3 & E4 --> MERGE[Cross-Reference & Merge<br/>Identify consensus, conflicts]
    MERGE --> SYNTH[Synthesis Agent<br/>Comprehensive answer with citations]
    SYNTH --> VERIFY[Fact Verification<br/>Check key claims against sources]
    VERIFY --> OUT[Final Research Report]
```

### Implementation Steps

```
Step 1: Query Decomposition
  Input: "What's the best way to implement rate limiting for our API?"
  Decomposed:
    Q1: "API rate limiting best practices 2026"
    Q2: "rate limiting algorithms (token bucket, sliding window, fixed window)"
    Q3: "rate limiting implementation Python FastAPI"
    Q4: "distributed rate limiting Redis"

Step 2: Parallel Source Querying
  For each Q, search across 2-3 sources in parallel

Step 3: Content Extraction
  For each result URL:
    Navigate with Playwright → extract main content → summarize with LLM

Step 4: Cross-Reference
  Compare summaries → identify common recommendations → flag contradictions

Step 5: Synthesize
  Produce a structured report with:
    - Recommended approach (consensus)
    - Alternative approaches (with trade-offs)
    - Code examples (from reliable sources)
    - Source citations
```

---

## 9.5 Patterns & Anti-Patterns — Session 9

| Pattern | Description |
|---|---|
| **DOM-First, Vision-Fallback** | Try structured DOM extraction first; use screenshots when DOM is insufficient |
| **Action Verification** | After every browser action, verify the expected state change occurred |
| **Multi-Source Cross-Reference** | Research from multiple sources; identify consensus; flag contradictions |
| **Content Extraction Pipeline** | Navigate → extract → summarize → cite. Never rely on raw HTML. |
| **Session Cookies Management** | Handle authentication cookies properly for authenticated browsing |

| Anti-Pattern | Why It Fails |
|---|---|
| **Screenshots for Everything** | Expensive, slow, unnecessary when DOM is available and clean |
| **Clicking Blindly** | Not verifying that a click produced the expected result; cascading errors |
| **Single Source Research** | Trusting one search result; high risk of outdated or incorrect information |
| **Exposing Real Credentials** | Using production credentials in browser automation; use service accounts with limited permissions |
| **No Navigation Limits** | Agent follows links indefinitely; burns tokens and time on tangential content |

---

# Session 10 — Computer Use & Desktop Agents

> **Goal**: Control desktop applications using screen understanding, accessibility trees, and OS-level automation.

---

## 10.1 ELI5

Browser agents browse the web. Desktop agents use the ENTIRE computer. They can open applications, click buttons, type in text fields, read what's on screen, and even interact with native apps like Excel, Outlook, Terminal, and IDEs — just like a person sitting at the computer.

---

## 10.2 Desktop Agent Architecture

```mermaid
graph TB
    subgraph "Agent Layer"
        DA[Desktop Agent<br/>LLM-powered controller]
    end
    
    subgraph "Perception Layer"
        SC[Screen Capture<br/>Full screen / window screenshots]
        AT[Accessibility Tree<br/>Structured UI element tree]
        OCR[OCR Engine<br/>Text extraction from images]
    end
    
    subgraph "Action Layer"
        KB[Keyboard Control<br/>Typing, shortcuts, hotkeys]
        MS[Mouse Control<br/>Click, drag, scroll, hover]
        OS_CMD[OS Commands<br/>CLI, process management]
        APP_API[Application APIs<br/>Office SDK, IDE extensions]
    end
    
    subgraph "Safety Layer"
        SB[Action Sandbox<br/>Restrict to allowed apps]
        RL[Rate Limiter<br/>Prevent rapid-fire actions]
        RB[Rollback Manager<br/>Undo if action goes wrong]
    end
    
    DA --> SC & AT & OCR
    SC & AT & OCR --> DA
    DA --> SB --> KB & MS & OS_CMD & APP_API
    SB --> RL
    SB --> RB
```

---

## 10.3 Three Perception Strategies

### Strategy 1: Accessibility Tree (Structured)

Operating systems expose UI element hierarchies through accessibility APIs (originally for screen readers):

```
Accessibility Tree Example (macOS):

Application: "Visual Studio Code"
├── Window: "project - VS Code"
│   ├── MenuBar
│   │   ├── MenuItem: "File"
│   │   ├── MenuItem: "Edit"
│   │   └── MenuItem: "View"
│   ├── Panel: "Explorer"
│   │   ├── TreeView: "Files"
│   │   │   ├── TreeItem: "src/" (expanded)
│   │   │   │   ├── TreeItem: "agent.py"
│   │   │   │   └── TreeItem: "tools.py"
│   │   │   └── TreeItem: "tests/" (collapsed)
│   ├── Editor: "agent.py"
│   │   ├── TextArea: (line 1) "import openai"
│   │   ├── TextArea: (line 2) "from tools import registry"
│   │   └── ...
│   └── Panel: "Terminal"
│       └── TextArea: "$ python run.py\nServer started on port 8000"
```

**Pros**: Structured, precise, token-efficient, works with screen readers
**Cons**: Not all apps expose complete trees; custom UI widgets may not appear

### Strategy 2: Screenshot + Vision Model

```
Take screenshot → Send to multi-modal model:

Prompt: "You are controlling a desktop computer. 
         Here is a screenshot of the current screen.
         Describe what you see and what UI elements are available."

Model Response: "I see Visual Studio Code with agent.py open. 
                 The terminal panel at the bottom shows a running server.
                 The file explorer on the left shows src/ and tests/ directories.
                 Available actions: I can click on files, type in editor, 
                 use the terminal, or access menus."
```

**Pros**: Works for ANY application, understands visual layout, captures dynamic content
**Cons**: Expensive, slower, coordinate-based actions less precise

### Strategy 3: Hybrid (Recommended)

```
Decision logic:
1. Query accessibility tree
2. If tree is complete and contains needed elements → use tree (cheap, fast)
3. If tree is missing elements or layout matters → take screenshot
4. If screenshot insufficient → combine both for maximum context
```

---

## 10.4 Action Execution — OS-Level Automation

### Keyboard & Mouse Control

```
Action Primitives:

Mouse Actions:
  click(x, y)                    - Left click at coordinates
  double_click(x, y)             - Double click
  right_click(x, y)              - Right click (context menu)
  drag(x1, y1, x2, y2)          - Click and drag
  scroll(x, y, amount)           - Scroll wheel
  move(x, y)                     - Move cursor (hover)

Keyboard Actions:
  type_text("hello world")       - Type a string of characters
  press_key("enter")             - Single key press
  hotkey("cmd", "s")             - Key combination (Cmd+S = save)
  hotkey("cmd", "shift", "p")    - Multi-key combo (VS Code command palette)

OS Actions:
  open_application("Safari")     - Launch application
  switch_to_window("VS Code")   - Bring window to front
  run_command("ls -la")          - Execute shell command
  take_screenshot()              - Capture current screen
```

### Application-Specific APIs (When Available)

Some apps expose APIs that are more reliable than GUI automation:

| Application | API Available? | Recommended Approach |
|---|---|---|
| **VS Code** | Yes (Extension API) | Use extension API for editing, terminal |
| **Microsoft Office** | Yes (Office SDK, COM) | Use SDK for document manipulation |
| **Browsers** | Yes (Playwright) | Use Playwright, not GUI automation |
| **Slack** | Yes (API) | Use Slack API, not desktop app |
| **Jira** | Yes (REST API) | Use REST API, not browser UI |
| **Terminal** | Yes (subprocess) | Execute commands directly, not through GUI |
| **Custom Enterprise Apps** | Usually No | GUI automation with accessibility tree |

> [!IMPORTANT]
> **Rule of thumb: If an API exists, use it.** GUI automation is a last resort. APIs are faster, more reliable, and easier to test. Only use desktop GUI automation for applications that don't expose APIs and can't be controlled any other way.

---

## 10.5 Safety Considerations for Desktop Agents

### Risk Assessment

| Risk | Impact | Mitigation |
|---|---|---|
| **Agent clicks wrong button** | Could delete files, close applications, submit forms | Verification step before destructive actions; undo capability |
| **Agent types in wrong window** | Typing credentials into a chat window instead of a password field | Always verify active window before typing |
| **Infinite action loop** | Agent keeps clicking trying to find an element that isn't there | Max action limits (50 actions per task); timeout |
| **Accessing unauthorized apps** | Agent opens HR system or financial tools that user shouldn't access | Application allowlist; only permitted apps can be controlled |
| **Screen capture data leakage** | Screenshots sent to external LLM contain sensitive data | PII detection on screenshots; use on-premise models for sensitive screens |

### Safety Framework

```
Before EVERY desktop action:
  1. CHECK: Is the target application in the allowlist?
  2. CHECK: Is this action type permitted? (read-only vs. write)
  3. CHECK: Has the action limit been reached?
  4. VERIFY: Is the correct window focused?  
  5. EXECUTE: Perform the action
  6. VERIFY: Did the expected state change occur?
  7. LOG: Record action, screenshot before/after, timestamp
```

---

## 10.6 Patterns & Anti-Patterns — Session 10

| Pattern | Description |
|---|---|
| **API-First, GUI-Last** | Use application APIs when available; GUI automation only for apps without APIs |
| **Accessibility-Tree-First** | Query the structured accessibility tree before taking screenshots |
| **Action Verification Loop** | After every GUI action, verify the expected state change occurred |
| **Application Allowlisting** | Only permit the agent to interact with pre-approved applications |
| **Screenshot Redaction** | Scrub or mask PII in screenshots before sending to external vision models |
| **Action Budgets** | Hard limits on total actions per task; prevent runaway GUI automation |

| Anti-Pattern | Why It Fails |
|---|---|
| **GUI for Everything** | Automating Jira via browser clicks when a REST API exists; fragile, slow, expensive |
| **Blind Typing** | Sending keystrokes without verifying which window is focused; data leakage risk |
| **Coordinate Hardcoding** | Hardcoding click positions (x:342, y:256) instead of using element selectors; breaks on resolution/layout changes |
| **No Action Limits** | Agent enters infinite loop clicking "Next" on a paginated table, forever |
| **Trusting Vision Coordinates** | Vision model says "click at (200, 300)" but the element moved; always cross-reference with accessibility tree if available |

---

*End of Part 2 — Sessions 6–10*
*Continue to Part 3 for Sessions 11–15: Channel Architecture, Safety, A2A, A2UI, and Routing & Economics*
