<!-- project-breakdown: {"id":"backend-deployment","prerequisites":["backend-foundation","supabase-environment"]} -->
# Automated backend deployment

Boundary approved in D-033. Complete-map approval for these dependencies and
criteria is recorded in [the overview](../overview.md).

## Outcome

A working pipeline deploys backend changes to the shared Supabase environment.

## Scope

In: backend deployment automation and verification that the pipeline works.
Out: mobile build automation, store distribution, Web hosting, and extra
environment promotion pipelines.

## Deliverables

A usable, documented backend deployment pipeline.

## Completion criteria

The backend scaffold can be deployed automatically to the agreed environment.
The same pipeline can later deploy completed features for readiness verification.

## Dependencies

- [Backend foundation](backend-foundation.md): A runnable backend structure provides deployable input.
- [Supabase environment](supabase-environment.md): The pipeline requires the agreed deployment target.

## Decisions

D-023: one shared environment. D-029 and D-030: backend-only deployment
automation; mobile builds may be manual.
D-033: this outcome boundary is approved.
Sources: recorded user interview answers in ../decisions.md.

## Deferred details

CI provider, triggers, pipeline configuration, credentials, and deployment commands.
