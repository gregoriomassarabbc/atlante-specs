<!-- project-breakdown: {"id":"web-integration","prerequisites":["web-auth","web-recovery","web-board-transfer","backend-readiness"]} -->
# Web real-backend integration and local verification

Boundary approved in D-038. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The complete React + TypeScript application runs locally against the verified
Supabase backend.

## Scope

In: the Web client's own real-service connection and full feature verification.
Out: KMP transport reuse, hosted Web deployment, and live-backend dependencies
during earlier fake-backed feature development.

## Deliverables

A locally runnable, real-backend-connected Web app and verification results.

## Completion criteria

After all Web fake-backed scope is complete, the agreed account/session,
recovery, Kanban, filtering, and board-transfer workflows work locally against
the verified backend.

## Dependencies

- [Web authentication](web-auth.md): The fake-backed account/session scope must be complete.
- [Web recovery](web-recovery.md): The fake-backed recovery scope must be complete.
- [Web board transfer](web-board-transfer.md): The fake-backed Kanban and JSON-transfer scope must be complete.
- [Backend readiness](backend-readiness.md): Final integration requires the verified deployed backend.

## Decisions

D-025 and D-027: feature parity and local Web delivery.
D-036 and D-037: separate React + TypeScript client and connection.
D-038: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Transport internals, local browser/server configuration, and verification tooling.
