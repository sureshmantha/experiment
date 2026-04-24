# Agentic Architecture Summary — Flowcharts

> Visual flowcharts for each topic from the Agentic Architecture Summary (249 papers)

---

## 1. Executive Overview — 12 Architectural Paradigms

```mermaid
graph TD
    A["🏗️ Multi-Agent LLM Systems<br/>(249 Papers)"]
    A --> B["💬 Conversation-Based"]
    A --> C["🔀 Mixture-of-Agents"]
    A --> D["🎭 Role-Playing"]
    A --> E["💻 SE Agents"]
    A --> F["⚙️ Meta-Design"]
    A --> G["⚖️ Evaluation"]
    A --> H["🏥 Domain-Specific"]
    A --> I["👁️ Multimodal"]
    A --> J["🎮 RL-Based"]
    A --> K["🌐 Social Sim"]
    A --> L["🛡️ Safety"]
    A --> M["📈 Scaling"]

    style A fill:#1a1a2e,stroke:#e94560,color:#fff,stroke-width:3px
    style B fill:#16213e,stroke:#0f3460,color:#fff
    style C fill:#16213e,stroke:#0f3460,color:#fff
    style D fill:#16213e,stroke:#0f3460,color:#fff
    style E fill:#16213e,stroke:#0f3460,color:#fff
    style F fill:#16213e,stroke:#0f3460,color:#fff
    style G fill:#16213e,stroke:#0f3460,color:#fff
    style H fill:#16213e,stroke:#0f3460,color:#fff
    style I fill:#16213e,stroke:#0f3460,color:#fff
    style J fill:#16213e,stroke:#0f3460,color:#fff
    style K fill:#16213e,stroke:#0f3460,color:#fff
    style L fill:#16213e,stroke:#0f3460,color:#fff
    style M fill:#16213e,stroke:#0f3460,color:#fff
```

---

## 2. Conversation-Based Multi-Agent Frameworks

```mermaid
graph TD
    subgraph AutoGen ["AutoGen (Microsoft)"]
        AG1["AssistantAgent<br/>LLM + Tools"] <--> AG2["UserProxyAgent<br/>Human / Code Exec"]
        AG1 <--> AG3["GroupChat<br/>Speaker Selection"]
        AG2 <--> AG3
    end

    subgraph CAMEL ["CAMEL"]
        CA1["AI User Role A"] <-->|"Inception Prompting"| CA2["AI Assistant Role B"]
        CA2 --> CA3["Task Decomposition"]
    end

    subgraph AgentScope ["AgentScope"]
        AS1["Actor-Based Agents"] --> AS2["Pipeline/DAG"]
        AS2 --> AS3["Distributed Runtime"]
        AS3 --> AS4["Monitor"]
    end

    subgraph AIOS ["AIOS — LLM OS"]
        AI1["Scheduler"] --> AI2["Context Mgr"]
        AI2 --> AI3["Memory Mgr"]
        AI3 --> AI4["Tool Mgr"]
        AI4 --> AI5["Access Mgr"]
    end

    CORE["💬 Conversation-Based Core"] --> AutoGen
    CORE --> CAMEL
    CORE --> AgentScope
    CORE --> AIOS

    style CORE fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

### Communication Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orchestrator
    participant A1 as Agent 1
    participant A2 as Agent 2
    participant T as Tools

    U->>O: Task Request
    O->>A1: Assign subtask
    A1->>T: Use tool
    T-->>A1: Result
    A1-->>O: Response
    O->>A2: Follow-up
    A2->>A1: Clarification
    A1-->>A2: Answer
    A2-->>O: Output
    O-->>U: Final Result
```

---

## 3. Mixture-of-Agents & Ensemble Methods

