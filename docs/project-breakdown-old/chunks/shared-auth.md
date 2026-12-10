<!-- project-breakdown: {"id":"shared-auth","prerequisites":["shared-theme","shared-api-fakes"]} -->
# Shared authentication and session flows

Boundary approved in D-032. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The shared application supports the agreed account/session flows against fakes.

## Scope

In: registration, sign-in, logout, and JWT refresh behavior.
Out: password-recovery implementation, live-backend integration, and
Web-specific adaptation.

## Deliverables

Shared fake-backed account/session behavior and its user-facing flows.

## Completion criteria

The agreed flows can be exercised on Android and iOS without the real backend.
This shared implementation is not duplicated per mobile target.

## Dependencies

- [Shared theme](shared-theme.md): Visual foundations support the account flows.
- [Shared API fakes](shared-api-fakes.md): Fakes provide the agreed account/session behavior.

## Decisions

D-005 through D-007: authenticated email/password accounts and open registration.
D-015: logout and JWT refresh. D-017: shared KMP implementation.
D-032: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Screen design, state management, token handling, navigation, and internal APIs.
