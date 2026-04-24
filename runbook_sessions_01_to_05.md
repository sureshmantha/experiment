# Agentic AI Implementation Runbook — Sessions 1–5

## Document Navigation

| Part | Sessions | Focus Area |
|---|---|---|
| **📍 This Document** | 1–5 | Foundations: Transformers, LLMs, First Agent, MCP, Reasoning |
| Part 2 | 6–10 | Core Architecture: Cognitive Design, Memory, Multi-Agent, Browser, Desktop |
| Part 3 | 11–15 | Integration: Channels, Safety, A2A, A2UI, Routing & Economics |
| Part 4 | 16–20 | Advanced: Event-Driven, Agentic Coding, Evaluation, Platform, Capstone |

---

# Session 1 — Foundations of Transformer Architecture

> **Goal**: Understand neural networks, attention mechanisms, and positional encoding that power modern AI.

---

## 1.1 Why This Matters for Agent Builders

You don't need to train transformers to build agents, but understanding *why* models behave as they do prevents costly mistakes: why prompts have token limits, why "lost in the middle" happens, why outputting JSON sometimes fails, and why certain prompt structures work better than others.

---

## 1.2 ELI5: Neural Networks → Transformers

### From Neurons to Networks

A neural network is a math function that learns patterns from data.

```
Input → [Layer 1: Multiply by weights + bias] → [Activation: Keep or discard]
      → [Layer 2: Multiply by weights + bias] → [Activation]
      → ...
      → Output (prediction)
```

**Analogy**: Imagine a factory assembly line. Raw materials (input) pass through stations (layers). Each station has workers (weights) who modify the material. After each station, a quality inspector (activation function) decides what gets through. The factory gets better because workers adjust based on feedback (training/backpropagation).

### The Problem Before Transformers

