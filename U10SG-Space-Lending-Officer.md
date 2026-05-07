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

- [Node-Decision](U10SG-Space-Decision)
- [Node-Appeal](U10SG-Space-Appeal)

## Observed Patterns (Student Contributions)

Students may append short observations here with a link back to their signal transition.
