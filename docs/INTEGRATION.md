# Neutral Integration Example

This document shows how an institution could exchange a public demand summary without exposing private organizational records.

## Exchange rules

1. Use an opaque `organizationRef`; never publish legal, personal, or account identifiers in a public payload.
2. Send only the fields covered by the published schema version.
3. Mark the intended sharing scope explicitly.
4. Preserve `observedAt` and provenance fields.
5. Treat the receiving party's match result as an explanation, not as an eligibility or funding decision.
6. Negotiate private details through an authenticated channel outside this public example.

## Example flow

```text
Institution A
  └─ publishes a demand-v1 public summary
       └─ Exchange validates the schema and provenance
            └─ Institutions B and C receive only the shared summary
                 └─ private collaboration begins only after consent
```

The example in [`integration-demand-share.json`](../examples/integration-demand-share.json) is synthetic. It does not contain a real organization, source URL, credential, person, or customer record.

## What this example does not define

This public reference does not define authentication, tenant authorization, consent enforcement, rate limits, audit-chain internals, or production endpoint URLs. Those controls belong to the private production platform.
