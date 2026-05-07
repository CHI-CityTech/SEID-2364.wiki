# Starter B - Policy and Authority Entry

- Stack ID: U10SG
- Card ID: U10-TMPL-B
- Card Type: Signal Template
- Page ID: U10SG-Signal-Template-Starter-B-Policy-Authority
- Unit: Unit 10
- Filter Tags: unit10, signal-template, starter, policy-authority

Use this prepopulated starter by copying its content into your own page and renaming to:

`U10SG-Signal-[StudentName]-Loan-[SignalID]`

## Start Conditions

- Start Space: [Space-Application-Form](U10SG-Space-Application-Form)
- Entry Lens: Policy constraints and authority design
- Branch ID: main
- Initial Trust Level: 68
- Initial Representation: structured application payload
- Temporal Condition: fresh

## Initial Space State

- Current Space State: institution-governed intake and validation layer
- Possible Decisions in This Space:
  - accept and forward
  - reject for incompleteness
  - request exception handling
- Decision Authority Map:
  - institution: schema, validation, and routing control
  - applicant: input control within allowed fields

## Transition Log

### Transition T0 (START)
Parent Transition ID (or START): START
Branch ID: main
Branch Status (active / merged / closed): active
From Space: [Space-Application-Form](U10SG-Space-Application-Form)
To Space: [Space-AI-Scoring](U10SG-Space-AI-Scoring)
Vector / Edge Transmission Description: structured fields are transformed into model-ready features under policy constraints

#### SVD
S: Structured application submission
V: Validation and feature preparation
D: Scoring-ready feature vector

#### Trust Update
Previous: 68
Change: [student fills]
New: [student fills]

#### Required Links and Research Evidence
Space Page Link: [Space-Application-Form](U10SG-Space-Application-Form)
Relevant Agent Page Link(s): [Agent-Lending-Institution](U10SG-Agent-Lending-Institution)
Course Material Link(s): [student fills]
Authoritative Source Link(s): [student fills]
Zotero Link(s): [student fills]
