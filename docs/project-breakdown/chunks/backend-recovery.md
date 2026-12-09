<!-- project-breakdown: {"id":"backend-recovery","prerequisites":["api-contract","backend-auth"]} -->
# Backend password recovery

Boundary approved in D-031. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The prototype supports forgotten-password reset with development-only simulated
delivery.

## Scope

In: the backend reset workflow for the agreed app accounts. Out: real reset-email
delivery, selecting an email provider, and production delivery infrastructure.

## Deliverables

Verifiable reset behavior and a development-only means of exercising delivery.

## Completion criteria

The agreed reset workflow can be exercised against the account system without
a real email service. The simulation is explicitly bounded to development.

## Dependencies

- [API contract](api-contract.md): Contract defines the observable recovery behavior.
- [Backend authentication](backend-auth.md): Recovery operates on the app's account system.

## Decisions

D-011: forgotten-password reset is required. D-021: authentication runs in
Supabase custom functions. D-028: development-only simulated delivery is
sufficient. D-031: this separate outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Reset-token design, simulation mechanism, safety controls, payloads, and internals.
