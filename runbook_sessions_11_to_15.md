# Agentic AI Implementation Runbook — Sessions 11–15

## Document Navigation

| Part | Sessions | Focus Area |
|---|---|---|
| Part 1 | 1–5 | Foundations: Transformers, LLMs, First Agent, MCP, Reasoning |
| Part 2 | 6–10 | Core Architecture: Cognitive Design, Memory, Multi-Agent, Browser, Desktop |
| **📍 This Document** | 11–15 | Integration: Channels, Safety, A2A, A2UI, Routing & Economics |
| Part 4 | 16–20 | Advanced: Event-Driven, Agentic Coding, Evaluation, Platform, Capstone |

---

# Session 11 — Channel Architecture, Voice & Gateway

> **Goal**: Connect agents to WhatsApp, Slack, Discord, voice, and 20+ channels through a unified adapter pattern.

---

## 11.1 ELI5

Your agent is smart, but it's trapped in a box. Unless you plug it into the places where people actually work — Slack, Teams, WhatsApp, email, phone calls, web dashboards — nobody can use it. The Channel Architecture is the set of "plugs" that connect your agent to the real world.

---

## 11.2 The Unified Channel Architecture

### Core Principle: Agent Logic Should Never Know Which Channel It's Talking To

```mermaid
graph TB
    subgraph "Inbound Channels"
        SL[Slack]
        MS[Microsoft Teams]
        WA[WhatsApp Business]
        DC[Discord]
        EM[Email / SMTP]
        SMS[SMS / Twilio]
        WEB[Web Chat Widget]
        VOICE[Voice / Phone]
        JIRA_WH[Jira Webhooks]
        GH_WH[GitHub Webhooks]
    end
    
    subgraph "Channel Gateway"
        GW[Gateway Service<br/>Normalize all inbound messages<br/>to CanonicalMessage format]
    end
    
    subgraph "Agent Core"
        AG[Agent<br/>Processes CanonicalMessage<br/>Returns CanonicalResponse]
    end
    
    subgraph "Outbound Channels"
        SL_O[Slack API]
        MS_O[Teams API]
        WA_O[WhatsApp API]
        DC_O[Discord API]
        EM_O[Email SMTP]
        SMS_O[SMS API]
        WEB_O[WebSocket]
        VOICE_O[Voice TTS]
    end
    
    SL & MS & WA & DC & EM & SMS & WEB & VOICE & JIRA_WH & GH_WH --> GW
    GW --> AG
    AG --> GW
    GW --> SL_O & MS_O & WA_O & DC_O & EM_O & SMS_O & WEB_O & VOICE_O
```

### The Canonical Message Format

All inbound messages are normalized to a single format:

```
CanonicalMessage {
  message_id:     string (UUID)
  channel:        enum (slack, teams, whatsapp, discord, email, sms, web, voice)
  channel_meta: {
    channel_id:   string (e.g., Slack channel ID)
    thread_id:    string (e.g., Slack thread ts)
    guild_id:     string (Discord-specific)
  }
  user: {
    user_id:      string (internal canonical user ID)
    display_name: string
    email:        string
    role:         string
  }
  content: {
    text:         string (normalized plain text)
    rich_text:    string (channel-specific formatting, optional)
    attachments:  [{ type: "image" | "file" | "audio", url: string, mime_type: string }]
  }
  conversation_id: string (maps to session for continuity)
  timestamp:      ISO-8601
  metadata: {
    is_direct_message: boolean
    is_mention:        boolean (e.g., @agent in Slack)
    is_thread_reply:   boolean
    priority:          enum (normal, urgent)
  }
}
```

### The Channel Adapter Pattern

Each channel has an adapter that handles protocol-specific details:

```
ChannelAdapter Interface:

  receive(raw_event) → CanonicalMessage
    - Parse channel-specific payload
    - Extract text, attachments, user info
    - Map channel user ID to canonical user ID
    - Return normalized CanonicalMessage

  send(canonical_response, channel_meta) → void
    - Convert CanonicalResponse to channel-specific format
    - Handle channel-specific formatting (Slack markdown vs. Discord markdown vs. HTML email)
    - Respect channel-specific constraints (message length limits, attachment size)
    - Send via channel API

  supports_feature(feature) → boolean
    - "threading" → true for Slack, Teams; false for SMS
    - "rich_formatting" → true for Slack, Discord; false for SMS
    - "attachments" → true for most; false for voice
    - "reactions" → true for Slack, Discord; false for email
    - "interactive_buttons" → true for Slack, Teams, WhatsApp; false for email
```

### Channel Capability Matrix

| Channel | Threading | Rich Format | Attachments | Buttons | Typing Indicator | Max Message Length |
|---|---|---|---|---|---|---|
| **Slack** | ✅ | ✅ (Markdown + Block Kit) | ✅ | ✅ | ✅ | 40,000 chars |
| **Teams** | ✅ | ✅ (Adaptive Cards) | ✅ | ✅ | ✅ | 28,000 chars |
| **Discord** | ✅ | ✅ (Markdown) | ✅ | ✅ | ✅ | 2,000 chars |
| **WhatsApp** | ✅ | 🟡 (Limited) | ✅ | ✅ (Quick Replies) | ✅ | 4,096 chars |
| **Email** | ✅ (RE: chains) | ✅ (HTML) | ✅ | ❌ | ❌ | Unlimited |
| **SMS** | ❌ | ❌ | ❌ | ❌ | ❌ | 160 chars |
| **Web Chat** | ✅ | ✅ (HTML/Markdown) | ✅ | ✅ | ✅ | Unlimited |
| **Voice** | ❌ | ❌ | ❌ | ❌ | ❌ | ~30s per turn |

