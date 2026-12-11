<p align="center"><img src="media/vajra-logo.png" alt="Vajra" width="420"></p>

# Vajra × Aelum | Enterprise AI Workforce Partnership

> **Proposed positioning:** **Vajra — Enterprise AI Workforce, powered by Aelum**  
> **From AI assistance to governed AI execution.**

**Status:** Confidential discussion draft · 11 December 2026  
**Repository:** Partnership proposal, solution blueprints, pilot plan and go-to-market working material  
**Product codebase:** [AgentCollab](https://github.com/mahi80/AgentCollab) · **Product experience:** [app.vajra.ink](https://app.vajra.ink)

---

## Watch: the digital twin

### Digital twin for automotive component plants

https://github.com/user-attachments/assets/19b8e5fb-24fd-4158-884f-3b4e42168249

*1 min 31 s, with voice-over. Turn the sound on. Simulated plant. Or download the [video file](media/vajra-for-auto.mp4).*

### Digital twin for pharma quality

https://github.com/user-attachments/assets/92e05c80-e004-4123-bc25-bf222f4ccc9f

*1 min 21 s, with voice-over. Simulated plant. Or download the [video file](media/vajra-for-pharma.mp4).*

How Vajra and Aelum take this to market: [go-to-market plan](docs/12-go-to-market-vajra-aelum.md).

---

## 1. Executive proposition

Vajra is the product/platform layer: a coordinated AI workforce in which specialist agents can analyse a task, plan work, use approved tools, collaborate across roles, produce deliverables and request human approval at important control points.

Aelum is the proposed enterprise go-to-market and delivery partner: bringing customer relationships, transformation consulting, domain access, implementation capacity and change management.

Together, the parties could take governed AI execution into enterprise operations—starting with **automotive manufacturing**, expanding into **pharma manufacturing**, and using the same Vajra core across other enterprise workflows.

This repository is a proposal, not a statement that Aelum has accepted the partnership or that every industry workflow described here is already implemented or production-validated.

## 2. Why this partnership could work

| Vajra contributes | Aelum could contribute | Joint customer value |
|---|---|---|
| Multi-agent orchestration and role-based workflows | Enterprise relationships and account access | Faster path from discovery to a credible pilot |
| Tool connectivity through MCP/A2A patterns and SDKs | Consulting, process mapping and integration delivery | Solutions grounded in real operating processes |
| Human approvals, policy controls and audit-oriented execution | Enterprise governance and change management | More controlled adoption than ungoverned AI experiments |
| Reusable platform and industry workflow packs | Domain specialists and implementation teams | Repeatable deployments rather than one-off demos |
| Product roadmap and platform engineering | Customer success and expansion | A recurring software opportunity with services pull-through |

**Strategic principle:** Aelum should not need to build and maintain a new agent platform from scratch; Vajra should not need to build a large enterprise sales and delivery organisation before validating demand.

## 3. Proposed market sequence

1. **Automotive manufacturing — flagship entry:** supplier quality, non-conformance, 8D/CAPA, production loss and maintenance analysis.
2. **Pharma manufacturing — second vertical:** deviations, CAPA, change control, batch documentation and quality knowledge workflows, with strict GxP validation boundaries.
3. **Enterprise AI workforce — horizontal platform:** delivery engineering, IT operations, procurement, document workflows and business analysis.

Initial automotive prospecting geography: Faridabad–Manesar–Gurugram, followed by Pune–Chakan and other manufacturing clusters. This is a proposed territory focus, not an exclusivity commitment.

## 4. What is in this repository

| Document | Purpose |
|---|---|
| [Partnership proposal](docs/01-partnership-proposal.md) | Strategic rationale, roles, structure and the ask |
| [Product and platform overview](docs/02-vajra-platform.md) | What exists in the platform and what must be validated |
| [Automotive solution blueprint](docs/03-automotive-manufacturing.md) | Flagship use cases, workflow, data and controls |
| [Pharma solution blueprint](docs/04-pharma-manufacturing.md) | Second vertical and regulated-use boundaries |
| [90-day pilot plan](docs/05-90-day-pilot.md) | Scope, phases, owners, deliverables and success measures |
| [Roadmap](docs/06-roadmap.md) | 0–12 month product and commercial milestones |
| [Commercial model](docs/07-commercial-model.md) | Illustrative revenue sharing and pricing hypotheses |
| [Governance and risk](docs/08-governance-and-risk.md) | IP, data, security, accountability and contract topics |
| [Joint GTM playbook](docs/09-joint-go-to-market.md) | Target buyers, sales motion and pipeline process |
| [Executive pitch](docs/10-executive-pitch.md) | 10-slide meeting narrative |
| [Demo storyboard](docs/11-demo-storyboard.md) | A credible automotive demonstration sequence |
| [Automotive digital twin demo](demos/automotive-digital-twin/README.md) | Interactive scripted concept demo, synthetic data and walkthrough |
| [Go to market: Vajra and Aelum](docs/12-go-to-market-vajra-aelum.md) | Offer ladder, what's in it for Aelum and plants, first 90 days |
| [Aelum FAQ](docs/13-aelum-faq.md) | What Aelum gets, is the twin ready, how data is collected |
| [Vajra and ServiceNow](docs/14-vajra-and-servicenow.md) | How Vajra fits Aelum's ServiceNow practice: who does what, how the systems could connect, what is not built |
| [Decision log](DECISIONS.md) | Current working assumptions and decisions |
| [Open questions](OPEN-QUESTIONS.md) | Items to agree before signing or starting a pilot |

## 5. Proposed partnership structure

Start with a **90-day, non-exclusive strategic commercial alliance**, not a joint venture or equity transaction.

- Vajra retains ownership of its pre-existing platform, source code, architecture, SDKs and generic product improvements.
- Aelum leads or co-leads customer access, consulting, implementation and account relationships as agreed per opportunity.
- Customer-specific work, data access, support obligations and commercial split are defined in each statement of work (SOW).
- No equity, board rights, source-code transfer or broad exclusivity is implied.
- “Powered by Aelum” is a proposed co-brand and requires Aelum's written approval and brand guidelines.

See the [commercial model](docs/07-commercial-model.md) and [governance notes](docs/08-governance-and-risk.md). All percentages and prices are negotiation hypotheses only.

## 6. The first pilot

The recommended flagship pilot is an automotive supplier-quality workflow:

**NCR / rejection case → evidence gathering → cross-functional analysis → draft 8D/CAPA → quality-manager review → approved action tracking.**

Use historical or appropriately de-identified records first. The system should recommend and draft; authorised customer personnel retain all decisions that affect product disposition, process changes, safety or compliance.

Pilot scope and measurable outcomes are in [the 90-day plan](docs/05-90-day-pilot.md).

## 7. Important accuracy and maturity boundaries

The existing AgentCollab/Vajra repository describes platform capabilities such as multi-agent coordination, connectors, SDKs, approvals and deployment options. The product README also identifies areas where real agent CLI runs and customer-specific outcomes still need validation.

Therefore this proposal deliberately separates:

- **Existing platform foundation:** capabilities described in the current product repository.
- **Proposed industry solution:** automotive and pharma agents, integrations, data models, evaluation sets and workflows to be configured and validated.
- **Pilot targets:** desired measurements, not achieved results.
- **Commercial hypotheses:** starting points for discussion, not approved prices or commitments.

Before an enterprise deployment, validate each connector, model/tool execution path, security boundary, workload, latency, cost, recovery behaviour and customer acceptance criteria in the actual target environment.

## 8. Suggested next meeting outcome

Agree only on the next evidence-producing steps:

1. Name one executive sponsor from each side.
2. Select one automotive design-partner account and one bounded use case.
3. Confirm access to sample/historical data and a process owner.
4. Run a technical and security discovery workshop.
5. Approve a scoped pilot SOW, success baseline and commercial terms.
6. Review results before discussing scale, exclusivity or any deeper corporate structure.

---

**Confidentiality:** This repository is intended for private partnership discussion. Do not add customer names, production records, personal data, credentials, confidential Aelum material or regulated records without explicit authorisation and appropriate controls.

**Disclaimer:** This is a commercial working proposal, not legal, tax, financial or regulatory advice. Final agreements should be reviewed by qualified counsel and the customer's relevant security, quality and compliance teams.
