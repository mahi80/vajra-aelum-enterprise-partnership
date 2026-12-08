# 03 · Automotive manufacturing solution blueprint

## Positioning

**Vajra Automotive Manufacturing Intelligence** is the proposed flagship industry solution: a governed AI workforce for quality, supplier, production and maintenance knowledge workflows.

The initial target is automotive component manufacturers and Tier-1/Tier-2 suppliers. Start in the Faridabad–Manesar–Gurugram manufacturing cluster, subject to Aelum's actual account access; expand to Pune–Chakan after the first repeatable deployment.

## First wedge: supplier quality and non-conformance

### Business problem

Quality teams often need to gather evidence across disconnected QMS, ERP, MES, inspection, supplier and document systems before they can prepare a complete 8D or corrective-action review. Information is duplicated, context is fragmented and experienced engineers spend time assembling evidence.

### Proposed workflow

1. A quality engineer opens or selects an NCR / supplier rejection case.
2. Vajra retrieves only records the user is authorised to access.
3. Specialist agents assemble relevant evidence from approved sources.
4. The supervisor identifies missing evidence, conflicting records and unsupported claims.
5. Vajra drafts a structured problem statement, containment options, root-cause hypotheses and 8D/CAPA sections.
6. A quality engineer reviews, edits and approves the deliverable.
7. The approved record is exported or passed to the customer workflow through an approved integration.

```mermaid
flowchart LR
    N[NCR / supplier rejection] --> S[Vajra supervisor]
    S --> Q[Quality evidence agent]
    S --> P[Production context agent]
    S --> M[Maintenance history agent]
    S --> V[Supplier history agent]
    Q --> C[Evidence correlation and gap check]
    P --> C
    M --> C
    V --> C
    C --> D[Draft 8D / CAPA]
    D --> H[Quality manager review]
    H -->|Approved| E[Customer QMS / controlled export]
    H -->|Needs changes| D
```

## Proposed automotive agent catalogue

| Agent | Inputs | Outputs for human review |
|---|---|---|
| Quality | NCR, inspection, defect codes, customer complaints | Defect summary, evidence map, draft 8D |
| Production | Line, shift, operation, output, downtime | Production context and loss timeline |
| Maintenance | Asset history, work orders, failure codes | Relevant maintenance history and possible correlations |
| Supplier | Supplier, part, lot, delivery and incoming inspection | Supplier/lot trend and evidence summary |
| Process | Approved process sheets and work instructions | Relevant process steps and document references |
| Compliance | Customer-approved standards and controlled documents | Checklist and source references |
| Supervisor / verifier | All agent outputs | Evidence coverage, contradictions, missing data and draft recommendations |

## Candidate use cases after the first wedge

- Repeat-defect and recurring NCR analysis.
- Supplier scorecard narrative and risk review.
- 8D report preparation and evidence completeness.
- CAPA ageing and overdue-action summarisation.
- Downtime and maintenance-event investigation support.
- Shift-handover and daily plant review packs.
- Engineering change impact research.
- Audit evidence retrieval and controlled-document Q&A.

These are roadmap candidates, not committed first-pilot scope.

## Required data model (initial)

Core entities:
- Plant, production line, work centre, machine/asset.
- Part, product, supplier, customer, material lot/batch.
- NCR, defect, inspection, complaint, 8D, CAPA.
- Production order, operation, shift, downtime event.
- Maintenance work order, failure mode, spare part.
- Document, revision, approval status and effective date.

Every source record should retain its origin ID, timestamp, revision, access scope and source link where possible. Resolve master-data mismatches before drawing correlations.

## Data and integration prerequisites

| System | Initial data needed | Preferred approach |
|---|---|---|
| QMS | NCR, 8D, CAPA, inspection | Read-only API/export |
| ERP | Part, supplier, PO, lot | Approved API/view |
| MES | Line, shift, operation, output | Curated event or batch extract |
| CMMS | Asset and work-order history | Read-only API/export |
| Document system | Controlled procedures, drawings where authorised | Version-aware document connector |

A first pilot can use a controlled, de-identified historical dataset. Do not assume a prospect's systems or data formats before discovery.

## Safety and quality boundaries

- AI drafts and recommends; authorised customer personnel decide.
- No autonomous product release, scrap/rework disposition or supplier approval.
- No machine-control commands or automatic process-parameter changes.
- No safety interlock changes or bypass.
- Show source references and distinguish observed facts from hypotheses.
- Escalate insufficient, conflicting or stale evidence.
- Preserve the customer's QMS as the system of record.

## Pilot outcomes to measure

Baseline first, then compare like-for-like cases:
- Time from NCR selection to first reviewable 8D draft.
- Engineer time spent searching and assembling evidence.
- Evidence completeness and source citation coverage.
- Percentage of drafts accepted with minor edits.
- Unsupported statement / hallucination rate on a labelled test set.
- Human review time and correction categories.
- User adoption and workflow completion.
- Cost per completed case and end-to-end latency.

Targets must be agreed with the design partner after baseline measurement. Do not promise a fixed productivity percentage before measuring.

## Buyer and sponsor map

- Economic sponsor: Plant Head, COO or Head of Quality.
- Process owner: Supplier Quality / Plant Quality Head.
- Technical approver: CIO, IT Head, Enterprise Architect or OT/IT security.
- Daily users: Quality Engineers, Supplier Quality Engineers, Production and Maintenance leads.
- Governance: Quality Systems, Information Security, Legal and customer compliance teams.
