# 13 · Aelum FAQ: value, the digital twin and data collection

> Answers for the first conversations with Aelum. Honest about what is built. Figures are negotiation hypotheses from the [commercial model](07-commercial-model.md).

## What Aelum gets, in one line

**A ready-made AI offer for its plant clients, plus a free first meeting that leads to a paid pilot. Aelum builds nothing and puts in no money, and earns on services and subscriptions.**

| For Aelum | Why it matters |
|---|---|
| New AI offer, no build cost | No need to hire an AI team or build a platform |
| Easy door opener | Free Quality X-ray and a 90-second video, not a sales pitch |
| Services revenue | About 80% of implementation, about 70% of integrations (to negotiate) |
| Recurring revenue | About 25% of subscriptions on accounts Aelum brings |
| Bigger accounts | Moves Aelum from IT projects into plant operations and quality heads |
| Pharma later | Same platform, second vertical |
| Low risk | 90 days, non-exclusive, no equity |

## "Do you have a digital twin ready?"

**Answer:** "Yes, a working twin of three simulated plants: fasteners, plastic moulding and pharma tablets. It is not connected to a real plant yet. That is what the pilot does: we put the client's plant into it from their own records."

| Ready now | Not yet |
|---|---|
| 3D twin of 3 simulated plants | Any real plant connected |
| Trace from a complaint to its cause to the lots to hold | Live data from machines (MES, sensors) |
| Plant model in ISA-95 with the plant's own rules | The plant's real layout: the twin is not built from CAD |
| Videos and a live demo | The AI copilot that drafts the 8D, as a configured workflow |
| 660 test cases for the AI | A customer reference |

**Effort to put a real plant in:** about 1–2 weeks from the plant's exports. It is a twin of the process and its quality records, not a CAD or physics model.

Demo videos: see the [README](../README.md#watch-the-digital-twin).

## "How do you collect data?"

**Answer:** "We start from exports, not integrations. No IT project in the first three months."

| Stage | How | Client's effort |
|---|---|---|
| **1. Quality X-ray** (weeks 1–3) | The plant shares 20–30 closed 8Ds and complaints, rejection registers and the control plan, as Excel or PDF. The intake tool removes customer names and part numbers on the plant's own PC | 2 hours from the quality head |
| **2. Pilot** (90 days) | Weekly read-only exports from ERP and QMS: lots, rejects, maintenance | One process owner |
| **3. Production** | Read-only feeds from SAP, QMS and MES through APIs or nightly extracts | One service account; Aelum's integration team |

**Rules to say up front:**
- The data stays the client's.
- Nothing leaves the plant without being anonymised.
- The AI drafts; the plant's quality manager decides.
- Any reuse of data for AI labs needs a separate, opt-in agreement.

## What Aelum may ask next

| Question | Answer |
|---|---|
| "Any customer reference?" | "Not yet. You would be part of the first one." |
| "Who builds the integrations?" | "Aelum's team, with our specifications. That is Aelum's services revenue." |
| "How does this fit our ServiceNow work?" | "ServiceNow runs the workflow, Vajra does the investigation, and your team builds the connector. Nothing is connected yet." See [Vajra and ServiceNow](14-vajra-and-servicenow.md). |
| "Can it run on-premises?" | "The pilot runs on exports. The deployment model is agreed per client." |
| "What do you need from us?" | "A sponsor, 10 target plants, 3 demo meetings in the first month." |

## Words to avoid

Do not call it "live", "validated" or "proven at a client". Say: **"Built and working on simulated plants; the pilot puts your client's plant in."**
