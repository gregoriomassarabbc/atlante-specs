<!-- project-breakdown: {"id":"web-recovery","prerequisites":["web-theme","web-api-fakes"]} -->
# Web password-recovery flow

Boundary approved in D-038. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The React application supports the agreed password-reset flow against fakes.

## Scope

In: user-facing recovery with development-only simulated delivery.
Out: real email delivery and live-backend integration.

## Deliverables

A React + TypeScript fake-backed recovery workflow.

## Completion criteria

The agreed recovery workflow runs locally without a real email provider or
live backend.

## Dependencies

- [Web theme](web-theme.md): Visual foundations support the recovery flow.
- [Web API fakes](web-api-fakes.md): Fakes provide the agreed recovery behavior.

## Decisions

D-011 and D-028: reset with development-only simulated delivery.
D-025: Web feature parity. D-036 and D-037: separate React + TypeScript logic.
D-038: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Screen design, routing, simulation interaction, and implementation internals.