### Response Adaptation

The agent generates a `CanonicalResponse`, and the adapter transforms it:

```
CanonicalResponse:
  text: "Sprint 42 is at risk. 3 stories are blocked."
  structured_data: { risk_level: "high", blocked: 3, total: 14 }
  suggested_actions: [
    { label: "View Blockers", action: "show_blocked_tickets" },
    { label: "Escalate", action: "escalate_to_manager" }
  ]

Slack Output:
  Block Kit message with:
  - Header: ⚠️ Sprint 42 Risk Alert
  - Section: "3 stories are blocked (14 total)"
  - Buttons: [View Blockers] [Escalate]

SMS Output:
  "⚠️ Sprint 42 at risk: 3/14 stories blocked. Reply BLOCKERS for details."

Email Output:
  HTML email with formatted table, color-coded risk level, action links

Voice Output:
  TTS: "Sprint 42 is at risk. 3 out of 14 stories are blocked. 
        Would you like me to show the blocked stories or escalate?"
```

---

## 11.3 Voice Channel — Special Considerations

### Voice Pipeline Architecture

```mermaid
graph LR
    MIC[User Speech] --> STT[Speech-to-Text<br/>Whisper / Deepgram / Google STT]
    STT --> AG[Agent Core<br/>Process as text]
    AG --> TTS[Text-to-Speech<br/>ElevenLabs / Google TTS / Azure]
    TTS --> SPEAK[Audio Output]
    
    STT --> VAD[Voice Activity Detection<br/>Know when user stops talking]
```

| Component | Options | Latency Target |
|---|---|---|
| **Speech-to-Text** | Whisper (open source), Deepgram (fastest API), Google STT | < 500ms |
| **Text-to-Speech** | ElevenLabs (most natural), Google TTS, Azure Cognitive | < 500ms |
| **Voice Activity Detection** | Silero VAD (open source), Deepgram streaming | Real-time |
| **Total round-trip target** | STT + Agent + TTS | < 3 seconds |

### Voice-Specific Design Rules

1. **Keep responses short**: Max 2-3 sentences per turn (vs. paragraphs in text channels)
2. **Use confirmation prompts**: "I'll reassign ALPHA-201 to Bob. Should I proceed?"
3. **Handle interruptions**: User should be able to interrupt mid-response
4. **No visual-only data**: Don't read out tables or long lists; offer to send detailed data via another channel
5. **Fallback to text**: "This analysis has detailed data. I'll send it to your Slack. Would you like a brief summary now?"

---

## 11.4 Patterns & Anti-Patterns — Session 11

| Pattern | Description |
|---|---|
| **Canonical Message Format** | All channels normalize to one format; agent logic is channel-agnostic |
| **Adapter Pattern** | Each channel has a dedicated adapter that handles protocol-specific encoding/decoding |
| **Capability-Aware Response** | Response formatter checks what the channel supports before rendering (buttons, rich text, etc.) |
| **Cross-Channel Handoff** | "I'll send the detailed analysis to your email and a summary here in Slack" |
| **Conversation Threading** | Map channel-specific threads to a unified conversation ID for continuity |

| Anti-Pattern | Why It Fails |
|---|---|
| **Channel-Specific Agent Logic** | `if channel == "slack": ...` littered through agent core; impossible to add new channels |
| **One Format for All Channels** | Sending Slack Block Kit JSON to email or SMS; completely broken rendering |
| **Ignoring Message Length Limits** | Sending a 5,000-char response to Discord (max 2,000) or SMS (max 160) |
| **Voice Responses Like Text** | Reading out a 10-row table over voice; terrible UX |

---

# Session 12 — Error Correction, Safety & Container Isolation

> **Goal**: Implement circuit breakers, JSON repair, and Docker-based sandboxing for safe agent execution.

---

## 12.1 ELI5

Things break. APIs go down, LLMs produce garbage JSON, and code might have bugs. Your agent needs to be like a self-healing robot: when something breaks, it fixes what it can, avoids what's dangerous, and asks for help when it's stuck.

---

## 12.2 The Error Correction Stack

