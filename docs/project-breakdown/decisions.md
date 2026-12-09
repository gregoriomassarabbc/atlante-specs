# Decisions

## D-001: Initial application vision

- Confirmed answer: "I want to build a Kanban app (boards, columns, cards, labels) to use within my team".
- Source: user's direct answer in the project discovery interview.
- Affected scope: application vision and initial feature concepts; no chunks yet.
- Supersedes: none.
- Status: confirmed. Detailed behavior and first-release limits remain open.

## D-002: Planning output location

- Confirmed answer: `/Users/MassaG03/smp/agentic-bootcamp/docs/project-breakdown`.
- Source: user's explicit output-directory selection.
- Affected scope: all project breakdown records and eventual generated artifact.
- Supersedes: none.
- Status: confirmed.

## D-003: Platform direction and delivery priority

- Confirmed answer: "mobile first ( Android and iOS ) then Web. No Desktop aplication is required".
- Source: user's answer about first-version platforms.
- Affected areas: Mobile and later Web; chunk boundaries are not yet agreed.
- Supersedes: none.
- Status: confirmed. This records delivery direction, not an assumed requirement
  that all mobile work technically blocks all Web work.

## D-004: Essential first-mobile-release workflow

- Confirmed answer: "Create a board. Update a board. Create Columns and Create cards and label them. move the cards from the TODO columns to in progress column and to done column."
- Source: user's description of the essential team workflow.
- Affected scope: boards, columns, cards, labels, and moving work through TODO,
  In Progress, and Done.
- Supersedes: none.
- Status: confirmed. This does not decide default columns, deletion, assignments,
  comments, deadlines, permissions, or other unmentioned behavior.

## D-005: Authentication is required

- Confirmed answer: "Access via authentication."
- Source: user's answer about access to shared boards.
- Affected scope: authenticated access; account provisioning, sign-in method,
  membership, and authorization remain open.
- Supersedes: none.
- Status: confirmed. No authentication provider or protocol is selected.

## D-006: App email-and-password accounts

- Confirmed answer: "Email and password accounts for this app".
- Source: user's sign-in approach selection.
- Affected scope: account authentication and corresponding client/backend work.
- Supersedes: none; refines D-005.
- Status: confirmed. Account provisioning and recovery requirements remain open.

## D-007: Open account registration

- Confirmed answer: "Anyone can register with email and password".
- Source: user's account creation selection.
- Affected scope: user registration and authentication.
- Supersedes: none; refines D-006.
- Status: confirmed. This does not grant every registered user access to all
  team boards; the sharing boundary remains to be agreed.

## D-008: One shared team workspace

- Confirmed answer: "One shared team workspace for all registered users".
- Source: user's team and board organization selection.
- Affected scope: workspace boundaries and membership; separate teams/workspaces
  and per-board membership are not the selected organization model.
- Supersedes: none; resolves the sharing-boundary question left open in D-007.
- Status: confirmed. Editing roles and permissions remain open.

## D-009: Equal editing permissions

- Confirmed answer: "Everyone has equal editing permissions".
- Source: user's editing permissions selection.
- Affected scope: authorization within the shared team workspace.
- Supersedes: none; resolves the permission question in D-008.
- Status: confirmed. No differentiated admin/member/viewer roles are required
  for the agreed editing workflow.

## D-010: Broad areas approved

- Confirmed answer: "Approve these areas".
- Source: user's explicit review of API Contract, Backend, Mobile,
  Infrastructure, and later Web.
- Affected areas: all five; Mobile includes Android and iOS.
- Supersedes: none.
- Status: areas approved. This is not approval of unproposed chunks, dependency
  edges, unresolved features, or a complete map.

## D-011: Password reset without email verification

- Confirmed answer: "Forgotten-password reset only".
- Source: user's first-release account verification/recovery selection.
- Affected scope: authentication contract, backend/client account recovery,
  and any required supporting recovery service.
- Supersedes: none; refines D-006.
- Status: forgotten-password reset is required; email verification is not in
  the first-release scope. No delivery service/provider has been selected.

## D-012: Manual refresh for shared-board updates

- Confirmed answer: "Manual refresh is sufficient".
- Source: user's shared-board update selection.
- Affected scope: collaboration behavior, client refresh, and backend contract.
- Supersedes: none.
- Status: confirmed. Live updates and periodic automatic refresh are not required.

