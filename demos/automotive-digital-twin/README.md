# Automotive Digital Twin — Vajra concept demo

A browser-based, interactive concept prototype for the Vajra × Aelum automotive manufacturing partnership discussion.

## Run it
Open [index.html](./index.html) in any modern browser. No build step or server is required.

## Demo flow
1. Review the simulated plant twin and operational KPIs.
2. Select **Trigger quality incident** to create a fictional weld-porosity NCR.
3. Select **Run agent investigation** to simulate Quality, Production, Maintenance, Supplier and Verifier agents.
4. Review the draft 8D/CAPA and the open evidence gap.
5. Select the simulated quality-manager approval to demonstrate the human gate.
6. Reset to replay.

## What this demonstrates
- A manufacturing workflow represented as a digital-twin-style plant view.
- Cross-functional agent roles and evidence correlation.
- A draft 8D/CAPA workflow with verification and human approval.
- Explicit separation between recommendations and authorised operational decisions.

## Important limitations
This is a **front-end scripted simulation**, not a live digital twin. All plant names, metrics, incidents, records and evidence are synthetic. No MES, QMS, ERP, CMMS, PLC, sensor, supplier portal or customer environment is connected. Agent actions are deterministic browser-side scripts, not live LLM calls. No real quality record is created, approved, closed or changed.

The demo is a discussion aid and should not be represented as production-validated capability. A real pilot requires customer discovery, data access, integration engineering, security review, evaluation, validation and an agreed human-approval design.

## Next step for a live pilot
Use the [automotive solution blueprint](../../docs/03-automotive-manufacturing.md) and [90-day pilot plan](../../docs/05-90-day-pilot.md) to define one customer-specific workflow, source systems, evidence model, golden test cases, security boundaries and measurable baseline.