```mermaid
graph TD
    subgraph Full_MoA ["Full MoA"]
        L0A["LLM A"] & L0B["LLM B"] & L0C["LLM C"]
        L0A & L0B & L0C --> L1A["LLM D"]
        L0A & L0B & L0C --> L1B["LLM E"]
        L1A & L1B --> AGG["Aggregator"]
        AGG --> OUT["Final Response"]
    end

    subgraph SMoA ["Sparse MoA"]
        Q1["Query"] --> R["Router top-k"]
        R -->|"Selected"| E1["Expert 1"]
        R -->|"Selected"| E2["Expert 3"]
        R -.->|"Skip"| E3["Expert 2"]
        E1 & E2 --> F1["Fusion"]
    end

    subgraph Vote ["Agent Forest"]
        V1["Agent 1"] & V2["Agent 2"] & V3["Agent N"]
        V1 & V2 & V3 --> MV["Majority Vote"]
    end

    subgraph Route ["RouteMoA"]
        RQ["Query"] --> RC["Classifier"]
        RC --> BEST["Best Model"]
        BEST --> RR["Response"]
    end

    style Full_MoA fill:#0f3460,stroke:#e94560,color:#fff
    style SMoA fill:#16213e,stroke:#e94560,color:#fff
    style Vote fill:#1a1a2e,stroke:#e94560,color:#fff
    style Route fill:#0a1628,stroke:#e94560,color:#fff
```

---

## 4. Role-Playing & Society Simulation

### MetaGPT Assembly Line

```mermaid
graph LR
    PM["📋 Product Mgr<br/>→ PRD"] --> ARCH["🏛️ Architect<br/>→ Design"]
    ARCH --> PJM["📊 Project Mgr<br/>→ Tasks"]
    PJM --> ENG["👨‍💻 Engineer<br/>→ Code"]
    ENG --> QA["🧪 QA<br/>→ Tests"]
    QA -->|"Bug"| ENG
    SMP["Shared Message Pool"] -.-> PM & ARCH & PJM & ENG & QA
    style SMP fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-dasharray:5 5
```

### Generative Agents — Memory Architecture

```mermaid
graph TD
    OBS["👁️ Observe"] --> MS["🧠 Memory Stream"]
    MS --> RET["🔍 Retrieval<br/>Recency × Importance × Relevance"]
    RET --> REF["💭 Reflection"]
    REF --> PLAN["📅 Planning"]
    PLAN --> ACT["⚡ Action"]
    ACT --> OBS
    REF -->|"Updates"| MS
    style MS fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

### ChatDev Phases

```mermaid
graph LR
    D["🎨 Design<br/>CEO ↔ CTO"] --> C["💻 Coding<br/>Dev ↔ Reviewer"]
    C --> T["🧪 Testing<br/>Tester ↔ Dev"]
    T --> DOC["📄 Docs"]
    T -->|"Bug"| C
```

---

## 5. Software Engineering Multi-Agent Systems

```mermaid
graph TD
    subgraph MAGIS ["MAGIS — Issue Resolution"]
        M1["Manager<br/>Plans Strategy"] --> M2["Repo Custodian<br/>Navigate Code"]
        M2 --> M3["Developer<br/>Generate Patch"]
        M3 --> M4["QA<br/>Validate"]
        M4 -->|"Fail"| M3
        M4 -->|"Pass"| M5["✅ Resolved"]
    end

    subgraph CodeR ["CodeR — Task Graphs"]
        CR1["Issue"] --> CR2["Task Graph"]
        CR2 --> CR3["Node A"]
        CR2 --> CR4["Node B"]
        CR2 --> CR5["Node C"]
        CR3 & CR4 & CR5 --> CR6["Merge"]
    end

    subgraph Safety ["AutoSafeCoder"]
        S1["Generator"] --> S2["Static Analyzer"]
        S2 --> S3["Fuzzer"]
        S3 --> S4["Reviewer"]
        S4 -->|"Vuln"| S1
        S4 -->|"Safe"| S5["✅ Deploy"]
    end

    style MAGIS fill:#0f3460,stroke:#e94560,color:#fff
    style CodeR fill:#16213e,stroke:#e94560,color:#fff
    style Safety fill:#1a1a2e,stroke:#e94560,color:#fff
```

---

## 6. Workflow Automation & Meta-Design

### ADAS — Meta Agent Search

```mermaid
graph TD
    META["🧬 Meta Agent"] --> DESIGN["Design New Architecture"]
    DESIGN --> CODE["Generate Code"]
    CODE --> EVAL["Benchmark Eval"]
    EVAL -->|"Good"| ARCHIVE["📚 Discovery Archive"]
    EVAL -->|"Poor"| META
    ARCHIVE -->|"Inspire"| META
    ARCHIVE --> TRANSFER["🔄 Cross-Domain Transfer"]
    style META fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

### AFlow — MCTS over Workflows

