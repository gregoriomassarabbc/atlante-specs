<!-- project-breakdown: {"id":"api-contract","prerequisites":[]} -->
# Shared API contract

Boundary approved in D-033. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

An agreed description of observable service behavior lets backend and client
fake development proceed independently.

## Scope

In: agreed account/session/recovery, Kanban, and board-transfer behavior.
Out: implementing endpoints, fakes, storage, or application features.

## Deliverables

A shared contract covering the agreed workflows and behavior needed to build
and verify their real and fake implementations.

## Completion criteria

Backend and client-fake work can use the same agreed expectations without
requiring the other implementation to exist first.

## Dependencies

None.

## Decisions

The original request requires contract-first, production-like client fakes.
D-004 through D-016: agreed account and Kanban scope.
D-025: later Web feature parity. D-028: simulated reset delivery.
D-033: this outcome boundary is approved.
Sources: original user request and recorded interview answers in ../decisions.md.

## Deferred details

The contract itself, including endpoint/payload schemas, behavioral scenarios,
token policy, board JSON format, and import conflict semantics, is work for this
future component session rather than this breakdown interview.
