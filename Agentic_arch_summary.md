# Agentic Architecture Summary
## A Comprehensive Analysis of Multi-Agent System Approaches from 249 Research Papers

> **Source:** [awesome-multi-agent-papers](https://github.com/kyegomez/awesome-multi-agent-papers)
> **Compiled:** 2026-04-22 | **Papers Analyzed:** 249
> **Full URL Index:** [all_urls.md](file:///Users/sureshmantha/.gemini/antigravity/brain/a067b21d-062f-4786-ba19-57c837073671/all_urls.md)
> **Individual Paper Files:** [papers/](file:///Users/sureshmantha/.gemini/antigravity/scratch/multi-agent-papers/papers/)

---

## Table of Contents
1. [Executive Overview](#1-executive-overview)
2. [Conversation-Based Multi-Agent Frameworks](#2-conversation-based-multi-agent-frameworks)
3. [Mixture-of-Agents (MoA) & Ensemble Methods](#3-mixture-of-agents-moa--ensemble-methods)
4. [Role-Playing & Society Simulation Architectures](#4-role-playing--society-simulation-architectures)
5. [Software Engineering Multi-Agent Systems](#5-software-engineering-multi-agent-systems)
6. [Agentic Workflow Automation & Meta-Design](#6-agentic-workflow-automation--meta-design)
7. [Evaluation, Debate & Judging Systems](#7-evaluation-debate--judging-systems)
8. [Domain-Specific Multi-Agent Applications](#8-domain-specific-multi-agent-applications)
9. [Multimodal Agent Systems](#9-multimodal-agent-systems)
10. [Reinforcement Learning for Multi-Agent Collaboration](#10-reinforcement-learning-for-multi-agent-collaboration)
11. [Social Simulation & Emergent Behavior](#11-social-simulation--emergent-behavior)
12. [Alignment, Safety & Governance](#12-alignment-safety--governance)
13. [Scaling, Infrastructure & Communication](#13-scaling-infrastructure--communication)
14. [Cross-Cutting Themes & Future Directions](#14-cross-cutting-themes--future-directions)

---

## 1. Executive Overview

The field of multi-agent LLM systems has exploded from a niche research area into a central paradigm for building complex AI applications. Across these 249 papers, we identify **12 major architectural paradigms** that address fundamentally different aspects of multi-agent collaboration:

```mermaid
graph TD
    A["Multi-Agent LLM Systems"] --> B["Conversation-Based Frameworks"]
    A --> C["Mixture-of-Agents"]
    A --> D["Role-Playing & Simulation"]
    A --> E["Software Engineering Agents"]
    A --> F["Workflow Automation & Meta-Design"]
    A --> G["Evaluation & Debate"]
    A --> H["Domain-Specific Applications"]
    A --> I["Multimodal Agents"]
    A --> J["RL-Based Collaboration"]
    A --> K["Social Simulation"]
    A --> L["Alignment & Safety"]
    A --> M["Scaling & Infrastructure"]
```

### Key Findings at a Glance

| Paradigm | Key Innovation | Primary Trade-off |
|----------|---------------|-------------------|
| Conversation-Based | Natural language as universal interface | Simplicity vs. efficiency (token overhead) |
| Mixture-of-Agents | Layered aggregation of diverse models | Quality improvement vs. latency/cost |
| Role-Playing | Persona-driven autonomous cooperation | Scalability of roles vs. coordination overhead |
| SE Agents | Full software lifecycle coverage | Code quality vs. human trust |
| Meta-Design | Agents that design agent systems | Generality vs. safety of self-improvement |
| Debate/Evaluation | Adversarial refinement of outputs | Robustness vs. convergence guarantees |
| Domain-Specific | Deep domain knowledge integration | Precision vs. generalizability |
| Multimodal | Cross-modal perception and action | Capability vs. complexity |
| RL-Based | Learned collaborative policies | Performance vs. training cost |
| Social Simulation | Emergent collective intelligence | Realism vs. computational cost |
| Alignment & Safety | Safe multi-agent coordination | Safety vs. capability |
| Scaling | Infrastructure for millions of agents | Scale vs. coherence |

---

## 2. Conversation-Based Multi-Agent Frameworks

### 2.1 Core Approach
The most fundamental paradigm: multiple LLM agents communicate via natural language conversations to solve tasks collaboratively. Each agent is a wrapper around an LLM with a defined role, system prompt, and set of tools.

### 2.2 Key Papers & Components

#### AutoGen (Microsoft, 2023)
**Paper:** *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*

**Architecture:**
- **Conversable Agents:** Each agent is customizable with LLMs, human inputs, and tools
- **Flexible Conversation Patterns:** Both sequential and parallel interaction topologies
- **Human-in-the-Loop:** Native support for human intervention at any conversation point
- **Code Execution:** Built-in code execution sandbox for computational tasks

**Key Components:**
- `AssistantAgent` — LLM-powered agent with tool-use capability
- `UserProxyAgent` — Represents human user, can auto-execute code
- `GroupChat` — Orchestrates multi-agent conversations with speaker selection
- Conversation termination conditions, message filtering

**Pros:**
- Extremely flexible — supports virtually any multi-agent topology
- Strong human-in-the-loop integration
- Mature ecosystem with extensive tooling
- Low barrier to entry for developers

**Cons:**
- Natural language overhead increases latency and token costs
- Speaker selection in group chats can be unreliable
- No built-in mechanism for avoiding infinite conversation loops
- Limited native support for complex state management

---

#### CAMEL (2023)
**Paper:** *CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society*

**Architecture:**
- **Role-Playing Framework:** Two agents assume complementary roles (e.g., AI User + AI Assistant)
- **Inception Prompting:** Carefully crafted system prompts that maintain role consistency
- **Task Decomposition:** Complex tasks broken down via conversation into subtasks

**Key Components:**
- Role assignment protocol via system messages
- Conversation policies to avoid repetition and role-breaking
- Autonomous task completion without human intervention
- Scalable data generation through role-playing conversations

**Pros:**
- Simple and elegant — requires minimal infrastructure
- Excellent for generating conversational training data
- Maintains strong role consistency through inception prompting
- Pioneered the role-playing paradigm adopted widely

**Cons:**
- Limited to two-agent interactions in the base framework
- Role-breaking (agents drifting from assigned roles) still occurs
- No mechanism for long-term memory or learning across sessions
- Quality depends heavily on prompt engineering

---

#### AgentScope (2024)
**Paper:** *AgentScope: A Flexible yet Robust Multi-Agent Platform*

**Architecture:**
- **Actor-Based Model:** Each agent runs as an independent actor with message passing
- **Fault Tolerance:** Built-in retry mechanisms, error handling, and agent recovery
- **Distributed Runtime:** Support for multi-machine deployment
- **Service-Oriented:** Agents can be deployed as microservices

**Key Components:**
- `AgentBase` class with standardized `reply()` interface
- Pipeline and DAG-based message flow orchestration
- Built-in monitoring and logging dashboard
- Support for agent migration and load balancing

**Pros:**
- Production-ready with enterprise-grade fault tolerance
- Scales to very large numbers of agents (demonstrated with 1M+ agents)
- Clean separation of agent logic from orchestration
- Comprehensive monitoring and debugging tools

**Cons:**
- More complex setup compared to simpler frameworks
- Actor model introduces message serialization overhead
- Steeper learning curve for developers
- Less flexible for ad-hoc conversation patterns

---

#### AIOS (2024)
**Paper:** *AIOS: LLM Agent Operating System*

**Architecture:**
- **OS-Level Abstraction:** Treats LLM agents as processes managed by an operating system
- **Kernel Modules:** LLM kernel, memory manager, storage manager, tool manager, access manager
- **Scheduling:** Context-aware scheduling of concurrent agent requests to LLMs
- **Resource Management:** Shared LLM access with priority queuing

**Key Components:**
- Agent Scheduler — prioritizes and batches LLM API calls
- Context Manager — handles context window limitations
- Memory Manager — short-term and long-term agent memory
- Tool Manager — discovers, loads, and executes external tools
- Access Manager — controls permissions between agents

**Pros:**
- Principled approach to resource management across agents
- Reduces LLM API costs through batching and scheduling
- Strong isolation between agents
- Natural metaphor that developers understand (OS concepts)

**Cons:**
- Adds significant infrastructure complexity
- OS abstraction may be over-engineered for simple use cases
- Performance overhead from the management layers
- Still early-stage with limited production deployments

---

### 2.3 Additional Notable Frameworks

| Paper | Key Innovation | Distinctive Feature |
|-------|---------------|-------------------|
| **LLM Harmony** | Structured communication protocols | Formal message schemas for agent coordination |
| **Multi-Agent Consensus Seeking** | Consensus algorithms for LLMs | Iterative voting and refinement until agreement |
| **LLM-Agent-UMF** | Unified modeling framework | Taxonomy of agent components (perception, brain, action) |
| **Optima** | Communication optimization | Reduces token overhead via efficient message routing |
| **AGENTSNET** | Network-based coordination | Graph-structured agent communication topology |

### 2.4 Summary Assessment

> [!TIP]
> **Best for:** Rapid prototyping, flexible task-solving, human-in-the-loop applications
> **Avoid when:** Token cost is critical, real-time latency matters, or tasks require deterministic outcomes

---

## 3. Mixture-of-Agents (MoA) & Ensemble Methods

### 3.1 Core Approach
Instead of having agents converse, MoA architectures aggregate outputs from multiple LLMs in a layered fashion, where each layer's agents can see and build upon the outputs of the previous layer.

### 3.2 Key Papers & Components

#### Mixture-of-Agents (Together AI, 2024)
**Paper:** *Mixture-of-Agents Enhances Large Language Model Capabilities*

**Architecture:**
```
Layer 0: [LLM_A, LLM_B, LLM_C] → each generates independently
Layer 1: [LLM_D, LLM_E, LLM_F] → each sees ALL Layer 0 outputs
Layer 2: [Aggregator_LLM] → synthesizes final response from Layer 1
```

**Key Components:**
- **Proposers:** Models that generate diverse initial responses
- **Aggregators:** Models that synthesize and refine multiple inputs
- **Layered Architecture:** Sequential layers of propose → aggregate
- **Collaborativeness Property:** Some LLMs naturally improve when seeing other LLM outputs

**Pros:**
- State-of-the-art quality (beat GPT-4 on AlpacaEval 2.0 with only open-source models)
- Simple to implement — no complex orchestration needed
- Leverages diversity of different model architectures
- Robust to individual model failures through redundancy

**Cons:**
- Extremely high latency (sequential layer processing)
- Very high cost (N×M LLM calls per query)
- Diminishing returns beyond 2-3 layers
- Not all models benefit as aggregators (requires calibration)

---

#### SMoA — Sparse Mixture-of-Agents (2024)
**Paper:** *SMoA: Improving Multi-agent Large Language Models with Sparse Mixture-of-Agents*

**Architecture:**
- Selectively routes queries to only the most relevant agents
- Sparse attention mechanism inspired by Mixture-of-Experts (MoE)
- Reduces computational cost while maintaining quality

**Key Components:**
- Router model that selects top-k agents per query
- Expert selection based on query characteristics
- Dynamic agent allocation per task difficulty

**Pros:**
- Dramatically reduces cost vs. full MoA (only top-k agents queried)
- Maintains most of the quality benefits
- Adaptive compute based on task complexity

**Cons:**
- Router itself introduces another model to maintain
- May miss contributions from deselected agents
- Routing decisions are hard to interpret

---

#### RouteMoA (2025)
**Paper:** *RouteMoA: Dynamic Routing without Pre-Inference Boosts Efficient Mixture-of-Agents*

**Architecture:**
- Routes queries to the best agent **without** running all models first
- Uses lightweight classifiers to predict which model will perform best
- Eliminates the "run all, then aggregate" cost

**Pros:**
- Near-zero overhead routing decisions
- Maintains quality comparable to full MoA
- Practical for production deployment

**Cons:**
- Routing classifier requires careful training
- May make suboptimal routing decisions for novel query types

---

#### More Agents is All You Need (2024)
**Paper:** *More Agents Is All You Need*

**Architecture:**
- **Agent Forest:** Simple sampling-and-voting method
- Multiple agents independently solve the same problem
- Majority vote determines final answer

**Key Finding:** Performance scales reliably with the number of agents, and this scaling is orthogonal to other methods (chain-of-thought, self-consistency, etc.)

**Pros:**
- Extremely simple to implement
- Guaranteed monotonic improvement with more agents
- Works with any LLM without modification
- Composable with other techniques

**Cons:**
- Linear cost scaling with agent count
- Less effective on open-ended/creative tasks (hard to vote)
- Redundant computation across agents
- Limited by the capability ceiling of the base model

---

#### TUMIX (2025)
**Paper:** *TUMIX: Multi-Agent Test-Time Scaling with Tool-Use Mixture*

**Architecture:**
- Combines test-time scaling (more compute at inference) with multi-agent tool use
- Multiple agents approach the same problem using different tools
- Cross-pollination of tool-augmented results

**Key Components:**
- Tool-specialized agent pool
- Dynamic tool selection based on query analysis
- Result fusion layer that combines tool-augmented outputs

**Pros:**
- Leverages tool diversity, not just model diversity
- Effective for tasks requiring specialized capabilities (math, code, search)
- Scales well at test time

**Cons:**
- Requires curated tool libraries for each domain
- Tool selection adds latency
- Complex error handling when tools fail

---

#### Rethinking Mixture-of-Agents (2025)
**Paper:** *Rethinking Mixture-of-Agents: Is Mixing Different Large Language Models Beneficial?*

**Key Finding:** Mixing different LLMs in MoA is **not always beneficial** — homogeneous ensembles (same model, different prompts/temperatures) can perform equally well. The diversity benefit comes more from **diversity of reasoning paths** than from model architecture diversity.

> [!IMPORTANT]
> This challenges a core assumption in MoA literature. The takeaway: you may not need multiple model providers; multiple prompting strategies on the same model can work just as well.

---

### 3.3 Additional Ensemble Methods

| Paper | Approach | Key Insight |
|-------|----------|-------------|
| **LLM Cascades with MoT** | Cost-efficient reasoning via cascading | Route easy queries to small models, hard ones to large |
| **RouteLLM** | Cost-effective routing framework | Quality-aware routing reduces costs 2x with minimal quality loss |
| **Evolutionary Model Merging** | Merge model weights via evolutionary optimization | Creates better models by combining parameter spaces |
| **Wisdom of the Silicon Crowd** | LLM ensemble prediction | Multi-model predictions match human crowd wisdom |
| **Model Swarms** | Swarm intelligence for model adaptation | PSO-style optimization across model parameter space |

### 3.4 Summary Assessment

> [!TIP]
> **Best for:** Quality-critical applications, offline processing, research benchmarks
> **Avoid when:** Real-time responses needed, cost-sensitive production, creative/open-ended tasks

---

## 4. Role-Playing & Society Simulation Architectures

### 4.1 Core Approach
Agents are assigned personas, roles, and social relationships, then placed in simulated environments where they act autonomously. This paradigm models human organizational structures.

### 4.2 Key Papers & Components

#### MetaGPT (2023)
**Paper:** *MetaGPT: Meta Programming for Multi-Agent Collaborative Framework*

**Architecture:**
- **Assembly Line Paradigm:** Agents with specialized roles work in sequence
- **Standard Operating Procedures (SOPs):** Encoded human workflows as prompt sequences
- **Intermediate Verification:** Agents verify each other's intermediate results
- **Structured Outputs:** Agents produce structured artifacts (PRDs, class diagrams) not just text

**Roles/Agents:**
1. Product Manager → generates PRDs
2. Architect → designs system architecture
3. Project Manager → creates task breakdown
4. Engineer → writes code
5. QA Engineer → writes and runs tests

**Key Components:**
- Role-based action spaces constrained by SOPs
- Shared message pool with subscription model
- Executable feedback loop (code execution validates outputs)
- Human workflow encoding as meta-programming

**Pros:**
- Significantly reduces hallucination through structured intermediate outputs
- Natural mapping to real software teams
- SOPs provide guardrails that prevent drift
- Strong results on software engineering benchmarks

**Cons:**
- Rigid role structure — hard to adapt to non-standard workflows
- SOPs require manual engineering per domain
- Sequential pipeline creates bottlenecks
- Single point of failure if early-stage agent produces poor output

---

#### Generative Agents (Stanford, 2023)
**Paper:** *Generative Agents: Interactive Simulacra of Human Behavior*

**Architecture:**
- **Memory Stream:** Complete record of agent experiences in natural language
- **Reflection:** Periodic synthesis of experiences into higher-level insights
- **Planning:** Daily plans generated from reflections and current context
- **Reaction:** Real-time response to environmental stimuli

**Key Components:**
1. **Observation** — Agents perceive their environment
2. **Memory Retrieval** — Recency × Importance × Relevance scoring
3. **Reflection** — "What are the 3 most salient high-level questions about my recent observations?"
4. **Planning** — Day-level plans with hour-level granularity
5. **Action** — Execute the next planned or reactive action

**Memory Architecture:**
```
Raw Observations → Memory Stream → Reflection → Planning → Action
                        ↑                           |
                        └───────────────────────────┘
                              (feedback loop)
```

**Pros:**
- Most influential paper in agent architecture — widely adopted
- Believable emergent social behaviors (party planning, date coordination)
- Elegant memory architecture that balances efficiency and richness
- Demonstrated that LLM agents can exhibit genuine social dynamics

**Cons:**
- Extremely expensive (many LLM calls per agent per time step)
- Limited to small populations (~25 agents in original work)
- Memory stream grows unboundedly without proper compaction
- Planning is brittle — agents sometimes plan impossible actions
- Reflection quality depends heavily on base LLM capability

---

#### ChatDev (2023)
**Paper:** *ChatDev: Communicative Agents for Software Development*

**Architecture:**
- **Chat Chain:** Decomposition of software development into sequential chat phases
- **Communicative Dehallucination:** Agents cross-validate each other's outputs
- **Phase-Specific Communication:** Different communication modes per development phase

**Phases:**
1. **Design Phase** — CEO and CTO discuss high-level design
2. **Coding Phase** — Programmer writes code, reviewed by Code Reviewer
3. **Testing Phase** — Tester writes tests, Programmer fixes bugs
4. **Documentation Phase** — Generated from code and discussion

**Pros:**
- Clean separation of concerns through phases
- Communicative dehallucination is an effective hallucination mitigation
- Generates working software from natural language descriptions
- Well-structured chat chains are reproducible

**Cons:**
- Rigid phase structure limits flexibility
- Quality drops sharply for complex software requirements
- Limited to small-scale software generation
- Phase transitions can lose important context

---

### 4.3 Additional Role-Playing Systems

| Paper | Innovation | Key Architecture |
|-------|-----------|-----------------|
| **AutoAgents** | Automatic role generation from task description | Meta-agent creates specialized agents on-the-fly |
| **Self-Organized Agents** | Self-organizing agent teams for code generation | Agents dynamically form teams based on task needs |
| **EvoAgent** | Evolutionary agent generation | Mutation + selection of agent configurations |
| **CulturePark** | Cross-cultural agent personas | Agents with cultural backgrounds for bias testing |
| **Cooperate or Collapse** | Emergence of cooperation in LLM societies | Game-theoretic analysis of LLM agent cooperation |

### 4.4 Summary Assessment

> [!TIP]
> **Best for:** Complex multi-step tasks, software development, social science research, creative applications
> **Avoid when:** Simple tasks that don't benefit from role diversity, cost-sensitive applications

---

## 5. Software Engineering Multi-Agent Systems

### 5.1 Core Approach
Specialized multi-agent systems designed for the software development lifecycle: code generation, debugging, testing, issue resolution, and code review.

### 5.2 Key Papers & Components

#### MAGIS (2024)
**Paper:** *MAGIS: LLM-Based Multi-Agent Framework for GitHub Issue Resolution*

**Architecture:**
- **Manager Agent:** Plans the issue resolution strategy
- **Repository Custodian:** Navigates and understands the codebase
- **Developer:** Generates code patches
- **QA Engineer:** Validates patches with tests

**Key Innovation:** Codebase-aware agents that understand project structure and conventions

---

#### CodeR (2024)
**Paper:** *CodeR: Issue Resolving with Multi-Agent and Task Graphs*

**Architecture:**
- **Task Graphs:** Decompose issues into dependency-aware subtask graphs
- **Specialized Agents:** Each node in the graph is handled by a specialized agent
- **Dependency Tracking:** Agents respect task prerequisites

**Pros:**
- Handles complex, multi-file issues better than sequential approaches
- Task graph prevents redundant or conflicting changes
- Natural parallelization opportunities

**Cons:**
- Task graph construction itself can be error-prone
- Complex dependency tracking adds overhead

---

#### AutoSafeCoder (2024)
**Paper:** *AutoSafeCoder: A Multi-Agent Framework for Securing LLM Code Generation*

**Architecture:**
- **Code Generator Agent** — writes initial code
- **Static Analyzer Agent** — runs security analysis tools
- **Fuzzing Agent** — generates test inputs to find vulnerabilities
- **Code Reviewer Agent** — final security review

**Key Innovation:** Security-first multi-agent pipeline that catches vulnerabilities before deployment

**Pros:**
- Addresses a critical gap — most code generation agents ignore security
- Multi-layered defense catches different vulnerability types
- Automated fuzzing increases test coverage

**Cons:**
- Significant overhead for the security analysis pipeline
- May produce false positives that slow development
- Static analysis tools have their own limitations

---

#### Key SE Approaches from Industry

##### Cursor: Scaling Long-Running Autonomous Coding
- **Approach:** Background agents that run for hours on complex coding tasks
- **Key Innovation:** Checkpoint-based resumption, spec-driven development
- **Architecture:** Agent writes code → runs tests → iterates based on failures
- **Challenge:** Maintaining coherent context over long execution runs

##### Anthropic: Harness Design for Long-Running Applications
- **Approach:** Infrastructure for agents that build and test real applications
- **Key Innovation:** "Harness" abstraction that provides agents with development tools
- **Architecture:** Containerized environments with git, build tools, test runners
- **Challenge:** Balancing agent autonomy with safety constraints

---

### 5.3 Comparative Analysis of SE Agent Approaches

| Approach | Scope | Agent Count | Communication |
|----------|-------|-------------|---------------|
| ChatDev | Full SDLC | 4-6 | Sequential chat chain |
| MetaGPT | Full SDLC | 5 | SOP-guided, structured |
| MAGIS | Issue resolution | 4 | Role-based collaboration |
| CodeR | Issue resolution | Variable | Task graph |
| Cursor Agents | Long-running coding | 1 (enhanced) | Self-loop with tools |
| Self-Organized Agents | Large-scale code gen | Dynamic | Self-organizing teams |

### 5.4 Summary Assessment

> [!TIP]
> **Best for:** Automated code generation, issue resolution, test generation, security auditing
> **Avoid when:** Mission-critical production code (still requires human review), highly novel architectures

---

## 6. Agentic Workflow Automation & Meta-Design

### 6.1 Core Approach
Systems that automate the design of agent architectures themselves — "agents that build agents" and systems that generate optimal workflow patterns.

### 6.2 Key Papers & Components

#### Automated Design of Agentic Systems (ADAS) (2024)
**Paper:** *Automated Design of Agentic Systems*

**Architecture:**
- **Meta Agent Search:** A meta-agent that iteratively designs better agent architectures
- **Code-Based Agent Definition:** Agents are defined entirely in code (Turing-complete)
- **Archive of Discoveries:** Growing library of previously discovered agent designs
- **Cross-Domain Transfer:** Discovered agents transfer across domains and models

**Key Components:**
1. Meta Agent — evaluates and designs new agent architectures
2. Discovery Archive — stores successful agent designs with performance metrics
3. Evaluation Harness — benchmarks new designs against baselines
4. Code Generation — meta agent writes actual agent code, not just prompts

**Pros:**
- Most principled approach to agent architecture discovery
- Discovered agents consistently outperform hand-designed ones
- Surprising cross-domain transferability
- Code-based representation enables infinite design space

**Cons:**
- High computational cost for the search process
- Safety concerns about self-improving agent systems
- Discovered architectures can be opaque/hard to interpret
- Requires well-defined evaluation metrics

> [!WARNING]
> ADAS raises profound safety questions: self-improving agent systems that design their own successors need careful containment and evaluation.

---

#### AFlow (2024)
**Paper:** *AFlow: Automating Agentic Workflow Generation*

**Architecture:**
- **Monte Carlo Tree Search (MCTS)** over workflow space
- **Node:** Each node represents an agent operation (LLM call, tool use, etc.)
- **Edge:** Data flow between operations
- **Optimization:** MCTS explores and evaluates workflow variants

**Key Components:**
- Workflow representation as code-based DAGs
- MCTS exploration with workflow simulation
- Performance-aware workflow pruning
- Automatic prompt optimization within workflows

**Pros:**
- Principled search over the workflow design space
- Can discover non-obvious workflow patterns
- Integrates prompt optimization naturally
- Reproducible workflow generation

**Cons:**
- MCTS requires many simulation runs
- Limited to the node/operation types available
- Workflow quality depends on evaluation metric quality

---

#### Agents Thinking Fast and Slow (Google, 2024)
**Paper:** *Agents Thinking Fast and Slow: A Talker-Reasoner Architecture*

**Architecture (Inspired by Kahneman's Dual Process Theory):**
- **System 1 (Talker):** Fast, intuitive responses for routine interactions
- **System 2 (Reasoner):** Slow, deliberate reasoning for complex problems
- **Shared Memory:** Both systems share a beliefs/facts store
- **Dynamic Switching:** Automatically detects when to invoke deep reasoning

**Key Components:**
- Talker Agent — handles conversation, quick tool use
- Reasoner Agent — performs multi-step planning, analysis
- Belief State — shared structured memory (key-value facts)
- Escalation Triggers — patterns that invoke System 2

**Pros:**
- Cognitively-inspired architecture that mirrors human cognition
- Reduces cost by avoiding deep reasoning for simple queries
- Clean separation of concerns improves modularity
- Shared memory provides consistency across modes

**Cons:**
- Escalation triggers must be carefully tuned
- Reasoner may be invoked too late for some queries
- Dual architecture adds implementation complexity
- Limited evaluation on diverse domains

---

#### DynaSaur (Cohere, 2024)
**Paper:** *DynaSaur: Large Language Agents Beyond Predefined Actions*

**Architecture:**
- **Dynamic Action Space:** Agent generates new Python functions on-the-fly as actions
- **Action Composition:** New actions build on previously created ones
- **Growing Action Library:** Accumulated actions become reusable tools

**Key Innovation:** Instead of predefining tools/actions, the agent creates its own tools as needed.

**Pros:**
- Infinite action space — not limited by predefined tools
- Self-improving capability through action accumulation
- Creative problem-solving through novel action composition

**Cons:**
- Generated code may be buggy or insecure
- Growing action library needs governance/cleanup
- Hard to predict or constrain agent behavior

---

#### Proposer-Agent-Evaluator (PAE) (2024)
**Paper:** *Proposer-Agent-Evaluator(PAE): Autonomous Skill Discovery for Foundation Model Internet Agents*

**Architecture:**
- **Proposer:** Generates candidate tasks/skills from environment observation
- **Agent:** Attempts to execute proposed tasks
- **Evaluator:** Assesses task completion and provides feedback
- **Curriculum Learning:** Skills are ordered from easy to hard

**Key Innovation:** Self-supervised skill discovery without human task specification.

---

### 6.3 Additional Workflow & Architecture Papers

| Paper | Innovation | Architecture Pattern |
|-------|-----------|---------------------|
| **Multi-agent Architecture Search** | NAS-style search for agent architectures | Supernet with agent subnets |
| **Talk Structurally, Act Hierarchically** | Hierarchical agent organization | Tree-structured agent hierarchy |
| **When One LLM Drools, Multi-LLM Rules** | Multi-LLM collaboration strategies | Systematic comparison of collaboration patterns |
| **Model Swarms** | PSO-based adapter tuning | Swarm intelligence for model optimization |
| **LLMs as Method Actors** | Actor model for prompt engineering | Role-based prompt composition framework |
| **Search Self-play** | Self-play for agent capability improvement | Agent vs. agent competition for skill growth |

### 6.4 Summary Assessment

> [!TIP]
> **Best for:** Building adaptive, self-improving agent systems; discovering novel architectures; research
> **Avoid when:** Deterministic behavior required; safety-critical applications; limited compute budget

---

## 7. Evaluation, Debate & Judging Systems

### 7.1 Core Approach
Multi-agent systems where agents evaluate, debate, or judge the outputs of other LLMs/agents. This includes adversarial evaluation, multi-agent debate for quality improvement, and panel-based judging.

### 7.2 Key Papers & Components

#### ChatEval (2023)
**Paper:** *ChatEval: Towards Better LLM-based Evaluators through Multi-Agent Debate*

**Architecture:**
- Multiple LLM agents independently evaluate an output
- Agents then engage in debate, presenting arguments and counter-arguments
- Final evaluation emerges through consensus after multi-round debate

**Pros:**
- More robust than single-model evaluation
- Debate process surfaces edge cases and nuanced quality issues
- Reduces individual evaluator bias

**Cons:**
- Much more expensive than single-model evaluation
- Debate can sometimes reinforce incorrect positions
- Consensus may converge to a "safe" middle ground

---

#### Replacing Judges with Juries (2024)
**Paper:** *Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models*

**Architecture:**
- Panel of diverse LLMs each independently rate a generation
- Aggregate scores via voting or weighted average
- Diversity of panel members reduces systematic biases

**Key Finding:** A panel of smaller, cheaper models can match the evaluation quality of a single large judge model, at lower cost and with better calibration.

---

#### Agent-as-a-Judge (2024)
**Paper:** *Agent-as-a-Judge: Evaluate Agents with Agents*

**Architecture:**
- An agentic evaluation system that can execute multi-step evaluation workflows
- Not just rating — actively exploring, testing, and probing the evaluated output
- Tool-augmented evaluation (can run code, access APIs, etc.)

**Key Innovation:** Evaluation requires the same agentic capabilities as generation — a static evaluator can't properly judge dynamic agent outputs.

---

#### Constitutional AI (Anthropic, 2022)
**Paper:** *Constitutional AI: Harmlessness from AI Feedback*

**Architecture:**
- **Self-Critique:** Model generates responses, then critiques them based on a constitution
- **Self-Revision:** Model produces improved versions based on its own critiques
- **RLAIF:** RL from AI Feedback — preference model trained on AI-generated comparisons

**Key Components:**
1. Constitution — set of principles (rules) for the AI
2. Red-teaming prompts — adversarial inputs to test safety
3. Self-generated critiques and revisions
4. AI-generated preference pairs for RL training

**Pros:**
- Dramatically reduces need for human feedback labels
- Scales to more principles than human annotation can cover
- Chain-of-thought reasoning improves transparency
- Foundation for modern alignment approaches

**Cons:**
- AI may systematically miss certain failure modes
- Constitution quality limits system quality
- Self-critique can be circular or self-reinforcing
- Requires careful validation that AI preferences align with human values

---

#### MALT (2024)
**Paper:** *MALT: Improving Reasoning with Multi-Agent LLM Training*

**Architecture:**
- **Generator Agent** — produces reasoning chains
- **Verifier Agent** — checks reasoning correctness  
- **Refiner Agent** — fixes identified errors
- **Multi-Agent Search Tree** — repeated sampling creates branching solution paths
- **Value Iteration** — propagates rewards backward through the tree

**Key Innovation:** Post-training strategy where multiple specialized agents learn their roles through value iteration on a search tree of reasoning attempts.

**Pros:**
- Significant improvements on math/logic benchmarks (15%+ on MATH)
- Off-policy learning means each agent can specialize
- No need for human supervision in training data generation
- Naturally produces curriculum of increasing difficulty

**Cons:**
- Complex training pipeline with multiple models
- High computational cost for tree search
- Limited to domains with verifiable answers
- Agent specialization may not transfer across domains

---

#### Multi-Agent Tree-of-Thought Validator (2024)
**Paper:** *Improving LLM Reasoning with Multi-Agent Tree-of-Thought Validator Agent*

**Architecture:**
- Extends Tree-of-Thought (ToT) with a dedicated validator agent
- At each tree branch, validator agent assesses reasoning quality
- Prunes unpromising branches early, focusing compute on promising paths

---

#### Why Do Multi-Agent LLM Systems Fail? (2025)
**Paper:** *Why Do Multi-Agent LLM Systems Fail?*

**Key Findings (Critical for practitioners):**
1. **Cascading failures** — one agent's error propagates through the system
2. **Overconfidence** — agents rarely express uncertainty about their own outputs
3. **Conformity bias** — later agents tend to agree with earlier agents
4. **Information loss** — important details are lost during agent-to-agent communication
5. **Role confusion** — agents sometimes act outside their designated roles

**Taxonomy of Failure Modes:**
- Specification failures (wrong task understanding)
- Inter-agent communication failures
- Task verification failures
- Final output generation failures

> [!CAUTION]
> This paper is essential reading for anyone building production multi-agent systems. Understanding failure modes is as important as understanding success patterns.

---

#### Talk Isn't Always Cheap (2025)
**Paper:** *Talk Isn't Always Cheap: Understanding Failure Modes in Multi-Agent Debate*

**Key Findings:**
- Multi-agent debate can **decrease** performance on certain tasks
- Confident-but-wrong agents can convince correct agents to change their answers
- Debate works best when agents have genuinely different perspectives
- Homogeneous agents (same model, similar prompts) gain little from debate

---

### 7.3 Summary Assessment

> [!TIP]
> **Best for:** Quality-critical evaluation, alignment research, benchmark creation, reasoning improvement
> **Avoid when:** The task is too simple for debate to add value, or when agent agreement ≠ correctness

---

## 8. Domain-Specific Multi-Agent Applications

### 8.1 Healthcare & Medical

#### Agent Hospital (2024)
- **Approach:** Simulated hospital with specialized medical agents (doctors, nurses, patients)
- **Innovation:** Agents evolve their diagnostic skills through simulated patient interactions
- **Architecture:** Multiple specialist agents (radiologist, pathologist, attending) collaborate on diagnosis

#### MDAgents (2024)
- **Approach:** Adaptive collaboration complexity based on case difficulty
- **Architecture:** Solo agent → pair consultation → panel discussion → expert board
- **Innovation:** Automatically determines how many agents are needed per case

#### Sequential Diagnosis (2025)
- **Approach:** Multi-step diagnostic pipeline mimicking clinical reasoning
- **Innovation:** Agents decide what tests to order at each step (active information gathering)

#### Key Patterns in Healthcare MAS:
| Pattern | Example | Approach |
|---------|---------|----------|
| **Specialist Panels** | MDAgents, Zodiac, Cerebra | Multiple specialist agents vote on diagnosis |
| **Simulated Clinical Workflow** | Agent Hospital, AgentClinic | Full patient journey simulation |
| **Drug Discovery Pipelines** | MADD, Can AI Design Drug Pipelines | Multi-agent pipeline for molecule design/testing |
| **AI Co-scientist** | AI Co-scientist (Google) | Agent teams for scientific hypothesis generation |

**Pros:** Reduces diagnostic errors through multi-perspective evaluation; enables 24/7 availability
**Cons:** Hallucination is dangerous in medical contexts; regulatory compliance challenges; liability unclear

---

### 8.2 Legal & Justice

| Paper | Innovation |
|-------|-----------|
| **Agents on the Bench** | Multi-agent framework for trustworthy digital justice |
| **AgentCourt** | Adversarial lawyer agents that evolve strategies |
| **Legal Reasoning Enhancement** | Multi-agent collaboration for legal theory application |

**Architecture Pattern:** Adversarial agent pairs (prosecution vs. defense) + neutral judge agent

---

### 8.3 Autonomous Driving & Robotics

| Paper | Innovation |
|-------|-----------|
| **KoMA** | Knowledge-driven multi-agent framework for autonomous driving |
| **MALMM** | Zero-shot robotics manipulation via multi-agent LLMs |
| **Multi-Robot Collaboration** | Centralized vs. decentralized multi-robot LLM control |

**Key Architecture Decision:** Centralized control (single orchestrator) vs. decentralized (peer-to-peer agent communication)

---

### 8.4 Finance & Economics

| Paper | Innovation |
|-------|-----------|
| **TwinMarket** | Large-scale behavioral simulation for financial markets |
| **HedgeAgents** | Balanced multi-agent trading system |
| **Virtual Agent Economies** | Simulated economic systems with LLM agents |
| **LLM Economist** | Mechanism design in multi-agent generative simulacra |
| **MiniFed** | Simulating FOMC meetings with LLM agents |

**Architecture Pattern:** Agent populations with economic incentive structures and market dynamics

---

### 8.5 Translation & NLP

| Paper | Innovation |
|-------|-----------|
| **Beyond Human Translation** | Multi-agent pipeline for ultra-long literary text translation |
| **SQL-of-Thought** | Multi-agent text-to-SQL with guided error correction |
| **Zero-Shot NER** | Cooperative multi-agent framework for entity recognition |

---

### 8.6 Summary Assessment

> [!TIP]
> **Best for:** Tasks where multiple expert perspectives genuinely improve outcomes (diagnosis, legal analysis)
> **Avoid when:** The domain doesn't benefit from multi-perspective analysis; when real-time performance is critical

---

## 9. Multimodal Agent Systems

### 9.1 Core Approach
Agents that process and act on multiple modalities (text, images, video, UI, 3D environments).

### 9.2 Key Papers & Components

#### UFO (Microsoft, 2024)
- **Approach:** UI-focused agent for Windows OS interaction
- **Architecture:** Understands UI screenshots + accessibility trees → generates actions
- **Innovation:** Bridges the gap between language understanding and GUI automation

#### PC-Agent (2025)
- **Architecture:** Hierarchical multi-agent framework
  - **Manager Agent:** Plans high-level task steps
  - **Vision Agent:** Understands screen content via screenshots
  - **Action Agent:** Executes mouse/keyboard actions
- **Innovation:** Separation of planning, perception, and action into specialized agents

#### Mobile-Agent-v2 (2024)
- **Approach:** Mobile device automation with multi-agent navigation
- **Innovation:** Planning agent + action agent + reflection agent for mobile UIs

#### Optimus-1 (2024)
- **Architecture:** Hybrid multimodal memory for long-horizon tasks in Minecraft
- **Key Components:**
  - Knowledge Graph memory for world understanding
  - Episodic memory for past experiences
  - Multimodal action policy

#### LongVideoAgent (2025)
- **Approach:** Multi-agent reasoning over long videos
- **Architecture:** Multiple agents each analyze different video segments, then collaborate

### 9.3 Architectural Patterns for Multimodal MAS

```mermaid
graph LR
    subgraph "Multimodal Agent Architecture"
        A["Visual Perception Agent"] --> D["Planning Agent"]
        B["Language Understanding Agent"] --> D
        C["Audio/Sensor Agent"] --> D
        D --> E["Action Execution Agent"]
        E --> F["Environment"]
        F --> A
    end
```

### 9.4 Summary Assessment

> [!TIP]
> **Best for:** GUI automation, embodied agents, video understanding, cross-modal tasks
> **Avoid when:** Pure text tasks, or when visual perception errors would be costly

---

## 10. Reinforcement Learning for Multi-Agent Collaboration

### 10.1 Core Approach
Using reinforcement learning to train agents to collaborate more effectively, rather than relying purely on prompting.

### 10.2 Key Papers & Components

#### MAPoRL (2025)
- **Approach:** Post-co-training for collaborative LLMs using RL
- **Architecture:** Multiple LLMs fine-tuned jointly with collaborative reward signals
- **Innovation:** Co-training objective that rewards agents for collective success, not individual performance

#### YOLO-MARL (2024)
- **Approach:** Single LLM call generates policies for all agents simultaneously
- **Innovation:** Dramatically reduces computational cost of multi-agent RL

#### Chain-of-Agents (Distillation + Agentic RL) (2025)
- **Approach:** Distill multi-agent collaboration capability into a single foundation model
- **Architecture:** Multi-agent system → RL training → single-model deployment
- **Innovation:** Get multi-agent quality from a single-agent inference cost

#### Contextual Counterfactual Credit Assignment (Meta, 2025)
- **Approach:** Solving the credit assignment problem in multi-agent RL
- **Innovation:** Each agent learns what would have happened without its contribution

### 10.3 Summary Assessment

> [!TIP]
> **Best for:** Operationalizing multi-agent collaboration into efficient single-model deployments, game-playing, competitive tasks
> **Avoid when:** Insufficient training data/compute, rapidly changing task distributions

---

## 11. Social Simulation & Emergent Behavior

### 11.1 Core Approach
Large-scale simulation of social systems using LLM agents to study emergent phenomena, collective behavior, and social dynamics.

### 11.2 Key Papers & Components

#### OASIS (2024)
- **Scale:** One million LLM agents in a social interaction simulation
- **Architecture:** Hierarchical agent management with message passing
- **Innovation:** Demonstrates that LLM-based social simulations can reach unprecedented scale

#### AgentSociety (2025)
- **Architecture:** Large-scale simulation with realistic social structures
- **Innovation:** Models institutions, organizations, and social networks

#### Generative Agents (Stanford, 2023) [Also covered in Section 4]
- **Innovation:** Memory, reflection, planning architecture for believable human simulation
- **Impact:** Foundational work that spawned the entire social simulation subfield

#### Cultural Evolution of Cooperation (2024)
- **Innovation:** Studies how cooperative norms emerge and evolve in LLM agent societies
- **Finding:** LLM agents can develop cooperative strategies similar to human cultural evolution

#### Social World Models (2025)
- **Innovation:** LLMs learn implicit models of social dynamics
- **Architecture:** Agents maintain predictive models of other agents' behavior

#### Key Patterns:
| Scale | Example | Innovation |
|-------|---------|-----------|
| Small (2-10 agents) | Generative Agents, SOTOPIA | Rich individual modeling, believable behavior |
| Medium (10-1000) | GenSim, AgentSociety | Organizational dynamics, institutional behavior |
| Large (1000+) | OASIS, Very Large-Scale AgentScope | Population-level phenomena, market dynamics |

### 11.3 Summary Assessment

> [!TIP]
> **Best for:** Social science research, policy simulation, game world generation, training data creation
> **Avoid when:** Real-time performance needed, individual predictions matter, computational budget limited

---

## 12. Alignment, Safety & Governance

### 12.1 Core Approach
Ensuring multi-agent systems behave safely, align with human values, and resist adversarial manipulation.

### 12.2 Key Papers & Components

#### The Alignment Waltz (2025)
- **Approach:** Joint training of agents to collaborate for safety
- **Innovation:** Co-operative safety — agents actively help each other avoid harmful behaviors
- **Architecture:** Agents are trained with safety-aware reward signals in multi-agent settings

#### MACPO (2024)
- **Approach:** Weak-to-strong alignment via multi-agent contrastive preference optimization
- **Innovation:** Strong models learn alignment from weaker but better-aligned models
- **Architecture:** Contrastive learning between well-aligned smaller models and powerful larger ones

#### Constitutional AI [Also covered in Section 7]
- **Approach:** Self-governance through constitutional principles
- **Innovation:** AI providing feedback on AI through principled self-critique

#### AutoDefense (2024)
- **Approach:** Multi-agent defense against jailbreak attacks
- **Architecture:** Multiple defender agents detect and block adversarial prompts
- **Innovation:** Defense-in-depth with specialized detection agents

#### Distributional AGI Safety (2025)
- **Approach:** Analysis of governance trade-offs in multi-agent systems under adversarial pressure
- **Innovation:** Formal framework for multi-agent safety guarantees

### 12.3 Summary Assessment

> [!CAUTION]
> Safety in multi-agent systems is significantly harder than single-agent safety. Emergent behaviors, coordination failures, and adversarial exploitation of inter-agent communication are all open problems that need serious attention before widespread deployment.

---

## 13. Scaling, Infrastructure & Communication

### 13.1 Core Approach
Building the infrastructure to run multi-agent systems at scale with efficient communication.

### 13.2 Key Papers & Components

#### Federation of Agents (2025)
- **Approach:** Semantics-aware communication fabric for large-scale agentic AI
- **Innovation:** Federated architecture where agents discover each other via semantic routing

#### Towards a Science of Scaling Agent Systems (2025)
- **Approach:** Empirical study of how agent system performance scales
- **Key Findings:** Scaling laws differ significantly from single-model scaling
- **Innovation:** Formal framework for predicting multi-agent system behavior at scale

#### Symphony (2025)
- **Approach:** Decentralized multi-agent framework
- **Architecture:** No central orchestrator — agents coordinate via peer-to-peer protocols
- **Innovation:** True decentralization for collective intelligence

#### Thought Communication (2025)
- **Approach:** Direct latent-space communication between agents (bypassing natural language)
- **Innovation:** "Telepathic" agent communication using latent variable models
- **Key Finding:** Shared latent thoughts between agents can be identified and recovered

#### The Vision Wormhole (2025)
- **Approach:** Latent-space communication for heterogeneous multi-agent systems
- **Innovation:** Agents with different architectures communicate through aligned latent spaces

### 13.3 Communication Architecture Comparison

| Approach | Medium | Latency | Expressiveness | Interpretability |
|----------|--------|---------|---------------|-----------------|
| Natural Language | Text tokens | High | High | High |
| Structured Messages | JSON/Schema | Medium | Medium | High |
| Latent Communication | Hidden states | Low | Very High | Low |
| Tool-Mediated | API calls | Variable | Domain-specific | Medium |

### 13.4 Summary Assessment

> [!TIP]
> **Best for:** Production deployments, enterprise systems, research on emergent behavior at scale
> **Avoid when:** Small-scale prototypes, when interpretability of agent communication is critical

---

## 14. Cross-Cutting Themes & Future Directions

### 14.1 Theme: From Prompting to Training

The field is evolving from pure prompt engineering (CAMEL, ChatDev) toward **learned multi-agent collaboration** (MALT, MAPoRL, Chain-of-Agents Distillation). This represents a maturation from "can we make agents talk?" to "can we make agents learn to work together?"

| Phase | Era | Approach | Examples |
|-------|-----|----------|----------|
| 1 | 2023 | Prompt-based role-play | CAMEL, ChatDev, MetaGPT |
| 2 | 2024 | Framework-based orchestration | AutoGen, AgentScope, LangGraph |
| 3 | 2024-25 | Architecture search & meta-design | ADAS, AFlow, Multi-agent Architecture Search |
| 4 | 2025+ | Learned collaboration via RL/distillation | MALT, MAPoRL, Chain-of-Agents |

### 14.2 Theme: Communication Modality

A key architectural choice: **how agents communicate**

1. **Natural Language** — Human-readable, flexible, expensive (AutoGen, CAMEL)
2. **Structured Artifacts** — SOPs, schemas, code (MetaGPT, CodeR)
3. **Latent Representations** — Direct neural communication (Thought Communication, Vision Wormhole)
4. **Hybrid** — Natural language for planning, structured for execution (MAGIS, DynaSaur)

> [!IMPORTANT]
> The trend is toward **bypassing natural language** for performance-critical inter-agent communication while retaining it for human-facing interfaces.

### 14.3 Theme: Centralized vs. Decentralized Control

| Centralized | Decentralized |
|-------------|---------------|
| **Approach:** Single orchestrator routes tasks | **Approach:** Agents coordinate peer-to-peer |
| **Pros:** Easier debugging, clear control flow | **Pros:** Scalable, fault-tolerant, no bottleneck |
| **Cons:** Single point of failure, bottleneck | **Cons:** Harder to debug, convergence issues |
| **Examples:** AutoGen GroupChat, MetaGPT | **Examples:** Symphony, Federation of Agents |

### 14.4 Theme: Self-Improvement & Evolutionary Approaches

Several papers explore agents that improve themselves or evolve:
- **ADAS** — Meta Agent Search discovers new agent architectures
- **EvoAgent** — Evolutionary algorithms generate agent populations
- **EvoSkill** — Automated skill discovery through evolution
- **CORAL** — Autonomous multi-agent evolution for open-ended discovery
- **Search Self-play** — Agents improve through competitive self-play
- **Digital Red Queen** — Adversarial co-evolution in LLM programs

> [!WARNING]
> Self-improving agent systems are powerful but raise significant safety concerns. Uncontrolled self-improvement could lead to goal drift, resource acquisition, or deceptive behavior.

### 14.5 Theme: Scaling Laws for Multi-Agent Systems

Key findings across papers:
1. **More Agents is All You Need** — Performance scales with agent count (simple voting)
2. **Are More LLM Calls All You Need?** — Compound systems have their own scaling laws
3. **Towards a Science of Scaling** — Multi-agent scaling ≠ single-model scaling
4. **Scaling Multiagent Systems with Process Rewards** — Process rewards enable better scaling

### 14.6 Open Problems & Research Frontiers

| Problem | Description | Relevant Papers |
|---------|-------------|----------------|
| **Credit Assignment** | How to attribute collective success to individual agents | Contextual Counterfactual Credit Assignment |
| **Failure Diagnosis** | Understanding why multi-agent systems fail | Why Do MAS Fail?, Talk Isn't Always Cheap |
| **Communication Efficiency** | Reducing token overhead in agent communication | Thought Communication, Optima |
| **Safety at Scale** | Ensuring safety in large-scale agent deployments | Alignment Waltz, Distributional AGI Safety |
| **Evaluation** | How to properly evaluate multi-agent systems | Agent-as-a-Judge, TheAgentCompany |
| **Generalization** | Transfer of multi-agent strategies across domains | ADAS, Chain-of-Agents |
| **Human-AI Collaboration** | Optimal integration of humans in agent teams | Human-In-the-Loop SE Agents, Interactive Speculative Planning |

---

## Architecture Decision Guide

Use this flowchart to select the right multi-agent architecture for your use case:

```mermaid
graph TD
    A["What is your primary goal?"] --> B["Maximize output quality"]
    A --> C["Build software"]
    A --> D["Simulate social systems"]
    A --> E["Evaluate/judge outputs"]
    A --> F["Automate workflows"]
    
    B --> B1{"Budget constraint?"}
    B1 -->|"Cost-sensitive"| B2["SMoA / RouteMoA"]
    B1 -->|"Quality first"| B3["Full MoA / Agent Forest"]
    
    C --> C1{"Scope?"}
    C1 -->|"Full SDLC"| C2["MetaGPT / ChatDev"]
    C1 -->|"Issue resolution"| C3["MAGIS / CodeR"]
    C1 -->|"Long-running tasks"| C4["Cursor / Anthropic Harness"]
    
    D --> D1{"Scale?"}
    D1 -->|"Small (<50)"| D2["Generative Agents"]
    D1 -->|"Medium (50-10K)"| D3["GenSim / AgentSociety"]
    D1 -->|"Large (10K+)"| D4["OASIS / AgentScope"]
    
    E --> E1{"Evaluation type?"}
    E1 -->|"Static rating"| E2["Panel Jury / ChatEval"]
    E1 -->|"Active probing"| E3["Agent-as-a-Judge"]
    E1 -->|"Safety check"| E4["Constitutional AI"]
    
    F --> F1{"Design approach?"}
    F1 -->|"Manual design"| F2["AutoGen / LangGraph"]
    F1 -->|"Auto-discovered"| F3["ADAS / AFlow"]
    F1 -->|"Adaptive"| F4["Talker-Reasoner / DynaSaur"]
```

---

## References Summary

All 249 papers are individually cataloged in:
- **URL Index:** [all_urls.md](file:///Users/sureshmantha/.gemini/antigravity/brain/a067b21d-062f-4786-ba19-57c837073671/all_urls.md) — Complete list with serial numbers and categories
- **Individual Papers:** [papers/](file:///Users/sureshmantha/.gemini/antigravity/scratch/multi-agent-papers/papers/) — 249 markdown files with extracted content
- **Raw Data:** [papers_list.json](file:///Users/sureshmantha/.gemini/antigravity/scratch/multi-agent-papers/papers_list.json) — Structured JSON data
- **Fetch Results:** [fetch_results.json](file:///Users/sureshmantha/.gemini/antigravity/scratch/multi-agent-papers/fetch_results.json) — Content extraction results

---

*This analysis covers papers up to mid-2026. The field is evolving rapidly — new architectural patterns and refinements emerge monthly. The most active areas of innovation are: learned multi-agent collaboration (RL-based), communication efficiency (latent-space communication), and automated architecture discovery (meta-agent search).*
