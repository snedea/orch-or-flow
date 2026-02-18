# Proposal: Workday Recruiting Applicant Experience

**Date**: 2026-02-17
**Evaluated by**: Orchestration vs Flowise Evaluation Agent
**Category**: HR/HCM (Recruiting)
**Type**: Solution Proposal (not an existing flow evaluation)

---

## The Problem

Workday Recruiting's applicant experience is widely criticized across Reddit, Glassdoor, and hiring forums. The complaints are consistent and specific:

1. **Terrible resume parsing** -- The system can't reliably distinguish education from work experience, misattributes dates, and loses formatting. Candidates spend 20+ minutes correcting what the parser got wrong.
2. **No cross-tenant identity** -- Every company using Workday Recruiting requires a new account. A job seeker applying to 10 companies creates 10 separate Workday accounts with 10 separate passwords.
3. **Redundant data entry** -- Even within a single tenant, candidates re-enter the same name, address, education, and work history for every application. There is no "applicant profile" that persists.
4. **Application abandonment** -- The friction from P1-P3 is so severe that candidates abandon applications when they see the Workday logo on the career site. Companies lose top talent to competitors with simpler application flows.

These are not edge cases. They are the dominant experience for millions of external applicants.

---

## Problem Decomposition

Not every problem here is solvable with the same tool. The first step is to classify each sub-problem by what kind of solution it requires.

| # | Sub-Problem | Root Cause | Solvable Today? | Technology |
|---|------------|------------|-----------------|------------|
| P1 | Resume Parsing | Rule-based parsers fail on unstructured resumes | Yes | **Flowise AgentFlow** |
| P2 | Cross-Tenant Identity | Architectural: each tenant is isolated by design | No | **Workday Platform** (requires product investment) |
| P3 | Redundant Data Entry | No persistent applicant profile within a tenant | Partially | **Hybrid** (Flowise pre-fill + Orchestration writeback) |
| P4 | Application Abandonment | Consequence of P1 + P2 + P3 | Indirectly | Addressed by solving P1 + P3 |

### Why This Decomposition Matters

The Reddit complaints conflate four distinct problems. A naive "fix Workday Recruiting" initiative would try to solve all four with one tool and fail. The honest answer:

- **P1 is an LLM problem.** LLMs are dramatically better at parsing unstructured resumes than regex/rule-based systems. This is buildable today with Flowise.
- **P2 is a platform problem.** Cross-tenant identity requires Workday to build a federated identity layer. No amount of Flowise or Orchestration engineering can work around tenant isolation. This requires Workday product investment.
- **P3 is a hybrid problem.** Within a single tenant, an intelligent agent can pre-fill application fields from a parsed resume and persist the profile. This requires Flowise for the parsing/reasoning and Orchestration for the Workday API writeback.
- **P4 is a symptom.** Fix P1 and P3, and abandonment decreases. P2 remains a platform gap.

---

## Proposed Architecture: Intelligent Applicant Experience Agent

### Overview

A Flowise AgentFlow that acts as the applicant's front-end experience, backed by a Workday Orchestration for system-of-record writes. The agent handles the "thinking" (parsing, mapping, clarification), and the orchestration handles the "doing" (candidate creation, application submission).

