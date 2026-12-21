# Contributing to OpenGrantAtlas

Thank you for your interest in contributing to the public technical layer of OpenGrantAtlas.

OpenGrantAtlas is building a Global Opportunity Exchange that connects:

```text
Demand → Opportunity → Coalition → Capital → Commitment → Execution → Impact
```

This repository is a public reference layer for schemas, interoperability examples, architecture concepts, and developer documentation. It is not the production platform and does not contain the private implementation.

## What you can contribute

We welcome contributions that improve the public technical ecosystem, including:

- Versioned public schemas and validation examples.
- Neutral interoperability patterns for institutions and data providers.
- Architecture documentation and lifecycle terminology.
- Synthetic examples covering different countries, currencies, sectors, and organization types.
- Developer tooling that consumes or validates the public schemas.
- Documentation improvements, diagrams, tutorials, and translations.
- Clarifications that improve the distinction between matching, eligibility, interest, commitment, execution, reported outcomes, and verified impact.

## Before you start

1. Search existing issues and pull requests to avoid duplicate work.
2. For substantial changes, open an issue first to discuss the proposed direction.
3. Keep changes focused and explain the intended user or developer benefit.
4. Do not assume that a public schema change represents a change to the private production API.
5. Use a new schema version for incompatible changes; do not silently break an existing version.

## Working with public schemas

Public schemas are versioned under `schemas/`. When proposing a schema change:

- Preserve the existing version for backward-compatible fixes.
- Create a new version for incompatible changes.
- Use stable, descriptive identifiers.
- Document required fields, lifecycle states, provenance, and limitations.
- Avoid fields that require private implementation details.
- Include at least one synthetic example.
- Explain how a consumer can validate or migrate the data.

Every public data example must make clear whether a value is observed, reported, indicative, or independently verified.

## Data and privacy requirements

All examples and documentation submitted to this repository must use synthetic data unless the contributor has clear permission to publish the material.

Never submit:

- Credentials, access tokens, private keys, or secrets.
- Customer, beneficiary, employee, or personal information.
- Private organization identifiers or internal database IDs.
- Production URLs, connection strings, or deployment configuration.
- Private source code, database migrations, authorization policies, or security controls.
- Proprietary scoring logic, internal algorithms, or commercial strategy.
- Content copied from the private OpenGrantAtlas repository.

Use clearly synthetic identifiers such as `org_public_example` and `demand_example_001`.

## Pull request guidelines

A good pull request should include:

- A clear title using an action verb, such as `Add`, `Clarify`, or `Improve`.
- A short explanation of the problem being solved.
- A description of the proposed change.
- Links to related issues or discussions.
- Updated examples or documentation where relevant.
- Validation results for JSON, schemas, links, or scripts that were changed.
- A note confirming that no private or sensitive material was included.

Keep pull requests small enough to review. Separate unrelated documentation, schema, and tooling changes into different pull requests where practical.

## Commit messages

Use concise commit messages that describe the change:

```text
Add opportunity-v1 provenance example
Clarify commitment and interest terminology
Improve integration documentation
```

## Review principles

Contributors and reviewers should prefer:

- Clear and internationally understandable terminology.
- Explicit provenance and observation timestamps.
- Backward-compatible evolution where possible.
- Honest representation of uncertainty and missing evidence.
- Privacy-preserving examples.
- Separation of public reference contracts from private production controls.

A match score is not an eligibility decision. Partner capability is not a capacity reservation. Funder interest is not a financial commitment. Reported outcomes are not independently verified impact.

## Issue templates and questions

Use issues for bugs, documentation gaps, schema proposals, and public interoperability questions. Include a minimal reproducible example when reporting a validation or tooling problem.

For private security concerns, do not open a public issue. Follow the process in [`SECURITY.md`](SECURITY.md).

## Licensing

Contributions to this repository are made under the license applicable to the submitted file and the repository's public license terms. The MIT License in this repository applies only to the public files published here. It does not grant rights to the private OpenGrantAtlas production repository, private algorithms, trademarks, customer data, or commercial materials. See [`docs/LICENSE-BOUNDARY.md`](docs/LICENSE-BOUNDARY.md).

By submitting a contribution, you confirm that you have the right to submit it and that it does not contain confidential or restricted material.

## Code of conduct

Please communicate respectfully, assume good intent, and focus on improving the public technical ecosystem. Harassment, discrimination, personal attacks, and deliberate publication of private information are not acceptable.

Thank you for helping make opportunity data more interoperable, transparent, and useful for organizations around the world.
