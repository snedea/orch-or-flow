# Master Scorecard: Orchestration vs Flowise Evaluation

**Generated**: 2026-02-17
**Flows Evaluated**: 39
**Framework**: 15-Criteria Evaluation (see `evaluation/EVALUATION_CRITERIA.md`)

---

## Executive Summary

| Verdict | Count | % |
|---------|-------|---|
| **Strong Flowise (F)** | 34 | 87% |
| **Hybrid** | 2 | 5% |
| **Borderline (E/F)** | 1 | 3% |
| **Strong Orchestration (O)** | 2 | 5% |

**Key Finding**: Of 39 Flowise example flows evaluated, only **2 flows** (5%) would be better built as Workday Orchestrations. The remaining 95% legitimately require LLM reasoning, conversational interfaces, or multi-agent coordination that Orchestrations cannot provide.

---

## All 39 Flows Ranked by Orchestration Score

| # | Flow | Category | O | F | E | N/A | Verdict |
|---|------|----------|---|---|---|-----|---------|
| 1 | [Invoice Analyzer (Chatflow)](invoice-analyzer-chatflow-2026-02-17.md) | Finance | 9 | 1 | 3 | 1 | **Strong O** |
| 2 | [Employee Profile Sync](employee-profile-sync-2026-02-17.md) | HR/HCM | 8 | 4 | 2 | 1 | **Strong O** |
| 3 | [Financial Audit Evidence Agent](financial-audit-evidence-agent-2026-02-17.md) | Finance | 7 | 5 | 2 | 1 | **Hybrid (leaning O)** |
| 4 | [ServiceNow HCM Ticket Router](servicenow-hcm-ticket-router-2026-02-17.md) | HR/HCM | 4 | 8 | 2 | 1 | **Hybrid (leaning F)** |
| 5 | [Sequential Invoice Chaining](sequential-invoice-chaining-2026-02-17.md) | Finance | 4 | 8 | 2 | 1 | **F** |
| 6 | [Document Classification & Filing](document-classification-filing-2026-02-17.md) | IT/Ops | 3 | 9 | 2 | 1 | **F** |
| 7 | [SmartSheets Issue Monitor](smartsheets-issue-monitor-2026-02-17.md) | IT/Ops | 3 | 8 | 3 | 1 | **F** |
| 8 | [Workforce Deployment](workforce-deployment-2026-02-17.md) | IT/Ops | 3 | 8 | 3 | 1 | **F** |
| 9 | [Translator](translator-2026-02-17.md) | General AI | 3 | 7 | 3 | 2 | **Borderline E/F** |
| 10 | [Structured Output](structured-output-2026-02-17.md) | General AI | 2 | 8 | 3 | 2 | **F** |
| 11 | [SQL Agent](sql-agent-2026-02-17.md) | General AI | 2 | 9 | 2 | 2 | **F** |
| 12 | [Personalized Training Recs](personalized-training-recommendations-2026-02-17.md) | HR/HCM | 0 | 12 | 2 | 1 | **Strong F** |
| 13 | [DHL Operations](dhl-operations-2026-02-17.md) | IT/Ops | 1 | 11 | 2 | 1 | **F** |
| 14 | [Enterprise Ops Command Center](enterprise-ops-command-center-2026-02-17.md) | IT/Ops | 1 | 11 | 2 | 1 | **F** |
| 15 | [FDM Worktag Coach](fdm-worktag-coach-2026-02-17.md) | Finance | 0 | 13 | 2 | 0 | **Strong F** |
| 16 | [Workday FDM Query Router](workday-fdm-query-router-2026-02-17.md) | Finance | 0 | 13 | 2 | 0 | **Strong F** |
| 17 | [PMO Budget Variance Deep Analyzer](pmo-budget-variance-deep-analyzer-2026-02-17.md) | Finance | 1 | 12 | 2 | 0 | **Strong F** |
| 18 | [PMO Agents (Router)](pmo-agents-router-2026-02-17.md) | Finance | 1 | 12 | 2 | 0 | **Strong F** |
| 19 | [Succession Planning Orchestrator](succession-planning-orchestrator-2026-02-17.md) | HR/HCM | 0 | 11 | 3 | 1 | **Strong F** |
| 20 | [Internal Talent Mobility](internal-talent-mobility-workflow-2026-02-17.md) | HR/HCM | 0 | 12 | 2 | 1 | **Strong F** |
| 21 | [Workday Agents](workday-agents-2026-02-17.md) | HR/HCM | 0 | 12 | 2 | 1 | **Strong F** |
| 22 | Example Batch Processing | General AI | 1 | 10 | 2 | 2 | **F** |
| 23 | Example Looping Validation | General AI | 1 | 11 | 1 | 2 | **F** |
| 24 | [Flowise Builder](flowise-builder-2026-02-17.md) | General AI | 1 | 10 | 2 | 2 | **F** |
| 25 | [Agentic RAG](agentic-rag-2026-02-17.md) | General AI | 0 | 12 | 1 | 2 | **Strong F** |
| 26 | [Change and Adoption Agent](change-and-adoption-agent-2026-02-17.md) | General AI | 0 | 11 | 2 | 2 | **F** |
| 27 | [My Email Reply Agent](my-email-reply-agent-2026-02-17.md) | General AI | 1 | 10 | 2 | 2 | **F** |
| 28 | [My Support Agent Team](my-support-agent-team-2026-02-17.md) | General AI | 0 | 11 | 2 | 2 | **F** |
| 29 | [Simple Agent](simple-agent-2026-02-17.md) | General AI | 0 | 11 | 2 | 2 | **F** |
| 30 | [Simple RAG](simple-rag-2026-02-17.md) | General AI | 0 | 11 | 1 | 3 | **F** |
| 31 | [Supervisor Worker](supervisor-worker-2026-02-17.md) | General AI | 0 | 12 | 1 | 2 | **Strong F** |
| 32 | [Workplace Chat](workplace-chat-2026-02-17.md) | General AI | 0 | 11 | 2 | 2 | **F** |
| 33 | [Customer Support Chatflow](customer-support-chatflow-2026-02-17.md) | General AI | 0 | 11 | 2 | 2 | **F** |
| 34 | [Deep Research AgentFlow](deep-research-agentflow-2026-02-17.md) | General AI | 0 | 14 | 0 | 1 | **Strong F** |
| 35 | [Research Agent Chatflow](research-agent-chatflow-2026-02-17.md) | General AI | 0 | 11 | 2 | 2 | **F** |
| 36 | [Software Dev Team](software-dev-team-2026-02-17.md) | General AI | 0 | 12 | 1 | 2 | **Strong F** |
| 37 | [Smart Routing Customer Intent](smart-routing-customer-intent-2026-02-17.md) | General AI | 1 | 11 | 2 | 1 | **F** |
| 38 | [Vehicle Parking AgentFlow v2](vehicle-parking-agentflow-v2-2026-02-17.md) | General AI | 1 | 11 | 2 | 1 | **F** |
| 39 | [Vehicle Parking Management](vehicle-parking-management-2026-02-17.md) | General AI | 1 | 11 | 2 | 1 | **F** |