## D-013: Online-only mobile use

- Confirmed answer: "Online use only".
- Source: user's mobile offline-behavior selection.
- Affected scope: Android/iOS client behavior and dependency boundaries.
- Supersedes: none.
- Status: confirmed. Offline viewing, offline editing, and offline-change
  synchronization are not required in the first mobile release.

## D-014: Additional first-release capabilities needed

- Confirmed answer: "Additional capabilities are required".
- Source: user's first-release scope-boundary response.
- Affected scope: first-release feature boundaries and possible work chunks.
- Supersedes: none.
- Status: the need for additional scope is confirmed; its contents are unresolved.

## D-015: Additional capabilities specified

- Confirmed answer: "Log OUt, JWT Token refres, Add labels to cards and filter by label. Import/Export whole board as a JSON."
- Source: user's description of additional first-release requirements.
- Affected scope: authentication/session behavior, card labeling/filtering, and
  whole-board JSON import/export across the relevant client/backend boundary.
- Supersedes: none; resolves the unspecified-capabilities question in D-014.
- Status: confirmed. Adding labels reaffirms D-004; filtering is additional.
  No token policy, JSON schema, compatibility target, or import overwrite rule
  has been selected.

## D-016: Project-owned board JSON format

- Confirmed answer: "Define our own board JSON format".
- Source: user's JSON compatibility selection.
- Affected scope: board import/export and the shared contract.
- Supersedes: none; resolves the compatibility question in D-015.
- Status: confirmed. No existing third-party board format is required.
  The payload schema itself remains deferred.

## D-017: Shared Kotlin Multiplatform mobile app

- Confirmed answer: "Kotlin Multiplatform with shared business, data, logic and UI".
- Source: user's mobile development approach.
- Affected area: Mobile, targeting Android and iOS.
- Supersedes: none.
- Status: confirmed. Plan shared mobile outcomes, retaining platform-specific
  work only where genuinely needed. No Web code-sharing strategy or additional
  mobile libraries/module design has been selected.

## D-018: Reuse KMP for later Web delivery

- Confirmed answer: "Reuse shared KMP logic and UI where supported".
- Source: user's later-Web approach selection.
- Affected areas: Mobile/shared KMP work and later Web compatibility/adaptation.
- Supersedes: none; resolves the Web-sharing question in D-017.
- Status: confirmed. Do not assume every mobile capability is browser-compatible;
  identify a high-level Web compatibility/adaptation outcome.
- Later change: D-035 replaces KMP UI reuse with React for Web. Whether any KMP
  business/data logic remains shared is resolved by D-036: none is planned.

## D-019: Managed Supabase hosting

- Confirmed answer: "Managed Supabase — Supabase runs the backend services".
- Source: user's clarification of "will use a VSP hosting on superbase".
- Affected areas: Backend and Infrastructure.
- Supersedes: none; resolves the ambiguous hosting answer.
- Status: confirmed. Plan managed Supabase, not a self-managed VPS. The specific
  Supabase services used and operational requirements remain to be refined.

## D-020: Separate authentication rather than Supabase Auth

- Confirmed answer: "Build separate authentication".
- Source: user's authentication-responsibility selection.
- Affected areas: API Contract, Backend, Infrastructure, and client authentication.
- Supersedes: none; refines D-019 without changing the managed Supabase choice.
- Status: confirmed. Do not plan Supabase Auth as the account/session provider.
  Where the separate authentication backend runs remains unresolved.

## D-021: Custom authentication hosted within Supabase

- Confirmed answer: "Within Supabase, using custom server-side functions".
- Source: user's custom-authentication hosting selection.
- Affected areas: Backend and Infrastructure.
- Supersedes: none; resolves the hosting boundary left open in D-020.
- Status: confirmed. Plan custom authentication functions within managed
  Supabase, not a separately hosted authentication server. Function internals
  and the supporting password-reset email service remain undecided.

## D-022: Start from scratch

- Confirmed answer: "from scratch".
- Source: user's existing-assets/integrations response.
- Affected areas: all approved areas.
- Supersedes: none.
- Status: confirmed. No existing code, Supabase project, data, or service was
  identified for reuse. Do not invent migration or legacy-integration work.

