# Evaluation: ServiceNow HCM Ticket Router

**Date**: 2026-02-17
**Evaluated by**: Orchestration vs Flowise Evaluation Agent
**Category**: HR/HCM

---

## Use Case Summary

A ticket classification and routing system that uses LLM-based analysis to categorize incoming ServiceNow HCM tickets into one of nine categories (Payroll, Benefits, Time, Employee Data, Onboarding, Performance, Compliance, General HR, Not HCM) and then routes them to domain-specific agents that provide resolution guidance, escalation paths, and assignment group recommendations with SLA information.

**Flow Structure:** Start (Chat) -> ConditionAgent "Classify Ticket" (9 categories: Payroll, Benefits, Time, Employee Data, Onboarding, Performance, Compliance, General HR, Not HCM) -> routes to domain-specific Agent nodes (HCM Payroll Agent, HCM Benefits Agent, HCM General Agent, etc.) -> End

**Node types:** Start, ConditionAgent, Agent (x3+ visible, likely more)

---

## Scorecard

| # | Criterion | Score | Rationale |
|---|---|---|---|
| 1 | **Decision Logic Type** | **F** | LLM classifies unstructured ticket text into 9 HCM categories |
| 2 | **Data Nature** | **F** | Free-text ServiceNow ticket descriptions |
| 3 | **Iteration Pattern** | **E** | Single-pass classification and routing; no loops |
| 4 | **Tool/Action Selection** | **O** | After classification, routing is deterministic to predefined agent |
| 5 | **State & Memory** | **F** | Agents have memory enabled for ticket context |
| 6 | **Human-in-the-Loop** | **E** | Automated routing; no approval gates |
| 7 | **Error Recovery** | **O** | Standard routing; "Not HCM Related" is a catch-all, not adaptive reasoning |
| 8 | **Integration Scope** | **O** | Designed for ServiceNow ticket routing with assignment groups and SLAs |
| 9 | **Knowledge Retrieval (RAG)** | **N/A** | No RAG configured |
| 10 | **Output Type** | **F** | Generated ticket notes, resolution steps, and escalation paths |
| 11 | **User Interface** | **F** | Chat interface for ticket input |
| 12 | **Multi-Agent Coordination** | **F** | Router-to-specialist pattern across 9 categories |
| 13 | **Execution & Performance** | **O** | Ticket routing at scale would benefit from batch processing |
| 14 | **Governance & Auditability** | **F** | Non-deterministic classification; but downstream SLA tracking is rule-based |
| 15 | **Build & Maintain Complexity** | **F** | Prompt engineering for classifier and domain-specific agents |

---

## Tally

| Score | Count | Criteria |
|---|---|---|
| **F (Flowise)** | **8** | #1, #2, #5, #10, #11, #12, #14, #15 |
| **O (Orchestration)** | **4** | #4, #7, #8, #13 |
| **E (Either)** | **2** | #3, #6 |
| **N/A** | **1** | #9 |

---

## Verdict: Hybrid (F = 8, O = 4)

The ServiceNow HCM Ticket Router is a **genuine hybrid** -- the most nuanced case among the six evaluated flows. The LLM classification of unstructured tickets is clearly agentic, but the downstream routing to domain-specific queues with SLA rules is a classic orchestration pattern.

### Where Flowise Wins: The Classification Layer

The front half of this flow is inherently agentic:
- **Free-text ticket classification** -- tickets arrive as unstructured natural language ("My paycheck was short this month and I think my benefits deductions are wrong"). Routing this to the correct HCM category requires semantic understanding, not keyword matching.
- **Multi-category intent detection** -- distinguishing between 9 categories with overlapping terminology (a "benefits" issue could also be "payroll") requires LLM reasoning.
- **Generated resolution guidance** -- the domain-specific agents produce contextual resolution steps and escalation paths as narrative text.

### Where Orchestration Wins: The Routing Layer

The back half has orchestration characteristics:
- **Deterministic routing post-classification** (#4) -- once a ticket is classified as "Payroll," the routing to the Payroll assignment group is a fixed rule, not a reasoning decision.
- **SLA enforcement** (#8, #13) -- assignment group routing with SLA timers, priority levels, and escalation thresholds is classic ServiceNow workflow / orchestration logic.
- **Scale requirements** (#13) -- a production ticket routing system may need to handle hundreds of tickets per hour, where LLM latency per ticket becomes a concern.

### Recommended Production Architecture

A production implementation would likely split this into two layers:

```
[Flowise AgentFlow - Ticket Classification]
    |
    |-- LLM classifies ticket text into category
    |-- LLM generates initial resolution notes
    |-- Returns: { category, priority, notes, suggestedGroup }
    |
    v
[ServiceNow Workflow / Orchestration - Routing & SLA]
    |
    |-- Assigns to correct assignment group
    |-- Sets SLA timers based on priority
    |-- Triggers escalation rules
    |-- Updates ticket fields deterministically
```

This hybrid architecture uses each tool where it excels: Flowise for the semantic classification that requires LLM reasoning, and ServiceNow workflows or Workday Orchestration for the deterministic routing and SLA enforcement that requires auditability and throughput.

---

*Generated by the Orchestration vs Flowise Evaluation Agent*
*Context Foundry | 2026-02-17*