```mermaid
graph TB
    subgraph "Layer 1: Input Validation"
        IV[Schema Validation<br/>Reject malformed inputs before processing]
    end
    
    subgraph "Layer 2: Output Repair"
        OR[JSON Repair<br/>Fix malformed LLM outputs]
        SF[Schema Enforcement<br/>Validate against expected schema]
        FB[Fallback Generation<br/>If repair fails, ask LLM to try again]
    end
    
    subgraph "Layer 3: Execution Safety"
        CB[Circuit Breakers<br/>Stop calling failing services]
        RT[Retry Policies<br/>Exponential backoff]
        TO[Timeouts<br/>Hard limits on all operations]
    end
    
    subgraph "Layer 4: Container Isolation"
        DK[Docker Sandbox<br/>Ephemeral containers for code execution]
        NS[Network Isolation<br/>No outbound connectivity]
        RL_SB[Resource Limits<br/>CPU, memory, disk, PID caps]
    end
    
    IV --> OR --> SF --> FB
    FB --> CB --> RT --> TO
    TO --> DK --> NS --> RL_SB
```

---

## 12.3 JSON Repair — Fixing LLM Output

### Common LLM JSON Failures

| Failure Type | Example | Repair Strategy |
|---|---|---|
| **Trailing comma** | `{"a": 1, "b": 2,}` | Strip trailing commas before closing brackets |
| **Single quotes** | `{'key': 'value'}` | Replace single quotes with double quotes |
| **Unquoted keys** | `{key: "value"}` | Add quotes around keys |
| **Missing closing bracket** | `{"a": 1, "b": 2` | Add missing `}` or `]` |
| **Embedded markdown** | `` ```json\n{"a": 1}\n``` `` | Strip markdown code fences |
| **Extra text before/after** | `Sure! Here's the JSON: {"a": 1}` | Extract JSON from text using regex/parser |
| **Truncated output** | `{"stories": [{"id": 1}, {"id": 2` | Detect truncation; re-request with higher max_tokens |
| **Control characters** | JSON with embedded newlines in strings | Escape control characters |

### JSON Repair Pipeline

```
Repair Pipeline (try each step, stop when valid JSON obtained):

Step 1: Try parsing raw output as JSON
  → If valid: ✅ Done

Step 2: Extract JSON from surrounding text
  → Regex: find content between first { and last }
  → Try parsing → If valid: ✅ Done

Step 3: Strip markdown code fences
  → Remove ```json and ``` wrappers
  → Try parsing → If valid: ✅ Done

Step 4: Apply structural repairs
  → Fix trailing commas
  → Fix single quotes to double quotes
  → Add missing closing brackets
  → Try parsing → If valid: ✅ Done

Step 5: Use a JSON repair library (e.g., json-repair)
  → Automated repair of common issues
  → Try parsing → If valid: ✅ Done

Step 6: Re-prompt the LLM (last resort)
  → "Your previous response was not valid JSON. 
      Please respond with ONLY valid JSON matching this schema: {schema}"
  → Max 2 retry attempts

Step 7: Generate fallback/error response
  → Return default values or error response to the caller
```

> [!WARNING]
> **Never silently discard a repair.** Log every repair action. If you're repairing > 10% of LLM outputs, something is wrong with your prompt, model, or temperature settings. Investigate root cause.

---

## 12.4 Circuit Breaker Pattern — Detailed Implementation

### States

```mermaid
stateDiagram-v2
    [*] --> Closed: Normal operation
    Closed --> Open: failure_count >= threshold (5)
    Open --> HalfOpen: After cooldown_period (60s)
    HalfOpen --> Closed: probe_request succeeds
    HalfOpen --> Open: probe_request fails
```

### Per-Tool Circuit Breaker Configuration

```
circuit_breaker_config:
  jira_api:
    failure_threshold: 5         # Open after 5 consecutive failures
    cooldown_seconds: 60         # Wait 60s before probing
    timeout_seconds: 10          # Request timeout
    fallback: "cached_data"      # Use cached Jira data when circuit is open
    
  github_api:
    failure_threshold: 3
    cooldown_seconds: 30
    timeout_seconds: 15
    fallback: "unavailable_message"
    
  llm_provider:
    failure_threshold: 3
    cooldown_seconds: 30
    timeout_seconds: 60
    fallback: "fallback_model"   # Switch to alternative LLM provider
```

---

## 12.5 Container Isolation — Sandboxing Code Execution

### Docker-Based Sandboxing

For agents that need to execute code (Dev Agent, QA Agent), every execution happens in an ephemeral container:

```
Sandbox Lifecycle:

1. SPAWN container from pre-built image
   - Image contains: language runtimes (Python, Node.js), common libraries
   - Image does NOT contain: credentials, production data, network tools
   
2. MOUNT read-only code snapshot
   - Code to analyze/test is mounted as a read-only volume
   - Agent cannot modify source files through the sandbox
   
3. EXECUTE user's code/tests
   - Run within the container with resource limits
   - Capture stdout, stderr, exit code
   
4. COLLECT results
   - Extract output files, test results, coverage reports
   - Sanitize output (remove file paths, internal IPs)
   
5. DESTROY container
   - Container is deleted after execution
   - No state persists between executions
   - Any malicious modifications die with the container
```

### Resource Limits Configuration

```
Container Constraints:
  cpu_limit:       "1.0"         # 1 CPU core max
  memory_limit:    "512MB"       # 512MB RAM max
  disk_limit:      "100MB"       # 100MB writable space
  pid_limit:       50            # Max 50 processes (prevents fork bombs)
  network:         "none"        # NO network access
  read_only_root:  true          # Root filesystem is read-only
  timeout:         60            # Hard kill after 60 seconds
  capabilities:    "drop_all"    # No Linux capabilities
  user:            "nobody"      # Run as unprivileged user
```

