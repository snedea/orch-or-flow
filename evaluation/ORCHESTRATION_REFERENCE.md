# Workday Orchestration Reference

## What It Is

Workday Orchestrate is a **low-code, browser-based, deterministic workflow engine** built into the Workday Cloud Platform. It enables event-driven integration and process automation across Workday and external systems.

- **Engine**: Integration Framework (Maya engine v1.4345.0, Flow version 3.3.0)
- **Adoption**: 1,300+ customers, 1.4 billion integration events processed
- **Trigger Types**: Business Process events, scheduled execution, remote API invocation
- **Runtime**: Up to 48 hours per execution

## Architecture

An orchestration is a JSON-based flow definition packaged as:
```
app_package.zip
├── appManifest.json              # App ID, reference ID, org ID
└── orchestration/
    ├── MainFlow.orchestration     # Primary flow definition
    ├── ErrorHandler.suborchestration
    └── Helper.suborchestration
```

## Node Types (from IntSys_Generator analysis)

| Node Type | Purpose |
|---|---|
| `StartIntegrationFrameworkTrigger` | Entry point, receives launch parameters |
| `EndEmptyMaya` | Flow termination |
| `CreateValues` | Variable assignment, data extraction, expressions |
| `CreateTextTemplate` | XML/text generation with variable interpolation (`{{expr}}`) |
| `SendWorkdayApiRequest` | SOAP/REST API calls with auth, retry, timeout config |
| `BranchOnConditions` | If/else conditional routing on field values |
| `ContinueOnConditions` | Assertion/guard clauses (halt if condition fails) |
| `LogToFile` | CSV logging with severity levels |
| `SendIntegrationMessage` | Integration event messages (INFO/ERROR/CRITICAL) |
| `StoreDocument` | Document storage with expiry (e.g., P30D) |
| `CallSubflow` | Invoke sub-orchestrations with parameter passing |

## Expression Language (EL)

Key functions observed:
- **Launch params**: `lp.existsAndHasValue()`, `lp.stringParam()`, `lp.referenceData()`, `lp.descriptor()`, `lp.integrationEventWid()`
- **String ops**: `.split()`, `.replace()`, `.isEmpty()`, `.escapeXml()`, `.pathEncode()`, `.toString()`
- **XML ops**: `.asXML()`, `.wrapSoapV11()`, `.beautifyXML()`, `.fragmentAtXPath()`, `.removeXmlDeclaration()`
- **Documents**: `documents.getDocumentCount()`, `documents.get(0)`
- **System**: `system.namedLogFile()`, `date.now()`, `datetime.now()`, `chars.newline()`
- **String interpolation**: `s"${expr1}${expr2}"`
- **Comparisons**: `.greaterThan()`, `.not()`, `.is2xxStatusCode()`

## Strengths

1. **Native Workday integration** -- Deep platform access to SOAP/REST APIs, business events, credentials
2. **Deterministic execution** -- Same input always produces same output, fully auditable
3. **Browser-based builder** -- No local IDE required
4. **Proven scale** -- 1.4 billion events, 48-hour runtime support
5. **Structured data mastery** -- XML/JSON transformation, SOAP envelope wrapping, XPath
6. **Error handling** -- Local + global error handlers, retry policies, integration messages
7. **Sub-orchestrations** -- Modular decomposition with parameter passing
8. **Event-driven** -- React to Workday business process events in real-time
9. **SOX-compliant** -- Deterministic, auditable, enterprise-grade governance

## Limitations

1. **No LLM/AI capabilities** -- Cannot call or reason with language models natively
2. **No RAG** -- No vector stores, embeddings, or semantic search
3. **No conversational UI** -- Background process only, no chat interface
4. **No cross-execution memory** -- State is scoped to a single run
5. **No dynamic tool selection** -- All steps are predefined at build time
6. **No streaming** -- Request/response paradigm only
7. **No content generation** -- Cannot produce natural language text
8. **No unstructured data interpretation** -- Works with fields, not free text
9. **Deterministic only** -- Cannot handle ambiguity or confidence-based routing
10. **Expression language limits** -- Powerful but not a full programming language

## Typical Use Cases

- Employee data sync (Workday to external HR systems)
- Financial transaction processing
- Integration system provisioning (as seen in IntSys_Generator)
- Business event-driven notifications
- Scheduled data exports/imports
- API-driven record creation/updates
- Document generation and storage
