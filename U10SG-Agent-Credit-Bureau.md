# Agent: Credit Bureau

- Stack ID: U10SG
- Card ID: U10-AG-CREDIT-BUREAU
- Card Type: Agent
- Page ID: U10SG-Agent-Credit-Bureau
- Unit: Unit 10
- Filter Tags: unit10, agent, credit-bureau, data, history

This agent is the external data provider that supplies standardized historical credit indicators.

## Role

External data provider supplying historical credit indicators.

## Goals

- provide standardized risk-relevant data
- maintain data reliability and market trust

## Authority

Controls data collection and correction workflows for bureau records.

## Access

Large historical credit datasets and correction systems.

## Observability

Strong record-level observability, limited visibility into lender-specific model usage.

## Constraints

- data accuracy disputes
- update latency
- legal obligations for correction handling

## Typical Effects on Signals

- normalization of applicant history
- persistence of historical errors
- baseline framing of risk before lender modeling

## Related Spaces

- [Space-AI-Scoring](U10SG-Space-AI-Scoring)

## Observed Influence Patterns (Student Contributions)

Students may append short observations here with a link back to their signal transition.