### When to Use Containers vs. Direct Execution

| Scenario | Container Sandbox | Direct Execution |
|---|---|---|
| Running user-provided code | ✅ Always | ❌ Never |
| Running LLM-generated code | ✅ Always | ❌ Never |
| Running your own trusted test suites | 🟡 Recommended | ✅ Acceptable if isolated |
| Calling an external API | ❌ No (needs network) | ✅ Via tool executor with auth |
| Reading a file from disk | 🟡 If untrusted file | ✅ If trusted file |

---

## 12.6 Patterns & Anti-Patterns — Session 12

| Pattern | Description |
|---|---|
| **JSON Repair Pipeline** | Multi-step repair: extract → strip markdown → fix syntax → re-prompt → fallback |
| **Circuit Breaker per Tool** | Independent circuit breakers for each external service; one service failing doesn't affect others |
| **Ephemeral Sandboxes** | Every code execution in a fresh, disposable container with no network access |
| **Retry with Backoff** | Exponential backoff (1s, 2s, 4s, 8s) with jitter for transient failures |
| **Graceful Degradation** | When a tool is down, use cached data or offer a degraded but functional response |
| **Error Budget Tracking** | Track error rates over time; automatically alert if error budget is depleted |

| Anti-Pattern | Why It Fails |
|---|---|
| **Silent Failures** | Swallowing exceptions and returning empty data; user gets wrong impression |
| **Infinite Retries** | Retrying a failing service 100 times; hammers the service, burns time |
| **Executing Code in the Agent Process** | Running LLM-generated code in the same process as the agent; security and stability disaster |
| **Shared Container State** | Reusing containers between executions; previous execution can poison the next |
| **Network in Sandbox** | Allowing sandbox to make HTTP calls; data exfiltration vector |

---

# Session 13 — A2A: Agent-to-Agent Protocol

> **Goal**: Enable cross-vendor agent collaboration using Google's Agent2Agent protocol with capability discovery and task delegation.

---

## 13.1 ELI5

MCP lets agents talk to TOOLS. A2A lets agents talk to OTHER AGENTS. Imagine your Scrum Master Agent needs help from a specialized Legal Compliance Agent that was built by a different team or vendor. A2A is the common language they use to find each other, negotiate, and collaborate.

---

## 13.2 A2A Architecture

### The Core Concepts

```mermaid
graph LR
    subgraph "Agent A (Client)"
        CA[Client Agent<br/>Needs help with a task]
    end
    
    subgraph "A2A Protocol"
        DISC[Discovery<br/>Find agents with capabilities]
        TASK[Task Management<br/>Create, update, cancel tasks]
        MSG[Messaging<br/>Exchange messages within tasks]
        ART[Artifacts<br/>Share structured outputs]
    end
    
    subgraph "Agent B (Server)"
        SA[Server Agent<br/>Provides specialized capability]
    end
    
    CA <--> DISC <--> SA
    CA <--> TASK <--> SA
    CA <--> MSG <--> SA
    CA <--> ART <--> SA
```

### Key A2A Concepts

| Concept | What It Is | Example |
|---|---|---|
| **Agent Card** | JSON document describing an agent's capabilities, authentication, and endpoint | `{"name": "Legal Agent", "capabilities": ["contract_review", "compliance_check"], "url": "https://legal-agent.acme.com"}` |
| **Task** | A unit of work delegated from one agent to another | "Review this user story for GDPR compliance" |
| **Message** | Communication within a task (instructions, clarifications, status updates) | "This story handles EU user data and needs a DPA reference" |
| **Artifact** | Structured output from a task (files, data, results) | Compliance report in JSON format |
| **Part** | A segment of content within a message (text, file, data) | Text part + attached PDF part in the same message |

---

## 13.3 The Agent Card — Identity & Discovery

### Agent Card Structure

```
Agent Card (Published at: https://agent.example.com/.well-known/agent.json)

{
  "name": "Sprint Analytics Agent",
  "description": "Analyzes sprint velocity, burndown, and team capacity 
                  using historical data across multiple projects.",
  "url": "https://sprint-analytics.acme.com/a2a",
  "version": "2.0",
  
  "capabilities": [
    {
      "id": "velocity_analysis",
      "name": "Sprint Velocity Analysis",
      "description": "Analyzes velocity trends across N sprints for a team",
      "inputSchema": {
        "type": "object",
        "properties": {
          "team_id": { "type": "string" },
          "sprint_count": { "type": "integer", "default": 6 }
        }
      }
    },
    {
      "id": "capacity_planning",
      "name": "Capacity Planning",
      "description": "Calculates available capacity for next sprint"
    }
  ],
  
  "authentication": {
    "schemes": ["oauth2"],
    "oauth2": {
      "tokenUrl": "https://auth.acme.com/token",
      "scopes": ["sprint:read"]
    }
  },
  
  "provider": {
    "organization": "Acme Corp",
    "contact": "sprint-team@acme.com"
  }
}
```

### Discovery Flow

