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

## Narrative Mediation Description

This Space converts prior representations into machine-readable risk judgments. Multiple signals converge here: applicant-provided data, bureau data, institutional thresholds, and model behavior. The scoring outcome is not merely a technical output; it is a mediated policy decision point that can reweight opportunities, trigger human review, or close pathways before the applicant sees why.

## Signal Layers in This Space

- Applicant signal: structured application and declared attributes
- Evaluator/institution signal: threshold policy, routing logic, risk appetite
- Compliance/audit signal: model governance logs, monitoring artifacts, and review triggers

## Space Medium Variants

- In-house model service
- Vendor API scoring service
- Batch scoring pipeline
- Hybrid scoring with manual exception flags

## Space Location and Components

- Space context: virtual-computational scoring environment plus institutional policy layer
- Core components:
	- feature pipeline and model input set
	- scoring model and threshold rules
	- score output channel and explanation artifact (if available)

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

## Baseline EDOCA Profile (Space-Level)

- Energy: Low to Moderate per case (high system energy in aggregate)
- Distortion: Moderate to High (proxy effects, data quality, model bias)
- Observability: Internally high, externally constrained
- Control: Institution and model pipeline operators
- Authority: Institutional policy with technical delegation to model logic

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

- [Space-Lending-Officer](U10SG-Space-Lending-Officer)
- [Space-Decision](U10SG-Space-Decision) for an automated path

## Decision-Based Connection Types

- Proceed (automated): score clears policy threshold and moves to [Space-Decision](U10SG-Space-Decision)
- Escalate (human review): uncertainty or policy trigger routes to [Space-Lending-Officer](U10SG-Space-Lending-Officer)
- Loop (data quality): missing or conflicting features return to [Space-Application-Form](U10SG-Space-Application-Form)

## Observed Patterns (Student Contributions)

Students may append short observations here with a link back to their signal transition.
