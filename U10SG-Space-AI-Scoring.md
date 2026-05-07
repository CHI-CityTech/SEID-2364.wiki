# Space Card: AI Scoring

- Stack ID: U10SG
- Card ID: U10-SP-AI-SCORING
- Card Type: Space
- Page ID: U10SG-Space-AI-Scoring
- Unit: Unit 10
- Filter Tags: unit10, space, ai, scoring, risk

This space is the automated scoring environment where structured application data is translated into risk estimates.

## Space Description

Automated risk estimation from structured application features.

## Accepted Signal Forms

- tabular feature vectors
- engineered variables
- bureau-derived indicators

## Transformation (Vector)

Application features are transformed into a score, rank, or risk class.

## Constraints

- model architecture and training data limits
- threshold policy
- feature availability and quality

## Access

Institutional system and model operators.

## Authority

Institution defines model use and cutoffs; model executes scoring logic.

## Observability

Variable. High internal telemetry; low external transparency.

## Relevant Agents

- [Agent-AI-Model](U10SG-Agent-AI-Model)
- [Agent-Lending-Institution](U10SG-Agent-Lending-Institution)
- [Agent-Credit-Bureau](U10SG-Agent-Credit-Bureau)

## External Influences

- historical bias in training data
- vendor constraints
- regulatory scrutiny

## Distortion Risks

- proxy discrimination
- data drift
- confidence overstatement

## Possible Outputs

- risk score
- recommendation band
- explanation artifact, if available

## Next Spaces

- [Node-Lending-Officer](U10SG-Space-Lending-Officer)
- [Node-Decision](U10SG-Space-Decision) for an automated path

## Observed Patterns (Student Contributions)

Students may append short observations here with a link back to their signal transition.