```
How Agent A finds Agent B:

1. Agent A needs velocity analysis
2. Agent A checks its Agent Registry (internal directory):
   - Query: "agents with capability: velocity_analysis"
   - Result: Sprint Analytics Agent at https://sprint-analytics.acme.com

3. Agent A fetches Agent Card:
   GET https://sprint-analytics.acme.com/.well-known/agent.json

4. Agent A reads capabilities, understands input schema

5. Agent A authenticates:
   POST https://auth.acme.com/token
   → Receives OAuth2 token scoped to sprint:read

6. Agent A creates a task:
   POST https://sprint-analytics.acme.com/a2a/tasks
   {
     "capability": "velocity_analysis",
     "input": { "team_id": "team-alpha", "sprint_count": 6 }
   }
```

---

## 13.4 Task Lifecycle

```mermaid
stateDiagram-v2
    [*] --> submitted: Agent A creates task
    submitted --> working: Agent B accepts
    submitted --> rejected: Agent B rejects (can't handle)
    working --> input_needed: Agent B needs more info
    input_needed --> working: Agent A provides info
    working --> completed: Agent B finishes
    working --> failed: Agent B encounters error
    completed --> [*]
    failed --> [*]
    rejected --> [*]
```

### Task States

| State | Description | Who Transitions |
|---|---|---|
| `submitted` | Task has been created by client agent | Client |
| `working` | Server agent is processing the task | Server |
| `input_needed` | Server needs additional information | Server (requests) → Client (provides) |
| `completed` | Task finished successfully; artifacts are available | Server |
| `failed` | Task failed; error details included | Server |
| `rejected` | Server can't handle this task (capability mismatch, capacity) | Server |
| `canceled` | Client canceled the task | Client |

---

## 13.5 Multi-Agent Collaboration via A2A

### Example: Cross-Team Sprint Planning

```mermaid
sequenceDiagram
    participant SM as Scrum Master Agent
    participant VA as Velocity Agent
    participant RA as Risk Assessment Agent
    participant CA as Capacity Agent
    
    SM->>VA: Create task: Analyze velocity for Team Alpha
    SM->>CA: Create task: Check capacity for Sprint 44
    
    Note over VA: Working on velocity analysis...
    Note over CA: Working on capacity check...
    
    VA->>SM: Completed: velocity trending down 15%
    CA->>SM: Completed: 35 pts available, 2 devs on PTO
    
    SM->>SM: Synthesize: Low velocity + reduced capacity = risk
    
    SM->>RA: Create task: Assess sprint risk
               Input: velocity data + capacity data
    
    RA->>SM: Completed: HIGH risk. Recommend reducing scope by 20%.
    
    SM->>SM: Generate recommendation for Product Owner
```

---

## 13.6 Patterns & Anti-Patterns — Session 13

| Pattern | Description |
|---|---|
| **Agent Cards for Discovery** | Publish machine-readable capability descriptions; enable dynamic agent discovery |
| **Capability-Based Delegation** | Select agents based on declared capabilities, not hardcoded addresses |
| **Task State Management** | Full lifecycle tracking (submitted → working → completed/failed) |
| **Input Negotiation** | Agents can request additional information mid-task (input_needed state) |
| **Result Artifacts** | Tasks produce structured, typed artifacts — not just text responses |

| Anti-Pattern | Why It Fails |
|---|---|
| **Hardcoded Agent Addresses** | Agent A directly calls `http://velocity-agent:8080`; breaks when agents move or scale |
| **No Capability Validation** | Sending a "velocity analysis" task to a "code review" agent; task fails or produces nonsense |
| **Synchronous A2A Calls** | Agent A blocks waiting for Agent B to finish; Agent B takes 2 minutes; timeout |
| **No Error Handling for Rejected Tasks** | Not handling the case where Agent B says "I can't do this" |
| **Trust Everything from Other Agents** | Agent A trusts Agent B's output without validation; cascading hallucination risk |

---

# Session 14 — A2UI / AG-UI: Agent-to-User Interface

> **Goal**: Build agents that generate dynamic, interactive UIs at runtime using declarative and event-based protocols.

---

## 14.1 ELI5

Normally, developers build a user interface first, then connect it to data. With A2UI, the AGENT builds the interface AT RUNTIME. The agent decides "the user needs to see a table of blocked tickets with action buttons" and generates the UI components on-the-fly.

---

## 14.2 Why Dynamic Agent UIs?

### The Problem with Static UIs

```
Static UI:
  Developer designs dashboard → Builds UI → Deploys
  Problem: The UI shows fixed charts regardless of what the agent discovers
  
  If agent finds a critical blocker → user sees the same generic dashboard
  If agent needs human approval → no approval UI exists
  If agent has 3 action options → no option selector UI
```

### The A2UI Solution

```
Dynamic UI:
  Agent analyzes situation → Generates UI specification → Frontend renders it
  
  Agent discovers blocker → renders ALERT component with action buttons
  Agent needs approval → renders APPROVAL FORM with accept/reject
  Agent has options → renders OPTION SELECTOR with descriptions
```

---

## 14.3 A2UI Event Protocol