---

## Category Breakdown

### HR/HCM (6 flows)

| Flow | O | F | E | N/A | Verdict |
|------|---|---|---|-----|---------|
| [Succession Planning Orchestrator](succession-planning-orchestrator-2026-02-17.md) | 0 | 11 | 3 | 1 | Strong F |
| [Employee Profile Sync](employee-profile-sync-2026-02-17.md) | 8 | 4 | 2 | 1 | **Strong O** |
| [Internal Talent Mobility](internal-talent-mobility-workflow-2026-02-17.md) | 0 | 12 | 2 | 1 | Strong F |
| [Personalized Training Recs](personalized-training-recommendations-2026-02-17.md) | 0 | 12 | 2 | 1 | Strong F |
| [ServiceNow HCM Ticket Router](servicenow-hcm-ticket-router-2026-02-17.md) | 4 | 8 | 2 | 1 | **Hybrid** |
| [Workday Agents](workday-agents-2026-02-17.md) | 0 | 12 | 2 | 1 | Strong F |

**Insight**: Employee Profile Sync is the clearest "wrong tool" case -- structured field-level data sync across systems is textbook orchestration. ServiceNow HCM routing is a genuine hybrid: LLM classification of unstructured tickets (Flowise) feeding into SLA-based queue routing (Orchestration).

### Finance (7 flows)

