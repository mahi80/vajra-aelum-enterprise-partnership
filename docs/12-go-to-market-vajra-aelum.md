# 12 · Go to market: Vajra and Aelum together

> Discussion draft. Figures are the same negotiation hypotheses as in the [commercial model](07-commercial-model.md). Nothing here is agreed with Aelum or with any customer.

## Watch first

### Digital twin for automotive component plants

https://github.com/user-attachments/assets/19b8e5fb-24fd-4158-884f-3b4e42168249

*1 min 31 s, with voice-over. Turn the sound on. Simulated plant.*

### Digital twin for pharma quality

https://github.com/user-attachments/assets/92e05c80-e004-4123-bc25-bf222f4ccc9f

*1 min 21 s, with voice-over. Simulated plant.*

Both show the Vajra digital twin. Everything in them is simulated.

## Who brings what

| | Brings | Owns |
|---|---|---|
| **Vajra** (product) | AI agents that gather evidence and draft the 8D/CAPA, with a quality-manager approval gate | Platform IP, roadmap, product support |
| **Vajra digital twin** | A 3D digital twin of the plant, a plant graph (ISA-95) with the plant's own rules, lot-to-cause trace, an intake for 8D/NCR/inspection files, 660 test cases for the agents | Twin, test sets, any data licence with AI labs |
| **Mahendra** (founder) | Product and architecture, discovery workshops, demos, the technical close | Making the agents and the twin one offer |
| **Aelum** (channel and delivery) | Plant relationships, consulting, process mapping, integration and change management | The customer relationship and delivery, as agreed per account |

**One sentence for the customer:** *Aelum brings it in, the Vajra twin shows your plant and your evidence, Vajra's agents draft the investigation, your quality manager decides.*

## What we offer an automotive firm: a ladder

| Step | What the plant gets | Price | What we ask | Who leads |
|---|---|---|---|---|
| **0. Demo** | The video, then a live twin walkthrough on a simulated fastener and moulding plant | Free | 45 minutes with the plant head and quality head | Aelum books, Mahendra demos |
| **1. Quality X-ray** (2–3 weeks) | Their last 20–30 closed complaints/8Ds read and mapped: repeat root causes, cases closed without a real cause, cost of poor quality, their own plant shown in the twin. Plus the QMS document kit (IATF 16949, ISO 9001, ISO 14001) | Free, or credited against the pilot | Exports (Excel/PDF), anonymised on their PC; 2 hours of the quality head | Mahendra builds, Aelum runs the readout |
| **2. Pilot** (90 days) | Vajra drafting 8Ds for one workflow (customer complaint or supplier rejection), with the twin showing evidence and the lots to hold | US$5,400–11,000 fixed | One process owner, read-only extracts, a baseline | Joint, per [90-day plan](05-90-day-pilot.md) |
| **3. Annual** | Platform subscription, more lines and workflows, ERP/QMS feeds | US$5,400–54,000 a year by size, plus services | Renewal | Aelum owns the account, Vajra the product |
| **Optional: data licence** | Revenue share when their anonymised closed cases are licensed to AI labs as training and evaluation data | Plant earns, does not pay | A separate, opt-in agreement | Vajra |

The free X-ray is the door opener: it costs the plant two hours and some exports, and it ends with a pilot proposal built on their own numbers.

## What's in it for the automotive firm

| Pain today | What changes |
|---|---|
| An 8D takes days of chasing records across QMS, ERP, maintenance logs and Excel | Evidence pack and draft 8D in hours; the engineer reviews instead of collects |
| Containment is a guess: hold too much (cost) or too little (escape to the OEM) | The trace shows which lots shared the cause, from lot to machine to material |
| The same root cause comes back under a new 8D number | Repeat-cause view across all past cases |
| OEM and IATF audits ask for evidence of effective corrective action | Every draft cites its records; approval and changes are logged |
| Knowledge leaves with the experienced quality engineer | Closed cases become a searchable, reusable base |
| Quality is a cost centre | Optional revenue from licensing anonymised cases |

