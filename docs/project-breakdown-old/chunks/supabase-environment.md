<!-- project-breakdown: {"id":"supabase-environment","prerequisites":[]} -->
# Shared Supabase prototype environment

Boundary approved in D-033. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

The single managed Supabase environment is provisioned and verified for
prototype backend deployment.

## Scope

In: environment setup and basic access/readiness verification.
Out: additional environments, self-managed hosting, real email delivery,
application features, and deployment automation.

## Deliverables

An accessible prototype environment and the setup information required by
backend deployment, without committing credentials to planning files.

## Completion criteria

The environment is available for the agreed custom server-side backend work,
and deployment configuration can be supplied securely.

## Dependencies

None.

## Decisions

D-019: managed Supabase. D-021: custom authentication functions within Supabase.
D-022 and D-023: start from scratch with one shared prototype environment.
D-028: no real email provider required. D-033: this boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

Account/project configuration, region, access configuration, and secret handling.
