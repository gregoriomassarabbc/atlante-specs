<!-- project-breakdown: {"id":"web-foundation","prerequisites":["android-integration","ios-integration"]} -->
# React and TypeScript architecture and scaffolding

Boundary approved in D-038. Sequencing approved in D-026 and D-034.
Complete-map approval for these dependencies and criteria is recorded in
[the overview](../overview.md).

## Outcome

A runnable independent React + TypeScript application foundation.

## Scope

In: Web architecture and scaffolding for the agreed browser application.
Out: KMP reuse, feature implementation, hosted Web deployment, and starting
Web-specific work before both mobile targets are delivered.

## Deliverables

A documented Web structure and locally runnable application shell.

## Completion criteria

The React + TypeScript shell runs locally and can support its own UI, data logic,
API fakes, and real connection against the shared contract/backend.

## Dependencies

- [Android delivery](android-integration.md): User-required scheduling gate (D-026, D-034): Android must be delivered before Web-specific work starts.
- [iOS delivery](ios-integration.md): User-required scheduling gate (D-026, D-034): iOS must be delivered before Web-specific work starts.

## Decisions

D-026 and D-034: both mobile deliveries precede Web-specific work.
D-035 through D-037: independent React + TypeScript implementation.
D-038: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Build tooling, libraries, modules, routing, and internal architecture.
