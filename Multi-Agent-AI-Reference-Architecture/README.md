![AI Architecture diagram](AI-Architecture-Diagram.png)

# Agentic AI System — Reference Architecture

A tool and technology reference mapped from the **Agentic AI System – Reference Architecture** diagram, centered on **LangGraph**, **Amazon Bedrock**, **LangSmith**, **LangMem**, **Composio**, **E2B**, and open-source components.

## Component & Tool Summary

| Layer | Component | Tools / Technologies | Primary Role |
| :--- | :--- | :--- | :--- |
| **1. User / Client Layer** | Web / Mobile App | Next.js, Streamlit | Frontend user interfaces |
| **1. User / Client Layer** | Chat / Voice | Chainlit, Vercel AI SDK | Conversational and voice clients |
| **1. User / Client Layer** | API / SDK | FastAPI, LangChain SDK | Programmatic access and client SDKs |
| **1. User / Client Layer** | Enterprise Systems | REST, gRPC | Internal and external service interfaces |
| **2. Orchestration / Control Plane** | Orchestrator / Workflow Engine | LangGraph (StateGraph, Planner, Router, Checkpointer) | Graph-based agent coordination and state flow |
| **2. Orchestration / Control Plane** | Task Decomposition | LangGraph Nodes | Breaking requests into executable steps |
| **2. Orchestration / Control Plane** | Agent Selection | LangGraph Router | Routing tasks to specialized agents |
| **2. Orchestration / Control Plane** | Plan & Execution Manager | LangGraph StateGraph | Managing multi-step execution state |
| **2. Orchestration / Control Plane** | State & Context Manager | LangGraph Checkpointer | Persisting checkpoints and execution context |
| **2. Orchestration / Control Plane** | Guardrails & Policy | LangGraph Interceptors, Llama Guard | Runtime policy enforcement and safety checks |
| **3. Agent Layer (Specialized Agents)** | Research Agent | LangGraph, Tavily | Search and information synthesis |
| **3. Agent Layer (Specialized Agents)** | Reasoning Agent | LangGraph, Amazon Bedrock (Claude, Llama) | Planning and decision-making |
| **3. Agent Layer (Specialized Agents)** | Action Agent | LangGraph, Composio, E2B | Executing external actions and tools |
| **3. Agent Layer (Specialized Agents)** | Data Agent | LangGraph, DuckDB, Pandas | Querying and processing structured data |
| **3. Agent Layer (Specialized Agents)** | Communication Agent | LangGraph, Composio (Slack, Email) | Messaging and notifications |
| **3. Agent Layer (Specialized Agents)** | Custom Agents | LangGraph, Amazon Bedrock | Domain-specific extension agents |
| **4. Tools & Integrations Layer** | Web Search | Tavily, DuckDuckGo | Live web retrieval |
| **4. Tools & Integrations Layer** | APIs | Composio (Slack, GitHub, 100+ tools) | Third-party SaaS integrations |
| **4. Tools & Integrations Layer** | Code Execution | E2B Sandbox (Python Runtime) | Isolated code execution |
| **4. Tools & Integrations Layer** | Databases | PostgreSQL, Supabase | Transactional and application data |
| **4. Tools & Integrations Layer** | File / Doc Processing | Unstructured, LlamaIndex | Document parsing and indexing |
| **4. Tools & Integrations Layer** | Other Services | Composio Hub | Additional connector catalog |
| **5. Memory & Knowledge Layer** | Short-term Memory (Context) | LangMem, LangGraph Checkpoint | Active turn and session context |
| **5. Memory & Knowledge Layer** | Long-term Memory (Vector DB) | LangMem, Qdrant, Chroma | Persistent semantic memory |
| **5. Memory & Knowledge Layer** | Knowledge Base (Docs) | LlamaIndex, PostgreSQL | Grounded reference documents |
| **5. Memory & Knowledge Layer** | Episodic / Event Store | LangMem Episodic Store | Historical interaction and event records |
| **5. Memory & Knowledge Layer** | User / Org Profile Store | LangMem, PostgreSQL | User and organization preferences |
| **6. Monitoring & Observability** | Tracing & Logging | LangSmith Tracing | End-to-end execution traces |
| **6. Monitoring & Observability** | Metrics & Dashboards | LangSmith Analytics, Prometheus | Latency, token, and runtime metrics |
| **6. Monitoring & Observability** | Alerts & Notifications | LangSmith Alerts, Slack, PagerDuty | Incident and anomaly alerting |
| **6. Monitoring & Observability** | Audit & Compliance | LangSmith Run History, OpenTelemetry | Telemetry export and run audits |
| **7. Reliability & Failure Management** | Error Detection | LangGraph Try-Except, LangSmith | Catching runtime and model faults |
| **7. Reliability & Failure Management** | Retry & Backoff | LangGraph Native Retry | Transient failure recovery |
| **7. Reliability & Failure Management** | Fallback / Alternative Agents | LangGraph Conditional Routing | Degraded or alternate execution paths |
| **7. Reliability & Failure Management** | Human-in-the-loop | LangGraph Human Interrupts | Approval gates for sensitive actions |
| **7. Reliability & Failure Management** | Circuit Breaker | LangGraph State Checkpoints | Containing cascading failures |
| **8. Governance & Security** | Authentication & Authorization | Keycloak, AWS IAM | Identity and access control |
| **8. Governance & Security** | Data Privacy & PII Protection | Microsoft Presidio | Redaction and sensitive data handling |
| **8. Governance & Security** | Policy Enforcement | Open Policy Agent (OPA) | Declarative authorization and rules |
| **8. Governance & Security** | Model & Prompt Guardrails | Llama Guard, NeMo Guardrails | Input/output safety filtering |
| **8. Governance & Security** | Compliance & Audit | LangSmith Audit Logs | Governance evidence and review trails |
| **9. Foundation / Infrastructure Layer** | LLM Providers | Amazon Bedrock, AWS / Mistral ecosystems (Claude, Llama, Titan, Mistral) | Base foundation models |
| **9. Foundation / Infrastructure Layer** | Model Gateway | Amazon Bedrock, LiteLLM | Unified routing and model abstraction |
| **9. Foundation / Infrastructure Layer** | Vector DB | Qdrant, Chroma, pgvector | Embeddings storage and similarity search |
| **9. Foundation / Infrastructure Layer** | Data Storage | MinIO, PostgreSQL, AWS S3 | Object and relational persistence |
| **9. Foundation / Infrastructure Layer** | Queue / Event Bus | Apache Kafka, Redis | Asynchronous messaging and streams |
| **9. Foundation / Infrastructure Layer** | Cache | Redis | Low-latency caching |
| **9. Foundation / Infrastructure Layer** | Secrets Manager | HashiCorp Vault, AWS Secrets Manager | Credential and key management |
| **9. Foundation / Infrastructure Layer** | CI/CD & Deployment | Docker, Kubernetes (K8s), GitHub Actions | Containerization, orchestration, and pipelines |
| **External Systems** | CRM | Salesforce, HubSpot | Customer relationship records |
| **External Systems** | ERP | SAP, Odoo | Enterprise resource planning |
| **External Systems** | Ticketing | Jira, GitHub | Issue and work tracking |
| **External Systems** | Payment / Billing | Stripe | Billing and payment workflows |
| **External Systems** | Other SaaS | Slack, Google Workspace (via Composio) | Team collaboration tools |