# Felipe Malta Rueda

**Engenheiro de Software Full Stack (.NET / C# · React · Angular) | Sistemas Distribuídos & IA Aplicada (LLMOps)**  
Vila Velha - ES (Remoto ou Híbrido) · [LinkedIn](https://www.linkedin.com/in/felipe-malta-rueda-0714b321b) · [E-mail](mailto:felipemr2003@gmail.com) · [Credencial Anthropic (Claude with Amazon Bedrock)](https://academy.claude.com/verify/c74670c5abd28ad06e00dceb65d7a288)

---

Engenheiro de software com **5+ anos de experiência** construindo sistemas distribuídos resilientes e de alto volume em produção — atualmente na **Localiza&Co** (plataforma de mobilidade em escala nacional) e anteriormente no **Grupo Autoglass** (100 mil+ usuários ativos/mês). Levo a mesma disciplina de produção — testes determinísticos, observabilidade, isolamento de falhas e governança de custos — para engenharia de IA aplicada.

### Projeto Open Source em Destaque

#### [EvalDiff](https://github.com/felipemr2003/evaldiff) — Motor de QA para IA, Avaliação de LLMs & Prevenção de Regressão (`.NET 10`, `Angular`, `PostgreSQL 17`)
Plataforma open source de engenharia de qualidade, avaliação automatizada (LLM Evals), observabilidade GenAI e bloqueio de regressões em produção para sistemas com LLMs e agentes de IA:
- **Arquitetura & Escala:** Clean Architecture em 4 camadas com Package-by-Feature (`Domain`, `Application`, `Infrastructure`, `Api`, `Cli`), ASP.NET Core Minimal APIs modulares, `PostgreSQL 17` com `pgvector`, `Result<T>` + `ProblemDetails` (RFC 7807), processamento assíncrono distribuído via Background Workers e mensageria (`Redis Streams` / `RabbitMQ`), Token-Bucket Rate Limiter (TPM/RPM), dashboard web A/B em `Angular` e ADRs.
- **Qualidade, Resiliência & FinOps:** Integração multi-provider (`Google Gemini`, `OpenAI`, `Amazon Bedrock` e `Azure OpenAI`) com políticas de resiliência `Polly` (Retry exponencial, Timeout e Circuit Breaker), suíte automatizada em `xUnit` + `ArchitectureTests` com test doubles determinísticos a custo `$0` no CI, contabilização exata de custos em `decimal` (USD/1k reqs), telemetria de latência (p50/p95) e Release Gates automatizados em CI/CD via CLI (`exit code 1` em regressão).
- **Engenharia de IA, Segurança & Observabilidade:** Pipeline híbrido combinando avaliadores determinísticos (JSON Schema, tool calling e SLA), LLM-as-a-Judge binário calibrado com rigor estatístico (`pass@k`, Cohen's Kappa), avaliação ponta a ponta de pipelines RAG (busca híbrida vetorial + Faithfulness anti-alucinação), módulo automatizado de Red Teaming (OWASP LLM Top 10 e métrica ASR), rastreamento distribuído com `OpenTelemetry` (GenAI Semantic Conventions), Trace Inspector de trajetórias de agentes e Data Flywheel.

---

### Destaques de Engenharia em Produção

- **Performance & Escala (Localiza&Co):** Reduzi em **~35% a latência p95** de serviços distribuídos críticos com tuning de queries, estratégias de cache e processamento assíncrono em `.NET`, `React`, `Kotlin`, `Kafka` e `RabbitMQ`.
- **Tempo Real & Resiliência (Grupo Autoglass):** Substituí polling por acompanhamento operacional em tempo real com `SignalR` e microsserviços assíncronos em `Kafka` para **100 mil+ usuários ativos/mês**, e reduzi em **~40% o tempo de triagem de bugs** com fluxos estruturados assistidos por LLMs.
- **Operação em Produção:** Ownership de ponta a ponta em integrações resilientes com parceiros (retries, idempotência, isolamento de falhas), observabilidade no `Datadog` (dashboards, alertas e troubleshooting de incidentes), CI/CD e rollouts progressivos (`ConfigCat`).

---

### Stack Principal

| Área | Tecnologias |
| :--- | :--- |
| **Backend & .NET** | `C#` · `.NET 8 / 10` · `ASP.NET Core` · `Minimal APIs` · `EF Core` · `NHibernate` · `SignalR` · `Polly` · `REST` · `SOAP` · `JWT` |
| **Frontend & Mobile** | `React` · `Angular` · `TypeScript` · `JavaScript (ES6+)` · `Android (Kotlin)` |
| **Sistemas Distribuídos & Dados** | `Microsserviços` · `Event-Driven Architecture` · `Apache Kafka` · `RabbitMQ` · `Redis Streams` · `PostgreSQL 17 (pgvector)` · `SQL Server` · `MySQL` · `Liquibase` · `Clean Architecture` · `DDD` · `SOLID` |
| **Cloud, DevOps & Observabilidade** | `AWS (EKS, S3, Secrets Manager, Parameter Store, Amazon Bedrock)` · `Azure (Azure OpenAI)` · `Docker` · `Kubernetes` · `GitHub Actions` · `ConfigCat` · `Datadog` · `Kibana` · `OpenTelemetry (GenAI)` |
| **IA Aplicada & LLMOps** | `Microsoft.Extensions.AI` · `OpenAI` · `Anthropic Claude` · `Google Gemini` · `LLM Evals & CI/CD Release Gates` · `LLM-as-a-Judge` · `Structured Outputs` · `Tool Calling` · `Agentes de IA` · `MCP` · `RAG` · `OWASP LLM Top 10` · `Guardrails & FinOps` |

---

### Certificações e Formação
- **Claude with Amazon Bedrock** — Anthropic *(dez/2026 — [Verificar Credencial](https://academy.claude.com/verify/c74670c5abd28ad06e00dceb65d7a288))*
- **Bacharelado em Sistemas de Informação** — Universidade Vila Velha (UVV) *(2022 – 2026)*