```mermaid
graph TD
    ROOT["Root Workflow"] --> N1["Variant A"]
    ROOT --> N2["Variant B"]
    N1 --> N1A["A.1"] & N1B["A.2"]
    N2 --> N2A["B.1"]
    N1A & N1B & N2A --> SIM["Simulate & Score"]
    SIM -->|"Best"| SELECT["✅ Selected Workflow"]
    style SELECT fill:#e94560,stroke:#1a1a2e,color:#fff
```

### Talker-Reasoner (Dual Process)

```mermaid
graph LR
    INPUT["Input"] --> DETECT{"Complex?"}
    DETECT -->|"No"| S1["⚡ System 1: Talker<br/>Fast"]
    DETECT -->|"Yes"| S2["🧠 System 2: Reasoner<br/>Slow"]
    S1 & S2 --> MEM["🗄️ Shared Belief State"]
    MEM --> S1 & S2
    S1 & S2 --> OUT["Response"]
    style S1 fill:#0f3460,stroke:#e94560,color:#fff
    style S2 fill:#e94560,stroke:#1a1a2e,color:#fff
```

### DynaSaur — Dynamic Actions

```mermaid
graph TD
    TASK["Task"] --> AGENT["DynaSaur"]
    AGENT -->|"New capability"| GEN["Generate Function"]
    GEN --> LIB["📚 Action Library"]
    AGENT -->|"Reuse"| LIB
    LIB --> EXEC["Execute"]
    EXEC -->|"Next"| AGENT
    style LIB fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

---

## 7. Evaluation, Debate & Judging

### Multi-Agent Debate

```mermaid
graph TD
    INPUT["Output to Evaluate"] --> E1["Evaluator 1"] & E2["Evaluator 2"] & E3["Evaluator 3"]
    E1 & E2 & E3 --> DEBATE["🗣️ Multi-Round Debate"]
    DEBATE --> CONSENSUS["✅ Consensus"]
    style DEBATE fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

### MALT — Multi-Agent Reasoning

```mermaid
graph TD
    GEN["Generator"] --> TREE["Search Tree"]
    TREE --> VER["Verifier"]
    VER -->|"Error"| REF["Refiner"]
    REF --> TREE
    VER -->|"Correct"| VI["Value Iteration"]
    VI -->|"Train"| GEN
    style TREE fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

### Constitutional AI

```mermaid
graph TD
    P["Prompt"] --> G["Generate"]
    G --> CR["Self-Critique vs Constitution"]
    CR --> REV["Self-Revision"]
    REV --> PAIR["Preference Pairs"]
    PAIR --> RL["RLAIF Training"]
    RL -->|"Improved"| G
    CONST["📜 Constitution"] -.-> CR
    style CONST fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-dasharray:5 5
```

---

## 8. Domain-Specific Multi-Agent Applications

### Healthcare

```mermaid
graph TD
    PATIENT["🧑‍🦲 Patient Case"] --> TRIAGE{"Difficulty?"}
    TRIAGE -->|"Simple"| SOLO["Solo Agent"]
    TRIAGE -->|"Medium"| PAIR2["Pair Consultation"]
    TRIAGE -->|"Complex"| PANEL["Specialist Panel"]
    TRIAGE -->|"Critical"| BOARD["Expert Board"]

    PANEL --> RAD["🔬 Radiologist"]
    PANEL --> PATH["🧫 Pathologist"]
    PANEL --> ATT["👨‍⚕️ Attending"]
    RAD & PATH & ATT --> VOTE["Consensus Diagnosis"]

    style PATIENT fill:#e94560,stroke:#1a1a2e,color:#fff
```

### Legal

```mermaid
graph LR
    CASE["📋 Case"] --> PROS["⚔️ Prosecution Agent"]
    CASE --> DEF["🛡️ Defense Agent"]
    PROS & DEF -->|"Arguments"| JUDGE["⚖️ Judge Agent"]
    JUDGE --> VERDICT["Verdict"]
```

### Finance

```mermaid
graph TD
    MKT["📊 Market Environment"] --> A1["Trader Agent 1"]
    MKT --> A2["Trader Agent 2"]
    MKT --> AN["Trader Agent N"]
    A1 & A2 & AN -->|"Actions"| MKT
    MKT --> EMERGE["📈 Emergent Market Dynamics"]
