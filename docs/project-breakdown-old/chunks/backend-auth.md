<!-- project-breakdown: {"id":"backend-auth","prerequisites":["api-contract","backend-foundation"]} -->
# Backend authentication and sessions

Boundary approved in D-031. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

Custom backend registration, sign-in, logout, and JWT refresh support the
agreed email/password accounts.

## Scope

In: open registration and the agreed account/session behavior within Supabase
custom server-side functions. Out: Supabase Auth, email verification, password
recovery implementation, and separate authentication-server hosting.

## Deliverables

Verifiable account/session behavior matching the agreed contract.

## Completion criteria

The agreed registration, sign-in, logout, and token-refresh behavior can be
verified against the contract. Password recovery remains a separate outcome.

## Dependencies

- [API contract](api-contract.md): Contract defines the observable account/session behavior.
- [Backend foundation](backend-foundation.md): Foundation provides the custom server-side structure.

## Decisions

D-005 through D-009: authenticated email/password accounts, open registration,
and one equally editable shared workspace. D-011: no first-release email
verification. D-015: logout and JWT refresh. D-020 and D-021: custom authentication
within Supabase. D-031: this separate outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Credential storage, token policy, session invalidation, endpoint schemas, and
internal implementation.
