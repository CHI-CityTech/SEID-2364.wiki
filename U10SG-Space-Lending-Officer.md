# Space Card: Lending Officer

- Stack ID: U10SG
- Card ID: U10-SP-LENDING-OFFICER
- Card Type: Space
- Page ID: U10SG-Space-Lending-Officer
- Unit: Unit 10
- Filter Tags: unit10, space, lending, officer, human-review

This space is the human review environment where model outputs are interpreted and translated into case-level recommendations.

## Space Description

Human decision review combining model output and contextual judgment.

## Narrative Mediation Description

This Space is where machine output, policy constraints, and human interpretation collide. The officer does not simply receive a score; they receive a structured signal with ambiguity, institutional pressure, and accountability risk. Decisions here can either reduce distortion through contextual correction or amplify it through time pressure, bias, and uneven override practices.

## Signal Layers in This Space

- Applicant signal: application context and documented evidence
- Evaluator signal: officer interpretation, notes, and recommendation rationale
- Compliance/audit signal: exception logs, override traces, and policy adherence records

## Space Medium Variants

- Branch office review workstation
- Centralized underwriting queue
- Assisted decision dashboard
- Supervisor escalation channel

## Space Location and Components

- Space context: hybrid institutional workspace (virtual case tools plus human deliberation practices)
- Core components:
	- case dashboard with model outputs
	- officer notes and exception workflow
	- policy references and escalation path

## Accepted Signal Forms

- model score
- application summary
- notes and exceptions

## Transformation (Vector)

Model output is interpreted, weighted, and translated into a recommendation.

## Constraints

- workload pressure
- policy targets
- incomplete explanation access

## Access

Loan officers and authorized managers.

## Authority

Officer may approve, deny, or request additional documentation within policy bounds.

## Observability

Medium. Internal notes may be visible internally, limited externally.

## Baseline EDOCA Profile (Space-Level)

- Energy: Moderate to High (case interpretation and exception handling effort)
- Distortion: Moderate (automation bias and selective interpretation risk)
- Observability: Internal medium/high, external low
- Control: Officer within institutional constraints
- Authority: Shared (officer discretion under institutional policy authority)

## Relevant Agents

- [Agent-Loan-Officer](U10SG-Agent-Loan-Officer)
- [Agent-Lending-Institution](U10SG-Agent-Lending-Institution)
- [Agent-AI-Model](U10SG-Agent-AI-Model)

## External Influences

- productivity metrics
- institution risk appetite
- fairness oversight climate

## Distortion Risks

- automation bias
- selective override behavior
- inconsistent exception handling

## Possible Outputs

- approve recommendation
- deny recommendation
- conditional or pending recommendation

## Next Spaces

- [Space-Decision](U10SG-Space-Decision)
- [Space-Appeal](U10SG-Space-Appeal)

## Decision-Based Connection Types

- Proceed: officer recommendation finalizes in [Space-Decision](U10SG-Space-Decision)
- Loop: additional documentation request returns to [Space-Application-Form](U10SG-Space-Application-Form)
- Branch: contested interpretation can open an early contestation path toward [Space-Appeal](U10SG-Space-Appeal)

## Observed Patterns (Student Contributions)

Students may append short observations here with a link back to their signal transition.
