<!-- project-breakdown: {"id":"web-board-transfer","prerequisites":["web-kanban"]} -->
# Web whole-board JSON import and export

Boundary approved in D-038. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The React application imports/exports an entire board as JSON against fakes.

## Scope

In: the agreed board-transfer workflow and browser file interaction, using the
project-owned JSON format. Out: third-party formats and live integration.

## Deliverables

A fake-backed React + TypeScript board import/export workflow.

## Completion criteria

A whole board can be exported/imported through the agreed browser workflow
without live backend calls.

## Dependencies

- [Web Kanban](web-kanban.md): Transfer operates on boards in the React Kanban experience.

## Decisions

D-015 and D-016: whole-board transfer using the project's own JSON format.
D-025: Web feature parity. D-036 and D-037: separate React + TypeScript logic.
D-038: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

File interaction, payload schema, import conflict semantics, and validation details.
