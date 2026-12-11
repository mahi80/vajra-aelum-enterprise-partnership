# 14 · Vajra and ServiceNow: how they fit

> Discussion draft, 11 December 2026, for Aelum's ServiceNow leads and architects. Nothing on this page is built or tested on a ServiceNow instance, and nothing is agreed with Aelum. What it says about ServiceNow and about Aelum comes from the public pages listed at the end, read on 11 December 2026. Shares are the negotiation hypotheses in the [commercial model](07-commercial-model.md).

## In one line

**ServiceNow runs the quality workflow. Vajra investigates the cause in the plant's records. Aelum sells and delivers both.**

Vajra does not replace ServiceNow, the customer's QMS or any ServiceNow application. It does one step that sits outside them today: reading lots, machines, material, inspection results and past 8Ds together, and drafting the investigation for a person to approve.

## Why this fits Aelum

| What Aelum's public pages say | What Vajra adds |
|---|---|
| A ServiceNow consulting, implementation and resale partner since 2016 ([ServiceNow partner finder][sn-aelum]) | An AI product designed to sit beside the platform Aelum already delivers. Nothing is replaced |
| A manufacturing practice whose offerings include quality inspections and CAPA ([Aelum, manufacturing][aelum-mfg]) | The investigation that comes before the CAPA: evidence, lot trace, ranked causes and a draft 8D |
| Accreditations in operational technology and in Now Assist ([ServiceNow partner finder][sn-aelum]) | A specialist agent that ServiceNow's own AI agents could call. To be tested, see below |
| A certified integrator for Ignition ([Aelum, partners][aelum-partners]) | A later route from file exports to live machine data |

## One complaint, end to end

```mermaid
flowchart TD
    C[Complaint or rejection] --> N["ServiceNow or QMS: non-conformance record"]
    N --> E["Vajra: evidence, lot trace, ranked causes"]
    P["Plant records: ERP, QMS, MES exports"] --> E
    E --> D["Vajra: draft 8D and proposed actions"]
    D --> H{Quality manager review}
    H -->|Needs changes| D
    H -->|Approved| A["ServiceNow: root cause, actions, tasks"]
    A --> O[Owners complete and close in ServiceNow]
```

- **ServiceNow** stays the system of record for the non-conformance, the root cause, the actions and their owners. Where the customer keeps these in another QMS, that QMS stays the record.
- **Vajra** supplies the evidence pack, the lots that share the cause, the ranked causes and the draft, each with its sources.
- **People** decide. Vajra does not close a CAPA, change a disposition or release product ([governance](08-governance-and-risk.md)).

ServiceNow documents an application for this workflow, Quality Issue Management. It tracks non-conformances and quality issues, and supports root-cause work and corrective and preventive actions ([ServiceNow documentation][sn-qim]). Below it is called ServiceNow's quality application.

## Three kinds of customer

| Customer | What we offer | Aelum's work |
|---|---|---|
| Runs ServiceNow with its quality application | Vajra reads the non-conformance, investigates, and writes the approved result back | Connector, configuration, rollout |
| Runs ServiceNow and handles quality elsewhere (a QMS or Excel) | Vajra starts from exports; approved actions become ServiceNow tasks | Connector, and the quality application if the customer wants it |
| Does not run ServiceNow | Vajra from exports, as in the [90-day pilot](05-90-day-pilot.md) | Implementation. ServiceNow is a later conversation, not a condition |

We assume most mid-size component plants are in the third row, so the pilot never depends on ServiceNow. Aelum's account list will show whether that is right.

## How the systems could connect

| Route | How it works | ServiceNow's side | Vajra's side today |
|---|---|---|---|
| **1. REST** | Vajra reads the case and writes the approved result, using a least-privilege service account | [Table API][sn-table] for records, [Attachment API][sn-attach] for files | No ServiceNow connector exists. The platform already holds outside actions (email, Slack, HubSpot, named web addresses) until a person approves them, and a ServiceNow write would use the same gate |
| **2. A2A** | A ServiceNow AI agent hands the investigation to Vajra and gets the result back on the same task | [Action Fabric][sn-af]: A2A, with ServiceNow as the primary or the secondary agent | The [platform guide][ac-guide] says each project can be hired over A2A (version 1.0, and it understands 0.3). Never tried with ServiceNow |
| **3. MCP** | ServiceNow's AI agents use outside tools through an MCP client; outside agents use ServiceNow actions through its MCP Server Console | [Action Fabric][sn-af]: MCP client and MCP Server Console | The platform serves its own tools to its agents over MCP. It publishes no investigation tool for ServiceNow to call |

**Proposed order:** route 1 for the first account, because it is the simplest to secure and audit. Routes 2 and 3 deserve one joint test, because they would make Vajra a specialist agent inside ServiceNow's own agent workflows.

Three points for Aelum's architects to check:

- The tables and fields of the quality application are to be mapped on an instance that has it installed. This page names none, because we have read only the public documentation.
- A ServiceNow community article on Action Fabric, written by a ServiceNow employee, gives Zurich Patch 9 or Australia Patch 2 as the minimum release for the MCP Server Console. It also says the AI Gateway does not govern A2A traffic in the current release ([article][sn-af-explained]).
- The Action Fabric page names prebuilt MCP servers for IT service management, IT operations and CMDB. It names none for quality, so a quality server would be Aelum's build.