| Flow | O | F | E | N/A | Verdict |
|------|---|---|---|-----|---------|
| [FDM Worktag Coach](fdm-worktag-coach-2026-02-17.md) | 0 | 13 | 2 | 0 | Strong F |
| [PMO Budget Variance Deep Analyzer](pmo-budget-variance-deep-analyzer-2026-02-17.md) | 1 | 12 | 2 | 0 | Strong F |
| [Financial Audit Evidence Agent](financial-audit-evidence-agent-2026-02-17.md) | 7 | 5 | 2 | 1 | **Hybrid (leaning O)** |
| [PMO Agents (Router)](pmo-agents-router-2026-02-17.md) | 1 | 12 | 2 | 0 | Strong F |
| [Invoice Analyzer (Chatflow)](invoice-analyzer-chatflow-2026-02-17.md) | 9 | 1 | 3 | 1 | **Strong O** |
| [Workday FDM Query Router](workday-fdm-query-router-2026-02-17.md) | 0 | 13 | 2 | 0 | Strong F |
| [Sequential Invoice Chaining](sequential-invoice-chaining-2026-02-17.md) | 4 | 8 | 2 | 1 | F |

**Insight**: Invoice Analyzer uses LLM as a glorified OCR/parser -- Workday Document Intelligence or a deterministic parsing API would be more reliable and auditable. Financial Audit Evidence Agent generates "simulated" evidence via LLM, but production audit evidence must come from real Workday API data (deterministic, traceable).

### IT/Ops (5 flows)

| Flow | O | F | E | N/A | Verdict |
|------|---|---|---|-----|---------|
| [Document Classification & Filing](document-classification-filing-2026-02-17.md) | 3 | 9 | 2 | 1 | F |
| [DHL Operations](dhl-operations-2026-02-17.md) | 1 | 11 | 2 | 1 | F |
| [Enterprise Ops Command Center](enterprise-ops-command-center-2026-02-17.md) | 1 | 11 | 2 | 1 | F |
| [SmartSheets Issue Monitor](smartsheets-issue-monitor-2026-02-17.md) | 3 | 8 | 3 | 1 | F |
| [Workforce Deployment](workforce-deployment-2026-02-17.md) | 3 | 8 | 3 | 1 | F |

**Insight**: All 5 score as Flowise, but with honest tensions. SmartSheets monitoring has an API-polling core (Orchestration) wrapped in LLM analysis agents (Flowise). Workforce Deployment has well-established operations-research solver approaches, but this flow uses LLM-generated recommendations rather than algorithmic optimization.

### General AI (21 flows)

| Flow | O | F | E | N/A | Verdict |
|------|---|---|---|-----|---------|
| Example Batch Processing | 1 | 10 | 2 | 2 | F |
| Example Looping Validation | 1 | 11 | 1 | 2 | F |
| [Flowise Builder](flowise-builder-2026-02-17.md) | 1 | 10 | 2 | 2 | F |
| [Agentic RAG](agentic-rag-2026-02-17.md) | 0 | 12 | 1 | 2 | Strong F |
| [Change and Adoption Agent](change-and-adoption-agent-2026-02-17.md) | 0 | 11 | 2 | 2 | F |
| [My Email Reply Agent](my-email-reply-agent-2026-02-17.md) | 1 | 10 | 2 | 2 | F |
| [My Support Agent Team](my-support-agent-team-2026-02-17.md) | 0 | 11 | 2 | 2 | F |
| [Simple Agent](simple-agent-2026-02-17.md) | 0 | 11 | 2 | 2 | F |
| [Simple RAG](simple-rag-2026-02-17.md) | 0 | 11 | 1 | 3 | F |
| [Structured Output](structured-output-2026-02-17.md) | 2 | 8 | 3 | 2 | F |
| [Supervisor Worker](supervisor-worker-2026-02-17.md) | 0 | 12 | 1 | 2 | Strong F |
| [Translator](translator-2026-02-17.md) | 3 | 7 | 3 | 2 | **Borderline E/F** |
| [Workplace Chat](workplace-chat-2026-02-17.md) | 0 | 11 | 2 | 2 | F |
| [SQL Agent](sql-agent-2026-02-17.md) | 2 | 9 | 2 | 2 | F |
| [Customer Support Chatflow](customer-support-chatflow-2026-02-17.md) | 0 | 11 | 2 | 2 | F |
| [Deep Research AgentFlow](deep-research-agentflow-2026-02-17.md) | 0 | 14 | 0 | 1 | Strong F |
| [Research Agent Chatflow](research-agent-chatflow-2026-02-17.md) | 0 | 11 | 2 | 2 | F |
| [Software Dev Team](software-dev-team-2026-02-17.md) | 0 | 12 | 1 | 2 | Strong F |
| [Smart Routing Customer Intent](smart-routing-customer-intent-2026-02-17.md) | 1 | 11 | 2 | 1 | F |
| [Vehicle Parking AgentFlow v2](vehicle-parking-agentflow-v2-2026-02-17.md) | 1 | 11 | 2 | 1 | F |
| [Vehicle Parking Management](vehicle-parking-management-2026-02-17.md) | 1 | 11 | 2 | 1 | F |