```
Applicant uploads resume (chat widget on career site)
    |
    v
[1. Start] -- Form input: resume file + job requisition ID
    |
    v
[2. LLM Node: Resume Parser] -- Structured JSON output
    |   Extracts: work_history[], education[], skills[], contact{}
    |   Each field has confidence score (0.0-1.0)
    |
    v
[3. ConditionAgent: Parse Quality Gate]
    |   Routes based on overall confidence:
    |   HIGH (>0.85) --> Field Mapper
    |   MEDIUM (0.5-0.85) --> Clarification HIL
    |   LOW (<0.5) --> Manual Entry Fallback
    |
    |--- HIGH confidence path:
    |       |
    |       v
    |   [5. Agent: Field Mapper] -- ReAct, 5 iterations
    |       Maps parsed data to Workday Recruiting fields
    |       for the specific job requisition
    |       |
    |       v
    |   [6. Human Input: Application Review]
    |       Candidate sees pre-filled application
    |       Approves, edits, or rejects
    |       |
    |       v
    |   [7. HTTP Node: Submit to Orchestration]
    |       POST structured payload to Workday Orchestration API
    |       |
    |       v
    |   [8. Direct Reply] -- "Your application has been submitted"
    |
    |--- MEDIUM confidence path:
    |       |
    |       v
    |   [4. Human Input: Clarification]
    |       "Is 'MIT Media Lab' education or work experience?"
    |       "Did you work at Acme Corp from 2019-2021 or 2019-2022?"
    |       |
    |       v
    |   [5. Agent: Field Mapper] -- (same as above, now with corrections)
    |       ... continues to Review HIL and Submit
    |
    |--- LOW confidence path:
            |
            v
        [Direct Reply] -- "We couldn't parse your resume reliably.
            Please enter your information manually."
            (Falls back to standard Workday application form)
```

### Node-by-Node Specification

#### Node 1: Start
- **Type**: `startAgentflow`
- **Inputs**: Resume file (PDF/DOCX), Job Requisition ID, Candidate email
- **State initialization**: `{ resumeText: "", parsedResume: {}, confidence: 0, mappedFields: {} }`
- **Memory**: Ephemeral (single session, no cross-session persistence)

#### Node 2: Resume Parser (LLM Node)
- **Type**: `LLM`
- **Model**: Claude Sonnet 4.6 (fast, structured output)
- **Structured Output Schema**:
```json
{
  "contact": {
    "name": "string",
    "email": "string",
    "phone": "string",
    "location": "string"
  },
  "work_history": [
    {
      "company": "string",
      "title": "string",
      "start_date": "string",
      "end_date": "string | null",
      "description": "string",
      "confidence": "number"
    }
  ],
  "education": [
    {
      "institution": "string",
      "degree": "string",
      "field": "string",
      "graduation_date": "string",
      "confidence": "number"
    }
  ],
  "skills": ["string"],
  "certifications": ["string"],
  "overall_confidence": "number",
  "ambiguities": [
    {
      "field": "string",
      "issue": "string",
      "options": ["string"]
    }
  ]
}
```
- **Why LLM beats regex**: A rule-based parser sees "MIT Media Lab, 2018-2020" and can't tell if it's education or work. An LLM reads the surrounding context ("Research Assistant" vs "M.S. in Media Arts and Sciences") and classifies correctly. The `ambiguities` array captures cases where even the LLM isn't sure, routing them to human clarification.

#### Node 3: Parse Quality Gate (ConditionAgent)
- **Type**: `conditionAgentNode`
- **Routing logic**: LLM evaluates overall parse quality, not just a numeric threshold. Considers:
  - Are all required fields populated?
  - Are any confidence scores below 0.5?
  - Are there unresolved ambiguities?
  - Does the work history have logical date progression?
- **Routes**: HIGH (proceed), MEDIUM (clarify), LOW (fallback)

#### Node 4: Clarification HIL
- **Type**: `humanInputNode`
- **Behavior**: Presents specific ambiguities to the candidate as multiple-choice questions. Not "re-enter your resume" but "We found 3 items we'd like to confirm":
  - "Is MIT Media Lab (2018-2020) where you studied or worked?"
  - "Your resume mentions 'Python' -- is this a programming skill or a reference to something else?"
- **Approval path**: Corrections feed back into the parsed resume, then continue to Field Mapper
- **Rejection path**: Candidate chooses manual entry fallback

