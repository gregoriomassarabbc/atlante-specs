<!-- project-breakdown: {"id":"shared-recovery","prerequisites":["shared-theme","shared-api-fakes"]} -->
# Shared password-recovery flow

Boundary approved in D-032. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The shared application supports the agreed password-reset flow against fakes.

## Scope

In: the user-facing recovery flow and development-only simulated delivery.
Out: real email delivery, backend reset implementation, and live integration.

## Deliverables

A reusable fake-backed password-recovery flow.

## Completion criteria

The agreed recovery behavior can be exercised on Android and iOS without the
live backend or a real email provider.

## Dependencies

- [Shared theme](shared-theme.md): Visual foundations support the recovery flow.
- [Shared API fakes](shared-api-fakes.md): Fakes provide the agreed recovery behavior.

## Decisions

D-011: password reset required. D-028: simulated delivery is sufficient for
development. D-017: shared KMP implementation.
D-032: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Screen design, navigation, simulation interaction, and internal implementation.
