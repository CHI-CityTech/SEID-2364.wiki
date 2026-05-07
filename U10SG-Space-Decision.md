# Space Card: Decision

- Stack ID: U10SG
- Card ID: U10-SP-DECISION
- Card Type: Space
- Page ID: U10SG-Space-Decision
- Unit: Unit 10
- Filter Tags: unit10, space, decision, outcome, communication

This space is the formal outcome communication environment where institutional judgment becomes an externally delivered decision.

## Space Description

Formal institutional outcome communication to applicant.

## Narrative Mediation Description

This Space turns internal deliberation into an externally actionable message. It is where downstream trust often rises or collapses because complex pathway history is compressed into concise outcome language. The decision signal may be legally sufficient yet experientially opaque, creating a gap between institutional confidence and applicant understanding.

## Signal Layers in This Space

- Applicant-facing signal: decision status, terms, and reason statements
- Evaluator/institution signal: finalized outcome code and policy-consistent language
- Compliance/audit signal: adverse action compliance, timestamping, and record retention

## Space Medium Variants

- Portal notification
- Email/letter communication
- In-branch verbal notification with written follow-up
- API-level decision return to intermediary systems

## Space Location and Components

- Space context: institutional communication channel bridging internal workflow and external recipient
- Core components:
	- decision code and outcome template
	- reason-language generator or policy text
	- outbound delivery channel and timestamp record

## Accepted Signal Forms

- final decision code
- summary reason statement
- terms and conditions

## Transformation (Vector)

Internal recommendation and policy logic become an externally communicated decision.

## Constraints

- legal communication requirements
- template reason language
- explainability limits

## Access

Institution sends; applicant receives.

## Authority

Institution finalizes and issues outcome.

## Observability

High for outcome, low for full process provenance.

## Baseline EDOCA Profile (Space-Level)

- Energy: Low to Moderate for delivery, high impact for recipient
- Distortion: Moderate (abstraction of causal pathway)
- Observability: Outcome visible, process lineage constrained
- Control: Institution controls message framing and timing
- Authority: Institutional and legal authority over formal outcome issuance

## Relevant Agents

- [Agent-Lending-Institution](U10SG-Agent-Lending-Institution)
- [Agent-Applicant](U10SG-Agent-Applicant)

## External Influences

- adverse action disclosure rules
- product constraints
- communication policy

## Distortion Risks

- reason abstraction hides causal chain
- ambiguous denial rationale
- trust collapse from opaque outcomes

## Possible Outputs

- approval
- denial
- conditional approval
- referral to appeal

## Next Spaces

- [Space-Appeal](U10SG-Space-Appeal)

## Decision-Based Connection Types

- Terminate: outcome is accepted and pathway closes in [Space-Decision](U10SG-Space-Decision)
- Branch: contested outcome routes to [Space-Appeal](U10SG-Space-Appeal)
- Loop: conditional outcome requiring updates returns to [Space-Application-Form](U10SG-Space-Application-Form)

## Observed Patterns (Student Contributions)

Students may append short observations here with a link back to their signal transition.
