<!-- project-breakdown: {"id":"shared-kanban","prerequisites":["shared-theme","shared-api-fakes"]} -->
# Shared Kanban workflow, labels, and filtering

Boundary approved in D-032. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The shared application supports the agreed team Kanban workflow against fakes.

## Scope

In: creating/updating boards, creating columns/cards, labeling/filtering cards,
moving cards through the agreed workflow, and manual refresh.
Out: board JSON transfer, extra unagreed features, offline synchronization,
live updates, and live-backend integration.

## Deliverables

The reusable fake-backed Kanban user experience.

## Completion criteria

The agreed workflow can be exercised on Android and iOS without a running
backend, using the fake's authenticated-user behavior.

## Dependencies

- [Shared theme](shared-theme.md): Visual foundations support the Kanban experience.
- [Shared API fakes](shared-api-fakes.md): Fakes provide the agreed shared-workspace behavior.

## Decisions

D-004: essential workflow. D-008 and D-009: one equally editable shared workspace.
D-012 and D-013: manual refresh and online-only scope. D-015: labels/filtering.
D-017: shared KMP implementation. D-032: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Board layout, column defaults/customization, interactions, filter matching,
state management, and internal implementation.
