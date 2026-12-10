<!-- project-breakdown: {"id":"kmp-foundation","prerequisites":[]} -->
# Shared KMP architecture and scaffolding

Boundary approved in D-032. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

A runnable Android/iOS foundation for shared business/data logic and UI.

## Scope

In: shared application boundaries and Android/iOS scaffolding.
Out: feature implementation, final live-backend integration, and Web-specific
setup, which must wait for mobile delivery.

## Deliverables

A documented shared application structure and runnable mobile shells.

## Completion criteria

Both mobile targets can run the scaffold, and shared work has an agreed home
without duplicating Android/iOS feature implementations.

## Dependencies

None.

## Decisions

D-017: shared KMP logic/UI for Android/iOS. D-035 and D-036: separate React Web,
superseding the prior Web-sharing direction.
D-026: postpone Web-specific work. D-032: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Modules, libraries, build configuration, navigation, and internal architecture.
