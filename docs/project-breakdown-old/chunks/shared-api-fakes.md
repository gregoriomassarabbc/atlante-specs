<!-- project-breakdown: {"id":"shared-api-fakes","prerequisites":["api-contract","kmp-foundation"]} -->
# Shared production-like API fakes

Boundary approved in D-032. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

Shared client feature development can exercise agreed service behavior without
the live backend.

## Scope

In: contract-matching fake account/session/recovery and Kanban behavior needed
by the agreed features, including board transfer. Out: backend implementation,
live integration, and Web-specific setup.

## Deliverables

A reusable fake API boundary supporting the shared client scope.

## Completion criteria

The contract's agreed observable scenarios can be exercised on the mobile
targets without deployed services. The same mobile fake implementation supports
Android/iOS; separate React fakes will implement the same contract.

## Dependencies

- [API contract](api-contract.md): Contract defines the behavior the fakes must mimic.
- [KMP foundation](kmp-foundation.md): Foundation provides the shared client structure.

## Decisions

The original project-breakdown request requires production-like, fake-first
client development. D-017: shared KMP work. D-036: independent React fakes
against the same contract.
D-032: this outcome boundary is approved.
Sources: original user request and recorded interview answers in ../decisions.md.

## Deferred details

Fake implementation, fixtures, payloads, and specific scenarios to define in
the contract component.