### The Event Stream Architecture

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Agent
    
    User->>Frontend: "Show me sprint health"
    Frontend->>Agent: Initiate task
    
    Agent->>Frontend: Event: LIFECYCLE_START
    Agent->>Frontend: Event: TEXT_CHUNK "Analyzing sprint data..."
    Agent->>Frontend: Event: TOOL_CALL { tool: "get_sprint", params: {...} }
    Agent->>Frontend: Event: TOOL_RESULT { data: {...} }
    Agent->>Frontend: Event: TEXT_CHUNK "Sprint 42 has 3 blocked stories."
    
    Agent->>Frontend: Event: UI_COMPONENT {
        type: "alert",
        severity: "warning",
        title: "Sprint at Risk",
        message: "3 stories blocked, velocity down 20%"
    }
    
    Agent->>Frontend: Event: UI_COMPONENT {
        type: "data_table",
        columns: ["Ticket", "Status", "Blocked By"],
        rows: [
            ["ALPHA-201", "Blocked", "QA Capacity"],
            ["ALPHA-215", "Blocked", "External API"],
            ["ALPHA-220", "Blocked", "Design Review"]
        ]
    }
    
    Agent->>Frontend: Event: UI_COMPONENT {
        type: "action_buttons",
        buttons: [
            { id: "escalate", label: "Escalate Blockers", style: "danger" },
            { id: "reassign", label: "Reassign Stories", style: "primary" },
            { id: "ignore", label: "Accept Risk", style: "secondary" }
        ]
    }
    
    Agent->>Frontend: Event: LIFECYCLE_END
    
    User->>Frontend: Clicks "Escalate Blockers"
    Frontend->>Agent: User Action: { action_id: "escalate" }
    
    Agent->>Frontend: Event: TEXT_CHUNK "Escalating blockers..."
    Agent->>Frontend: Event: TOOL_CALL { tool: "send_escalation", params: {...} }
    Agent->>Frontend: Event: UI_COMPONENT {
        type: "success_banner",
        message: "Escalation sent to Team Lead and Engineering Manager"
    }
```

### Event Types

| Event Category | Event Type | Description |
|---|---|---|
| **Lifecycle** | `LIFECYCLE_START` | Agent begins processing |
| | `LIFECYCLE_END` | Agent finishes processing |
| **Content** | `TEXT_CHUNK` | Streaming text content (for progressive display) |
| | `TEXT_COMPLETE` | Full text block (for non-streaming) |
| **Tool Activity** | `TOOL_CALL_START` | Agent is calling a tool (show loading) |
| | `TOOL_CALL_END` | Tool call completed (show result) |
| **UI Components** | `UI_COMPONENT` | Agent wants to render a dynamic UI element |
| **User Interaction** | `USER_ACTION` | User clicked a button, submitted a form, selected an option |
| **State** | `STATE_UPDATE` | Agent's internal state changed (for debugging/transparency) |
| **Error** | `ERROR` | Something went wrong (show error UI) |

---

## 14.4 Declarative UI Components

### Component Catalog

The agent selects from a catalog of pre-built UI component types:

| Component Type | When Agent Uses It | Rendered As |
|---|---|---|
| **text** | Narrative content, explanations | Markdown-rendered paragraph |
| **alert** | Important notices, warnings, errors | Colored banner with icon |
| **data_table** | Tabular data (tickets, metrics, comparisons) | Sortable, filterable table |
| **chart** | Trends, distributions, comparisons | Bar, line, pie chart |
| **action_buttons** | User needs to make a choice | Button group |
| **form** | Agent needs structured input from user | Form with typed fields |
| **approval** | HITL approval for agent's proposed action | Accept/Reject with details |
| **progress** | Long-running task with stages | Step indicator with status |
| **code_block** | Code snippets, configurations | Syntax-highlighted code |
| **tree** | Hierarchical data (dependencies, org chart) | Expandable tree view |
| **diff** | Code changes, before/after comparisons | Side-by-side diff view |
| **card_list** | Collection of items (tickets, PRs, people) | Card grid with summaries |

### Component Schema Example

```
UI_COMPONENT Event:
{
  "type": "approval",
  "data": {
    "title": "Reassign ALPHA-201",
    "description": "Move from Alice (8 tickets) to Bob (3 tickets)",
    "details": [
      { "label": "Current Assignee", "value": "Alice Chen" },
      { "label": "Proposed Assignee", "value": "Bob Smith" },
      { "label": "Story Points", "value": "5" },
      { "label": "Sprint Impact", "value": "None (both are in Sprint 43)" }
    ],
    "actions": [
      { "id": "approve", "label": "Approve Reassignment", "style": "primary" },
      { "id": "reject", "label": "Keep Current Assignment", "style": "secondary" },
      { "id": "modify", "label": "Assign to Someone Else", "style": "outline" }
    ]
  }
}
```

---

## 14.5 Patterns & Anti-Patterns — Session 14

| Pattern | Description |
|---|---|
| **Event-Driven UI Streaming** | Agent emits events; frontend renders progressively. User sees progress in real-time. |
| **Declarative Components** | Agent specifies WHAT to show (data, type); frontend decides HOW to render it |
| **Component Catalog** | Pre-built set of UI components; agent selects from a known vocabulary |
| **User Action Feedback Loop** | User interactions (button clicks, form submissions) flow back to agent as events |
| **Progressive Rendering** | Show text and components as they're generated; don't wait for full completion |

| Anti-Pattern | Why It Fails |
|---|---|
| **Agent Generating HTML** | Agent outputs raw `<div>` tags; security risk (XSS), inconsistent styling, fragile |
| **Static UI for Dynamic Data** | Fixed dashboard that can't adapt to what the agent discovers; misses critical context |
| **No Loading States** | UI is blank while agent processes; user thinks it's broken |
| **Blocking on User Input** | Agent sends a form and blocks entirely; should continue processing other work while waiting |

---

# Session 15 — Model Routing, Agent Economics & Observability

> **Goal**: Implement intelligent multi-model routing with cost tracking, budget controls, and OpenTelemetry instrumentation.

---

## 15.1 ELI5

Different LLMs are like different consultants: some are cheap and fast (junior analysts), others are expensive and thorough (senior partners). An "Agent Economist" decides which consultant to use for each task to save money without sacrificing quality. And you need dashboards to track every dollar spent and every second of latency.

---

## 15.2 Intelligent Model Routing

### The Router Architecture

```mermaid
graph TB
    REQ[Incoming Request] --> CLASS[Complexity Classifier<br/>Analyze task difficulty]
    
    CLASS --> T1{Tier?}
    T1 -->|Simple| M1["Tier 1: Fast Model<br/>Gemini Flash / GPT-4o-mini<br/>$0.075-0.15 / 1M tokens<br/>~200ms latency"]
    T1 -->|Moderate| M2["Tier 2: Balanced Model<br/>Gemini Pro / GPT-4o<br/>$2.50-3.50 / 1M tokens<br/>~800ms latency"]
    T1 -->|Complex| M3["Tier 3: Power Model<br/>Claude Opus / o3<br/>$10-15 / 1M tokens<br/>~2000ms latency"]
    T1 -->|PII-Sensitive| M4["Tier 4: On-Premise<br/>LLaMA 3.1 70B<br/>Fixed GPU cost<br/>~1500ms latency"]
    
    M1 & M2 & M3 & M4 --> FALL{Primary failed?}
    FALL -->|Yes| FB[Fallback Model<br/>Next tier up or alternative provider]
    FALL -->|No| OUT[Response]
    FB --> OUT
