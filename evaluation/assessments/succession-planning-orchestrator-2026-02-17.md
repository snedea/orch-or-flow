# Evaluation: Succession Planning Orchestrator

**Date**: 2026-02-17
**Evaluated by**: Orchestration vs Flowise Evaluation Agent
**Source Flow**: `context-foundry/extensions/flowise/example-flows/succession-planning-orchestrator.json`

---

## Use Case Summary

An AI-powered system that:
- Analyzes an organization to identify 4-6 critical roles requiring succession planning
- Evaluates 3-5 potential successors per role using a weighted 5-step methodology (Skill Match 30%, Performance 25%, Aspirations 20%, Readiness 15%, Development Needs 10%)
- Classifies successors as Ready Now (>=90%), Ready 1-2 Years (70-89%), or High Potential (<70%)
- Generates an executive dashboard, development plans, and manager alerts
- Self-corrects via iterative loops (max 3 passes) if coverage is insufficient

---

## Scorecard

| # | Criterion | Score | Rationale |
|---|---|---|---|
| 1 | **Decision Logic Type** | **F** | The ConditionAgent uses LLM reasoning to decide "is analysis complete?" -- not a field-value check. Candidate scoring uses a weighted rubric that requires judgment, not a formula on structured fields. An orchestration would need every decision path hardcoded. |
| 2 | **Data Nature** | **F** | Input is an org name (free text). Processing involves reasoning about roles, people, skills, career trajectories -- all unstructured or semi-structured concepts. Output is a narrative executive report with prose analysis, not a structured API payload. |
| 3 | **Iteration Pattern** | **F** | Two iteration patterns that push beyond orchestration: (1) dynamic for-each over a runtime-determined array of critical roles (count unknown at design time), and (2) quality-refinement loops that repeat until coverage meets a threshold. Orchestrations can loop over known datasets but cannot do "keep refining until good enough." |
| 4 | **Tool/Action Selection** | **F** | The Successor Assessor agent autonomously decides which Workday APIs to call based on what information it needs for each specific role. Different roles may need different data (compensation data for flight risk, talent cards for performance, succession plans for existing coverage). An orchestration would call all APIs in a fixed sequence regardless. |
| 5 | **State & Memory** | **F** | The flow maintains `$flow.state.findings` that accumulates across loop iterations -- each pass builds on what was found before. The ConditionAgent needs context from ALL previous analysis to decide if coverage is sufficient. Orchestrations are single-execution scoped with no cross-iteration memory accumulation. |
| 6 | **Human-in-the-Loop** | **E** | This specific flow was designed with NO human-in-the-loop (fully autonomous). Neither tool's HIL capability matters here. However, the design doc notes HIL could be added post-ConditionAgent if needed -- Flowise would handle that more naturally. Scored as tie since HIL is not used. |
| 7 | **Error Recovery** | **F** | The loop pattern IS the error recovery: if the first pass misses roles or produces insufficient coverage, the ConditionAgent detects this and routes back for refinement with accumulated context. This is semantic error recovery ("the analysis isn't good enough, try harder") not technical error recovery ("the API returned 500, retry"). |
| 8 | **Integration Scope** | **E** | The flow needs Workday HCM data (Workers, Talent Cards, Succession Plans, Compensation APIs) -- that's orchestration territory. But it ALSO needs LLM reasoning, which is Flowise territory. The hybrid pattern applies: Flowise does the reasoning, calls Workday APIs via HTTP tools. Neither tool alone covers the full scope. |
| 9 | **Knowledge Retrieval (RAG)** | **N/A** | This flow does not use RAG. It queries Workday APIs directly and uses LLM reasoning on the results. No vector stores, no document retrieval, no embeddings. Could potentially benefit from RAG (e.g., searching HR policy docs for development program options), but the current design doesn't require it. |
| 10 | **Output Type** | **F** | The output is a 6-section narrative executive report with prose analysis, risk assessments, development plans, and strategic recommendations. This is generated content, not a system action. An orchestration outputs API payloads and file deliveries, not executive prose. |
| 11 | **User Interface** | **F** | The flow uses a form-based input (organization, department, threshold) and delivers a streamed narrative response. Flowise provides this natively with its embedded chat widget and form input mode. Orchestrations have no user-facing interface -- you'd need to build a separate front-end. |
| 12 | **Multi-Agent Coordination** | **F** | The flow uses a clear hierarchy: Role Identifier (planner) -> Successor Assessor (worker, invoked N times via iteration) -> Report Synthesizer (aggregator) -> ConditionAgent (quality gate). Four specialized agents collaborate with distinct roles. Orchestrations can use sub-orchestrations but each would follow fixed paths, not reason about their task. |
| 13 | **Execution & Performance** | **E** | This is an on-demand analytical report, not a high-throughput batch job. A few seconds of LLM thinking time per role is acceptable. Neither tool has a decisive advantage. Orchestration would be faster (no LLM latency) but couldn't produce the analysis. Flowise can produce the analysis but takes longer. Acceptable trade-off. |
| 14 | **Governance & Auditability** | **O** | This is the ONE criterion where Orchestration wins. Succession planning involves sensitive talent data (performance ratings, compensation, flight risk). A deterministic, fully auditable execution path is more defensible for HR compliance. Flowise's non-deterministic LLM outputs mean the same input could produce different assessments. For SOX-adjacent HR processes, this matters. |
| 15 | **Build & Maintain Complexity** | **F** | Building this in an orchestration would require: hardcoding every scoring rubric as expression language formulas, pre-defining all possible role types and successor counts, writing XML templates for the report format, and having no ability to reason about edge cases. In Flowise, the agent prompts encode the methodology and the LLM handles variations naturally. The Flowise flow is 8 nodes; an equivalent orchestration would be 50+ nodes of rigid logic. |