What the plant keeps: every decision on disposition, process change, safety or the customer. The system recommends and drafts; people decide.

## What's in it for Aelum

| | Detail |
|---|---|
| A new offer for existing accounts | A governed AI workflow for plant and quality heads, without building an agent platform |
| Fits the ServiceNow practice | Vajra is designed to feed ServiceNow's quality workflow, with Aelum building the connector. Not built yet: see [Vajra and ServiceNow](14-vajra-and-servicenow.md) |
| Easy first meeting | A free X-ray and a 90-second video, not a sales deck |
| Services revenue | 80% of implementation, 70% of custom integration (hypothesis) |
| Recurring revenue | 25% of platform subscription on accounts Aelum brings and supports (hypothesis) |
| Data licence share | To agree: a finder's share of data-licence revenue on Aelum accounts |
| Moves into pharma | Same team and platform, second vertical, with GxP limits stated up front |
| Low commitment | 90-day, non-exclusive alliance; no equity, no build cost |

## What's in it for Vajra

- Distribution into plants without a sales team.
- Real cases: the agents are tested on the plant's own closed 8Ds, not only on simulated ones.
- The twin and its test sets prove the agents before the pilot.
- With consent, anonymised cases can be licensed to AI labs as training and evaluation data.

## The first 90 days of the alliance

| Weeks | Aelum | Mahendra (Vajra) | Output |
|---|---|---|---|
| 1–2 | Name a sponsor; pick 10 target plants in Faridabad–Manesar–Gurugram (fasteners, forging, machining, plating, moulding, sheet metal) | Fix the demo: twin, video, a Vajra 8D draft on one simulated case | Target list, demo ready |
| 3–6 | Book 10 demo meetings | Run demos; take X-rays for 3 plants | 3 X-rays under way |
| 7–10 | Readouts with plant heads | Map each plant's files into the intake; their plant in the twin | 3 X-ray reports |
| 11–13 | Pilot proposals and SOWs | Pilot setup for the first signed plant | 1–2 pilots signed |

**Success at day 90:** one paid pilot signed, two more in proposal, and the alliance terms confirmed.

## Pitch for the first meeting (5 minutes)

1. **Video** (90 s).
2. **Their problem:** "How many complaints and 8Ds a month? How long does one take? How often does a cause come back?"
3. **Offer:** "Give us 20–30 closed 8Ds. In three weeks you get your repeat causes, your cost of poor quality and your plant in the twin. Free."
4. **Next:** "If it shows value, a 90-day pilot on one workflow."
5. **Guardrail, said out loud:** "What you saw is simulated. Nothing leaves your plant without being anonymised, and your team makes every decision."

## Be honest about what is built

| | Status |
|---|---|
| Vajra digital twin, plant graph, 3 simulated plants, 22 faults, 660 test cases | Built, simulated data only |
| Intake for 8D, NCR, incoming inspection, warranty, defect logs, supplier CAR | Built; not yet run on a real plant's files |
| Vajra multi-agent platform (AgentCollab) | Built; agent runs on real customer work not yet validated |
| Vajra 8D/CAPA workflow pack | Proposed; to configure in the pilot |
| ERP/QMS/MES connectors | Not built; the pilot starts from exports |
| ServiceNow connector | Not built; Vajra has never been connected to a ServiceNow instance |
| Pharma intake (deviation, OOS, change control), GxP validation | Not built |
| Any customer, any AI-lab buyer | None yet |

## To agree with Aelum before the first customer meeting

1. One sponsor and one named account owner.
2. Whether the free X-ray is offered under Aelum's name, Vajra's or jointly.
3. Account registration rules for plants Mahendra already knows.
4. **Data licence:** whether anonymised cases from Aelum accounts may be offered to AI labs, with plant consent, and Aelum's share.
5. Who signs the pilot SOW and invoices.
