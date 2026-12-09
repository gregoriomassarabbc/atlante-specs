# Team Kanban: project overview

Working label for the user's application, not a confirmed product name.

## Vision

Build a Kanban app for use within the user's team.
Start from scratch; no existing application, data, or service must be reused.

## Scope

Confirmed concepts: boards, columns, cards, and labels.
The first mobile release must support creating and updating boards, creating
columns, creating and labeling cards, and moving cards through TODO, In Progress,
and Done columns. Column defaults/customization are deferred to the contract
session; additional unagreed capabilities are not included.
Delivery direction: mobile first on Android and iOS, then Web.
Desktop is out of scope. Later Web includes the same agreed features as mobile;
running it locally is sufficient, without a hosted Web deployment. Delivery
priority does not automatically create technical dependency edges; however, D-026 explicitly
requires Web-specific work to wait until mobile delivery. This is a scheduling
gate, not a need for a live backend during fake-backed Web development. Shared
KMP work is not postponed by this restriction.
The mobile prototype must be installable on the team's physical Android/iOS
devices, without app-store or store testing-channel distribution.
Android and iOS will use Kotlin Multiplatform with shared business/data logic
and shared UI, rather than duplicate native feature implementations. The later
Web client will be a separate React + TypeScript application with its own logic,
UI, API fakes, and live connection against the same contract/backend. KMP sharing
is between Android and iOS only.
Access requires email-and-password accounts managed for this app. Account
registration is open to anyone, and all registered users belong to one shared
team workspace with equal editing permissions. Forgotten-password reset is
required; email verification is not required in the first release.
Password-reset delivery may be simulated for development in this prototype;
real reset emails and an email-delivery provider are not required.
Manual refresh is sufficient for seeing teammate changes; live updates and
periodic background refresh are not required. Backend services will be hosted
on managed Supabase, not a self-managed VPS.
The initial prototype uses one shared backend environment; separate development,
staging, and production environments are not part of this breakdown.
Automated backend deployment to the shared Supabase environment is required.
Mobile builds may be manual. No CI provider or pipeline implementation has
been selected.
Authentication will be built separately rather than provided by Supabase Auth;
it will run within Supabase as custom server-side functions, without a separate
authentication server.
Mobile use is online only; offline viewing, editing, and synchronization are not
required.

Additional confirmed first-release capabilities:

- Log out and refresh JWT tokens.
- Add labels to cards (reaffirming the original workflow) and filter by label.
- Import/export an entire board as JSON.

The project will define its own board JSON format; no existing format must be
supported. Token policy, payload schemas, and other feature implementation
details remain deferred.
The fictional evaluation applications are not requirements for this project.

## Areas

Approved in D-010:

- API Contract: shared observable authentication and Kanban behavior.
- Backend: accounts and the shared Kanban service.
- Mobile: a Kotlin Multiplatform app targeting Android and iOS with shared logic/UI.
- Infrastructure: managed Supabase setup, deployment, and operational readiness.
- Web: a separate React + TypeScript application against the same API contract/backend.

These areas were refined through D-038. Only explicitly chosen stack constraints
apply; database design, API schemas, libraries, and pipeline internals remain
work for the relevant component sessions.

## Chunks

Backend boundaries approved in D-031:

- [Architecture/scaffolding](chunks/backend-foundation.md).
- [Authentication/sessions](chunks/backend-auth.md).
- [Password recovery](chunks/backend-recovery.md).
- [Kanban service](chunks/backend-kanban.md).

Shared KMP boundaries approved in D-032:

- [Architecture/scaffolding](chunks/kmp-foundation.md).
- [Theme/layout foundations](chunks/shared-theme.md).
- [Production-like API fakes](chunks/shared-api-fakes.md).
- [Authentication/session flows](chunks/shared-auth.md).
- [Password-recovery flow](chunks/shared-recovery.md).
- [Kanban workflow, labels, and filtering](chunks/shared-kanban.md).
- [Whole-board JSON import/export](chunks/shared-board-transfer.md).

Contract/infrastructure boundaries approved in D-033:

- [Shared API contract](chunks/api-contract.md).
- [Supabase environment](chunks/supabase-environment.md).
- [Automated backend deployment](chunks/backend-deployment.md).
- [Deployed backend readiness](chunks/backend-readiness.md).

Mobile integration/delivery boundaries and sequencing approved in D-034:

- [Shared real-backend connection](chunks/shared-live-connection.md), after all
  shared fake-backed scope and backend readiness.
- [Android device integration/delivery](chunks/android-integration.md).
- [iOS device integration/delivery](chunks/ios-integration.md).

The per-target checks may run in parallel after the common connection. Both
mobile targets must be delivered before Web-specific work starts.