```

### Routing Signals

| Signal | How to Detect | Routing Decision |
|---|---|---|
| **Query length** | Token count of input | Short (< 100 tokens) → Tier 1 |
| **Entity count** | NER extraction | Many entities (> 5) → Tier 2+ |
| **Question type** | Intent classification | "what/who" → Tier 1; "why/how" → Tier 2+ |
| **Temporal scope** | Date range extraction | Today → Tier 1; "last quarter" → Tier 2 |
| **Required tools** | Tool count estimation | 0-1 tools → Tier 1; 3+ tools → Tier 2+ |
| **PII detected** | PII scanner on input | PII present → Tier 4 (on-premise) |
| **User preference** | User settings | "fast mode" → always Tier 1 |
| **Budget remaining** | Cost tracking | Budget < 10% → force Tier 1 |

### Fallback Chain Configuration

```
Model fallback chain:

Primary:         gemini-pro
  ↓ (if fails)
Fallback 1:      gpt-4o
  ↓ (if fails)
Fallback 2:      claude-sonnet
  ↓ (if fails)
Fallback 3:      llama-3.1-70b (self-hosted)
  ↓ (if fails)
Emergency:       Return cached response or error message

Criteria for failover:
  - HTTP 5xx response
  - Timeout (> configured timeout per model)
  - Rate limit exceeded (429)
  - Content filter triggered (for legitimate requests)
```

---

## 15.3 Agent Economics — Cost Management

### Cost Attribution Model

```
Cost tracking schema:

cost_record {
  id:              UUID
  timestamp:       ISO-8601
  user_id:         string          — Who made the request
  team_id:         string          — Which team
  agent_id:        string          — Which agent (scrum_master, dev, qa)
  task_type:       string          — What kind of task (sprint_health, code_review)
  model_used:      string          — Which LLM model
  
  input_tokens:    integer         — Tokens sent to model
  output_tokens:   integer         — Tokens received from model
  cached_tokens:   integer         — Tokens served from cache (0 cost)
  
  input_cost:      decimal         — $ cost of input tokens
  output_cost:     decimal         — $ cost of output tokens
  total_cost:      decimal         — Total $ cost
  
  tool_calls:      integer         — Number of tools invoked
  latency_ms:      integer         — Total request latency
  
  cache_hit:       boolean         — Was this served from semantic cache?
}
```

### Budget Controls

```
Budget hierarchy:

Organization: $10,000/month total
  ├── Department: Engineering: $6,000/month
  │   ├── Team Alpha: $2,000/month
  │   │   ├── User Alice: $200/month
  │   │   └── User Bob: $200/month
  │   └── Team Beta: $2,000/month
  └── Department: Product: $4,000/month
      ├── PM Team: $2,000/month
      └── Design Team: $2,000/month

