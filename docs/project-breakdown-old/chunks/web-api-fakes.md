<!-- project-breakdown: {"id":"web-api-fakes","prerequisites":["api-contract","web-foundation"]} -->
# Web production-like API fakes

Boundary approved in D-038. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

React feature work can exercise agreed service behavior without connecting to
the live backend.

## Scope

In: React-side fakes for the agreed account/session/recovery and Kanban/board
transfer behavior. Out: reusing KMP fake code or requiring live backend calls.

## Deliverables

Production-like Web fakes implementing the same contract as mobile/backend.

## Completion criteria

Agreed observable contract scenarios can be exercised locally without live
services. Waiting for mobile delivery is a scheduling constraint, not a fake's
technical dependence on the deployed backend.

## Dependencies

- [API contract](api-contract.md): Contract defines the behavior the Web fakes must mimic.
- [Web foundation](web-foundation.md): Foundation provides the independent React client structure.

## Decisions

The original request requires production-like, fake-first clients.
D-026 and D-034: Web-specific work waits for mobile delivery.
D-036: React has its own fakes against the shared contract.
D-038: this outcome boundary is approved.
Sources: original user request and recorded interview answers in ../decisions.md.

## Deferred details

Fake tooling, fixtures, payloads, and specific scenarios defined by the contract.