Dependencies and completion criteria were approved with the complete map in D-039.
Web boundaries approved in D-038:

- [React + TypeScript architecture/scaffolding](chunks/web-foundation.md).
- [Web theme/layout foundations](chunks/web-theme.md).
- [Web API fakes](chunks/web-api-fakes.md).
- [Web authentication/session flows](chunks/web-auth.md).
- [Web password-recovery flow](chunks/web-recovery.md).
- [Web Kanban workflow, labels, and filtering](chunks/web-kanban.md).
- [Web board JSON import/export](chunks/web-board-transfer.md).
- [Web real-backend integration/local verification](chunks/web-integration.md).

The earlier KMP Web proposal was not approved; D-035 through D-038 select
independent React + TypeScript work instead. There are 26 agreed chunk boundaries.

## Waves

Approved map: 26 chunks across 11 dependency-derived waves.
Counts show dependency-independent parallel potential, not staffing capacity.
Waves are not global stage gates: a chunk starts when its own prerequisites
finish. The explicit mobile-before-Web restriction is enforced separately as
two sequencing prerequisites on the React scaffold.

| Wave | Parallel potential | Outcomes |
| --- | --- | --- |
| 1 | 4 | API contract; backend scaffold; KMP scaffold; Supabase environment |
| 2 | 4 | Mobile theme; mobile API fakes; backend authentication; backend deployment pipeline |
| 3 | 5 | Backend recovery; backend Kanban; mobile authentication; mobile recovery; mobile Kanban |
| 4 | 2 | Mobile board JSON transfer; deployed backend readiness |
| 5 | 1 | Shared mobile live connection |
| 6 | 2 | Android device integration/delivery; iOS device integration/delivery |
| 7 | 1 | React + TypeScript scaffold |
| 8 | 2 | Web theme; Web API fakes |
| 9 | 3 | Web authentication; Web recovery; Web Kanban |
| 10 | 1 | Web board JSON transfer |
| 11 | 1 | Web live integration/local verification |

### Dependency rationale

- Contract and independent scaffolds/environment are roots; there is no invented
  contract prerequisite on scaffolding.
- Theme requires its application shell; fakes require the shared contract and
  the relevant mobile or React foundation.
- Backend account/session behavior uses the contract and backend foundation.
  Recovery and the authenticated Kanban service build on that account boundary.
- Each client's fake-backed authentication, recovery, and Kanban work can run
  in parallel after its theme/fakes. Fake identity supports Kanban/recovery
  development without waiting for a finished sign-in screen.
- Board transfer builds on that client's board experience.
- Deployment automation uses the backend scaffold and environment; readiness
  deploys and verifies the completed backend through that pipeline.
- The shared mobile live connection waits for all mobile fake-backed scope and
  backend readiness. Android/iOS device checks follow it independently.
- Both mobile deliveries must complete before React scaffolding starts because
  the user explicitly requires that order (D-026, D-034), not because React
  fake-backed development needs a live backend.
- Web's own live integration waits for all Web fake-backed scope and verified
  backend readiness. Web does not reuse KMP feature/fake/transport code.

Exact direct prerequisites and their reasons appear in each chunk document;
[graph.json](graph.json) carries the same edges and marks the two scheduling
gates with `"type": "sequencing"`. All other edges are technical prerequisites.

## Interactive tracker

Open [the offline tracker](index.html) directly in a browser. It contains all
26 chunks with dependency focus, readiness, parallel counts, and completion
tracking. Browser autosave is local to that browser/profile; export progress
as JSON for a portable backup or to resume with the planning skill.

Progress does not modify these Markdown files or implement the application.
Reopening a prerequisite requires confirmation before completed downstream
work is reopened. Map or chunk-document changes require fresh approval and
regeneration; old-revision progress must be reconciled, not silently imported.

## Interview state

- Phase: approved; complete map and documented criteria agreed in D-039.
- Output directory: `/Users/MassaG03/smp/agentic-bootcamp/docs/project-breakdown`.
- Areas/scope approval: five broad areas in D-010, refined by D-011 through D-038.
- Complete-map approval: user explicitly selected "Approve this map and generate
  the tracker"; provenance in D-039.
- Approved revision: `4c415f3180cbf77459bd8362d4dd1229ec315e8d6ee079e73b9b326ea63f5ab4`.
- Tracker: generated as `index.html` and verified directly via `file://` in
  Chrome, including the two mobile-before-Web gates and cascading reopen.
- Next step: user review of the generated tracker. Future map/chunk edits
  require reapproval.
- Records: [decisions](decisions.md) and [open questions](questions.md).

No application code has been generated. Tracker generation was authorized in D-039.
