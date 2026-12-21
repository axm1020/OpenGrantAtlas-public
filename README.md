# OpenGrantAtlas Public Layer

OpenGrantAtlas is building a Global Opportunity Exchange that connects unmet needs, funding opportunities, capable partners, coalition formation, capital, commitments, execution, and impact.

This repository contains the public-facing technical layer of the project. It is intentionally limited to product concepts, interoperability examples, public schemas, and architecture explanations. The production platform, tenant isolation, authorization policies, audit implementation, private algorithms, deployment configuration, and commercial roadmap remain in the private repository.

## Opportunity lifecycle

```text
Demand → Opportunity → Coalition → Capital → Commitment → Execution → Impact
```

The platform supports two complementary paths:

- **Published funding:** official opportunities collected from permitted public sources.
- **Generated funding:** new opportunity concepts formed from documented unmet needs, partner capability signals, and funder hypotheses.

A match score is not an eligibility decision. Partner capability is not a capacity reservation. Funder interest is not a financial commitment. Reported outcomes are not independently verified impact.

## Public contents

- [Architecture overview](docs/ARCHITECTURE.md)
- [Neutral integration guide](docs/INTEGRATION.md)
- [Versioned public schemas](schemas/v1/)
- [Public opportunity lifecycle example](examples/opportunity-lifecycle.json)
- [Public demand exchange example](examples/integration-demand-share.json)
- [Contribution guidelines](CONTRIBUTING.md)
- [Public-layer license](LICENSE)
- [License boundary](docs/LICENSE-BOUNDARY.md)

## What is deliberately excluded

This repository does not contain production credentials, customer data, private migrations, row-level security policies, tenant authorization code, proprietary scoring logic, audit-chain implementation, deployment secrets, or internal commercial strategy.

## Status

The public layer is an evolving technical showcase and interoperability reference. It is not a deployable copy of the OpenGrantAtlas production platform. Public schemas use explicit version identifiers such as `demand-v1` and `opportunity-v1`; incompatible changes will use a new version rather than silently changing an existing contract.
