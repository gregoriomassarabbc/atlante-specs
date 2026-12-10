<!-- project-breakdown: {"id":"backend-kanban","prerequisites":["api-contract","backend-auth"]} -->
# Backend Kanban service

Boundary approved in D-031. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

Authenticated team members can use the agreed shared Kanban service.

## Scope

In: creating/updating boards, creating columns and cards, labeling/filtering
cards, moving cards through the agreed workflow, and backend behavior needed
for whole-board JSON transfer. All registered users share one workspace with
equal editing permissions.
Out: additional roles/workspaces, offline synchronization, live updates, and
unagreed extra features.

## Deliverables

Verifiable shared-board behavior matching the agreed contract.

## Completion criteria

The agreed Kanban operations and JSON-transfer support can be verified for
authenticated users in the shared workspace. Manual refresh is sufficient for
observing other users' changes.

## Dependencies

- [API contract](api-contract.md): Contract defines the shared Kanban and board-transfer behavior.
- [Backend authentication](backend-auth.md): The service requires the custom authenticated-account boundary.

## Decisions

D-004: essential board/column/card workflow. D-008 and D-009: one shared workspace
and equal editing permissions. D-012: manual refresh. D-015 and D-016: labels,
filtering, and the project's own board JSON format. D-031: this separate outcome
boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Endpoint schemas, data tables, column defaults/customization, filter matching,
JSON format, transfer responsibilities, and import conflict semantics.
