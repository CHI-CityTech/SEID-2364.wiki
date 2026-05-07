# Starter C - Model and Risk Entry

- Stack ID: U10SG
- Card ID: U10-TMPL-C
- Card Type: Signal Template
- Page ID: U10SG-Signal-Template-Starter-C-Model-Risk
- Unit: Unit 10
- Filter Tags: unit10, signal-template, starter, model-risk

Use this prepopulated starter by copying its content into your own page and renaming to:

`U10SG-Signal-[StudentName]-Loan-[SignalID]`

## Start Conditions

- Start Space: [Space-AI-Scoring](U10SG-Space-AI-Scoring)
- Entry Lens: Model behavior, thresholds, and risk calibration
- Branch ID: main
- Initial Trust Level: 62
- Initial Representation: model input feature set
- Temporal Condition: fresh

## Initial Space State

- Current Space State: scoring model active with threshold-based routing
- Possible Decisions in This Space:
  - automated pass to decision
  - route to human review
  - hold due to data quality concern
- Decision Authority Map:
  - institution: threshold and routing policy
  - model: score generation logic

## Transition Log

### Transition T0 (START)
Parent Transition ID (or START): START
Branch ID: main
Branch Status (active / merged / closed): active
From Space: [Space-AI-Scoring](U10SG-Space-AI-Scoring)
To Space: [Space-Lending-Officer](U10SG-Space-Lending-Officer)
Vector / Edge Transmission Description: model score and explanation artifact are routed for human interpretation

#### SVD
S: Model score output
V: Institutional routing and interpretive handoff
D: Human review packet

#### Trust Update
Previous: 62
Change: [student fills]
New: [student fills]

#### Required Links and Research Evidence
Space Page Link: [Space-AI-Scoring](U10SG-Space-AI-Scoring)
Relevant Agent Page Link(s): [Agent-AI-Model](U10SG-Agent-AI-Model), [Agent-Credit-Bureau](U10SG-Agent-Credit-Bureau)
Course Material Link(s): [student fills]
Authoritative Source Link(s): [student fills]
Zotero Link(s): [student fills]