## D-023: One shared backend environment for the prototype

- Confirmed answer: "One shared environment for an initial prototype".
- Source: user's backend-environments selection.
- Affected areas: Backend and Infrastructure.
- Supersedes: none.
- Status: confirmed. Do not add separate development, staging, or production
  environments to this prototype breakdown. Fake-backed client development
  remains independent of the shared live environment.

## D-024: Team-device installation without stores

- Confirmed answer: "Installable on our team's physical devices, without store distribution".
- Source: user's mobile delivery-boundary selection.
- Affected areas: Mobile and any supporting build/signing setup.
- Supersedes: none.
- Status: confirmed. Android and iOS delivery includes installation on team
  devices, not merely emulator/simulator execution. App-store publication and
  store testing-channel distribution are outside the selected scope.

## D-025: Web feature parity

- Confirmed answer: "The same agreed features as mobile".
- Source: user's later-Web feature-scope selection.
- Affected areas: shared KMP work, Web, API Contract, and Backend.
- Supersedes: none; refines D-003 and D-018.
- Status: confirmed. Include the agreed account/session/recovery, Kanban,
  labeling/filtering, and board JSON import/export capabilities on later Web.
  Reuse shared work rather than duplicating mobile feature implementation.

## D-026: Web-specific work waits for mobile delivery

- Confirmed answer: "Do not start Web-specific work until mobile is delivered".
- Source: user's mobile-first sequencing selection.
- Affected areas: Mobile delivery and Web-specific work.
- Supersedes: none; resolves the sequencing qualification in D-003.
- Status: confirmed scheduling restriction, not a technical requirement for
  developing against API fakes. Shared KMP work supports both platforms and is
  not postponed as Web-specific work. Preserve this explicit delivery gate in
  the eventual map without misrepresenting it as a live-backend requirement.

## D-027: Local Web delivery is sufficient

- Confirmed answer: "Running locally is sufficient".
- Source: user's Web delivery-boundary selection.
- Affected area: Web.
- Supersedes: none; resolves the Web delivery boundary in D-025.
- Status: confirmed. Include a locally runnable Web client with the agreed
  functionality and final real-backend integration; do not add Web hosting,
  public deployment, or a domain as required outcomes.

## D-028: Simulated password-reset delivery for development

- Confirmed answer: "Development-only simulated delivery is sufficient".
- Source: user's password-reset delivery selection.
- Affected areas: authentication contract, Backend, and shared client recovery.
- Supersedes: none; refines D-011 and D-021.
- Status: confirmed for this prototype. Keep the password-reset workflow, but
  do not require a real email provider or email-delivery setup. The development
  simulation mechanism and its safety boundaries belong in the authentication
  component, not an assumed production-ready delivery design.

## D-029: Automated deployment required

- Confirmed answer: "Include automated deployment as well".
- Source: user's prototype infrastructure-scope selection.
- Affected areas: Infrastructure and deployment readiness.
- Supersedes: none.
- Status: confirmed. Automated deployment is in scope in addition to setup
  and basic verification. Its target coverage remains to be clarified;
  no CI provider or pipeline implementation has been chosen.

## D-030: Backend-only deployment automation

- Confirmed answer: "Automated backend deployment only; mobile builds can be manual".
- Source: user's automation-coverage selection.
- Affected areas: Infrastructure, Backend, and Mobile delivery.
- Supersedes: none; resolves the coverage question in D-029.
- Status: confirmed. Automate backend deployment to the shared Supabase
  environment. Mobile builds may be manual; do not require mobile build
  automation or store delivery pipelines.

## D-031: Four Backend chunks approved

- Confirmed answer: "Approve these four chunks".
- Source: user's review of the proposed Backend split.
- Affected chunks: backend-foundation, backend-auth, backend-recovery,
  backend-kanban.
- Supersedes: none.
- Status: the four outcome boundaries are approved: architecture/scaffolding;
  authentication/sessions; password recovery; Kanban service. API contracts
  and infrastructure/deployment remain separate. Dependency edges and detailed
  completion criteria remain proposals until complete-map review.

## D-032: Seven shared KMP chunks approved

- Confirmed answer: "Approve these seven chunks".
- Source: user's review of the proposed shared KMP split.
- Affected chunks: kmp-foundation, shared-theme, shared-api-fakes, shared-auth,
  shared-recovery, shared-kanban, shared-board-transfer.
