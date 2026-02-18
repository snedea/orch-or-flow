# Flowise AgentFlow Reference

## What It Is

Flowise is an **open-source, visual, AI-native orchestration platform** for building multi-agent LLM workflows. Acquired by Workday in August 2025, it is now part of Workday Build as the **Flowise AgentBuilder**.

- **Architecture**: Node.js/TypeScript backend, React frontend, ReactFlow canvas
- **Foundation**: Built on LangChain.js (1000+ integrations)
- **Adoption**: 42,000+ GitHub stars, Fortune 500 customers (Thermo Fisher, Deloitte, Accenture, AWS)
- **License**: Apache 2.0 (open source)
- **Latest**: AgentFlow V2.2 (native state-machine engine)

## Three Builder Modes

1. **Assistant** -- Simple AI assistants (wraps OpenAI Assistants API)
2. **Chatflow** -- Visual node-based conversation flows (breadth-first execution)
3. **AgentFlow** -- Full autonomous agent workflows (state machine, the most powerful mode)

## Node Types (AgentFlow V2)

| Node | Purpose | Key Capability |
|---|---|---|
| **Start** | Entry point | Form inputs, chat input, state initialization, ephemeral memory toggle |
| **LLM** | Direct model access | Structured JSON output, multi-role messages, state updates |
| **Agent** | LLM + tools + memory | Autonomous tool selection, knowledge base integration, conversation memory |
| **ConditionAgent** | AI-powered router | LLM classifies intent, routes to N scenarios with confidence scoring |
| **Condition** | Deterministic branching | Rule-based: equals, contains, greater than, isEmpty |
| **Iteration** | For-each loop | Process arrays dynamically, child nodes access `$iteration` |
| **Loop** | Retry/refinement | Loop back to target node, max iteration protection |
| **Human Input (HIL)** | Approval gate | Pause for human decision, approval/rejection paths, feedback collection |
| **Direct Reply** | Terminal response | Send message to user, end execution path |
| **Execute Flow** | Nested workflow | Call other Chatflows/AgentFlows as sub-processes |
| **HTTP** | External API calls | REST integration with any external system |
| **Tool** | Deterministic tool execution | Specific pre-defined tool without LLM choice |
| **Retriever** | Knowledge retrieval | Document store search for RAG patterns |
| **Custom Function** | Server-side JavaScript | Arbitrary code execution |

## 13 Production-Ready Patterns

### Basic
1. **Chaining** -- Sequential pipeline with artifact handoffs
2. **Parallel** -- Concurrent multi-source research/analysis
3. **Routing** -- Intent-based classification to domain experts
4. **Batch Processing** -- Array processing with for-each iteration

### Advanced
5. **Iteration** -- Quality refinement loops with convergence detection
6. **Looping** -- Validation-driven retry with 3-path routing (PASS/FIX/FAIL)
7. **Hierarchy** -- Supervisor orchestrates workers with review gates
8. **Conditional Retry** -- Score-based quality validation with thresholds
9. **API Integration** -- External API with status-based error handling

### AI/Knowledge
10. **RAG** -- Document Q&A with citations and confidence scoring
11. **Smart Calculator** -- Cost optimization (cheap tools vs expensive LLM)
12. **Document Q&A with Confidence** -- Prevents hallucination with escalation
13. **Data Pipeline/ETL** -- Validation, routing, and error tracking

## Key Capabilities

### Agent-Based Decision Making
- Agents autonomously choose tools from a toolkit
- Multi-turn reasoning with tool chaining
- Graceful fallback when tools fail
- Memory-informed contextual decisions

### RAG (Retrieval-Augmented Generation)
- 18+ vector store integrations (Pinecone, Chroma, Weaviate, Milvus, pgvector, etc.)
- Document stores for PDF/document ingestion
- Embedding models (OpenAI, Cohere, Anthropic)
- Agentic RAG with self-correction and query refinement

### Memory Management
- `allMessages` -- Full conversation history
- `windowSize` -- Last N messages
- `conversationSummary` -- LLM-summarized history
- `conversationSummaryBuffer` -- Auto-summarize at token limit
- Flow State -- Persistent key-value store across all nodes in a session

### Tool Integration
- Built-in: web search, calculator, code interpreter, image generation, date/time
- Custom HTTP: Call any REST API with headers/auth
- Knowledge: Vector stores + document stores
- MCP (Model Context Protocol) support

### Structured Output
- JSON schema enforcement on LLM output
- Type validation (string, number, array, object)
- Enum constraints and required fields

### Streaming
- Server-Sent Events (SSE) with 7 event types
- Real-time token streaming for chat interfaces
- Python and TypeScript SDKs for consuming streams

### Deployment
- Self-hosted (Docker, Kubernetes, cloud VMs, on-prem)
- Flowise Cloud (managed)
- Queue mode (BullMQ + Redis) for horizontal scaling
- Embedded chat widget, Slack/Teams/WhatsApp integration

## Strengths

1. **AI-native** -- Every design decision centers on LLM orchestration
2. **Agent autonomy** -- LLMs decide which tools to use and when
3. **RAG first-class** -- Complete retrieval pipeline built in
4. **Visual builder** -- Non-trivial AI systems without deep coding
5. **LangChain ecosystem** -- 1000+ integrations immediately available
6. **Memory continuity** -- Conversation context across agent interactions
7. **Non-deterministic routing** -- ConditionAgent for intent classification
8. **Self-correction loops** -- Quality gates with iterative refinement
9. **Chat-first UI** -- Embedded chat, messaging platforms, streaming
10. **Open source** -- Apache 2.0, no vendor lock-in, full code access
11. **Multi-agent patterns** -- Supervisor/worker, domain experts, handoffs

## Limitations

1. **No native Workday connector** -- Accesses Workday via REST/HTTP tools only
2. **LLM latency** -- Each AI call adds seconds of processing time
3. **Non-deterministic** -- Same input may produce different outputs (challenging for audit)
4. **Memory leaks in production** -- Known scaling issues requiring pod restarts
5. **Debugging complexity** -- Error messages can be opaque for non-developers
6. **Requires AI expertise** -- Prompt engineering, agent design, vector DB knowledge
7. **Rapidly evolving** -- V1 to V2 architecture shift means ongoing migration
8. **Limited non-AI integrations** -- Fewer business app connectors than n8n/Zapier
9. **HITL bugs** -- Known checkpoint resumption issues in some scenarios
10. **Not SOX-compliant by default** -- Non-deterministic execution complicates audit trails

## Typical Use Cases

- Knowledge base Q&A assistants (HR policies, IT support)
- Customer support routing with AI classification
- Document analysis and summarization
- Multi-agent research and synthesis
- Conversational Workday assistants
- Content generation (job descriptions, reviews, reports)
- Intelligent data extraction from unstructured sources
- Agentic RAG for enterprise search
