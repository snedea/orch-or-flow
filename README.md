# Orchestration vs Flowise Evaluation Framework

An objective evaluation framework for determining whether a use case should be built as a **Workday Orchestration** or a **Flowise AgentFlow**.

## Why This Exists

Workday acquired Flowise in August 2025. Both tools build workflows, but they solve fundamentally different classes of problems:

| | Workday Orchestration | Flowise AgentFlow |
|---|---|---|
| **Core** | Deterministic workflow engine | Non-deterministic reasoning engine |
| **Decides with** | Predefined rules | LLM reasoning |
| **Data** | Structured (XML, JSON, CSV) | Unstructured (text, documents, conversations) |
| **Output** | System actions (API calls, records) | Generated content (text, analysis, responses) |
| **User** | Background process | Conversational interface |

The question is never "which is better" -- it's "which is better for **this** use case."

## 15 Evaluation Criteria

1. Decision Logic Type (deterministic vs AI-driven)
2. Data Nature (structured vs unstructured)
3. Iteration Pattern (dataset loops vs quality refinement loops)
4. Tool/Action Selection (predefined vs autonomous)
5. State & Memory (single-shot vs conversational)
6. Human-in-the-Loop (automated vs approval gates)
7. Error Recovery (retry/alert vs reason/adapt)
8. Integration Scope (Workday-native vs AI-native)
9. Knowledge Retrieval / RAG
10. Output Type (system action vs generated content)
11. User Interface (background vs chat)
12. Multi-Agent Coordination
13. Execution & Performance
14. Governance & Auditability
15. Build & Maintain Complexity

## Usage

### Interactive Evaluation (Claude Code)

```bash
# In Claude Code, run:
/evaluate employee-onboarding-assistant
```

The agent walks you through each criterion, collects scores, and produces a recommendation.

### Manual Evaluation

Open `evaluation/EVALUATION_CRITERIA.md` and use the scoring template with your Solution Architect.

## Project Structure

```
.
├── .claude/commands/evaluate.md       # Claude Code evaluation agent
├── evaluation/
│   ├── EVALUATION_CRITERIA.md         # Core framework (15 criteria)
│   ├── ORCHESTRATION_REFERENCE.md     # Orchestration capabilities
│   ├── FLOWISE_REFERENCE.md           # Flowise capabilities
│   └── assessments/                   # Saved evaluations
├── intsys_generator_jbnrby.zip        # Reference orchestration
└── README.md                          # This file
```

## Reference Material

This framework was built by analyzing:
- A real Workday Orchestration (IntSys_Generator) -- its JSON flow format, node types, Expression Language, and patterns
- The Context Foundry Flowise extension -- 13 production-ready patterns, all node types, validation rules
- Independent research on Workday Orchestration limitations and Flowise capabilities

## License

Internal use. Part of the Context Foundry ecosystem.
