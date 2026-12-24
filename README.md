# Felipe Malta Rueda

**Full Stack Software Engineer (.NET / C# · React · Angular) | Distributed Systems & Applied AI (LLMOps)**  
Vila Velha, Brazil (Remote) · [LinkedIn](https://www.linkedin.com/in/felipe-malta-rueda-0714b321b) · [Email](mailto:felipemr2003@gmail.com) · [Anthropic Credential (Claude with Amazon Bedrock)](https://academy.claude.com/verify/c74670c5abd28ad06e00dceb65d7a288)

---

Software engineer with **5+ years** building high-volume, resilient distributed systems in production — currently at **Localiza&Co** (nationwide mobility platform) and previously at **Grupo Autoglass** (100k+ monthly active users). I bring the same production discipline — deterministic testing, observability, fault isolation, and cost governance — to applied LLM engineering.

### Featured Open Source

#### [EvalDiff](https://github.com/felipemr2003/evaldiff) — AI QA & LLM Regression Engine (`.NET 10`)
Open-source evaluation and regression engine for LLM-powered systems, built with production software engineering standards:
- **Architecture:** 4-layer Clean Architecture + Package-by-Feature (`Domain`, `Application`, `Infrastructure`, `Api`, `Cli`), modular ASP.NET Core Minimal APIs, `PostgreSQL 17`, `Result<T>` + RFC 7807 `ProblemDetails`, and Architecture Decision Records (ADRs).
- **Quality & Reliability:** Automated `xUnit` test suite with `$0`-cost `FakeLlmClient` providers, `ArchitectureTests` enforcing layer boundaries, `decimal` cost accounting, and CI/CD Release Gates via CLI.
- **Scope & Roadmap:** Multi-provider LLM evaluation (deterministic checks + binary LLM-as-a-Judge rubrics + latency/cost tracking), with documented phased evolution (`V1 -> V2 -> V3`) covering RAG evaluation, AI security, and GenAI observability.

---

### Production Engineering Highlights

- **Performance & Scale (Localiza&Co):** Reduced p95 latency of critical distributed services by **~35%** through query tuning, caching strategies, and asynchronous processing across `.NET`, `React`, `Kotlin`, `Kafka`, and `RabbitMQ`.
- **Real-Time & Resilience (Grupo Autoglass):** Replaced polling with live operational tracking via `SignalR` and asynchronous `Kafka` microservices for **100k+ monthly active users**, and cut bug triage time by **~40%** by introducing structured LLM-assisted workflows.
- **Production Operations:** End-to-end ownership of resilient partner integrations (retries, idempotency, failure isolation), `Datadog` observability (dashboards, alerts, incident troubleshooting), CI/CD, and progressive rollouts (`ConfigCat`).

---

### Core Stack

| Area | Technologies |
| :--- | :--- |
| **Backend & .NET** | `C#` · `.NET 8 / 10` · `ASP.NET Core` · `Minimal APIs` · `EF Core` · `NHibernate` · `SignalR` · `Polly` · `REST` · `SOAP` · `JWT` |
| **Frontend & Mobile** | `React` · `Angular` · `TypeScript` · `JavaScript (ES6+)` · `Android (Kotlin)` |
| **Distributed Systems & Data** | `Microservices` · `Event-Driven Architecture` · `Apache Kafka` · `RabbitMQ` · `PostgreSQL 17` · `SQL Server` · `MySQL` · `Liquibase` · `Clean Architecture` · `DDD` · `SOLID` |
| **Cloud, DevOps & Observability** | `AWS (EKS, S3, Secrets Manager, Parameter Store, Amazon Bedrock)` · `Azure` · `Docker` · `Kubernetes` · `GitHub Actions` · `ConfigCat` · `Datadog` · `Kibana` |
| **Applied AI & LLMOps** | `Microsoft.Extensions.AI` · `OpenAI` · `Anthropic Claude` · `Google Gemini` · `LLM Evals & CI/CD Release Gates` · `LLM-as-a-Judge` · `Structured Outputs` · `Tool Calling` · `AI Agents` · `MCP` · `Guardrails & FinOps` |

---

### Certifications & Education
- **Claude with Amazon Bedrock** — Anthropic *(Dec 2026 — [Verify Credential](https://academy.claude.com/verify/c74670c5abd28ad06e00dceb65d7a288))*
- **B.S. in Information Systems** — Universidade Vila Velha (UVV) *(2022 – 2026)*
