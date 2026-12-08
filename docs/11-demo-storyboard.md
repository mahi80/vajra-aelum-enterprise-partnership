# 11 · Automotive demo storyboard

## Demo objective

Show how Vajra coordinates a governed workflow—not simply that a chatbot can answer a question.

**Scenario:** A supplier component has been rejected and a quality engineer needs to prepare a first reviewable 8D evidence pack.

Use synthetic or explicitly approved historical records. Label the demo dataset and all simulated integrations.

## Demo setup

Prepare:
- One NCR record with defect description, date, part and supplier.
- Inspection result and defect code.
- A few related historical NCRs.
- Production line/shift context.
- Relevant maintenance work-order history.
- Controlled work instruction or inspection procedure.
- One deliberately missing or conflicting evidence item to demonstrate verifier behaviour.

## Walkthrough

| Step | User sees | What to explain |
|---|---|---|
| 1. Intake | Select NCR case | User and record access scope |
| 2. Plan | Supervisor decomposes request | Why separate specialist agents are used |
| 3. Retrieve | Quality, supplier, production and maintenance evidence | Source references and permission boundaries |
| 4. Correlate | Timeline and related records | Correlation is not proof of causation |
| 5. Verify | Missing/conflicting evidence flags | System should expose uncertainty |
| 6. Draft | 8D structure with linked evidence | Output is a draft, not approved root cause |
| 7. Human review | Quality manager edits and approves | Human remains accountable |
| 8. Export | Approved draft to a controlled output | No uncontrolled write-back |

## Suggested 8D output sections

- D1: Team and roles (human-confirmed).
- D2: Problem description and scope.
- D3: Containment actions for review.
- D4: Root-cause hypotheses with evidence and confidence/uncertainty.
- D5: Proposed corrective-action options.
- D6: Verification plan for human ownership.
- D7: Recurrence-prevention suggestions.
- D8: Closure checklist (not automatically closed).

## Demo safety checklist

- No real customer/supplier names unless authorised.
- No credentials or production secrets in the demo environment.
- No machine-control tools.
- No autonomous QMS closure or product disposition.
- Clearly distinguish synthetic from real records.
- Show source links and missing evidence.
- Demonstrate denial of an unauthorised action.
- Demonstrate a human approval gate.

## Demo success

The audience should understand:
1. What the workflow saves the user from doing manually.
2. How agents divide work and share evidence.
3. How the system exposes uncertainty and gaps.
4. Where human accountability remains.
5. What must be integrated and validated for a real customer.