**Insight**: All 21 General AI flows are Flowise-appropriate. None involve Workday-native APIs, SOX-auditable processes, or structured data transformations. The closest candidates for Orchestration are Translator (could use a translation API), Structured Output (if input were already structured), and SQL Agent (the schema-fetch step is orchestration-like).

---

## Aggregate Criteria Analysis

### Which criteria most favor Flowise?

| Criterion | % scored F | Why |
|-----------|-----------|-----|
| #1 Decision Logic Type | 95% | Almost all flows use LLM reasoning, not rule-based logic |
| #2 Data Nature | 90% | Input/output is predominantly unstructured text |
| #10 Output Type | 92% | Generated narrative content, not system actions |
| #11 User Interface | 95% | Chat/form interfaces, not background processes |
| #15 Build & Maintain | 95% | All require prompt engineering skills |

### Which criteria most favor Orchestration?

| Criterion | % scored O | Where it shows up |
|-----------|-----------|-------------------|
| #14 Governance & Auditability | 15% | Finance (invoices, audits, budgets) and HR (compliance) |
| #3 Iteration Pattern | 8% | Single-pass extraction flows with no loops |
| #8 Integration Scope | 8% | Workday-native data sync and API integration |
| #13 Execution & Performance | 5% | Batch-processing invoice and sync scenarios |

### Criteria that rarely differentiate

| Criterion | % scored E or N/A | Note |
|-----------|-------------------|------|
| #6 Human-in-the-Loop | 85% E | Most flows are fully automated (neither tool tested) |
| #9 Knowledge Retrieval (RAG) | 64% N/A | Many flows don't use RAG |
| #13 Execution & Performance | 44% E | Interactive use cases where latency is acceptable for both |

---

## The Honest Take

### What this scorecard proves

1. **Flowise examples are Flowise examples.** These flows were designed to showcase Flowise capabilities. It would be surprising if many scored as Orchestration candidates. The 95% Flowise verdict reflects the selection bias of the sample, not the universe of enterprise use cases.

2. **The 2 Strong O findings are genuinely insightful.** Employee Profile Sync and Invoice Analyzer demonstrate that even Flowise practitioners sometimes reach for the LLM hammer when a simpler tool would work better. These flows would be more reliable, auditable, and performant as Orchestrations.

3. **The hybrid findings are where the real value lives.** ServiceNow HCM routing and Financial Audit Evidence represent the messy middle ground where both tools have legitimate roles. Production architectures for these would combine Flowise (classification, reasoning, content generation) with Orchestration (data access, SLA enforcement, audit trails).

### What this scorecard does NOT prove

- That Flowise is "better" than Orchestration (the sample is biased)
- That 95% of enterprise use cases should use Flowise (they shouldn't)
- That Orchestration has no role (it absolutely does for data integration, event-driven automation, and SOX-compliant processes)

### The missing Orchestration use cases

To balance this scorecard, you'd need to evaluate flows like:
- Employee data sync across HR systems
- Financial transaction posting and reconciliation
- Scheduled report generation and distribution
- Business process event handling (hire, terminate, transfer)
- API-driven record creation/updates
- Document generation from templates with structured data

These would score overwhelmingly as Strong O -- and they represent a large share of real enterprise integration work.

---

## Hybrid Architecture: The Production Answer

The most practical insight from this evaluation is the **Hybrid Pattern**:

```
[Flowise AgentFlow]                    [Workday Orchestration]
 - LLM reasoning                        - Workday API access
 - Intent classification                 - Auth & credentials
 - Content generation                    - Structured data transforms
 - Conversational UI                     - SOX-auditable execution
 - Multi-agent coordination              - Event-driven triggers
 - RAG/knowledge retrieval               - Batch processing
         |                                        |
         +---- HTTP Tools / API calls ----+
         |                                        |
    Flowise handles the                  Orchestration handles the
    "thinking" layer                     "doing" layer
```

For production Workday implementations, **both tools working together** covers more ground than either alone.

---

*Generated by the Orchestration vs Flowise Evaluation Agent*
*Context Foundry | 2026-02-17*
