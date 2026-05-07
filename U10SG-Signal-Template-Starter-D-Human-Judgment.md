# Starter D - Human Judgment Entry

- Stack ID: U10SG
- Card ID: U10-TMPL-D
- Card Type: Signal Template
- Page ID: U10SG-Signal-Template-Starter-D-Human-Judgment
- Unit: Unit 10
- Filter Tags: unit10, signal-template, starter, human-judgment

Use this prepopulated starter by copying its content into your own page and renaming to:

`U10SG-Signal-[StudentName]-Loan-[SignalID]`

## Start Conditions

- Start Space: [Space-Lending-Officer](U10SG-Space-Lending-Officer)
- Entry Lens: Human interpretation and discretionary authority
- Branch ID: main
- Initial Trust Level: 64
- Initial Representation: score-plus-context review packet
- Temporal Condition: fresh

## Initial Space State

- Current Space State: officer review under policy and workload constraints
- Possible Decisions in This Space:
  - approve recommendation
  - deny recommendation
  - request additional documentation
- Decision Authority Map:
  - officer: recommendation choice within policy bounds
  - institution: override and escalation authority

## Transition Log

### Transition T0 (START)
Parent Transition ID (or START): START
Branch ID: main
Branch Status (active / merged / closed): active
From Space: [Space-Lending-Officer](U10SG-Space-Lending-Officer)
To Space: [Space-Decision](U10SG-Space-Decision)
Vector / Edge Transmission Description: officer judgment is transformed into formal institutional outcome messaging

#### SVD
S: Human recommendation and case notes
V: Policy validation and outcome formatting
D: Formal decision communication

#### Trust Update
Previous: 64
Change: [student fills]
New: [student fills]

#### Required Links and Research Evidence
Space Page Link: [Space-Lending-Officer](U10SG-Space-Lending-Officer)
Relevant Agent Page Link(s): [Agent-Loan-Officer](U10SG-Agent-Loan-Officer), [Agent-Lending-Institution](U10SG-Agent-Lending-Institution)
Course Material Link(s): [student fills]
Authoritative Source Link(s): [student fills]
Zotero Link(s): [student fills]
