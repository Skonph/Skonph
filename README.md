# Hi, I'm Skon 👨‍💻
### Enterprise AI Architect | AI Forward Deployed Engineer (FDE) | Autonomous Multi-Agent Systems

I design and deploy **production-grade Enterprise AI & RAG platforms**, **Autonomous Multi-Agent AI Systems**, and **Deterministic LLM Safety Guardrails** on AWS — bridging executive architecture blueprints, strict Thailand PDPA / data-residency controls, modular Terraform IaC, and hands-on container delivery.

- **Portfolio Focus:** Enterprise AI Security Gateways, Zero-Trust RAG (RBAC/ACL), Hybrid Cloud/Edge LLM Routing, AWS Landing Zones (`ap-southeast-7` Thailand & APAC)
- **Contact:** `skonph@gmail.com`

---

## Flagship AI FDE Reference Project: Enterprise AI Chatbot & RAG Governance Platform (AWS Thailand `ap-southeast-7`)

**Repository:** [Skonph/enterprise-ai-chatbot-aws-thailand](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand)

A complete **Executive Architecture Blueprint + Destroy-Friendly Terraform MVP** solving real enterprise adoption blockers in regulated APAC environments:

![End-to-End Enterprise AI Architecture](https://raw.githubusercontent.com/Skonph/enterprise-ai-chatbot-aws-thailand/main/docs/tab1_end_to_end_architecture.png)

### What This Project Proves (AI FDE & Enterprise Architecture)
- **End-to-End Customer Delivery:** Goes from editable 2-tab executive blueprints ([Draw.io](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/blob/main/docs/enterprise-ai-chatbot-architecture.drawio)) to 5 modular Terraform modules, 3 containerized FastAPI microservices on ECS Fargate, an 18-case Excel UAT workbook, and an interactive HTML Admin Operational Runbook.
- **Zero-Trust RBAC + Database-Level RAG Isolation:** Entra ID JWT claims enforce Amazon OpenSearch `bool.filter` ACLs (`hr-confidential`, `engineering`, `all-employees`) *before* retrieval context ever reaches an LLM.
- **Thailand PDPA Data Sovereignty & Context DLP:** Runs local Thai + English ONNX embeddings (`paraphrase-multilingual-MiniLM-L12-v2`) inside `ap-southeast-7` (since Titan Embeddings is unavailable natively in `ap-southeast-7`), validates 13-digit Thai National IDs via mod-11 checksum, masks PII/secrets in both prompts and retrieved RAG context, and blocks prompt injections pre-egress.
- **Hybrid Cost vs. Residency Routing:** Pins confidential/PII workloads to **Amazon Bedrock (`ap-southeast-7`)** while safely offloading verified PII-free traffic to **Cloudflare Workers AI**.

### Core Stack
`Terraform` • `Amazon Bedrock (ap-southeast-7)` • `Amazon OpenSearch Service (k-NN + BM25)` • `Amazon ECS (Fargate)` • `FastAPI` • `ONNX / FastEmbed` • `Cloudflare Workers AI` • `AWS KMS / Secrets Manager / S3 / SQS / DynamoDB`

> **Direct Artifacts:**  
> [End-to-End & VPC Blueprints](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/tree/main/docs) • [Terraform Modules (5 Modules)](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/tree/main/infra/terraform) • [18-Case Test Workbook (.xlsx)](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/blob/main/docs/Enterprise-AI-Chatbot-MVP-Test-Procedure.xlsx) • [Admin Operational Runbook (.html)](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/blob/main/docs/Admin-Operational-Runbook.html)

---

### 🧠 Core Competencies & Specializations

* **Enterprise AI & RAG Governance:** Zero-Trust OpenSearch ACL filtering, Thailand PDPA DLP masking, pre-egress prompt-injection guardrails, and hybrid Bedrock + edge LLM policy routing.
* **Agentic AI Architecture:** Multi-agent supervisor-worker coordination, context engineering, tool-calling interfaces, and structured Pydantic schema validation.
* **Deterministic Guardrails on Non-Deterministic AI:** Multi-stage pre-flight combination locks and invariant validation protecting against LLM hallucinations.
* **Autonomous Self-Healing:** Event-driven reconciliation loops, automated drift detection, orphaned process termination, and SQLite WAL IPC buses.
* **Production Reliability & Verification:** Automated pre-flight smoke testing suites, end-to-end telemetry, real-time alerting, and UAT verification workbooks.
* **Cloud & DevSecOps:** Terraform IaC, AWS ECS Fargate, Amazon Bedrock, OpenSearch, Linux daemon orchestration (`systemd`/`cron`), Docker, Kubernetes, and CI/CD pipelines.

---

### 🏗️ Featured Architecture: Autonomous Closed-Loop Execution Framework

```mermaid
graph TD
    A[Telemetry / Data Streams] --> B[Supervisor Agent]
    B --> C{Deterministic Pre-Flight Gate}
    C -->|Pass| D[Autonomous Worker Engine]
    C -->|Fail| E[Circuit Breaker / Alert]
    D --> F[Atomic Execution Layer]
    F --> G[Self-Healing Audit Daemon]
    G -->|State Drift Detected| D
    G -->|Healthy| H[WAL State Store & Telemetry]
```
