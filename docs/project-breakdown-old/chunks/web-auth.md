<!-- project-breakdown: {"id":"web-auth","prerequisites":["web-theme","web-api-fakes"]} -->
# Web authentication and session flows

Boundary approved in D-038. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The React application supports the agreed account/session flows against fakes.

## Scope

In: registration, sign-in, logout, and JWT refresh.
Out: password-recovery implementation, KMP logic reuse, and live integration.

## Deliverables

React + TypeScript account/session behavior and user-facing flows.

## Completion criteria

The agreed account/session flows run locally against Web fakes without live
backend calls.

## Dependencies

- [Web theme](web-theme.md): Visual foundations support the account flows.
- [Web API fakes](web-api-fakes.md): Fakes provide the agreed account/session behavior.

## Decisions

D-005 through D-007 and D-015: agreed account/session scope.
D-025: Web feature parity. D-036 and D-037: separate React + TypeScript logic.
D-038: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Screen design, state management, token handling, routing, and internal APIs.
