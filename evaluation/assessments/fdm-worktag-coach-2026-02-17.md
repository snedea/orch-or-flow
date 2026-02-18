# Evaluation: FDM Worktag Coach

**Date**: 2026-02-17
**Evaluated by**: Orchestration vs Flowise Evaluation Agent
**Category**: Finance

---

## Use Case Summary
RAG-powered multi-agent coaching pipeline that reasons over FDM policy documents to provide conversational worktag guidance. Users describe financial transactions in natural language and the coach recommends appropriate worktag types with confidence scoring and policy citations.

**Architecture:** Start -> Query Analyzer Agent -> FDM Document Retriever (RAG) -> FDM Coach Agent (ReAct, with SearXNG + DateTime tools) -> Output Formatter Agent -> DirectReply

**Node Types:** startAgentflow, Agent (x3: Query Analyzer, Coach, Formatter), RetrieverNode, Tool (CurrentDateTime, SearXNG), DirectReply

---

## Scorecard

| # | Criterion | Score | Rationale |
|---|-----------|-------|-----------|
| 1 | Decision Logic Type | F | LLM reasons about worktag rules, relationships, and error patterns based on user's natural language transaction descriptions |
| 2 | Data Nature | F | User provides unstructured natural language descriptions of financial transactions; coach returns narrative guidance with policy citations |
| 3 | Iteration Pattern | F | ReAct agent loops up to 5 iterations for quality reasoning; not a dataset loop |
| 4 | Tool/Action Selection | F | Coach agent autonomously selects SearXNG search or DateTime tools based on context |
| 5 | State & Memory | F | Conversational context maintained across the multi-agent pipeline; designed for back-and-forth coaching |
| 6 | Human-in-the-Loop | E | No approval gate needed; fully automated coaching response |
| 7 | Error Recovery | F | Low-confidence scenarios trigger referral to Business Office; agent reasons about confidence levels |
| 8 | Integration Scope | F | No Workday API calls; purely AI reasoning over FDM documentation |
| 9 | Knowledge Retrieval (RAG) | F | Core to the flow: semantic search over FDM documentation with topK=6 and score threshold |
| 10 | Output Type | F | Generated narrative content: worktag recommendations, policy citations, formatted tables |
| 11 | User Interface | F | Chat-based conversational interface for OSU staff |
| 12 | Multi-Agent Coordination | F | 3-agent pipeline: Query Analyzer -> Coach (ReAct) -> Formatter |
| 13 | Execution & Performance | E | Interactive AI response acceptable for coaching use case |
| 14 | Governance & Auditability | F | Non-deterministic; explicitly provides confidence scores and "consult Business Office" disclaimers |
| 15 | Build & Maintain Complexity | F | Requires prompt engineering, RAG tuning, FDM domain knowledge in prompts |

---

## Tally

| Score | Count | Criteria |
|---|---|---|
| F | 13 | 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 12, 14, 15 |
| O | 0 | -- |
| E | 2 | 6, 13 |
| N/A | 0 | -- |

---

## Verdict: Strong F

This flow is fundamentally a conversational AI advisory system. It uses RAG over FDM policy documents, multi-agent coordination (Query Analyzer, Coach, Formatter), LLM reasoning with ReAct loops, and conversational memory -- none of which Workday Orchestrations can provide natively. The coach reasons about worktag rules, relationships, and error patterns based on natural language transaction descriptions, making it an inherently agentic use case that would be extremely difficult or impossible to build as an Orchestration.

---

## Real-World Validation: Ohio State University

OSU's Office of Business and Finance publishes a [FDM Request Process for New Worktag Values](https://busfin.osu.edu/document/fdm-request-process-new-worktag-values) reference guide (`wd-request_new_or_changed_financial_worktags_-_reference_guide.xlsx`) that is a direct fit for this agent's RAG knowledge base. The guide contains:

**Sheet 1 -- "Request Forms to use"**: A lookup table mapping 18+ worktag types to the correct Workday form, applicable company (Health System, UNIV, OSUP, OSUHP), and which security groups can initiate. Examples:

| Worktag | Form in Workday | Company |
|---------|----------------|---------|
| Cost Center | Create New or Edit Existing Cost Center (Health System) | Health System |
| Cost Center | New Cost Center (UNIV/OSUHP) | UNIV, OSUHP |
| Grant | New Non-OSP Grant | UNIV |
| Spend Category | Spend Category Request (Procurement) | HS, OSUP, UNIV |
| Earnings Operation | New Earnings Operation | UNIV |
| Project | New Project / Edit Project | All |

**Sheet 2 -- "Inactivation Checklist"**: A cross-reference matrix (23 worktag types x 9 systems) showing which Workday and non-Workday systems (Supervisory Org Costing, Payroll Funding, Procurement, Hierarchies, SIS, Time Tracking) must be checked before inactivating a worktag value -- with step-by-step instructions per system.

### Why OSU Would Benefit

Today, OSU staff must manually navigate this spreadsheet to answer questions like:

- *"I need a new cost center for OSUP -- what form do I use?"*
- *"Who has access to initiate a grant worktag request?"*
- *"I'm inactivating a Program worktag -- what systems do I need to check first?"*
- *"What's the difference between the Health System and UNIV cost center forms?"*

With the FDM Worktag Coach, this reference guide would be ingested into the RAG knowledge base, and the agent would answer these questions conversationally -- returning the right form name, company scope, security group requirements, and inactivation dependencies. The inactivation checklist is especially high-value as RAG content because it's a complex cross-reference matrix that's hard to navigate manually but trivial for an LLM to reason over.

The agent was already designed with OSU in mind (its prompts reference "OSU staff" and the Business Office). This reference guide from `busfin.osu.edu` is the same institution's material -- making this a validated, production-ready use case rather than a hypothetical demo.

---

*Generated by the Orchestration vs Flowise Evaluation Agent*
*Context Foundry | 2026-02-17*
