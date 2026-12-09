<!-- project-breakdown: {"id":"ios-integration","prerequisites":["shared-live-connection"]} -->
# iOS device integration and delivery

Boundary and sequencing approved in D-034. Complete-map approval for these
dependencies and criteria is recorded in [the overview](../overview.md).

## Outcome

The iOS prototype is installed on team devices and verified against the real
backend.

## Scope

In: a manually built installable iOS app and device verification of the agreed
feature scope using the shared live connection.
Out: duplicate feature/backend-connection implementation, automated mobile
builds, TestFlight, and App Store distribution.

## Deliverables

An installable iOS build and recorded real-device integration results.

## Completion criteria

Team devices can run the app, and the agreed accounts, recovery, Kanban,
filtering, and board-transfer workflows work against the shared backend.

## Dependencies

- [Shared live connection](shared-live-connection.md): Device verification uses the completed common backend integration.

## Decisions

D-024: team physical devices without store distribution. D-030: manual mobile
builds are sufficient. D-034: Android/iOS delivery checks follow the shared
connection and may proceed in parallel.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Developer-account/signing prerequisites, device provisioning/access, install
procedure, and verification tooling.