#### Node 5: Field Mapper (Agent)
- **Type**: `agentNode` (ReAct, max 5 iterations)
- **Tools**: HTTP tool to fetch job requisition field requirements from Workday
- **Task**: Map the parsed resume fields to the specific Workday Recruiting fields required for this job. Different jobs require different fields (some need certifications, some don't; some have custom questions).
- **Output**: A complete field-mapping payload ready for submission
- **State update**: Stores `mappedFields` in flow state

#### Node 6: Application Review HIL
- **Type**: `humanInputNode`
- **Behavior**: Shows the candidate their pre-filled application in a readable format. "Here's what we'll submit -- please review and approve."
- **Approval path**: Proceed to submission
- **Rejection path**: Candidate can edit specific fields, then re-approve

#### Node 7: Submit to Orchestration (HTTP)
- **Type**: `httpNode`
- **Method**: POST
- **Target**: Workday Orchestration API endpoint (remote invocation)
- **Payload**: Structured JSON with all mapped fields, candidate info, job requisition ID
- **Error handling**: Condition node checks HTTP response; 2xx proceeds, 4xx/5xx routes to error Direct Reply

#### Node 8: Confirmation (Direct Reply)
- **Type**: `directReplyNode`
- **Content**: Confirmation message with application reference number

### Workday Orchestration Backend

The Orchestration handles the system-of-record write. This is deterministic, auditable, and SOX-compliant.

```
[StartIntegrationFrameworkTrigger] -- Receives JSON payload from Flowise HTTP POST
    |
    v
[CreateValues] -- Extract candidate data, job req ID, mapped fields from payload
    |
    v
[BranchOnConditions] -- Does candidate already exist in this tenant?
    |
    |--- Existing candidate:
    |       [SendWorkdayApiRequest] -- PUT: Update candidate profile
    |
    |--- New candidate:
    |       [SendWorkdayApiRequest] -- POST: Create candidate via Recruiting API
    |
    v
[SendWorkdayApiRequest] -- POST: Submit job application for requisition
    |
    v
[StoreDocument] -- Store original resume as attachment (P30D retention)
    |
    v
[LogToFile] -- Audit log: candidate ID, job req, timestamp, source="AgentFlow"
    |
    v
[SendIntegrationMessage] -- INFO: "Application submitted via Intelligent Agent"
    |
    v
[EndEmptyMaya]
```

**Why Orchestration for this layer:**
- Native Workday SOAP/REST API access with built-in credential management
- Deterministic: same payload always produces same result
- Fully auditable integration event trail
- SOX-compliant for regulated industries
- Handles candidate create/update idempotently (check-then-act pattern)

---

## 15-Criteria Evaluation

Evaluating the **proposed Intelligent Applicant Experience Agent** (the Flowise front-end + Orchestration backend as a single solution).

| # | Criterion | Score | Rationale |
|---|-----------|-------|-----------|
| 1 | Decision Logic Type | **F** | Resume parsing requires LLM reasoning to distinguish work from education, resolve ambiguities, and assign confidence scores. The Parse Quality Gate uses a ConditionAgent, not rule-based branching. |
| 2 | Data Nature | **F** | Input is an unstructured resume (PDF/DOCX free-form text). Output is structured candidate data. This is a classic unstructured-to-structured transformation. |
| 3 | Iteration Pattern | **F** | The Field Mapper agent uses ReAct with up to 5 iterations to correctly map parsed fields to job-specific Workday fields. Not a dataset loop -- a quality-convergence loop. |
| 4 | Tool/Action Selection | **F** | The Field Mapper agent dynamically selects tools (HTTP to fetch job req fields, comparison logic) based on the specific job's requirements. Different jobs need different mapping strategies. |
| 5 | State & Memory | **F** | Flow state tracks parsed resume, confidence scores, clarification responses, and mapped fields across the multi-step pipeline. The Clarification HIL requires remembering what was already parsed. |
| 6 | Human-in-the-Loop | **F** | Two native HIL nodes: Clarification (resolve ambiguities) and Application Review (approve before submit). These are core to the value proposition, not optional. |
| 7 | Error Recovery | **F** | Parse failures route to clarification (semantic recovery), not simple retry. The agent reasons about WHAT is ambiguous and asks the candidate targeted questions. |
| 8 | Integration Scope | **O** | The end goal is writing to Workday Recruiting (candidate creation, job application submission). This is fundamentally a Workday data operation. |
| 9 | Knowledge Retrieval (RAG) | **N/A** | No RAG/vector store in this flow. Resume parsing is prompt-based, not retrieval-based. |
| 10 | Output Type | **F** | The agent generates conversational responses (clarification questions, review summaries, confirmation messages). The Orchestration generates system actions, but the user-facing output is generated text. |
| 11 | User Interface | **F** | Chat widget embedded on the career site. Candidates interact conversationally, not through a traditional form. Streaming responses via SSE. |
| 12 | Multi-Agent Coordination | **E** | Sequential pipeline (Parser -> Gate -> Mapper -> Review), not a supervisor/worker hierarchy. Could be modeled as sub-orchestrations OR as an agent pipeline. |
| 13 | Execution & Performance | **E** | Single-application processing. A few seconds of LLM thinking time is acceptable for an applicant who would otherwise spend 20+ minutes in manual entry. Not a batch/throughput scenario. |
| 14 | Governance & Auditability | **O** | The Orchestration backend provides SOX-compliant audit trails for the actual data writes. The Flowise front-end's non-determinism is acceptable because it produces a candidate-reviewed, human-approved payload before any system write. |
| 15 | Build & Maintain Complexity | **F** | Requires prompt engineering (resume parsing prompts), agent design (ReAct field mapper), and Flowise builder expertise. The Orchestration backend is standard integration work. |

---

## Tally

| Score | Count | Criteria |
|---|---|---|
| F | 10 | 1, 2, 3, 4, 5, 6, 7, 10, 11, 15 |
| O | 2 | 8, 14 |
| E | 2 | 12, 13 |
| N/A | 1 | 9 |

---

## Verdict: Strong Flowise with Orchestration Backend (Hybrid)

F=10, O=2, E=2. This is the same architectural pattern as [Document Classification & Filing](document-classification-filing-2026-02-17.md) (F=9, O=3): Flowise handles the AI reasoning layer (parsing, classification, clarification), and Orchestration handles the Workday system-of-record writes.

The critical insight: **the Orchestration backend is not optional.** Flowise has no native Workday connector. You cannot create a candidate record or submit a job application from Flowise without an Orchestration (or direct REST API calls with manual credential management). The Orchestration provides authenticated, auditable, SOX-compliant data writes that the Flowise front-end cannot.

---

## Comparison to FDM Worktag Coach

The [FDM Worktag Coach](fdm-worktag-coach-2026-02-17.md) scored F=13 -- a pure Flowise play with no Orchestration backend needed. That's because the Coach is read-only: it retrieves policy documents and generates advisory responses, never writing to Workday.

The Applicant Experience Agent is different: it **writes** to Workday (candidate creation, application submission, document storage). This write requirement is what makes the Orchestration backend non-negotiable and what gives criterion #8 (Integration Scope) and #14 (Governance) their O scores.

| Dimension | FDM Worktag Coach | Applicant Experience Agent |
|-----------|-------------------|---------------------------|
| Direction | Read-only (advisory) | Read-write (creates records) |
| Workday API | None | Candidate create, job apply, doc store |
| Orchestration needed | No | Yes (backend) |
| RAG | Yes (policy docs) | No |
| HIL | No | Yes (2 nodes) |
| Score | F=13, O=0 | F=10, O=2 |

---

## Honest Assessment

### What's Buildable Today (Single-Tenant)

Within a single Workday tenant, this solution is buildable with current Flowise AgentFlow V2 and Workday Orchestration capabilities:

- LLM-powered resume parsing with structured output (Flowise LLM node with JSON schema)
- Confidence-based routing via ConditionAgent (Flowise native)
- Human-in-the-loop clarification and review (Flowise HIL nodes)
- ReAct field mapping with tool access (Flowise Agent node)
- Workday candidate creation and application submission (Orchestration via SOAP/REST APIs)
- Document storage with retention policies (Orchestration StoreDocument)
- Full audit trail (Orchestration integration events)

**Deployment**: Flowise chat widget embedded on the company's Workday-powered career site. The Orchestration is invoked via remote API trigger.

### What Requires Workday Platform Investment

**Cross-tenant identity (P2) cannot be built with Flowise or Orchestration.** Each Workday tenant is architecturally isolated. There is no "applicant passport" that lets a candidate authenticate once and apply across companies. Building this would require:

- A federated identity service at the Workday platform level
- A shared applicant profile store outside of any single tenant
- OAuth/SAML integration across tenant boundaries
- Data sovereignty considerations (whose tenant "owns" the candidate data?)

This is a Workday product decision, not an integration engineering problem. It is the single largest source of applicant frustration and the one thing this proposal cannot address.

### Reddit Counter-Arguments

**"Just use LinkedIn Easy Apply"** -- LinkedIn Easy Apply solves P2 (one identity) and P3 (no re-entry) but creates its own problems: low-quality mass applications, recruiter spam, and loss of employer branding. The Intelligent Agent approach is complementary: it makes the Workday application path as frictionless as Easy Apply while maintaining the employer's career site experience.

**"The resume parser just needs better regex"** -- No. The reason parsers fail is that resumes are unstructured natural language documents with infinite formatting variations. Rule-based parsers have had 20 years to get this right and haven't. LLMs handle the ambiguity that regex cannot: distinguishing "MIT Media Lab" as education vs. work requires understanding context, not pattern matching.

**"Workday should just fix their UX"** -- Agreed, and P2 specifically requires Workday to act. But P1 (parsing) and P3 (data entry) are solvable today by customers using Flowise + Orchestration, without waiting for Workday's product roadmap. This proposal gives organizations a way to improve their applicant experience now.

**"AI parsing will hallucinate my work history"** -- This is why the architecture includes two HIL checkpoints. The candidate always reviews and approves the parsed data before submission. The agent never submits without human confirmation. Confidence scoring + clarification questions + human review creates a triple-check that is more reliable than the current experience of candidates correcting parser errors in tiny form fields.

---

## Risk Register

| Risk | Severity | Mitigation |
|------|----------|------------|
| LLM hallucination in resume parsing | High | Confidence scoring + Clarification HIL + Application Review HIL. Candidate always approves final data. |
| Flowise HIL bugs (known checkpoint issues) | Medium | Test thoroughly in staging. Keep manual entry fallback for LOW confidence path. |
| Workday API changes | Low | Orchestration abstracts API details. Version-pin SOAP/REST calls. |
| LLM latency (seconds per call) | Low | Acceptable trade-off: 5-10 seconds of LLM processing vs. 20+ minutes of manual re-entry. |
| Cross-tenant expectation gap | Medium | Clearly communicate that this solution improves single-tenant experience only. P2 requires Workday platform investment. |
| Memory leaks in Flowise production | Medium | Deploy with queue mode (BullMQ + Redis). Monitor pod health. Schedule restarts. |

---

## Implementation Roadmap

### Phase 1: Resume Parser MVP (4-6 weeks)
- Build Flowise AgentFlow: Start -> LLM Resume Parser -> ConditionAgent Gate -> Direct Reply
- Test with 100+ diverse resumes (different formats, industries, career levels)
- Tune structured output schema and confidence thresholds
- No Workday integration yet -- output is parsed JSON for validation

### Phase 2: Orchestration Backend (2-3 weeks)
- Build Workday Orchestration: candidate create/update, application submit, document store
- Test with known-good payloads (bypass Flowise, direct API testing)
- Validate audit trail and integration event logging

### Phase 3: Full Pipeline Integration (3-4 weeks)
- Connect Flowise HTTP node to Orchestration API endpoint
- Add Field Mapper agent with job-requisition-specific mapping
- Add both HIL nodes (Clarification + Application Review)
- End-to-end testing with real career site embedding

### Phase 4: Production Hardening (2-3 weeks)
- Load testing (concurrent applicants)
- Flowise queue mode deployment with Redis
- Monitoring and alerting (parse confidence metrics, submission success rates)
- Manual entry fallback path testing
- Security review (PII handling, data residency)

---

*Generated by the Orchestration vs Flowise Evaluation Agent*
*Context Foundry | 2026-02-17*