```

---

## 9. Multimodal Agent Systems

```mermaid
graph LR
    subgraph Perception ["Perception Layer"]
        VIS["👁️ Visual Agent"]
        LANG["💬 Language Agent"]
        SENS["📡 Sensor Agent"]
    end

    subgraph Cognition ["Cognition Layer"]
        PLAN2["🧠 Planning Agent"]
    end

    subgraph Action ["Action Layer"]
        ACT2["⚡ Execution Agent"]
    end

    VIS & LANG & SENS --> PLAN2
    PLAN2 --> ACT2
    ACT2 --> ENV["🌍 Environment"]
    ENV --> VIS

    style Perception fill:#0f3460,stroke:#e94560,color:#fff
    style Cognition fill:#e94560,stroke:#1a1a2e,color:#fff
    style Action fill:#16213e,stroke:#e94560,color:#fff
```

### PC-Agent Hierarchy

```mermaid
graph TD
    USER2["User Task"] --> MGR["👔 Manager Agent<br/>High-level Planning"]
    MGR --> VIS2["👁️ Vision Agent<br/>Screen Understanding"]
    VIS2 --> ACT3["🖱️ Action Agent<br/>Mouse/Keyboard"]
    ACT3 --> SCREEN["🖥️ Screen"]
    SCREEN --> VIS2
```

---

## 10. Reinforcement Learning for Multi-Agent Collaboration

```mermaid
graph TD
    subgraph Training ["RL Training Phase"]
        MULTI["Multi-Agent System"] --> REWARD["Collaborative<br/>Reward Signal"]
        REWARD --> TRAIN["Joint RL Training"]
        TRAIN --> MULTI
    end

    subgraph Approaches ["Key Approaches"]
        MA["MAPoRL<br/>Co-training"] --> GOAL["Collective<br/>Success"]
        YO["YOLO-MARL<br/>Single LLM Call"] --> EFF["Efficiency"]
        COA["Chain-of-Agents<br/>Distillation"] --> SINGLE["Single Model<br/>Deployment"]
        CC["Counterfactual<br/>Credit"] --> FAIR["Fair Credit<br/>Assignment"]
    end

    Training -->|"Produces"| DEPLOY["Deployable<br/>Agent Policy"]

    style Training fill:#0f3460,stroke:#e94560,color:#fff
    style Approaches fill:#16213e,stroke:#e94560,color:#fff
```

### Distillation Pipeline

```mermaid
graph LR
    MAS["Multi-Agent<br/>System"] -->|"Generate Data"| DATA["Training<br/>Data"]
    DATA -->|"RL Training"| SM["Single<br/>Foundation Model"]
    SM -->|"Deploy"| PROD["Production<br/>(Single-agent cost)"]

    style MAS fill:#e94560,stroke:#1a1a2e,color:#fff
    style PROD fill:#0f3460,stroke:#e94560,color:#fff
```

---

## 11. Social Simulation & Emergent Behavior

```mermaid
graph TD
    subgraph Small ["Small Scale (2-10)"]
        GA["Generative Agents"]
        SOT["SOTOPIA"]
    end

    subgraph Medium ["Medium Scale (10-1K)"]
        GS["GenSim"]
        AS2["AgentSociety"]
    end

    subgraph Large ["Large Scale (1K+)"]
        OA["OASIS (1M agents)"]
        ASC["AgentScope"]
    end

    Small -->|"Rich individual<br/>modeling"| EMERGE2["Emergent<br/>Social Phenomena"]
    Medium -->|"Organizational<br/>dynamics"| EMERGE2
    Large -->|"Population-level<br/>phenomena"| EMERGE2

    style Small fill:#0f3460,stroke:#e94560,color:#fff
    style Medium fill:#16213e,stroke:#e94560,color:#fff
    style Large fill:#1a1a2e,stroke:#e94560,color:#fff
    style EMERGE2 fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

---

## 12. Alignment, Safety & Governance

