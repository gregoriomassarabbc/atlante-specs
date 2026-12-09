<!-- project-breakdown: {"id":"shared-live-connection","prerequisites":["shared-auth","shared-recovery","shared-board-transfer","backend-readiness"]} -->
# Shared real-backend connection

Boundary and sequencing approved in D-034. Complete-map approval for these
dependencies and criteria is recorded in [the overview](../overview.md).

## Outcome

The completed fake-backed shared application connects to the verified backend
through one reusable live-service integration.

## Scope

In: connecting the agreed shared features to the real backend.
Out: duplicating the connection per platform, starting live integration before
fake-backed scope is complete, and target-specific device delivery checks.

## Deliverables

A shared live connection reused by Android/iOS. The independent React client
will have its own connection against the same contract/backend.

## Completion criteria

The agreed shared feature scope works against the verified backend through the
common integration. Target-specific installation and acceptance are checked
separately.

## Dependencies

- [Shared authentication](shared-auth.md): The fake-backed account/session scope must be complete.
- [Shared recovery](shared-recovery.md): The fake-backed recovery scope must be complete.
- [Shared board transfer](shared-board-transfer.md): The fake-backed Kanban and JSON-transfer scope must be complete.
- [Backend readiness](backend-readiness.md): Live integration requires the verified deployed backend.

## Decisions

D-017: shared KMP implementation. D-036: React has its own connection; this
shared connection is for Android/iOS only.
D-034: connect once after fake-backed scope and backend readiness, then perform
independent Android/iOS delivery checks.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Transport/adapter internals, configuration, target-specific compatibility, and
verification tooling.
