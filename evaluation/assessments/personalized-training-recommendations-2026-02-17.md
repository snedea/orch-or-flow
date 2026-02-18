# Evaluation: Personalized Training Recommendations

**Date**: 2026-02-17
**Evaluated by**: Orchestration vs Flowise Evaluation Agent
**Category**: HR/HCM

---

## Use Case Summary

An AI-powered training recommendation system that uses an LLM supervisor to dynamically select which specialist agents to consult in order to build a personalized training plan. The supervisor iteratively invokes agents for skills gap analysis, availability matching, experience level advising, project alignment, and career path planning until it determines the recommendation is comprehensive enough to finalize.

**Flow Structure:** Start (Form: skills, availability, experience, career stage, objectives) -> LLM "Supervisor" (selects next agent via structured output) -> Condition "Route to Agent" (5 branches + FINISH) -> specialized agents (Skills Gap Analyzer, Availability Matcher, Experience Level Advisor, Project Alignment, Career Path) -> loop back to Supervisor -> End

**Node types:** Start, LLM (Supervisor), Condition, Agent (x5), Loop

---

## Scorecard

| # | Criterion | Score | Rationale |
|---|---|---|---|
| 1 | **Decision Logic Type** | **F** | LLM Supervisor dynamically decides which specialist agent to consult next |
| 2 | **Data Nature** | **F** | Free-text skills, projects, learning objectives -- unstructured user input |
| 3 | **Iteration Pattern** | **F** | Quality-refinement loop: Supervisor repeatedly selects agents until FINISH |
| 4 | **Tool/Action Selection** | **F** | Supervisor autonomously selects from 5 agents + FINISH based on reasoning |
| 5 | **State & Memory** | **F** | Memory enabled; state tracks nextAgent across loop iterations |
| 6 | **Human-in-the-Loop** | **E** | Fully automated recommendation generation |
| 7 | **Error Recovery** | **F** | Supervisor reasons about completeness before selecting FINISH |
| 8 | **Integration Scope** | **F** | No API calls; pure AI reasoning about training recommendations |
| 9 | **Knowledge Retrieval (RAG)** | **N/A** | No RAG configured (but document store support available) |
| 10 | **Output Type** | **F** | Generated personalized training plan narrative |
| 11 | **User Interface** | **F** | Form input with streaming AI response |
| 12 | **Multi-Agent Coordination** | **F** | Supervisor-worker pattern with dynamic delegation loop |
| 13 | **Execution & Performance** | **E** | Interactive use; acceptable latency for training recommendations |
| 14 | **Governance & Auditability** | **F** | Non-deterministic; advisory recommendations |
| 15 | **Build & Maintain Complexity** | **F** | Requires prompt engineering for supervisor logic and 5 specialist agents |

---

## Tally

| Score | Count | Criteria |
|---|---|---|
| **F (Flowise)** | **12** | #1, #2, #3, #4, #5, #7, #8, #10, #11, #12, #14, #15 |
| **O (Orchestration)** | **0** | -- |
| **E (Either)** | **2** | #6, #13 |
| **N/A** | **1** | #9 |

---

## Verdict: Strong Flowise Candidate (F = 12)

Personalized Training Recommendations is a **strong Flowise use case** that exemplifies the supervisor-worker agentic pattern. Key factors driving the Flowise verdict:

- **Dynamic agent selection** -- the LLM Supervisor decides at runtime which of the 5 specialist agents to consult next, and in what order. This is autonomous tool selection, not a predefined sequence.
- **Quality-refinement loop** -- the Supervisor repeatedly invokes agents until it reasons that the training plan is comprehensive enough to finalize (FINISH). This is fundamentally different from a dataset iteration loop.
- **Unstructured input and output** -- users describe their skills, experience, and learning goals in free text. The system produces a personalized narrative training plan. Neither the input nor output fits neatly into structured schemas.
- **Supervisor reasoning** -- the core logic of "what information do I still need to make a good recommendation?" requires LLM reasoning. An orchestration would need every possible consultation sequence hardcoded.

### The Supervisor-Worker Pattern

This flow is a textbook implementation of the supervisor-worker agentic pattern:

```
User Input (Form)
    |
    v
[Supervisor LLM] <--- loop -+
    |                        |
    +-- Skills Gap Analyzer -+
    +-- Availability Matcher -+
    +-- Experience Advisor ---+
    +-- Project Alignment ----+
    +-- Career Path ----------+
    +-- FINISH --> End
```

The Supervisor's structured output determines which branch to take on each iteration. This dynamic routing with accumulated context is the defining characteristic that makes this unsuitable for traditional orchestration.

### Production Enhancement Opportunities

- **RAG integration** would significantly improve recommendations by grounding them in an actual training catalog, course descriptions, and learning path frameworks
- **Workday Learning API integration** could pull the employee's existing training history and certifications
- **Feedback loop** could allow users to rate recommendations and refine the system over time

---

*Generated by the Orchestration vs Flowise Evaluation Agent*
*Context Foundry | 2026-02-17*