```mermaid
graph TD
    SAFETY["🛡️ Multi-Agent Safety"]
    SAFETY --> COOP["Cooperative Safety<br/>(Alignment Waltz)"]
    SAFETY --> W2S["Weak-to-Strong<br/>(MACPO)"]
    SAFETY --> SELF["Self-Governance<br/>(Constitutional AI)"]
    SAFETY --> DEF["Defense-in-Depth<br/>(AutoDefense)"]
    SAFETY --> FORMAL["Formal Guarantees<br/>(Distributional AGI Safety)"]

    COOP --> P1["Agents help each other<br/>avoid harmful behavior"]
    W2S --> P2["Small aligned models<br/>teach large models"]
    DEF --> P3["Multiple defender agents<br/>detect adversarial prompts"]

    style SAFETY fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

---

## 13. Scaling, Infrastructure & Communication

```mermaid
graph TD
    subgraph Arch ["Architecture Choices"]
        CENT["Centralized<br/>Orchestrator"]
        DECENT["Decentralized<br/>Peer-to-Peer"]
        FED["Federated<br/>Semantic Routing"]
    end

    subgraph Comm ["Communication Modalities"]
        NL["Natural Language<br/>High interpretability<br/>High latency"]
        STRUCT["Structured Messages<br/>Medium both"]
        LATENT["Latent Space<br/>Low interpretability<br/>Low latency"]
    end

    CENT --> NL
    DECENT --> LATENT
    FED --> STRUCT

    NL & STRUCT & LATENT --> SCALE["📈 Scale to<br/>1M+ Agents"]

    style Arch fill:#0f3460,stroke:#e94560,color:#fff
    style Comm fill:#16213e,stroke:#e94560,color:#fff
    style SCALE fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

---

## 14. Cross-Cutting Themes & Future Directions

### Evolution of the Field

```mermaid
graph LR
    P1["Phase 1 (2023)<br/>Prompt-based<br/>CAMEL, ChatDev"] --> P2["Phase 2 (2024)<br/>Framework-based<br/>AutoGen, AgentScope"]
    P2 --> P3["Phase 3 (2024-25)<br/>Meta-Design<br/>ADAS, AFlow"]
    P3 --> P4["Phase 4 (2025+)<br/>Learned Collaboration<br/>MALT, MAPoRL"]

    style P1 fill:#0a1628,stroke:#e94560,color:#fff
    style P2 fill:#16213e,stroke:#e94560,color:#fff
    style P3 fill:#0f3460,stroke:#e94560,color:#fff
    style P4 fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

### Architecture Decision Guide

```mermaid
graph TD
    A["What is your goal?"] --> B["Maximize Quality"]
    A --> C["Build Software"]
    A --> D["Simulate Society"]
    A --> E["Evaluate Outputs"]
    A --> F["Automate Workflows"]

    B --> B1{"Budget?"}
    B1 -->|"Cost-sensitive"| B2["SMoA / RouteMoA"]
    B1 -->|"Quality first"| B3["Full MoA"]

    C --> C1{"Scope?"}
    C1 -->|"Full SDLC"| C2["MetaGPT / ChatDev"]
    C1 -->|"Issues"| C3["MAGIS / CodeR"]
    C1 -->|"Long-running"| C4["Cursor / Harness"]

    D --> D1{"Scale?"}
    D1 -->|"Small"| D2["Generative Agents"]
    D1 -->|"Medium"| D3["AgentSociety"]
    D1 -->|"Large"| D4["OASIS"]

    E --> E1{"Type?"}
    E1 -->|"Rating"| E2["Panel Jury"]
    E1 -->|"Probing"| E3["Agent-as-Judge"]
    E1 -->|"Safety"| E4["Constitutional AI"]

    F --> F1{"Approach?"}
    F1 -->|"Manual"| F2["AutoGen"]
    F1 -->|"Auto"| F3["ADAS / AFlow"]
    F1 -->|"Adaptive"| F4["Talker-Reasoner"]

    style A fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

### Open Problems

```mermaid
graph TD
    OPEN["🔬 Open Research<br/>Problems"] --> CR["Credit Assignment<br/>Who contributed what?"]
    OPEN --> FAIL["Failure Diagnosis<br/>Why do MAS fail?"]
    OPEN --> COMM2["Communication Efficiency<br/>Reduce token overhead"]
    OPEN --> SAFE2["Safety at Scale<br/>Safe large deployments"]
    OPEN --> EVAL2["Evaluation<br/>How to measure MAS?"]
    OPEN --> GEN2["Generalization<br/>Cross-domain transfer"]
    OPEN --> HUMAN["Human-AI Collaboration<br/>Optimal integration"]

    style OPEN fill:#e94560,stroke:#1a1a2e,color:#fff,stroke-width:3px
```

---

> **Source:** [Agentic Architecture Summary](file:///Users/sureshmantha/.gemini/antigravity/brain/a067b21d-062f-4786-ba19-57c837073671/Agentic_arch_summary.md) — 249 research papers analyzed
