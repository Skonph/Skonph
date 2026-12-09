# Hi, I'm Skon 👨‍💻
### Enterprise AI Architect | AI Forward Deployed Engineer (FDE) | Senior Solutions & Pre-Sales Architect

Customer-obsessed Senior Solutions Architect & Technical Pre-Sales Lead with **20+ years in Enterprise IT** (**MBA • AWS Solutions Architect Professional • AWS Security Specialty**), bridging executive AI architecture, strict Thailand/APAC regulatory compliance, FinOps economics, and hands-on Terraform/containerized delivery.

- **Focus Areas:** Enterprise AI Security Gateways, Zero-Trust RAG (RBAC/ACL), Thailand PDPA / CCA Compliance, Resilient Multi-Model Ensembling, Closed-Loop AI Observability, Hybrid Cloud/Edge LLM Routing, FinOps & Token Optimization, Autonomous Multi-Agent Systems
- **Contact:** `skonph@gmail.com`

---

## Flagship AI FDE Reference Projects (Side-by-Side)

| | 🛡️ Thai Enterprise AI Security, Compliance & FinOps Gateway | 🏗️ Enterprise AI Chatbot & Zero-Trust RAG Platform (AWS Thailand) |
|---|---|---|
| **Repository** | **[Skonph/thai-ai-gateway](https://github.com/Skonph/thai-ai-gateway)** • **[Release v1.1.0](https://github.com/Skonph/thai-ai-gateway/releases/tag/v1.1.0)** • **[Policy v1.0.0](https://github.com/Skonph/thai-ai-gateway/releases/tag/policy-v1.0.0)** *(Apache-2.0)* | **[Skonph/enterprise-ai-chatbot-aws-thailand](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand)** *(AWS `ap-southeast-7` MVP / MIT)* |
| **Core Problem Solved** | Uncontrolled GenAI PII exposure, Thai legal liability, shared API keys & token bloat | Regulated Thailand/APAC enterprise RAG with Zero-Trust ACL isolation & destroy-friendly AWS IaC |
| **Data Privacy & Security** | Customizable per-entity PII engine (**Block / Full Mask / Partial Mask / Audit**) for Thai ID (mod-11), Mobile, Email, Card (Luhn), `PRIVATE_KEY_BLOCK` & Custom Regex + **MCP Tool Policy & HITL Approval Gate** + **Frontier Threat Rule Packs** (CBRN/Biosecurity & PQC/HNDL) with bidirectional chat + MCP inspection | Thai PDPA DLP redaction across prompts & retrieved RAG chunks + pre-egress prompt-injection blocking |
| **Thai Legal Compliance** | Bilingual **Computer Crime Act B.E. 2560** (Sec. 5–16, Sec. 15 RAG Takedowns, Sec. 26 SHA-256 90d–2y traffic logs) & **Criminal Code Sec. 112** • [OWASP LLM 2025 / NIST AI RMF / ISO 42001 / EU AI Act](https://github.com/Skonph/thai-ai-gateway/blob/main/docs/AI_GOVERNANCE_FRAMEWORK_MAPPING.md) | 100% Thailand data residency enforcement via local Thai/English ONNX embeddings inside ECS Fargate (`ap-southeast-7`) |
| **Identity, FinOps & Routing** | Virtual Key brokering (`tgw_live_...`), per-User & per-OU RPM/Token/USD quotas (`429`), real-time **USD & THB** chargeback + CSV export | Mock Entra ID JWT persona switcher → Amazon OpenSearch `bool.filter` ACLs + Hybrid **Bedrock TH / Cloudflare Workers AI** routing |
| **Token Optimization** | **5-Stage Lossless Optimizer:** ACL-scoped semantic cache, JSON minification, RAG dedup, history compression & Bedrock prompt-cache hints | Cost-optimized destroy-friendly AWS architecture (`t3.small.search` + Fargate, **\$0/day** when torn down) |
| **Resilience, Ensembling & Observability** | **Multi-Model Ensembling** (`consensus` / `synthesize` / `best_of` + `>= 80%` budget guard), residency-safe fallback chains & circuit breakers, `$0.00` extractive RAG degradation, Prometheus `GET /metrics` & **Closed-Loop Auto-Remediation** logged to the CCA Sec. 26 SHA-256 chain | Hybrid Bedrock (`ap-southeast-7`) + Cloudflare Workers AI routing failover, CloudWatch operational telemetry & pre-egress deterministic guardrails |
| **Production & Verification Pack** | **7-Tab Admin Console**, GHCR container (`ghcr.io/skonph/thai-ai-gateway:1.1.0`), K8s HPA (`2–12` replicas), [Admin Guide](https://github.com/Skonph/thai-ai-gateway/blob/main/docs/Thai-AI-Gateway-Admin-Guide.html), [32-Case UAT Workbook (.xlsx)](https://github.com/Skonph/thai-ai-gateway/blob/main/docs/Thai-AI-Gateway-Test-Procedure.xlsx), **37 Unit Tests + 56-Case Red-Team & Resilience Eval Gate**, Dual-Track DevSecOps CI/CD (**CycloneDX 1.5 SBOM** & Canary `shadow -> enforce` releases) | 5 Modular Terraform Modules (77 AWS resources), [Draw.io Blueprints](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/tree/main/docs), [18-Case UAT Workbook (.xlsx)](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/blob/main/docs/Enterprise-AI-Chatbot-MVP-Test-Procedure.xlsx), [Admin Runbook](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/blob/main/docs/Admin-Operational-Runbook.html) |

### End-to-End AWS Thailand (`ap-southeast-7`) Enterprise Reference Blueprint
![End-to-End Enterprise AI Architecture](https://raw.githubusercontent.com/Skonph/enterprise-ai-chatbot-aws-thailand/main/docs/tab1_end_to_end_architecture.png)

---

### 🧠 Core Competencies & Specializations

* **AI Security, Governance & Frontier Guardrails:** Customizable PII/PDPA engines, Frontier Threat Rule Packs (CBRN/Biosecurity & PQC/HNDL), MCP HITL guardrails, Thailand Computer Crime Act B.E. 2560 (Sec. 5–16, Sec. 15 takedowns, Sec. 26 immutable logs), Criminal Code Sec. 112 guardrails, pre-egress injection defense, and global compliance mapping (OWASP LLM 2025, NIST AI RMF, ISO/IEC 42001, EU AI Act).
* **Zero-Trust Enterprise RAG, Multi-Model Ensembling & Resilience:** Entra ID RBAC → database-level OpenSearch ACLs (`bool.filter`), in-region multilingual ONNX embeddings, hybrid Bedrock (`ap-southeast-7`) + edge policy routing, parallel multi-model ensembling (`consensus`/`synthesize`/`best_of`), circuit breakers, and residency-safe graceful degradation.
* **AI FinOps & Token Engineering:** Virtual key brokering, User/OU budget & RPM governance, ACL-isolated semantic caching, lossless JSON/RAG compression, budget-guarded ensembling, and USD/THB cost attribution.
* **Agentic AI, Closed-Loop Observability & Autonomous Self-Healing:** Multi-agent supervisor-worker coordination, deterministic pre-flight guardrails, Prometheus metrics + threshold alarms driving closed-loop auto-remediation, event-driven reconciliation loops, and SQLite WAL IPC buses.
* **Cloud Architecture & DevSecOps Production Delivery:** Terraform IaC, AWS ECS Fargate, Amazon Bedrock, OpenSearch Service, Kubernetes HPA, Docker/GHCR containers, Dual-Track DevSecOps CI/CD (CycloneDX 1.5 SBOM, Canary `shadow -> enforce` gates), UAT verification workbooks, and executive stakeholder alignment.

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
