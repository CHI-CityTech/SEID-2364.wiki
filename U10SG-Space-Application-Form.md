# Space Card: Application Form

- Stack ID: U10SG
- Card ID: U10-SP-APPLICATION-FORM
- Card Type: Space
- Page ID: U10SG-Space-Application-Form
- Unit: Unit 10
- Filter Tags: unit10, space, application, form, institution

This space is the institutional interface where applicant context is converted into required fields.

## Space Description

Institutional interface where applicant data is encoded into required schema.

## Space Location and Components

- Space context: virtual platform interface governed by institutional policy and compliance constraints
- Core components:
	- application UI and validation logic
	- required/optional field schema
	- document upload and verification pipeline

## Accepted Signal Forms

- text fields
- dropdown categories
- numeric financial entries
- uploaded documents

## Transformation (Vector)

Context-rich applicant representation is compressed into structured fields.

## Constraints

- rigid field options
- mandatory and optional asymmetry
- user-interface friction and form assumptions

## Access

Applicant enters; institution configures form.

## Authority

Institution controls schema and validation rules.

## Observability

Medium. Applicant sees interface, not downstream feature engineering.

## Relevant Agents

- [Agent-Applicant](U10SG-Agent-Applicant)
- [Agent-Lending-Institution](U10SG-Agent-Lending-Institution)

## External Influences

- compliance requirements
- risk policy
- product design defaults

## Distortion Risks

- category forcing
- missing nuance
- input errors from ambiguity

## Possible Outputs

- structured application record
- validation error logs
- missing-value profile

## Next Spaces

- [Space-AI-Scoring](U10SG-Space-AI-Scoring)

## Decision-Based Connection Types

- Proceed: validated submission moves to [Space-AI-Scoring](U10SG-Space-AI-Scoring)
- Loop: incomplete or inconsistent fields return to [Space-Application-Form](U10SG-Space-Application-Form)
- Escalate: exception review request routes to [Space-Lending-Officer](U10SG-Space-Lending-Officer)

## Observed Patterns (Student Contributions)

Students may append short observations here with a link back to their signal transition.
