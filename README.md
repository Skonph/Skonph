# Hi, I'm Skon 👨‍💻
### Forward Deployed Engineer | Python, TypeScript, AWS, LLMs & AI Agents

[![Thai AI Gateway CI](https://github.com/Skonph/thai-ai-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/Skonph/thai-ai-gateway/actions/workflows/ci.yml) [![Social-Commerce AI Agent CI](https://github.com/Skonph/social-commerce-ai-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/Skonph/social-commerce-ai-agent/actions/workflows/ci.yml)

Forward Deployed Engineer & Enterprise AI Architect with **20+ years in Enterprise IT** (**MBA • AWS Solutions Architect Professional • AWS Security Specialty**), taking enterprise AI from Shadow IT pilots to secure, compliant production systems across Thailand & APAC.

- **Focus Areas:** Full-Stack AI Agents (`TypeScript` / `Next.js` + `LangGraph` HITL), Enterprise AI Security Gateways, Zero-Trust RAG (RBAC/ACL), Thailand PDPA / CCA Compliance, OpenTelemetry / Langfuse Tracing & Replay Evals, Resilient Multi-Model Ensembling, FinOps & Token Optimization
- **Contact:** [LinkedIn](https://www.linkedin.com/in/skon-phispratuang-3434a126/) • `skonph@gmail.com`

---

## Flagship AI FDE Reference Projects — The 3-Layer Stack

| | 🛡️ Control Plane: Thai Enterprise AI Security, Compliance & FinOps Gateway | 🏗️ Cloud Infra & RAG: Enterprise AI Chatbot & Zero-Trust RAG (AWS Thailand) | 🛍️ Full-Stack Agent App: Omnichannel Social-Commerce AI Agent |
|---|---|---|---|
| **Repository** | **[Skonph/thai-ai-gateway](https://github.com/Skonph/thai-ai-gateway)** • **[Release v1.3.0](https://github.com/Skonph/thai-ai-gateway/releases/tag/v1.3.0)** • **[Policy v1.0.0](https://github.com/Skonph/thai-ai-gateway/releases/tag/policy-v1.0.0)** *(Apache-2.0)* | **[Skonph/enterprise-ai-chatbot-aws-thailand](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand)** *(AWS `ap-southeast-7` MVP / MIT)* | **[Skonph/social-commerce-ai-agent](https://github.com/Skonph/social-commerce-ai-agent)** *(Next.js 15 / FastAPI / LangGraph / MIT)* |
| **Core Problem Solved** | Uncontrolled GenAI PII exposure, Thai legal liability, shared API keys & token bloat | Regulated Thailand/APAC enterprise RAG with Zero-Trust ACL isolation & destroy-friendly AWS IaC | End-to-end omnichannel AI sales & customer-service agent for Thai solo merchants (TikTok/Reels → LINE OA) eliminating LLM pricing hallucinations & PDPA leaks |
| **Data Privacy & Security** | Customizable per-entity PII engine (**Block / Full Mask / Partial Mask / Audit**) for Thai ID (mod-11), Mobile, Email, Card (Luhn), `PRIVATE_KEY_BLOCK` & Custom Regex + **MCP Tool Policy & HITL Approval Gate** + **Frontier Threat Rule Packs** (CBRN/Biosecurity & PQC/HNDL) with bidirectional chat + MCP inspection | Thai PDPA DLP redaction across prompts & retrieved RAG chunks + pre-egress prompt-injection blocking | Consumes **`thai-ai-gateway:1.1.0`** live to mask Thai ID, Mobile, Bank Account, Email & `THAI_SHIPPING_ADDRESS` before LLM/OTel spans; CRM re-hydration only on confirmed payment; multimodal Thai bank slip verification (`PAID` / `UNDERPAID` / `DUPLICATE_SLIP_REF` / `INVALID_OR_FAKE`) |
| **Thai Legal Compliance** | Bilingual **Computer Crime Act B.E. 2560** (Sec. 5–16, Sec. 15 RAG Takedowns, Sec. 26 SHA-256 90d–2y traffic logs) & **Criminal Code Sec. 112** + **Signed Compliance Evidence Reports** (7 frameworks, SHA-256/HMAC verify, JSON/MD/CSV/HTML) & **Closed-Loop Violation Remediation** (auto 730d Legal Hold, RAG quarantine, strike-based key suspension, LINE Messaging API Flex / Slack / Jira / ServiceNow / EventBridge connectors) • [OWASP LLM 2025 / NIST AI RMF / ISO 42001 / EU AI Act](https://github.com/Skonph/thai-ai-gateway/blob/main/docs/AI_GOVERNANCE_FRAMEWORK_MAPPING.md) | 100% Thailand data residency enforcement via local Thai/English ONNX embeddings inside ECS Fargate (`ap-southeast-7`) | Pre-egress Thai PDPA masking + CCA Sec. 26 audit trail via `thai-ai-gateway:1.1.0` + [AWS Bangkok (`ap-southeast-7`) Production Rollout Blueprint](https://github.com/Skonph/social-commerce-ai-agent/blob/main/docs/aws-bangkok-production-blueprint.md) (KMS CMK + S3 Object Lock WORM) |
| **Identity, FinOps & Routing** | Virtual Key brokering (`tgw_live_...`), per-User & per-OU RPM/Token/USD quotas (`429`), real-time **USD & THB** chargeback + CSV export + **AIP-C01 Domain 4 Value-Driven `model="auto"` Routing** (`balanced_value` default `perf / cost^0.65`, `max_value_per_dollar`, `min_cost`, `max_quality`), Empirical-Bayes smoothing & per-tier Pareto frontier classification | Mock Entra ID JWT persona switcher → Amazon OpenSearch `bool.filter` ACLs + Hybrid **Bedrock TH / Cloudflare Workers AI** routing | Unified omnichannel identity (`TikTok Comment/DM → 1-Tap LINE OA Handoff` single `customer_id`/`thread_id`), per-shop daily THB token caps via `thai-ai-gateway:1.1.0`, graceful `0.00 THB` deterministic fallback |
| **Optimization & Deterministic Tooling** | **5-Stage Lossless Optimizer:** ACL-scoped semantic cache, JSON minification, RAG dedup, history compression & Bedrock prompt-cache hints + **Versioned Prompt Template Registry** & **Global `enforce` Pre-Client Quality Gate** (`[1]..[K]` SHA-256 source citations, numeric fidelity, 1x Auto-Repair & `extractive_cited` fallback) | Cost-optimized destroy-friendly AWS architecture (`t3.small.search` + Fargate, **\$0/day** when torn down) | **Zero-LLM-Math `Decimal` Pricing Engine** (`THB/ml`, `THB/use`, bundles, shipping gap), grounded `[SPEC-*]`/`[REV-*]` RAG, proactive courier delay webhooks (`SORRY100` voucher) |
| **Resilience, Ensembling & Observability** | **Executive Compliance, Quality & FinOps Value SVG Dashboards (Pareto Frontier + Avoided-Cost ROI + What-If Simulator) + 10-panel Grafana JSON**, **Multi-Model Ensembling** (`consensus` / `synthesize` / `best_of` + `>= 80%` budget guard), residency-safe fallback chains & circuit breakers, `$0.00` extractive RAG degradation, Prometheus `GET /metrics` (incl. value-per-`$1` gauges) & **Closed-Loop Auto-Remediation** logged to the CCA Sec. 26 SHA-256 chain | Hybrid Bedrock (`ap-southeast-7`) + Cloudflare Workers AI routing failover, CloudWatch operational telemetry & pre-egress deterministic guardrails | Stateful **LangGraph `SqliteSaver` + `interrupt()` / `Command(resume=...)`** HITL damaged-item return workflow, **Next.js 15 / React 19 / TypeScript** split-screen Simulator + Live FDE SSE Console, **OpenTelemetry** waterfall + optional **Langfuse** export |
| **Production & Verification Pack** | **10-Tab Admin Console**, GHCR container (`ghcr.io/skonph/thai-ai-gateway:1.3.0`), K8s HPA (`2–12` replicas), [Admin Guide](https://github.com/Skonph/thai-ai-gateway/blob/main/docs/Thai-AI-Gateway-Admin-Guide.html), [32-Case UAT Workbook (.xlsx)](https://github.com/Skonph/thai-ai-gateway/blob/main/docs/Thai-AI-Gateway-Test-Procedure.xlsx), **51 Unit & Integration Tests + 68-Case Red-Team, Compliance, Quality & Value-Routing Eval Gate**, Dual-Track DevSecOps CI/CD (**CycloneDX 1.5 SBOM** & Canary `shadow -> enforce` releases) | 5 Modular Terraform Modules (77 AWS resources), [Draw.io Blueprints](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/tree/main/docs), [18-Case UAT Workbook (.xlsx)](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/blob/main/docs/Enterprise-AI-Chatbot-MVP-Test-Procedure.xlsx), [Admin Runbook](https://github.com/Skonph/enterprise-ai-chatbot-aws-thailand/blob/main/docs/Admin-Operational-Runbook.html) | 3-service Docker Compose stack (`thai-ai-gateway:1.1.0` + FastAPI + Next.js), **Unit + 12-Scenario Replay Regression Suite**, GitHub Actions CI (`pytest`, `tsc --noEmit`, `next build`, `docker compose config`), [UAT Checklist](https://github.com/Skonph/social-commerce-ai-agent/blob/main/docs/uat-checklist.md) & [AWS Bangkok Blueprint](https://github.com/Skonph/social-commerce-ai-agent/blob/main/docs/aws-bangkok-production-blueprint.md) |

### Composable 3-Repo FDE Architecture

```mermaid
flowchart LR
    APP["Skonph/social-commerce-ai-agent<br/>Next.js 15 + TypeScript • FastAPI • LangGraph HITL • OTel / Langfuse"] -->|Live PDPA Masking • THB Caps • CCA Sec. 26| GW["Skonph/thai-ai-gateway v1.3.0<br/>Security Control Plane • Value-Driven Auto-Routing • Quality Gate • 68-Case Eval Gate"]
    GW -->|Residency-Safe LLM Routing & Governance| INFRA["Skonph/enterprise-ai-chatbot-aws-thailand<br/>AWS ap-southeast-7 Multi-AZ ECS Fargate • Bedrock • OpenSearch ACLs • KMS & S3 WORM"]
```

### End-to-End AWS Thailand (`ap-southeast-7`) Enterprise Reference Blueprint
![End-to-End Enterprise AI Architecture](https://raw.githubusercontent.com/Skonph/enterprise-ai-chatbot-aws-thailand/main/docs/tab1_end_to_end_architecture.png)

---

### 🧠 Core Competencies & Specializations

* **Full-Stack AI Agent Engineering & Observability:** `TypeScript / React 19 / Next.js 15 (SSE)`, `FastAPI`, stateful **`LangGraph` `interrupt()` HITL orchestration**, zero-LLM-math `Decimal` tool calling, `OpenTelemetry` / `Langfuse` tracing, replay regression testing, and omnichannel webhook/CRM integration (TikTok, LINE OA, Thai bank slip verification).

* **AI Security, Governance & Frontier Guardrails:** Customizable PII/PDPA engines, Frontier Threat Rule Packs (CBRN/Biosecurity & PQC/HNDL), MCP HITL guardrails, signed compliance evidence reporting (SHA-256/HMAC + JSON/MD/CSV/HTML), Thailand Computer Crime Act B.E. 2560 (Sec. 5–16, Sec. 15 takedowns, Sec. 26 immutable logs), Criminal Code Sec. 112 guardrails, pre-egress injection defense, and global compliance mapping (OWASP LLM 2025, NIST AI RMF, ISO/IEC 42001, EU AI Act).
* **Zero-Trust Enterprise RAG, Pre-Client Quality Gates & Resilience:** Entra ID RBAC → database-level OpenSearch ACLs (`bool.filter`), in-region multilingual ONNX embeddings, versioned prompt template registries, pre-client `[1]..[K]` citation traceability & numeric fidelity enforcement (`Auto-Repair` + `extractive_cited` fallback), hybrid Bedrock (`ap-southeast-7`) + edge routing, parallel multi-model ensembling (`consensus`/`synthesize`/`best_of`), circuit breakers, and residency-safe graceful degradation.
* **AI FinOps, Value Routing & Token Engineering:** Virtual key brokering, User/OU budget & RPM governance, **AIP-C01 Domain 4 price-to-performance ratio measurement**, Pareto-frontier value-driven auto-routing, quality-gated USD/THB ROI showback, ACL-isolated semantic caching, lossless JSON/RAG compression, and budget-guarded ensembling.
* **Agentic AI, Closed-Loop Observability & Remediation Workflows:** Multi-agent supervisor-worker coordination, SLA-tracked violation remediation playbooks (auto Legal Hold, RAG quarantine, strike-based key suspension, LINE Messaging API / Slack / Jira / ServiceNow / EventBridge connectors), Prometheus + Grafana compliance dashboards driven by threshold alarms, and SQLite WAL IPC buses.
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
