# 08 · Governance, security, IP and risk framework

## Core principle

Vajra can support enterprise work only when the customer can understand who/what is acting, which data and tools are permitted, what was produced, what requires approval and how to stop or investigate execution.

This document is a design checklist, not a certification or assurance statement.

## Human authority and action tiers

| Tier | Example | Proposed control |
|---|---|---|
| 0 · Read | Search approved documents and records | User-scoped access; source traceability |
| 1 · Draft | Prepare analysis, 8D, CAPA or report draft | Human review before use |
| 2 · Reversible write | Create a draft ticket or update a non-critical field | Explicit permission, preview and approval |
| 3 · Consequential action | Close CAPA, approve supplier, release product, change process | Keep outside autonomous scope; authorised human decision in customer system |
| 4 · Safety-critical control | Machine/PLC settings, interlocks, safety systems | Out of scope for this proposal |

## Identity and access

- Use customer identity provider and least-privilege roles.
- Use managed/service identities where supported; avoid shared personal credentials.
- Scope access by tenant, plant, role, workflow and record sensitivity.
- Keep secrets in an approved secrets manager; never commit secrets to Git.
- Define connector scopes and review them periodically.
- Test cross-tenant and cross-role isolation.

## Data protection

- Customer owns its source data and customer-specific records.
- Process only data required for the agreed workflow.
- Define controller/processor roles, purposes, retention, deletion and breach notification in contract.
- No customer data used for model training or product improvement without explicit written permission.
- Use de-identified or synthetic data for demonstrations where feasible.
- Confirm model provider data handling, region, retention and subprocessors.
- Define backups, recovery, export and deletion on termination.

## Evidence, audit and observability

Capture, where appropriate:
- User, tenant, agent/workflow and task identifiers.
- Tool invocation, permission decision and approval events.
- Source record references and document versions.
- Model/provider and relevant configuration version.
- Output, reviewer edits and final disposition.
- Errors, retries, timeouts and human overrides.

Avoid logging secrets or unnecessary sensitive payloads. Agree retention and access to logs with the customer.

## IP and ownership principles

| Asset | Proposed ownership / treatment |
|---|---|
| Existing Vajra/AgentCollab source, architecture, SDKs and generic frameworks | Remain Vajra/founder pre-existing IP |
| Aelum pre-existing methods, templates and materials | Remain Aelum pre-existing IP |
| Customer data and confidential information | Remain customer-owned / governed by customer terms |
| Customer-specific configuration and deliverables | Defined in each SOW |
| Generic platform improvements | Remain Vajra IP, subject to agreed customer rights and confidentiality |
| Jointly authored reusable material | Explicitly allocate rights in writing before work begins |

No source-code transfer, broad sublicensing, reverse engineering or implied equity rights. Provide only the licenses necessary for the contracted service.

## Brand

“Vajra powered by Aelum” is proposed language only. It requires:
- Aelum written approval and brand guidelines.
- Approved logo usage and marketing claims.
- Defined scope, territory and term of brand license.
- Revocation and transition rules on termination.
- No representation that Aelum owns Vajra or that Vajra is an Aelum subsidiary unless legally agreed.

## Delivery and operational risks

| Risk | Mitigation |
|---|---|
| Poor source data/master-data mapping | Data profiling and data-quality gate before pilot |
| Unsupported AI-generated claims | Source citations, verifier, labelled test set and human review |
| Agent/tool failure or looping | Bounded retries, task budgets, timeouts, circuit breakers and manual recovery |
| Model/provider changes | Versioned configs, regression suite and fallback policy |
| Unclear accountability | RACI, approval matrix and SOW ownership |
| Unproven ROI | Baseline and like-for-like measurement |
| Security or data leakage | Least privilege, isolation tests, secret handling and approved deployment |
| Scope creep | Single workflow, change control and paid change requests |
| Partner dependency | Non-exclusive structure and customer continuity terms |

## Contract checklist

A master partner agreement and customer SOW should cover:
- Parties, scope, territory and non-exclusivity.
- Lead registration, customer ownership and conflict resolution.
- IP, licenses, feedback, derivative works and open-source obligations.
- Confidentiality, data protection and security schedules.
- Subprocessors and model-provider disclosures.
- Service levels, support, incident response and business continuity.
- Warranties, disclaimers, liability caps and indemnities.
- Fees, taxes, invoicing, collections and audit rights.
- Customer acceptance, change control and termination.
- Transition support and continuity for contracted customers.
- Brand and marketing approval.
- Dispute resolution and governing law.

Have qualified Indian commercial/IP counsel review all agreements. Customer legal, security, quality and compliance teams must approve their relevant controls.
