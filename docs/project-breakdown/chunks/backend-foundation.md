<!-- project-breakdown: {"id":"backend-foundation","prerequisites":[]} -->
# Backend architecture and scaffolding

Boundary approved in D-031. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

A runnable foundation for custom server-side work within managed Supabase.

## Scope

In: backend architecture boundaries and scaffolding for the agreed prototype.
Out: implementing authentication, recovery, or Kanban behavior; provisioning the
shared environment; deployment automation.

## Deliverables

A documented backend structure and runnable server-side scaffold.

## Completion criteria

The scaffold can be run and checked without implementing the application
features. Its boundaries support custom authentication rather than Supabase Auth.

## Dependencies

None.

## Decisions

D-019 and D-021: managed Supabase with custom server-side authentication functions.
D-022: start from scratch. D-031: this separate outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Function structure, internal libraries, storage design, commands, and tooling.