---

## Tally

| Score | Count | Criteria |
|---|---|---|
| **F (Flowise)** | **10** | #1, #2, #3, #4, #5, #7, #10, #11, #12, #15 |
| **O (Orchestration)** | **1** | #14 |
| **E (Either)** | **3** | #6, #8, #13 |
| **N/A** | **1** | #9 |

---

## Verdict: Strong Flowise Candidate (F = 10)

The Succession Planning Orchestrator is a **textbook Flowise use case**. It hits virtually every strength Flowise has:
- LLM-driven reasoning and classification
- Dynamic iteration over runtime-determined arrays
- Quality-refinement loops with self-correction
- Autonomous tool selection per context
- Multi-agent hierarchy (planner/worker/synthesizer/gate)
- Generated narrative output
- Form-based user interface with streamed response

### The One Orchestration Win: Governance (#14)

Criterion #14 (Governance & Auditability) is the legitimate concern. Succession planning data is sensitive. Non-deterministic LLM outputs mean:
- Running the same analysis twice may produce different scores
- Audit trails show what the LLM said, but not WHY it scored a candidate 78% vs 82%
- HR compliance may require reproducible, defensible assessments

**Mitigation**: Use structured JSON output schemas to constrain LLM scoring into defined ranges. Log full prompts and responses. Add a disclaimer that AI assessments are advisory, not final.

### Where Orchestration Still Plays a Role (Hybrid)

Even though Flowise wins overall, **Orchestration plays a supporting role**:

```
[Flowise AgentFlow - Succession Planning]
    |
    |-- Successor Assessor needs Workday data
    |       |
    |       +--> HTTP Tool calls Workday REST API directly
    |            (or)
    |       +--> HTTP Tool triggers a lightweight Orchestration
    |            that handles Workday auth + multi-API calls
    |            and returns aggregated employee data
    |
    |-- Could also trigger an Orchestration to WRITE results
        back into Workday Succession Plans via PUT API
```

The Orchestration acts as a **secure Workday data access layer** -- handling auth, API composition, and data transformation -- while Flowise handles all the reasoning.

---

## Key Insights

### 1. The "Could Orchestration Even Do This?" Test
Ask: "Could I build this with only if/else conditions and predefined API calls?" For succession planning, the answer is clearly no. The weighted assessment methodology, quality refinement loops, and narrative report generation require LLM reasoning.

### 2. The Domain Structure Demands Iteration + Reasoning
Succession planning has a 1:N:N structure (1 org → N roles → N successors). The outer N is unknown at design time. The inner analysis per role requires judgment, not formulas. This combination is Flowise's sweet spot.

### 3. The Hybrid Pattern Is the Production Answer
Demo mode works purely in Flowise with mock data. Production mode adds Workday API integration -- either via Flowise HTTP tools directly, or via a thin Orchestration that handles Workday auth and data assembly. Both tools in their strengths.

---

*Generated by the Orchestration vs Flowise Evaluation Agent*
*Context Foundry | 2026-02-17*