Enforcement:
  When team budget reaches 80% → Warning alert to team lead
  When team budget reaches 95% → Force Tier 1 models only
  When team budget reaches 100% → Block non-critical requests; allow only pre-approved workflows
```

### Cost Optimization Techniques

| Technique | How It Works | Expected Savings |
|---|---|---|
| **Intelligent Routing** | Route simple tasks to cheap models | 40-60% |
| **Semantic Caching** | Cache responses for similar queries | 20-30% |
| **Prompt Compression** | Remove unnecessary context from prompts | 10-15% |
| **Batch Processing** | Aggregate tasks for batch API pricing | 30-50% for batch-eligible |
| **Early Stopping** | Stop generating when answer is sufficient | 5-10% |
| **Output Length Control** | Set max_tokens based on expected output size | 5-10% |

---

## 15.4 OpenTelemetry Instrumentation

### What to Instrument

```mermaid
graph TB
    subgraph "Trace: Agent Request"
        S1["Span: receive_request<br/>User input, channel, session"]
        S2["Span: perception<br/>Intent classification, entity extraction"]
        S3["Span: memory_retrieval<br/>Vector search, graph traversal"]
        S4["Span: llm_call<br/>Model, tokens in/out, latency, cost"]
        S5["Span: tool_execution<br/>Tool name, params, result, latency"]
        S6["Span: output_guardrails<br/>Safety check, PII scan"]
        S7["Span: response_delivery<br/>Channel, format, delivery status"]
    end
    
    S1 --> S2 --> S3 --> S4 --> S5 --> S4
    S4 --> S6 --> S7
```

### Key Metrics to Track

| Category | Metric | Why It Matters |
|---|---|---|
| **Performance** | `agent.request.duration_ms` (p50, p95, p99) | Are users waiting too long? |
| **Performance** | `agent.llm_call.duration_ms` per model | Which models are slow? |
| **Performance** | `agent.tool.duration_ms` per tool | Which tools are bottlenecks? |
| **Cost** | `agent.tokens.total` per request | How expensive are requests? |
| **Cost** | `agent.cost.daily` per team | Are teams within budget? |
| **Quality** | `agent.guardrail.rejection_rate` | How often is output blocked for safety? |
| **Quality** | `agent.user.feedback_positive_rate` | User satisfaction trend |
| **Reliability** | `agent.tool.error_rate` per tool | Which tools are failing? |
| **Reliability** | `agent.llm.error_rate` per provider | Which providers are unreliable? |
| **Efficiency** | `agent.cache.hit_rate` | Is caching working? |
| **Efficiency** | `agent.loop.iteration_count` | How many steps per request? (detect loops) |

### Production Dashboard Layout

```
Dashboard: Agent Operations Center

Row 1: Health Overview
  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
  │ Total Reqs   │ │ Success Rate │ │ Avg Latency  │ │ Daily Cost   │
  │ 1,247 today  │ │ 98.2%        │ │ 2.3s (p50)   │ │ $142.50      │
  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘

Row 2: Model Performance
  [Line chart: Latency by model over 24 hours]
  [Bar chart: Token usage by model]

Row 3: Tool Reliability  
  [Heatmap: Tool success rate by hour]
  [Bar chart: Error count by tool]

Row 4: Cost Breakdown
  [Pie chart: Cost by team]
  [Line chart: Daily cost trend vs. budget]

Row 5: User Satisfaction
  [Line chart: Positive feedback rate over 30 days]
  [Bar chart: Most common user complaints]
```

---

## 15.5 Patterns & Anti-Patterns — Session 15

| Pattern | Description |
|---|---|
| **Complexity-Based Routing** | Route tasks to cost-appropriate models using multiple signals |
| **Fallback Chain** | Primary → Fallback 1 → Fallback 2 → Emergency; never a single point of failure |
| **Hierarchical Budgets** | Organization → Department → Team → User; enforce at each level |
| **Cost Attribution** | Every token tracked to user, team, agent, and task type |
| **Semantic Caching** | Cache responses with vector similarity; event-driven invalidation |
| **OpenTelemetry Instrumentation** | Instrument every layer: LLM calls, tool calls, memory retrieval, response delivery |
| **SLO-Based Alerting** | Define Service Level Objectives; alert when SLOs are at risk, not on individual metrics |

| Anti-Pattern | Why It Fails |
|---|---|
| **One Model for Everything** | GPT-4o for "what time is it?" wastes 100x more than needed |
| **No Cost Visibility** | Discovering a $5,000 bill at end of month; no ability to attribute or control |
| **No Fallback** | Single LLM provider; 2-hour outage = complete system failure |
| **Metrics Without Dashboards** | Collecting data but never looking at it; problems discovered by user complaints |
| **Alerting on Raw Metrics** | "Alert: latency is 500ms" — is that bad? Without SLOs, you don't know |
| **Budget Enforcement Without Grace** | Hard-blocking all requests at budget limit; critical workflows fail |

---

*End of Part 3 — Sessions 11–15*
*Continue to Part 4 for Sessions 16–20: Event-Driven Agents, Agentic Coding, Evaluation, Platform, & Capstone*