## What the first connector would do (proposed)

| Direction | What moves | Control |
|---|---|---|
| ServiceNow to Vajra | The non-conformance or quality issue: description, part, customer, dates, attachments | Read-only, limited to the plants and record types named in the SOW |
| Vajra to ServiceNow | Investigation summary with sources, lots to hold, ranked causes, the draft 8D as an attachment, proposed actions as draft tasks | Written only after the quality manager approves in Vajra. Every write is logged |
| Never | Closing a non-conformance or CAPA, changing a disposition, releasing product | Stays with authorised people in ServiceNow |

This follows the action tiers in the [governance framework](08-governance-and-risk.md): read, draft, and reversible writes with approval. Consequential actions stay with people.

## What Aelum earns

| Stream | Aelum's share | Note |
|---|---:|---|
| Aelum's own ServiceNow licences and services | All of it | Outside the alliance split. The commercial model shares no revenue on unrelated work |
| The ServiceNow connector (custom integration) | 70% | Hypothesis. Who owns the connector code is to be agreed in writing before work starts |
| Implementation | 80% | Hypothesis |
| Vajra subscription on accounts Aelum brings and supports | 25% | Hypothesis |

Shares apply to net collected revenue, as defined in the [commercial model](07-commercial-model.md).

## Be honest about what is built

| | Status |
|---|---|
| ServiceNow connector, on any route | Not built |
| Vajra connected to a ServiceNow instance | Never done |
| ServiceNow's quality application | Read in public documentation only. We have not used it on an instance |
| A2A between Vajra and ServiceNow | Each side documents A2A. The two have not been tried together, and the protocol versions need checking |
| Vajra 8D/CAPA workflow pack | Proposed; to configure in the pilot |
| Twin, plant graph, 660 test cases | Built, on simulated data only |

## Where ServiceNow's own AI comes in

ServiceNow has AI features of its own, and its quality application may gain more. Vajra's part is narrower: the investigation across plant records that sit outside ServiceNow. Where a customer's ServiceNow already covers that step, we say so and do not sell Vajra for it.

## A joint test before any customer

1. Aelum provides a demo or developer instance, with the quality application if Aelum has access to it.
2. Vajra takes one simulated case from the twin.
3. Round trip over REST: a non-conformance is created in ServiceNow, Vajra returns the evidence and the lots to hold, a person approves, and the summary and draft actions land on the record.
4. The same case once over A2A, to see whether the two sides work together.

**Output:** a short recording, the field mapping, and a list of what did not work. The effort is to be sized together; nothing here is scheduled.

## Questions for Aelum

- Which manufacturing accounts run ServiceNow, and which of them use its quality application?
- Who leads the manufacturing and operational-technology practice, and who would architect the connector?
- Can Aelum provide an instance for the joint test?
- Would Aelum present Vajra beside ServiceNow's quality application, or lead with one of them?
- Which route does Aelum's team prefer first: REST, A2A or MCP?
- Who owns the ServiceNow-side connector code?
- Is there a plant in Aelum's Ignition work where live machine data could feed a later phase?

## Sources

Public pages read on 11 December 2026.

| Page | Used for |
|---|---|
| [ServiceNow partner finder: Aelum Consulting Pvt. Ltd.][sn-aelum] | Partner since 2016, partner types, accreditations |
| [Aelum Consulting: manufacturing][aelum-mfg] | Manufacturing offerings |
| [Aelum Consulting: partner ecosystem][aelum-partners] | ServiceNow and Ignition partnerships |
| [ServiceNow documentation: Quality issue management][sn-qim] | What ServiceNow's quality application records. Page updated 10 September 2026 |
| [ServiceNow documentation: Table API][sn-table] and [Attachment API][sn-attach] | The REST route |
| [ServiceNow: Action Fabric][sn-af] | The MCP and A2A routes |
| [Action Fabric: MCP Server, MCP Client, and A2A Explained][sn-af-explained] | Minimum releases and stated limits. ServiceNow community article, published 16 June 2026 |
| [AgentCollab guide: A2A][ac-guide] | What the Vajra platform says about A2A, MCP and approved outside actions |

[sn-aelum]: https://www.servicenow.com/partners/partner-finder/aelum-consulting-pvt-ltd.html
[aelum-mfg]: https://aelumconsulting.com/industries/manufacturing/
[aelum-partners]: https://aelumconsulting.com/partner-ecosystem/
[sn-qim]: https://www.servicenow.com/docs/r/manufacturing/mco-quality-issue-management.html
[sn-table]: https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html
[sn-attach]: https://www.servicenow.com/docs/r/api-reference/rest-apis/c_AttachmentAPI.html
[sn-af]: https://www.servicenow.com/platform/action-fabric.html
[sn-af-explained]: https://www.servicenow.com/community/now-assist-articles/action-fabric-mcp-server-mcp-client-and-a2a-explained/ta-p/3557794
[ac-guide]: https://github.com/mahi80/AgentCollab/blob/main/docs/GUIDE.md#a2a-agents-of-any-vendor-both-ways
