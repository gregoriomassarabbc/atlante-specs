<!-- project-breakdown: {"id":"web-kanban","prerequisites":["web-theme","web-api-fakes"]} -->
# Web Kanban workflow, labels, and filtering

Boundary approved in D-038. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The React application supports the agreed team Kanban workflow against fakes.

## Scope

In: creating/updating boards, creating columns/cards, labeling/filtering cards,
moving cards through the agreed workflow, and manual refresh.
Out: board JSON transfer, extra unagreed features, and live integration.

## Deliverables

The fake-backed React + TypeScript Kanban experience.

## Completion criteria

The agreed shared-workspace workflow runs locally against Web fakes, including
their authenticated-user behavior, without live backend calls.

## Dependencies

- [Web theme](web-theme.md): Visual foundations support the Kanban experience.
- [Web API fakes](web-api-fakes.md): Fakes provide the agreed shared-workspace behavior.

## Decisions

D-004, D-008, D-009, D-012, and D-015: shared Kanban workflow and scope.
D-025: Web feature parity. D-036 and D-037: separate React + TypeScript logic.
D-038: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Board layout, column defaults/customization, interactions, filtering semantics,
state management, and implementation internals.
