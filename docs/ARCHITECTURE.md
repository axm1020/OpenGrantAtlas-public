# Public Architecture Overview

## Product position

OpenGrantAtlas is designed as infrastructure for exchanging opportunities, not as a traditional grant-search directory. Its public model connects demand with opportunity formation, delivery capability, capital, execution, and evidence of impact.

## Core lifecycle

### 1. Demand

An organization documents an unmet need with scope, geography, capabilities, urgency, budget context, and supporting evidence.

### 2. Opportunity

The exchange can reference a published funding opportunity or form a generated opportunity concept from compatible needs and documented signals. Generated concepts remain hypotheses until appropriate governance and funder engagement occur.

### 3. Coalition

Organizations with complementary roles can be identified and invited. Capability discovery is separate from reservation, contracting, or procurement.

### 4. Capital and commitment

Funding interest, indicative terms, approved commitments, and disbursements are distinct lifecycle states. The public model never treats a match or expression of interest as money committed.

### 5. Execution

Execution workspaces track milestones, evidence, review decisions, and outcomes. Evidence lineage should preserve the source and the point-in-time state that was evaluated.

### 6. Impact

Reported outcomes, evaluator findings, and independently verified impact are represented as separate evidence classes.

## Trust boundaries

The production platform applies organization isolation, role-based permissions, consent-aware sharing, idempotent mutations, append-only audit records, and immutable snapshots. Those controls are described conceptually here but are intentionally not reproduced in this public layer.

## Interoperability principles

- Use stable identifiers and explicit lifecycle states.
- Preserve source provenance and observation timestamps.
- Separate discovery, eligibility, commitment, execution, and impact claims.
- Treat missing evidence as a visible limitation rather than an inferred fact.
- Support international organizations, currencies, geographies, and legal contexts without assuming one market model.

## Example integration flow

1. Submit a documented demand record.
2. Discover published opportunities and generated opportunity hypotheses.
3. Review fit explanations and unmet requirements.
4. Form a coalition through governed invitations.
5. Record funder engagement separately from commitment.
6. Track execution evidence and outcome verification.

The production API and authorization details are not included in this public reference repository.