- Supersedes: none.
- Status: these shared outcome boundaries are approved, implemented once for
  Android/iOS with later Web reuse where supported. Device delivery and final
  real-backend integration remain separate outcomes to agree. Dependency edges
  and detailed completion criteria remain proposals for complete-map review.

## D-033: Contract and infrastructure outcomes approved

- Confirmed answer: "Approve these four chunks".
- Source: user's review of the proposed API Contract/Infrastructure outcomes.
- Affected chunks: api-contract, supabase-environment, backend-deployment,
  backend-readiness.
- Supersedes: none.
- Status: the four outcome boundaries are approved. Contract work, independent
  scaffolding, and environment setup can start in parallel. Backend readiness
  verifies the deployed completed backend before final client connection.
  Complete dependency edges and detailed criteria remain proposals for map review.

## D-034: Shared live connection and separate mobile delivery checks

- Confirmed answer: "Approve these three chunks and this sequencing".
- Source: user's mobile integration/delivery review.
- Affected chunks: shared-live-connection, android-integration, ios-integration.
- Supersedes: none; refines D-024 and D-026.
- Status: connect the completed fake-backed shared app to the verified backend
  once, then perform Android and iOS device integration/delivery checks in
  parallel where possible. Mobile builds may be manual. Web-specific work
  waits until both mobile targets are delivered. Do not duplicate the shared
  connection or feature work per target.

## D-035: React for Web instead of a KMP Web framework

- Confirmed answer: "for point one we are not going to use KMP framework but React".
- Source: user's correction to the proposed later-Web chunks.
- Affected areas: Web and potential cross-platform reuse boundaries.
- Supersedes: the KMP Web UI approach in D-018; Android/iOS remain shared KMP.
- Status: React is the Web UI direction. Whether React also has its own
  business/data logic, rather than reusing exported KMP logic, is unresolved.
  The proposed three Web chunks were not approved and must be revised.

## D-036: Independent React client against the shared contract

- Confirmed answer: "Separate React client with its own logic and API fakes, using the same API contract".
- Source: user's React sharing-boundary clarification.
- Affected areas: Web and shared KMP scope.
- Supersedes: remaining KMP/Web logic-sharing expectations in D-018; resolves
  the open sharing boundary in D-035.
- Status: React has its own business/data logic, UI, API fakes, and real-service
  connection against the same contract/backend. KMP code and the shared live
  connection in D-034 are shared between Android and iOS only. Web feature
  parity, local delivery, and the mobile-before-Web restriction remain unchanged.

## D-037: React with TypeScript

- Confirmed answer: "The Web app is a React + TypeScript project".
- Source: user's refinement of the React chunk proposal.
- Affected area: Web.
- Supersedes: none; refines D-035 and D-036.
- Status: confirmed stack constraint. The eight proposed React chunk boundaries
  have not yet been explicitly approved.

## D-038: Eight React and TypeScript chunks approved

- Confirmed answer: "Approve the eight chunks".
- Source: user's explicit Web chunk-boundary approval after specifying TypeScript.
- Affected chunks: web-foundation, web-theme, web-api-fakes, web-auth,
  web-recovery, web-kanban, web-board-transfer, web-integration.
- Supersedes: the unapproved KMP Web chunk proposal, not the approved mobile plan.
- Status: eight Web outcome boundaries approved. Web-specific work waits for
  mobile delivery, uses its own logic/fakes against the shared contract, and
  connects to the real backend only after fake-backed scope is complete.
  Complete dependency edges and detailed criteria still require map review.

## D-039: Complete map approved and tracker generation authorized

- Confirmed answer: "Approve this map and generate the tracker".
- Source: user's explicit complete-map review after the 26 chunks, 11 waves,
  dependency rationale, and linked scope/completion criteria were presented.
- Affected scope: the complete graph and all 26 chunk documents.
- Approved revision: `4c415f3180cbf77459bd8362d4dd1229ec315e8d6ee079e73b9b326ea63f5ab4`.
- Supersedes: none; completes the map-approval gate for this snapshot.
- Status: approved. Generate the offline tracker, not the application.
  Future structural or chunk-document changes require fresh map approval.