Earlier architectures for text (RNNs, LSTMs) processed words **one at a time, left to right**, like reading a book character by character. This meant:
- Slow training (couldn't parallelize)
- "Forgetful" — by the time you reach word 500, you've forgotten word 1
- Couldn't capture long-range dependencies ("The cat, which was sitting on the mat near the window overlooking the garden, **was** orange" — "was" depends on "cat" many words back)

### The Transformer Revolution (2017)

The paper "Attention Is All You Need" (Vaswani et al.) introduced a radically different approach: process **all words simultaneously** and let the model learn which words should attend to which other words.

---

## 1.3 The Attention Mechanism — Step by Step

### Intuition

When you read "The animal didn't cross the street because **it** was too tired," your brain instantly knows "it" refers to "the animal." Attention is the mathematical mechanism that lets the model make this connection.

### Self-Attention: The Core Operation

For each word (token) in the input, compute three vectors:

```
Query (Q):  "What am I looking for?"
Key (K):    "What do I contain?"
Value (V):  "What information do I provide?"
```

**Step-by-step walkthrough**:

```
Input sentence: "The cat sat on the mat"
Tokens: [The, cat, sat, on, the, mat]

Step 1: Create Q, K, V for each token (via learned weight matrices)
  Q_cat = Embedding("cat") × W_Q
  K_cat = Embedding("cat") × W_K
  V_cat = Embedding("cat") × W_V
  (same for all other tokens)

Step 2: Score each token against every other token
  score(cat, The) = Q_cat · K_The    (dot product)
  score(cat, cat) = Q_cat · K_cat
  score(cat, sat) = Q_cat · K_sat
  ... (for all pairs)

Step 3: Normalize scores via softmax (make them sum to 1)
  attention_weights = softmax([score_1, score_2, ..., score_N] / √d_k)
  
  Example result: cat attends to:
    The: 0.05, cat: 0.10, sat: 0.65, on: 0.05, the: 0.05, mat: 0.10

Step 4: Weighted sum of Value vectors
  output_cat = 0.05 × V_The + 0.10 × V_cat + 0.65 × V_sat + ...
```

**The formula (all in one line)**:
```
Attention(Q, K, V) = softmax(Q × K^T / √d_k) × V
```

- `√d_k` (scaling factor) prevents dot products from getting too large, which would push softmax into extreme 0/1 values

### Multi-Head Attention

Instead of computing attention once, do it **multiple times in parallel** (8 or 16 "heads"), each learning different relationships:

```
Head 1: Learns syntactic relationships   (subject → verb)
Head 2: Learns semantic relationships    (pronoun → referent)  
Head 3: Learns positional patterns       (adjacent words)
Head 4: Learns long-range dependencies   (opening clause → closing)
...

Final = Concat(Head_1, Head_2, ..., Head_h) × W_output
```

**Why multiple heads**: A single attention head can only learn one type of relationship pattern per layer. Multiple heads let the model capture syntax, semantics, co-reference, and more simultaneously.

---

## 1.4 Positional Encoding — Teaching Order to Transformers

### The Problem

Unlike RNNs that process sequentially, transformers process all tokens simultaneously. But word order matters! "Dog bites man" ≠ "Man bites dog."

### The Solution: Positional Encoding

Add a unique "position signal" to each token's embedding before feeding it to the model:

```
final_embedding = token_embedding + positional_encoding
```

**Original approach (sinusoidal)**:
```
PE(pos, 2i)   = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

Each position gets a unique pattern of sine and cosine waves at different frequencies. This lets the model learn relative distances between positions.

**Modern approach (RoPE — Rotary Position Embeddings)**:
- Used in LLaMA, Gemini, and most modern models
- Encodes position by rotating the Q and K vectors in 2D space
- Key advantage: naturally supports relative position (distance between tokens matters more than absolute position)
- Enables **context window extension** — models trained at 4K can sometimes be extended to 32K+ with RoPE scaling

### Why This Matters for Agents

- **Context window limits** exist because positional encodings degrade beyond training length
- **Position in the prompt affects attention**: Information at the start and end gets more attention than the middle ("lost in the middle" effect)
- **Production implication**: Place critical instructions at the START of system prompts and important context at the END, not buried in the middle

---

## 1.5 The Full Transformer Architecture

```mermaid
graph TB
    subgraph "Encoder (optional in decoder-only models)"
        IE[Input Embeddings + Positional Encoding]
        MHA1[Multi-Head Self-Attention]
        AN1[Add & Normalize]
        FF1[Feed-Forward Network]
        AN2[Add & Normalize]
        IE --> MHA1 --> AN1 --> FF1 --> AN2
    end
    
    subgraph "Decoder (this is what GPT/Gemini/Claude use)"
        OE[Output Embeddings + Positional Encoding]
        MMHA[Masked Multi-Head Self-Attention]
        AN3[Add & Normalize]
        CA[Cross-Attention to Encoder<br/>(if encoder exists)]
        AN4[Add & Normalize]
        FF2[Feed-Forward Network]
        AN5[Add & Normalize]
        OE --> MMHA --> AN3 --> CA --> AN4 --> FF2 --> AN5
    end
    
    AN5 --> LIN[Linear Layer]
    LIN --> SM[Softmax → Next Token Probabilities]
```

**Key components**:

| Component | Purpose | Analogy |
|---|---|---|
| **Embedding Layer** | Convert tokens (words/subwords) into dense vectors | Translating words into GPS coordinates in "meaning space" |
| **Positional Encoding** | Inject word order information | Adding timestamps to the GPS coordinates |
| **Multi-Head Attention** | Compute relationships between all tokens | A meeting where everyone simultaneously discusses who's related to whom |
| **Feed-Forward Network** | Process each position independently; add non-linearity | Each person independently thinks about what they learned from the meeting |
| **Layer Normalization** | Stabilize training by normalizing activations | A quality control checkpoint between stations |
| **Residual Connections** | Add input back to output of each sub-layer (skip connections) | Keeping a backup copy of your notes in case the meeting was unhelpful |
| **Masked Attention** | During generation, prevent attending to future tokens | No peeking at future words during text generation |

### Decoder-Only (GPT, Gemini, Claude, LLaMA)

Modern LLMs are **decoder-only** transformers: they only generate text left-to-right using masked self-attention. There's no encoder. The input (your prompt) and the output (the response) are processed as one continuous sequence.

```
[System Prompt Tokens] [User Prompt Tokens] [Generated Token 1] [Generated Token 2] ...
                                              ↑ Model generates one token at a time
                                                Each new token can attend to all previous tokens
```

---

## 1.6 From Theory to Agent Building: Key Takeaways

| Concept | Agent-Building Implication |
|---|---|
| **Token-based processing** | Every word counts toward your context budget; be concise |
| **Attention is quadratic** | Context window cost grows as O(n²); 128K context is ~16x more expensive than 32K |
| **Multi-head attention** | Models process multiple relationship types simultaneously; structured prompts help them activate the right "heads" |
| **Positional encoding limits** | Models have hard context limits; exceeding them degrades performance before hitting errors |
| **Lost in the middle** | Place critical info at prompt START and END; avoid burying key instructions in the middle |
| **Autoregressive generation** | Models generate one token at a time; they can't "go back and fix" earlier output (use structured formats to reduce errors) |
| **Temperature controls randomness** | Temperature 0 = deterministic (good for tools/code); Temperature 0.7 = creative (good for brainstorming) |

### Hands-On Production Considerations

1. **Prompt structure affects attention**: Use clear delimiters (`<system>`, `<context>`, `<user_query>`) to help the model's attention heads segment the prompt
2. **Context window budgeting**: Reserve at least 30% of context for the model's output. A 128K model with 120K of context has only 8K tokens for reasoning and response — that's often insufficient for complex tasks
3. **Batching for throughput**: Transformers can process multiple sequences in a batch efficiently due to parallel architectures. When doing bulk analysis (e.g., scanning 100 tickets), batch requests to the LLM provider

### Patterns & Anti-Patterns

| Pattern | Description |
|---|---|
| **Structured Prompt Delimiting** | Use XML-like tags or markdown headers to segment prompt sections, helping attention mechanisms |
| **Strategic Information Placement** | Put critical instructions at the start, reference data in the middle, final instructions at the end |
| **Token Budget Planning** | Calculate input tokens before sending; ensure output budget is adequate |

| Anti-Pattern | Why It Fails |
|---|---|
| **Paragraph-Soup Prompts** | Wall of unstructured text; model's attention can't differentiate instructions from context |
| **Context Window Stuffing** | Filling the entire context window leaves no room for reasoning; quality degrades dramatically |
| **Ignoring Token Costs** | Treating tokens as free; not optimizing prompt length or using cheaper models for simple tasks |

---

# Session 2 — Modern LLM Internals & The 2026 Model Landscape

> **Goal**: Learn tokenization, scaling laws, RLHF alignment, and the current state of reasoning and multi-modal models.

---

## 2.1 Tokenization — How Models See Text

### ELI5

Models don't read words — they read "tokens." A token is usually a piece of a word, a whole word, or a symbol. "understanding" might be split into ["under", "standing"]. The model sees numbers, not letters.

### How Tokenizers Work

**BPE (Byte Pair Encoding)** — The dominant algorithm:

```
Step 1: Start with individual characters
  "tokenization" → ["t", "o", "k", "e", "n", "i", "z", "a", "t", "i", "o", "n"]

Step 2: Find the most frequent pair and merge
  ("t", "o") → "to"  (most frequent pair)
  → ["to", "k", "e", "n", "i", "z", "a", "t", "i", "o", "n"]

Step 3: Repeat until vocabulary size is reached (typically 32K–100K tokens)
  Eventually: ["token", "ization"]
  Or even: ["tokenization"] (if frequent enough in training data)
```

### Tokenization Quirks That Affect Agents

| Quirk | Impact | Mitigation |
|---|---|---|
| **Code tokenizes differently than English** | `function calculateTotal()` might be 4–6 tokens; "calculate the total" is 3 tokens | Code-heavy prompts cost more tokens than natural language |
| **Numbers tokenize poorly** | "123456" might be ["123", "456"] — the model doesn't "see" it as one number | When asking models to do math, be explicit about format |
| **Whitespace matters** | Leading spaces, tabs, and newlines are separate tokens | Unnecessary whitespace wastes tokens |
| **Non-English text uses more tokens** | Japanese, Arabic, etc. use 2–3x more tokens than English for the same content | Budget more tokens for multilingual deployments |
| **JSON structure overhead** | `{"key": "value"}` uses tokens for braces, colons, quotes | XML tags can sometimes be more token-efficient than JSON |

### Production Tip: Token Counting

Always count tokens BEFORE sending a prompt:

```
# Pseudocode
def prepare_prompt(user_query, context, tools):
    prompt = assemble_prompt(user_query, context, tools)
    token_count = count_tokens(prompt, model="gemini-pro")
    
    if token_count > MODEL_MAX_CONTEXT * 0.7:
        # Trim context using priority ranking
        context = trim_context(context, target_tokens=MODEL_MAX_CONTEXT * 0.5)
        prompt = assemble_prompt(user_query, context, tools)
    
    return prompt
```

---

## 2.2 Scaling Laws — Bigger Isn't Always Better

### The Chinchilla Scaling Laws

Research from DeepMind (2022) established that model performance is a function of **three variables**:
1. Model parameters (N)
2. Training data (D)
3. Compute budget (C)

**Key finding**: For optimal performance per compute dollar, scale parameters AND data proportionally. A 70B model trained on 1.4T tokens outperforms a 280B model trained on 350B tokens at the same compute cost.

### What This Means in 2026

| Model Size | Parameters | Best Use | Example Models |
|---|---|---|---|
| **Small** | 1B–8B | On-device, edge, low-latency classification | Gemma 2 2B, Phi-3 Mini |
| **Medium** | 8B–70B | Self-hosted, balanced capability/cost | LLaMA 3.1 70B, Mixtral 8x22B |
| **Large** | 70B–200B+ | Cloud APIs, maximum capability | Gemini Pro, GPT-4o, Claude Sonnet |
| **Frontier** | Undisclosed (likely 1T+) | Cloud APIs, cutting-edge reasoning | Gemini Ultra, Claude Opus, o3 |

### Mixture of Experts (MoE) — More Capability, Less Cost

Modern models like Mixtral and (likely) GPT-4o use MoE:

```
Input → Router Network → selects 2 of 8 expert sub-networks
  Expert 1 (specializes in code)     ← selected
  Expert 2 (specializes in math)     ← not used
  Expert 3 (specializes in language) ← selected
  ...
  Expert 8 (specializes in reasoning)

Output = weighted combination of Expert 1 + Expert 3 outputs
```

**Key benefit**: A model with 8×7B parameters (56B total) only activates ~14B per forward pass. You get the knowledge of 56B with the latency/cost of 14B.

---

## 2.3 RLHF Alignment — Training Models to Be Helpful

### The Training Pipeline

```mermaid
graph LR
    A["Pre-training<br/>Learn language from internet text<br/>(unsupervised, trillions of tokens)"] --> B["SFT<br/>Supervised Fine-Tuning<br/>Learn to follow instructions<br/>(human-written Q&A pairs)"]
    B --> C["RLHF / DPO<br/>Learn human preferences<br/>(which response is 'better')"]
    C --> D["Deployed Model<br/>Helpful, harmless, honest"]
```

**Stage 1: Pre-training** (unsupervised)
- Feed the model trillions of tokens from the internet
- Model learns to predict the next token
- Result: A model that's great at text completion but terrible at following instructions
- Cost: Millions of dollars in GPU compute

**Stage 2: Supervised Fine-Tuning (SFT)**
- Train on curated (instruction, response) pairs written by human experts
- Model learns the FORMAT of helpful responses
- Result: Model that follows instructions but may produce subtly wrong or unsafe outputs

**Stage 3: RLHF (Reinforcement Learning from Human Feedback)**
- Show the model's outputs to human raters who rank them (A > B > C)
- Train a "reward model" that predicts human preferences
- Use RL (PPO algorithm) to optimize the model's outputs to maximize the reward model's score
- Result: Model that's helpful, harmless, and honest

**Stage 3 Alternative: DPO (Direct Preference Optimization)**
- Skip the reward model entirely
- Directly optimize the model using preference pairs (chosen vs. rejected responses)
- Simpler, more stable, increasingly popular in 2026

### Why Alignment Matters for Agents

| Alignment Property | Agent-Building Implication |
|---|---|
| **Instruction following** | Well-aligned models follow tool schemas more reliably |
| **Refusal behavior** | Models may refuse legitimate agent actions they perceive as "dangerous." You need to prompt carefully. |
| **Sycophancy** | Models trained to be "helpful" may agree with incorrect user assumptions rather than correcting them |
| **Safety guardrails** | Commercial models block some legitimate enterprise use cases (e.g., generating security test payloads for QA Agent) |

---

## 2.4 The 2026 Model Landscape

### Reasoning Models (o1, o3, Deep Think)

A major shift in 2024–2026: models that **"think" before answering** using internal chain-of-thought reasoning.

```
Standard Model:
  Input → [Single forward pass] → Output

Reasoning Model:
  Input → [Think step 1] → [Think step 2] → ... → [Think step N] → Output
  (Hidden chain-of-thought, not shown to user)
```

| Feature | Standard Models | Reasoning Models |
|---|---|---|
| **Speed** | Fast (single pass) | Slow (multiple passes) |
| **Cost** | Lower | 3–10x higher (thinking tokens are billed) |
| **Math/Logic** | Good | Excellent (near-human on competition math) |
| **Coding** | Good | Excellent (SWE-bench scores 2x higher) |
| **Best For** | General tasks, speed-critical | Complex planning, multi-step reasoning, code |
| **Agent Use Case** | Tier 1-2 model routing | Tier 3 for complex planning and debugging |

### Multi-Modal Models

2026 models process and generate multiple modalities:

```mermaid
graph LR
    subgraph Inputs
        T[Text]
        I[Images]
        A[Audio]
        V[Video]
        D[Documents/PDFs]
    end
    
    subgraph LLM
        M[Multi-Modal Model<br/>Gemini 2.0 / GPT-5V]
    end
    
    subgraph Outputs
        OT[Text]
        OI[Images]
        OA[Audio/Speech]
        OC[Code]
        OJ[Structured Data / JSON]
    end
    
    T & I & A & V & D --> M --> OT & OI & OA & OC & OJ
```

**Agent-Building Implications**:

| Capability | Agent Use Case |
|---|---|
| **Image input** | Browser Agent captures screenshots; Desktop Agent reads UI state visually |
| **Document input** | BA Agent reads PDFs, scanned documents, spreadsheets |
| **Audio input** | Process standup recordings, meeting transcripts |
| **Structured output** | Enforce JSON/XML tool call formats; generate Jira ticket schemas |
| **Code output** | Dev Agent generates code; QA Agent writes test scripts |

### The 2026 Model Comparison Table

| Model | Provider | Context | Strengths | Cost (per 1M tokens) | Best Agent Use |
|---|---|---|---|---|---|
| **Gemini 2.0 Flash** | Google | 1M | Speed, cost, multi-modal | $0.075 / $0.30 | Tier 1: Simple queries |
| **Gemini 2.0 Pro** | Google | 2M | Massive context, strong reasoning | $3.50 / $10.50 | Tier 2: Analysis over entire codebases |
| **GPT-4o** | OpenAI | 128K | Best function calling, tooling ecosystem | $2.50 / $10.00 | Tier 2: Tool-heavy agent workflows |
| **Claude Opus 4** | Anthropic | 200K | Instruction following, safety, long-form | $15.00 / $75.00 | Tier 3: Complex reasoning, document generation |
| **o3** | OpenAI | 128K | Reasoning, math, code | $10.00 / $40.00 | Tier 3: Complex planning, debugging |
| **LLaMA 3.2 70B** | Meta (self-hosted) | 128K | Full control, no data leaves infrastructure | GPU cost only | PII-sensitive contexts |

---

## 2.5 Patterns & Anti-Patterns — Session 2

| Pattern | Description |
|---|---|
| **Model-Task Matching** | Select models based on task requirements (speed, reasoning, cost), not prestige |
| **Tokenizer Awareness** | Count tokens before API calls; budget context window explicitly |
| **Alignment-Aware Prompting** | Understand model alignment to craft prompts that work WITH refusal behaviors, not against them |
| **Multi-Modal First** | Design agent perception to accept screenshots, documents, and audio — not just text |

| Anti-Pattern | Why It Fails |
|---|---|
| **Model Maximalism** | Always using the largest/most expensive model for every task |
| **Ignoring Tokenization** | Not counting tokens, hitting context limits, truncating critical context |
| **Fighting Alignment** | Trying to jailbreak safety features instead of designing around them |
| **Text-Only Design** | Building agents that can only process text when multi-modal input solves real problems |

---

# Session 3 — Developer Foundations & Your First Agent

> **Goal**: Build Python and Node.js skills, then create your first goal-directed agent with a working web UI.

---

## 3.1 Development Environment Setup

### Prerequisites Checklist

```
✅ Python 3.11+ installed
✅ Node.js 20+ LTS installed
✅ Git configured
✅ Code editor (VS Code recommended with Python + ESLint extensions)
✅ API keys for at least one LLM provider:
   - Google AI Studio (Gemini) — free tier available
   - OpenAI Platform — requires billing
   - Anthropic Console — requires billing
✅ Docker Desktop installed (needed for later sessions)
```

### Project Structure (Recommended)

```
arcturus-agent/
├── backend/                    # Python FastAPI backend
│   ├── pyproject.toml         
│   ├── src/
│   │   ├── agent/             # Agent logic
│   │   │   ├── __init__.py
│   │   │   ├── core.py        # Main agent loop
│   │   │   ├── prompts/       # Version-controlled prompts
│   │   │   │   └── system.md
│   │   │   └── tools/         # Tool implementations
│   │   │       ├── __init__.py
│   │   │       └── registry.py
│   │   ├── api/               # API routes
│   │   │   ├── __init__.py
│   │   │   └── routes.py
│   │   └── config.py          # Configuration management
│   └── tests/
│       └── test_agent.py
├── frontend/                   # Web UI
│   ├── index.html
│   ├── style.css
│   └── app.js
├── .env                        # API keys (NEVER commit)
├── .gitignore
└── README.md
```

---

## 3.2 Step-by-Step: Building Your First Agent

### Step 1: Core Agent Loop (Python)

The fundamental agent loop implements the Observe-Think-Act cycle:

```
Architecture:
┌──────────────────────────────────┐
│          Agent Loop              │
│  ┌─────────────────────────┐    │
│  │ 1. Receive user message │    │
│  └──────────┬──────────────┘    │
│             ▼                    │
│  ┌─────────────────────────┐    │
│  │ 2. Assemble prompt      │    │
│  │    (system + history    │    │
│  │     + tools + message)  │    │
│  └──────────┬──────────────┘    │
│             ▼                    │
│  ┌─────────────────────────┐    │
│  │ 3. Call LLM             │    │
│  └──────────┬──────────────┘    │
│             ▼                    │
│  ┌─────────────────────────┐    │
│  │ 4. Parse response       │    │
│  │    - Text? → return     │    │
│  │    - Tool call? → exec  │    │
│  └──────────┬──────────────┘    │
│             ▼                    │
│  ┌─────────────────────────┐    │
│  │ 5. Execute tool         │    │
│  │    Add result to history│    │
│  └──────────┬──────────────┘    │
│             ▼                    │
│       Go back to step 2         │
│       (until no more tools)     │
└──────────────────────────────────┘
```

**Implementation Flow**:

1. **Define your system prompt** — Store in `prompts/system.md`:
   ```
   You are a helpful agent that can use tools to answer questions.
   When you need to use a tool, call it using the function calling format.
   Always explain your reasoning before and after using tools.
   If you're unsure, ask the user for clarification.
   ```

2. **Define your tools** — Each tool is a function with:
   - Name (string identifier)
   - Description (what it does — this is what the LLM reads)
   - Parameters (JSON Schema defining inputs)
   - Implementation (the actual Python function)

3. **Build the loop**:
   ```
   while True:
       response = llm.call(messages, tools)
       if response.has_tool_calls:
           for tool_call in response.tool_calls:
               result = execute_tool(tool_call)
               messages.append(tool_result(result))
       else:
           return response.text
   ```

4. **Add safety limits**:
   - Max iterations (10-15)
   - Max tokens per request
   - Timeout per tool call

### Step 2: Tool Registration Pattern

Design your tool system to be **extensible from Day 1**:

```
Tool Registry Pattern:
┌───────────────────────────────────────┐
│           Tool Registry               │
│                                       │
│  register(name, description,          │
│           parameters, handler)        │
│                                       │
│  get_schemas() → [JSON schemas]       │
│  execute(name, params) → result       │
│                                       │
│  Registered tools:                    │
│  ├── "get_current_time" → handler_fn  │
│  ├── "search_web" → handler_fn        │
│  └── "calculate" → handler_fn         │
└───────────────────────────────────────┘
```

**Key principles**:
- Tools are registered at startup, not hardcoded in the agent loop
- Tool schemas are auto-generated from type definitions
- Tool execution is isolated (try/catch, timeout, logging)
- Tools return structured results (not raw strings)

### Step 3: Web UI

Build a simple but functional chat interface:

```
Frontend Architecture:
┌──────────────────────────────────────┐
│  Web UI (HTML + CSS + JavaScript)    │
│                                      │
│  ┌────────────────────────────────┐  │
│  │  Chat Message Display          │  │
│  │  - User messages (right)       │  │
│  │  - Agent messages (left)       │  │
│  │  - Tool calls (collapsible)    │  │
│  │  - Thinking indicator          │  │
│  └────────────────────────────────┘  │
│                                      │
│  ┌────────────────────────────────┐  │
│  │  Input Box + Send Button       │  │
│  └────────────────────────────────┘  │
│                                      │
│  Connects to: POST /api/chat         │
│  Or: WebSocket /ws/chat (streaming)  │
└──────────────────────────────────────┘
```

**Key UI requirements**:
- Show agent "thinking" state (loading animation)
- Display tool calls inline (shows what the agent is doing)
- Stream responses token by token (better UX than waiting for full response)
- Handle errors gracefully (network, API limits, timeouts)

### Step 4: Connecting Frontend to Backend

```
API Design:

POST /api/chat
  Request:  { "message": "What time is it?", "session_id": "abc-123" }
  Response: { 
    "response": "The current time is 3:45 PM EST.",
    "tool_calls": [
      {"tool": "get_current_time", "input": {}, "output": "2026-04-15T15:45:00-05:00"}
    ],
    "tokens_used": 342
  }

# For streaming (recommended):
WebSocket /ws/chat
  Send:    { "message": "What time is it?", "session_id": "abc-123" }
  Receive: { "type": "thinking", "content": "Let me check the time..." }
  Receive: { "type": "tool_call", "tool": "get_current_time", "input": {} }
  Receive: { "type": "tool_result", "output": "2026-04-15T15:45:00-05:00" }
  Receive: { "type": "token", "content": "The" }
  Receive: { "type": "token", "content": " current" }
  ...
  Receive: { "type": "done" }
```

---

## 3.3 Patterns & Anti-Patterns — Session 3

| Pattern | Description |
|---|---|
| **Tool Registry Pattern** | Centralized registration of tools with schemas; agent discovers tools at runtime |
| **Iteration Limits** | Hard cap on agent loop iterations to prevent runaway token usage |
| **Structured Tool Results** | Tools return typed objects with status codes, not raw strings |
| **Streaming Responses** | Stream tokens to the UI for responsive UX; don't wait for full completion |
| **Session Management** | Maintain conversation state per session; allow multiple concurrent users |

| Anti-Pattern | Why It Fails |
|---|---|
| **Inline Tool Code** | Tools defined inside the agent loop; can't test, version, or reuse independently |
| **No Error Handling on Tools** | Tool throws an exception and crashes the entire agent loop |
| **Synchronous Full Response** | User waits 15+ seconds staring at a blank screen before seeing any output |
| **God Key in Frontend** | Putting LLM API keys in frontend JavaScript; they'll be stolen immediately |
| **No Conversation History** | Agent forgets what was said 2 messages ago; breaks multi-turn interactions |

---

# Session 4 — MCP: The Model Context Protocol

> **Goal**: Master the Model Context Protocol for tool registration, discovery, and invocation across servers.

---

## 4.1 What Is MCP and Why Does It Exist?

### ELI5

Imagine every tool (Jira, GitHub, Slack, databases) speaks a different language. Without MCP, you need to write a custom translator for every tool for every agent. MCP is a **universal language** — any tool that speaks MCP can be used by any agent that speaks MCP, automatically.

### The Problem MCP Solves

Before MCP:
```
Agent A ←→ Custom Jira Integration
Agent A ←→ Custom GitHub Integration  
Agent A ←→ Custom Slack Integration
Agent B ←→ DIFFERENT Custom Jira Integration  (duplicate work!)
Agent B ←→ DIFFERENT Custom GitHub Integration (duplicate work!)
```

With MCP:
```
MCP Server: Jira ←→ (MCP Protocol) ←→ Any MCP Client (Agent A, Agent B, Agent C...)
MCP Server: GitHub ←→ (MCP Protocol) ←→ Any MCP Client
MCP Server: Slack ←→ (MCP Protocol) ←→ Any MCP Client
```

### MCP Architecture

```mermaid
graph LR
    subgraph "MCP Clients (Agents)"
        C1[Agent / LLM Application]
        C2[IDE Plugin]
        C3[Chat Interface]
    end
    
    subgraph "MCP Protocol (JSON-RPC over stdio/SSE/WebSocket)"
        P[Standardized Messages]
    end
    
    subgraph "MCP Servers (Tool Providers)"
        S1[Jira MCP Server]
        S2[GitHub MCP Server]
        S3[Database MCP Server]
        S4[File System MCP Server]
    end
    
    C1 & C2 & C3 <--> P <--> S1 & S2 & S3 & S4
```

---

## 4.2 MCP Core Concepts

### The Three Primitives

MCP defines three types of capabilities a server can expose:

| Primitive | What It Is | Who Controls It | Example |
|---|---|---|---|
| **Tools** | Functions the model can call | Model decides when to call (via function calling) | `create_jira_ticket(title, description)` |
| **Resources** | Data the application can read | Application decides when to read (not model-initiated) | `jira://board/TEAM-ALPHA/sprint/active` |
| **Prompts** | Pre-built prompt templates | User selects from menu | "Sprint Health Summary" template with fill-in-the-blank parameters |

### Tools (Model-Controlled)

```
Tool Definition (what the server advertises):
{
  "name": "create_jira_ticket",
  "description": "Creates a new Jira ticket in the specified project",
  "inputSchema": {
    "type": "object",
    "properties": {
      "project": { "type": "string", "description": "Project key (e.g., ALPHA)" },
      "summary": { "type": "string", "description": "Ticket title" },
      "description": { "type": "string", "description": "Detailed description" },
      "type": { "type": "string", "enum": ["Story", "Bug", "Task"] }
    },
    "required": ["project", "summary", "type"]
  }
}
```

The LLM sees this schema and decides when/how to call the tool based on the conversation.

### Resources (Application-Controlled)

```
Resource URI: jira://board/TEAM-ALPHA/sprint/active

Resource Response:
{
  "uri": "jira://board/TEAM-ALPHA/sprint/active",
  "mimeType": "application/json",
  "text": "{\"sprint_name\": \"Sprint 42\", \"stories\": [...], ...}"
}
```

Resources are like files the agent can read. The application (not the model) decides which resources to load into context.

### Prompts (User-Controlled)

```
Prompt Template:
{
  "name": "sprint_health_check",
  "description": "Generate a sprint health report",
  "arguments": [
    { "name": "team", "description": "Team name", "required": true },
    { "name": "sprint", "description": "Sprint number", "required": false }
  ]
}

When user selects this prompt:
→ Generates a pre-built message with the right context and instructions
→ Injected into the conversation as a user message
```

---

## 4.3 MCP Communication — Transport Layers

### Transport Options

| Transport | When to Use | How It Works |
|---|---|---|
| **stdio** | Local processes (CLI tools, local servers) | MCP server runs as a child process; communicates via stdin/stdout |
| **SSE (Server-Sent Events)** | Remote servers, web-based | HTTP-based, server pushes events to client |
| **Streamable HTTP** | Modern remote servers | HTTP POST for requests, streaming for responses |

### The Message Flow (JSON-RPC 2.0)

```
Client → Server: Initialize
{
  "jsonrpc": "2.0",
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": { "tools": {} },
    "clientInfo": { "name": "MyAgent", "version": "1.0" }
  },
  "id": 1
}

Server → Client: Capabilities
{
  "jsonrpc": "2.0",
  "result": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "tools": { "listChanged": true },
      "resources": { "subscribe": true }
    },
    "serverInfo": { "name": "JiraMCP", "version": "1.0" }
  },
  "id": 1
}

Client → Server: List available tools
{ "jsonrpc": "2.0", "method": "tools/list", "id": 2 }

Server → Client: Tool list
{
  "jsonrpc": "2.0",
  "result": {
    "tools": [
      { "name": "create_jira_ticket", "description": "...", "inputSchema": {...} },
      { "name": "get_sprint_status", "description": "...", "inputSchema": {...} }
    ]
  },
  "id": 2
}

Client → Server: Call a tool
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_sprint_status",
    "arguments": { "board_id": "TEAM-ALPHA" }
  },
  "id": 3
}

Server → Client: Tool result
{
  "jsonrpc": "2.0",
  "result": {
    "content": [
      { "type": "text", "text": "Sprint 42: 14 stories, 3 blocked..." }
    ]
  },
  "id": 3
}
```

---

## 4.4 Building an MCP Server — Step by Step

### Implementation Steps

```
Step 1: Choose your transport (stdio for local, SSE/HTTP for remote)

Step 2: Implement the server lifecycle:
  ├── Handle "initialize" → return capabilities
  ├── Handle "tools/list" → return tool schemas
  ├── Handle "tools/call" → execute tool logic, return result
  ├── Handle "resources/list" → return available resources
  ├── Handle "resources/read" → return resource content
  └── Handle cleanup/shutdown

Step 3: Define your tools with proper schemas:
  ├── Name: verb_noun format (create_ticket, get_status)
  ├── Description: Clear, concise (the LLM reads this!)
  ├── Input Schema: JSON Schema with types, descriptions, required fields
  └── Error handling: Return structured errors, not crashes

Step 4: Register your server with the client:
  For stdio: Configure the client to spawn your server process
  For SSE/HTTP: Configure the client with the server URL

Step 5: Test with an MCP Inspector tool
```

### MCP Server Best Practices

| Practice | Description |
|---|---|
| **Descriptive tool names** | `get_sprint_health` not `gsh` — the LLM uses the name to understand the tool |
| **Rich descriptions** | Include examples, edge cases, and when to use (vs. not use) in the description |
| **Strict input schemas** | Use `required`, `enum`, `pattern` — don't trust the LLM to pass valid inputs |
| **Structured error responses** | Return `{ "error": "BOARD_NOT_FOUND", "message": "..." }` not stack traces |
| **Idempotent operations** | If retried, the same call should produce the same result (especially for write operations) |
| **Rate limit awareness** | Respect the downstream API's rate limits; return appropriate retry-after signals |

---

## 4.5 Building an MCP Client — Step by Step

### Implementation Steps

```
Step 1: Connect to MCP server(s)
  ├── Spawn stdio process OR connect to HTTP endpoint
  └── Send "initialize" message, receive capabilities

Step 2: Discover tools
  ├── Call "tools/list" on each connected server
  └── Merge all tool schemas into a unified tool list

Step 3: Integrate with LLM
  ├── Pass unified tool list to LLM as function definitions
  ├── When LLM returns a tool call:
  │   ├── Route to the correct MCP server (by tool name)
  │   ├── Call "tools/call" with the LLM-provided arguments
  │   ├── Receive result
  │   └── Feed result back to LLM as tool response
  └── Continue until LLM stops calling tools

Step 4: Handle resource loading
  ├── List available resources from servers
  ├── Decide which resources to load (based on user query relevance)
  └── Include resource content in LLM context
```

### Multi-Server MCP Architecture

```mermaid
graph TB
    subgraph "Your Agent (MCP Client)"
        AGENT[Agent Core]
        ROUTER[Tool Router<br/>Maps tool names to servers]
    end
    
    subgraph "MCP Servers"
        S1["Jira MCP Server<br/>Tools: create_ticket, get_sprint, ..."]
        S2["GitHub MCP Server<br/>Tools: create_pr, search_code, ..."]
        S3["Slack MCP Server<br/>Tools: post_message, list_channels, ..."]
        S4["Database MCP Server<br/>Tools: query, list_tables, ..."]
    end
    
    AGENT --> ROUTER
    ROUTER --> S1 & S2 & S3 & S4
```

---

## 4.6 Patterns & Anti-Patterns — Session 4

| Pattern | Description |
|---|---|
| **Single Responsibility Servers** | One MCP server per integration (one for Jira, one for GitHub); keeps servers focused and independently deployable |
| **Progressive Tool Exposure** | Start with read-only tools; add write tools after validation; never expose destructive tools without HITL |
| **Schema-as-Documentation** | Tool descriptions serve as the LLM's documentation; invest in clear, complete descriptions |
| **Health Checks** | MCP servers should expose health status; client should handle server failures gracefully |
| **Tool Versioning** | Version tool schemas; support old and new versions during transitions |

| Anti-Pattern | Why It Fails |
|---|---|
| **Mega Server** | One MCP server with 50 tools for everything; impossible to scale, test, or deploy independently |
| **Vague Descriptions** | `"description": "Does stuff with Jira"` — the LLM can't decide when to use it |
| **No Input Validation** | MCP server blindly trusts client inputs; LLMs sometimes hallucinate parameter names/values |
| **Ignoring Server Lifecycle** | Not handling graceful shutdown; orphaned processes, resource leaks |
| **Stateful Servers** | MCP servers maintaining conversation state; they should be stateless (state belongs to the client/agent) |

---

# Session 5 — Planning, Reasoning & Structured Prompting

> **Goal**: Implement Chain-of-Thought, ReACT patterns, and self-validating task decomposition for intelligent agents.

---

## 5.1 The Reasoning Spectrum

```
No Reasoning                                              Deep Reasoning
├───────────────────────────────────────────────────────────────────────┤
Direct Answer    Few-Shot    Chain-of-Thought    ReAct    Plan & Execute    Tree of Thought
"Just answer"    "Examples"  "Think step by     "Think   "Make a plan     "Explore multiple
                              step"              & Act"   then execute"     reasoning paths"
```

Each technique trades **latency and tokens** for **accuracy and reliability**.

---

## 5.2 Chain-of-Thought (CoT) — Step by Step

### ELI5
Instead of asking someone "What's 17 × 24?" and expecting an instant answer, you say "Show your work." The answer is more likely to be correct when the person thinks through each step.

### Implementation Pattern

**Zero-Shot CoT** — Just add "Think step by step":
```
System: You are a sprint planning assistant.
        When analyzing, think step by step before giving your answer.

User: Should we add ALPHA-305 to Sprint 43?

Agent Response (with CoT):
"Let me think through this step by step:

1. Current sprint capacity: Team Alpha has 40 story points available in Sprint 43.
   Currently committed: 32 points. Remaining: 8 points.

2. ALPHA-305 estimation: This story is estimated at 5 points.
   5 ≤ 8, so it fits within capacity.

3. Dependencies: ALPHA-305 depends on ALPHA-298 (Auth service update).
   ALPHA-298 status: In Review, expected to merge by day 2 of sprint.
   Risk: Low — dependency should be resolved early.

4. Team expertise: ALPHA-305 requires frontend React skills.
   Alice and Carol have React expertise and have 3 and 5 points
   of remaining capacity respectively.

5. Conclusion: Yes, ALPHA-305 can be added to Sprint 43.
   Recommended assignee: Carol (more available capacity).
   Risk: Low (dependency likely resolved, capacity available)."
```

**Few-Shot CoT** — Provide examples of step-by-step reasoning:
```
System: You analyze sprint planning decisions. Here are examples of how to reason:

Example 1:
Question: Should we add BETA-100 (8 pts) to Sprint 20?
Reasoning:
- Sprint 20 capacity: 30 pts, committed: 28 pts, remaining: 2 pts
- BETA-100 requires 8 pts, which exceeds remaining capacity by 6 pts
- Decision: No. Adding would over-commit the sprint by 20%.

Example 2:
Question: Should we add GAMMA-50 (3 pts) to Sprint 15?
Reasoning:
- Sprint 15 capacity: 25 pts, committed: 20 pts, remaining: 5 pts
- GAMMA-50 requires 3 pts, fits within capacity
- No dependencies, team has relevant skills
- Decision: Yes. Sprint has capacity and no blockers.

Now analyze the user's question using the same reasoning structure.
```

### When to Use CoT

| Scenario | Use CoT? | Reasoning |
|---|---|---|
| "What time is it?" | ❌ No | Simple fact lookup, no reasoning needed |
| "Should we prioritize feature X or Y?" | ✅ Yes | Requires weighing multiple factors |
| "Summarize this ticket" | ❌ No | Direct transformation, no decision-making |
| "Why is velocity declining?" | ✅ Yes | Causal analysis requires multi-step reasoning |
| "Draft a user story for login" | 🟡 Optional | Creative task; CoT can help structure but isn't required |

---

## 5.3 ReAct (Reasoning + Acting) — Deep Dive

### The ReAct Framework

ReAct interleaves **reasoning traces** with **tool actions** in a single LLM generation:

```
Format:
Thought: [Internal reasoning about what to do next]
Action: [tool_name(parameter1="value1", parameter2="value2")]
Observation: [Result returned by the tool]
... (repeat)
Thought: [Final reasoning]
Answer: [Final response to user]
```

### Step-by-Step Implementation

**Step 1: System Prompt Design**

```
You are a sprint management agent. You have access to tools to query and 
manage sprint data. 

When responding to a request:
1. Think about what information you need
2. Use tools to gather that information
3. Reason about the results
4. Either gather more information or provide your answer

Format your response as:
Thought: <your reasoning>
Action: <tool_call>
Observation: <tool_result> (this will be provided by the system)
... (repeat as needed)
Answer: <your final response>

Rules:
- Always think before acting
- Gather sufficient evidence before concluding
- If a tool fails, explain the failure and try an alternative
- Maximum 10 thought-action cycles
```

**Step 2: Parsing the Agent's Output**

The tricky part is parsing the LLM's output to extract tool calls:

```
Agent Output Parser Logic:

1. Read LLM output line by line
2. If line starts with "Thought:": Log reasoning (for observability)
3. If line starts with "Action:": 
   a. Extract tool name and parameters
   b. Execute tool via tool registry
   c. Get result
   d. Append "Observation: <result>" to conversation
   e. Call LLM again with updated conversation
4. If line starts with "Answer:": Return to user (we're done)
5. If none of the above: The LLM deviated from format → retry with reminder
```

**Step 3: The Loop with Safety**

```
Algorithm: ReAct Agent Loop

Input: user_message, max_iterations=10
State: messages = [system_prompt, user_message]

for i in range(max_iterations):
    response = llm.call(messages)
    
    if response contains "Answer:":
        return extract_answer(response)
    
    if response contains "Action:":
        tool_name, params = parse_action(response)
        
        try:
            result = tool_registry.execute(tool_name, params, timeout=30s)
            messages.append(agent_message(response))
            messages.append(tool_result(f"Observation: {result}"))
        except ToolError as e:
            messages.append(tool_result(f"Observation: Error - {e.message}"))
    else:
        # LLM didn't follow format, nudge it
        messages.append(system_message("Please use the Thought/Action/Answer format."))

# If we reach here, the agent exceeded max iterations
return "I wasn't able to complete this task within the allowed steps. 
        Here's what I found so far: {summarize_progress(messages)}"
```

### ReAct vs. Native Function Calling

| Aspect | ReAct (Text-Based) | Native Function Calling (API-Based) |
|---|---|---|
| **How tools are called** | LLM outputs text like `Action: search("query")` | LLM outputs structured JSON tool call |
| **Parsing reliability** | Moderate (text parsing can fail) | High (structured response from API) |
| **Reasoning visibility** | Full (thoughts are in the output) | Partial (some providers hide reasoning) |
| **Provider support** | Any LLM (just needs text output) | OpenAI, Gemini, Anthropic, Mistral |
| **Production recommendation** | Good for prototyping and learning | **Use native function calling in production** |

> [!TIP]
> In production, **prefer native function calling** (OpenAI's `tools` parameter, Gemini's function calling, Anthropic's tool use) over text-based ReAct. It's more reliable, has better error handling, and is officially supported by LLM providers. Use text-based ReAct only when you need explicit reasoning traces in the output or when the LLM provider doesn't support function calling.

---

## 5.4 Plan-and-Execute — Structured Task Decomposition

### The Pattern

Instead of reasoning one step at a time (ReAct), create a **complete plan first**, then execute it step by step:

```
┌─────────────────────────────────────────────────┐
│ Phase 1: PLAN                                   │
│                                                  │
│ User: "Prepare a sprint retrospective for        │
│        Sprint 42"                                │
│                                                  │
│ Planner LLM creates:                            │
│ 1. Get Sprint 42 stories and completion status   │
│ 2. Get velocity data for last 4 sprints          │
│ 3. Get blockers that occurred during Sprint 42   │
│ 4. Get PR merge times for Sprint 42              │
│ 5. Analyze patterns and generate insights        │
│ 6. Draft retrospective document with             │
│    What Went Well / What Didn't / Action Items   │
└─────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────┐
│ Phase 2: EXECUTE                                │
│                                                  │
│ For each step in plan:                           │
│   Execute step (tool call or LLM reasoning)      │
│   Store result                                   │
│   Check: Did the step succeed?                   │
│     Yes → Continue to next step                  │
│     No  → RE-PLAN: Revise remaining steps        │
│                                                  │
│ After all steps: Compose final output            │
└─────────────────────────────────────────────────┘
```

### When Plan-and-Execute Beats ReAct

| Scenario | Better Approach | Why |
|---|---|---|
| "What's the sprint status?" | ReAct | Simple, 1-2 tool calls, no planning needed |
| "Compare velocity across 3 teams for last quarter" | Plan-and-Execute | Multiple data sources, clear sequence of steps |
| "Prepare a release readiness assessment" | Plan-and-Execute | 10+ steps, document generation, needs structure |
| "Why did build #543 fail?" | ReAct | Exploratory debugging, direction depends on findings |
| "Migrate all stories from Board A to Board B" | Plan-and-Execute | Multi-step, needs rollback plan, high risk |

---

## 5.5 Self-Validating Task Decomposition

### The Problem

Agents can generate plans that are subtly wrong: steps in the wrong order, missing dependencies, or tasks that aren't feasible with available tools.

### Solution: Self-Validation Loop

```
Step 1: Generate initial plan
Step 2: VALIDATE the plan (separate LLM call or same LLM with critic prompt)
  - Are all steps achievable with available tools?
  - Are steps in the correct dependency order?
  - Are there missing steps?
  - Is any step ambiguous?
Step 3: If validation fails, revise and re-validate (max 3 iterations)
Step 4: Execute validated plan
```

### Implementation Pattern

```
Validation Prompt:

You are a plan validator. Review this plan for executing the task: "{task}"

Plan:
{generated_plan}

Available tools:
{tool_list}

Check each criterion and respond in JSON:
{
  "is_valid": true/false,
  "issues": [
    {
      "step": 3,
      "issue": "Step 3 requires tool 'deploy_to_staging' which is not available",
      "suggestion": "Replace with manual deployment notification"
    }
  ],
  "missing_steps": [
    "Need to verify permissions before step 2"
  ],
  "order_issues": [
    "Step 4 depends on step 6's output; reorder"
  ]
}
```

---

## 5.6 Structured Output Formats

### Why Structure Matters

LLMs are token predictors. Without structural constraints, they produce variable-format outputs that are hard to parse reliably. Structured outputs enforce consistency.

### Techniques

**1. JSON Mode** (provider-specific):
```
LLM call with response_format = { "type": "json_object" }

Guaranteed valid JSON output.
```

**2. Structured Output with Schema** (OpenAI, Gemini):
```
LLM call with response_format = {
  "type": "json_schema",
  "json_schema": {
    "name": "sprint_analysis",
    "schema": {
      "type": "object",
      "properties": {
        "health_score": { "type": "number", "minimum": 0, "maximum": 100 },
        "risk_level": { "type": "string", "enum": ["low", "medium", "high"] },
        "blocked_tickets": { "type": "array", "items": { "type": "string" } },
        "recommendation": { "type": "string" }
      },
      "required": ["health_score", "risk_level", "recommendation"]
    }
  }
}
```

**3. XML Tags** (works with any model, especially Claude):
```
Wrap your response in these tags:
<analysis>
  <health_score>0-100</health_score>
  <risk_level>low|medium|high</risk_level>
  <blocked_tickets>
    <ticket>TICKET-ID</ticket>
  </blocked_tickets>
  <recommendation>Your recommendation</recommendation>
</analysis>
```

**4. Markdown with Strict Headers** (for human-readable outputs):
```
Format your response as:
## Sprint Health Score
[number 0-100]

## Risk Level  
[low/medium/high]

## Blocked Tickets
- [ticket ID]: [brief description]

## Recommendation
[your recommendation]
```

### Production Recommendation

| Format | When to Use | Reliability |
|---|---|---|
| **JSON Schema (native)** | Machine-to-machine, tool results, API responses | ⭐⭐⭐⭐⭐ |
| **XML Tags** | Complex nested structures, multi-part outputs | ⭐⭐⭐⭐ |
| **JSON Mode** | Simple structured outputs | ⭐⭐⭐⭐ |
| **Markdown** | Human-readable outputs, reports | ⭐⭐⭐ |
| **Free text** | Conversations, simple Q&A | ⭐⭐ |

---

## 5.7 Patterns & Anti-Patterns — Session 5

| Pattern | Description |
|---|---|
| **Right-Sizing Reasoning** | Use no CoT for simple tasks; zero-shot CoT for moderate; few-shot for complex |
| **ReAct for Exploration** | Interleave thinking and tool use for open-ended investigation |
| **Plan-and-Execute for Structure** | Create a verified plan before multi-step operations |
| **Self-Validation** | Have the LLM critique its own plan before execution; catch errors early |
| **Native Function Calling** | Use provider APIs for tool calling in production; text-based ReAct for prototyping |
| **Structured Output Enforcement** | Use JSON Schema mode to guarantee parseable outputs |
| **Prompt Templates as Code** | Store prompts in version-controlled markdown files; deploy via CI/CD |
| **Few-Shot Learning** | Provide 2-3 high-quality examples in the prompt for complex formatting or reasoning tasks |

| Anti-Pattern | Why It Fails |
|---|---|
| **CoT for Everything** | Wastes tokens and time on simple tasks; "think step by step about what time it is" is silly |
| **Unvalidated Plans** | Agent creates a 10-step plan with an infeasible step 3; discovers it after wasting steps 1-2 |
| **Free-Text Tool Parsing** | Trying to extract tool calls from natural language with regex; fragile, error-prone |
| **One-Size-Fits-All Prompting** | Same prompt structure for Q&A, planning, code generation, and analysis |
| **No Iteration Limits** | ReAct loop runs 50+ iterations; burns tokens, often going in circles |
| **Ignoring Failed Tool Calls** | Agent generates a plan, tool fails, agent pretends it succeeded and continues |

---

*End of Part 1 — Sessions 1–5*
*Continue to Part 2 for Sessions 6–10: Cognitive Architecture, Memory, Multi-Agent, Browser & Desktop Agents*
