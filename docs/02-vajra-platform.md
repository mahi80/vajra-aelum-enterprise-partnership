# 02 · Vajra platform overview

## Product thesis

Vajra is intended to be an enterprise AI workforce: a shared platform where multiple specialist agents collaborate on assigned work under policy, tool permissions and human oversight.

The product/codebase currently referenced for this proposal is [AgentCollab](https://github.com/mahi80/AgentCollab), with the hosted product experience at [app.vajra.ink](https://app.vajra.ink).

## Platform foundation described by the current product repository

The AgentCollab README describes:
- Specialist agent roles for consulting, forward-deployed engineering, building, technical review and coaching.
- Multi-agent task coordination, parallel work, task leases/heartbeats and recovery-oriented orchestration.
- Task-specific branches/worktrees, sandboxed execution, internal review workflows, GitHub pull requests and CI gates.
- MCP server/tool access and A2A agent support, with Python and JavaScript/TypeScript SDKs.
- Connectors for development, collaboration, CRM and workflow systems.
- Workspace/tenant concepts, identity-provider options and self-hosting/deployment choices.
- Model routing/fallback options and policy/approval controls.
- Document and presentation outputs and industry-oriented playbook concepts.

Treat this list as repository-described functionality. Validate the exact feature, connector, provider and deployment path needed for each customer before committing to it.

## Architecture concept

```mermaid
flowchart TD
    U[Business user / process owner] --> W[Vajra workspace]
    W --> P[Planner / supervisor]
    P --> A[Specialist agent pool]
    A --> T[Approved tools and connectors]
    T --> D[Customer systems and governed data]
    A --> V[Verifier / reviewer]
    V --> H{Approval required?}
    H -->|Yes| HITL[Authorised human approval]
    H -->|No, within policy| O[Draft / permitted result]
    HITL --> O
    O --> L[Audit events and outcome record]
```

This is a logical reference view, not a claim that every deployment has this exact topology. Customer architecture, identity, network, data residency and control requirements determine the actual design.

## Platform core versus industry packs

Keep one Vajra core and add vertical solution packs rather than creating separate products.

| Shared platform core | Automotive pack | Pharma pack |
|---|---|---|
| Orchestration and task state | NCR / 8D / CAPA workflow | Deviation / CAPA workflow |
| Agent roles and policies | Supplier and part context | Product, batch and process context |
| Tool/MCP/A2A interfaces | QMS, MES, ERP, CMMS connectors | QMS, LIMS, MES, document systems |
| Human approval and audit events | Quality and plant approval matrix | QA, validation and batch-review matrix |
| Model routing and evaluation hooks | Automotive terminology and test cases | GxP terminology and validated test cases |
| Tenant and deployment controls | Plant/supplier/site configuration | Site/product/process configuration |

Industry packs are proposed product work and must be scoped, built and validated with design partners.

## Automotive specialist roles (proposed)

- **Quality agent:** searches approved NCR, defect, inspection and complaint records; drafts issue summaries and 8D sections.
- **Production agent:** correlates downtime, line, shift and output context.
- **Maintenance agent:** summarises work orders, asset history and failure patterns.
- **Supplier agent:** compares supplier, part, lot and incoming inspection history.
- **Process agent:** organises process parameters and documented work instructions for review.
- **Compliance/document agent:** retrieves controlled procedures and applicable requirements for human review.
- **Supervisor/verifier:** checks evidence coverage, contradictions, citations and policy compliance before presenting a recommendation.

Agents should not independently release product, change machine settings, approve suppliers, close CAPA or alter safety-critical controls.

## Integration strategy

Start with read-only or curated extracts:
- QMS: NCR, complaint, 8D, CAPA and audit records.
- ERP: supplier, purchase order, material and part master.
- MES: production order, line, shift, operation and output.
- CMMS: equipment, work order, failure code and maintenance history.
- Document repository: controlled work instructions, standards and procedures.

Prefer customer-approved APIs, views or export pipelines. Use least-privilege service identities, scoped access and data minimisation. Avoid direct database access until security and ownership are approved.

## Evaluation and observability

Each industry pack needs:
- Golden task set with representative cases and expected evidence.
- Retrieval metrics such as recall@k, precision@k and MRR where retrieval is used.
- Factuality/evidence checks and citation coverage.
- Workflow completion and human correction rates.
- Latency, token/model cost, connector failure and recovery metrics.
- Role-based access, approval and audit tests.
- Regression tests across prompt, model, workflow and connector changes.

## Maturity statement

The platform repository describes a broad capability set, while also noting that real agent CLI runs and customer-specific outcome proof still require validation. Therefore, a demo should distinguish mocked/tested paths from live integrations and real executions. No industry-specific production performance is claimed in this proposal.
