# 04 · Pharma manufacturing solution blueprint

## Role in the portfolio

Pharma manufacturing is the proposed second vertical after automotive. Reuse the Vajra platform core, but build a separate validated workflow pack, terminology, data model, access model and evaluation set.

## Initial use case: deviation and CAPA knowledge workflow

A bounded first use case is to help authorised quality personnel assemble evidence and prepare draft documentation for deviation investigation and CAPA review.

Proposed workflow:
1. User selects a deviation record.
2. Vajra retrieves approved, access-controlled source records and effective controlled documents.
3. Specialist agents organise event chronology, batch/process context, equipment history and prior related cases.
4. Verifier checks citations, document versions, missing evidence and contradictory statements.
5. Vajra drafts a structured investigation summary and proposed questions/actions.
6. Qualified QA personnel review and approve all content in the validated customer process.

## Proposed agent roles

- Deviation intake and chronology agent.
- Batch/process context agent.
- Equipment and maintenance-history agent.
- Controlled-document retrieval agent.
- CAPA history and effectiveness-check assistant.
- Supervisor/verifier for evidence, completeness and policy checks.

## Candidate workflows

- Deviation investigation evidence pack.
- CAPA history and overdue-action summarisation.
- Change-control impact research.
- SOP and controlled-document Q&A.
- Audit preparation and evidence indexing.
- Batch record exception summarisation for human review.

## GxP and validation boundaries

This is a high-control environment. The pilot must not be represented as a validated GxP system unless the customer has completed the required intended-use assessment, validation and approvals.

Before deployment, jointly determine:
- Intended use and whether the workflow is GxP-impacting.
- Applicable customer quality-system requirements and regulatory obligations.
- Validation approach, traceability and test evidence.
- Electronic records/signatures requirements where applicable.
- Audit-trail expectations, retention and time synchronisation.
- Role-based access, segregation of duties and identity controls.
- Change control for prompts, models, tools, connectors and configuration.
- Data integrity, backup, recovery and periodic review.

The AI system should not autonomously release a batch, approve a deviation/CAPA, sign a quality record, change a validated process or make a regulated disposition decision.

## Pilot data

Use synthetic or appropriately de-identified data for early prototyping. Production or regulated records require explicit customer authorisation, approved environment, data-processing terms and validation controls.

## Measures

- Time to assemble a reviewable evidence pack.
- Citation accuracy and effective-document-version accuracy.
- Completeness of chronology and evidence links.
- QA reviewer correction and rejection rates.
- Access-control and audit-trail test results.
- Validation deliverables completed against the agreed intended use.

No regulatory compliance or validation status is claimed by this proposal.
