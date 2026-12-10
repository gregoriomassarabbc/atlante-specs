<!-- project-breakdown: {"id":"shared-board-transfer","prerequisites":["shared-kanban"]} -->
# Shared whole-board JSON import and export

Boundary approved in D-032. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The shared application can import/export an entire board as JSON against fakes.

## Scope

In: the agreed board-transfer workflow using the project's own JSON format.
Out: third-party format compatibility, live-backend integration, and
Web-specific file-handling adaptation.

## Deliverables

A reusable fake-backed board import/export workflow.

## Completion criteria

A whole board can be exported and imported through the agreed workflow on both
mobile targets without a running backend.

## Dependencies

- [Shared Kanban](shared-kanban.md): Transfer operates on boards in the shared Kanban experience.

## Decisions

D-015: whole-board JSON import/export. D-016: project-owned format.
D-017: shared KMP implementation. D-032: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

JSON schema, import conflict semantics, file handling, validation behavior,
and internal client/backend transfer responsibilities.
