# Design-system planning decisions

**Status:** Confirmed by the user on 2026-12-14
**Scope:** Coordinated design-system foundations for Atlante web and mobile, plus a separate neutral token repository.

## Intent

Create reusable, Figma-backed design-system foundations for the web and Compose Multiplatform clients. Keep the existing cross-platform domain contract authoritative, and coordinate design-token values through one platform-neutral source with native adapters.

## Proposal destinations

- Create a web design-system OpenSpec change in `atlante-frontend`.
- Create a mobile design-system OpenSpec change in `atlante-mobile`.
- Create a separate OpenSpec change for the neutral design-token repository at `/Users/MassaG03/smp/agentic-bootcamp/atlante-design-tokens`.
- Do not put these client-only changes in `atlante-shared-specs`: its OpenSpec configuration permits only changes affecting backend, mobile, and web.

## Confirmed decisions

### Shared token source

- Use one dedicated, neutral token repository as the canonical source.
- Represent tokens in a small, documented, versioned JSON schema with explicit primitive and semantic groups and light/dark values. Semantic tokens alias primitives rather than repeating resolved values.
- Keep token names stable and additive; renaming or removing a token requires coordinated breaking changes.
- Keep Figma as the visual authority; update the JSON through manually reviewed changes.
- Each client keeps a pinned snapshot of the JSON. Do not fetch Figma or the token repository at runtime.
- Let each client own its local CSS or Kotlin generator from its pinned snapshot; commit the generated outputs and check freshness in CI. The token repository owns the schema, source data, documentation, and validation, not a shared client generator.
- Reject invalid schema/data and unresolved semantic aliases during repository validation.
- Follow the operating-system light/dark preference on both clients; do not add a theme-selection control.
- Shared semantic colors must use the same approved values on web and mobile.
- Map one Figma design unit to one CSS px on web and one dp/sp on Compose. Keep text scalable with platform settings.
- Bundle Inter as a self-hosted font only after its source and redistribution license are verified.

### Domain-label color compatibility

- Preserve the shared domain contract's 20 label-color identifiers; do not change the backend or wire/API enum as part of these client design-system changes.
- The existing Figma label picker has only `Accent`, `Success`, and `Warning` choices. Complete and approve Figma mappings for all 20 domain identifiers before implementing domain-colored label chips.
- Until then, the base design systems may provide the three verified semantic chip tones, but must not present them as the complete domain-label palette or guess a mapping.

### Shared component foundation

- Keep scope to verified reusable primitives: theme and typography foundations, buttons, single-line and multiline fields, semantic chips, banners, icons, explicit sheet/dialog variants, toast, skeleton, checkbox, and navigation-item primitive.
- Exclude feature composites and product flows such as auth stories, board/task/column components, and shared-label CRUD screens. Those flows can consume the foundation in separate feature work.
- Expose sheet and dialog layout variants explicitly; do not invent width thresholds or automatic layout selection.
- Field components present caller-provided validation and error state; feature/domain logic applies the existing shared text-validation rules.
- Keep user-facing text localizable and supplied by callers or the clients' existing localization mechanisms.
- Do not invent motion behavior not specified by Figma.

### Mobile-specific decisions

- Add a dedicated `:core:designsystem` module.
- Use the Figma Touch button size by default. Keep the 44-unit visual size while maintaining 48dp Android and 44pt iOS interaction targets.
- Use platform window-size classes for adaptive helpers; do not define new Atlante-specific width cutoffs in this change.
- Add a non-product component gallery for development and previews while retaining the temporary navigation shell.

### Web-specific decisions

- Use Compact buttons by default; keep the Touch size available to consumers.
- Build web primitives with native React/CSS and no new component-library dependency; expose a dev-only in-app component showcase rather than adding Storybook.
- Integrate the new theme and primitives into the existing responsive shell without changing its established navigation behavior or breakpoints.
- Verify responsive visuals manually in a browser; do not add Playwright for this change.

### Mobile component implementation

- Theme the existing Compose Material 3 components for the design system rather than building a separate custom primitive library on Compose Foundation.

### Accessibility and acceptance

- Defer manual accessibility acceptance to feature work. Do not claim a WCAG conformance audit as part of these design-system changes.
- Preserve native semantics, accessible names, and designed focus states in the components.
- Exercise the mobile gallery on Android and iOS, and include relevant module build/test and generated-token freshness checks in CI.

## Figma evidence

Inspected the Atlante Figma file `O61wxesxW9PyN7Yu84gHqm`:

- [00 Design System, node `2317:2`](https://www.figma.com/design/O61wxesxW9PyN7Yu84gHqm/Gregorio-Massara-s-team-library?node-id=2317-2)
- [03 Shared Labels, node `2326:4`](https://www.figma.com/design/O61wxesxW9PyN7Yu84gHqm/Gregorio-Massara-s-team-library?node-id=2326-4)
- [07 Shared States, node `2326:8`](https://www.figma.com/design/O61wxesxW9PyN7Yu84gHqm/Gregorio-Massara-s-team-library?node-id=2326-8)

### Verified token values

The file contains `Graphite Primitives`, `Color Light`, `Color Dark`, `Spacing`, `Radius`, and `Typography Primitives` variable collections.

| Semantic color | Light | Dark |
|---|---|---|
| Background/canvas | `#F5F6F8` | `#13171D` |
| Background/surface | `#FFFFFF` | `#1C212A` |
| Background/subtle | `#EEF0F4` | `#232A35` |
| Text/primary | `#242A35` | `#E2E7EF` |
| Text/muted | `#626B7A` | `#A4AFBF` |
| Border/default | `#DCE0E7` | `#36404F` |
| Accent/primary | `#3F56B5` | `#A7B8FF` |
| Accent/subtle | `#E9EDFC` | `#2C3758` |
| Text/on-accent | `#FFFFFF` | `#18244C` |
| Feedback/success | `#37654C` | `#A0CFAD` |
| Feedback/success-subtle | `#E8F1EB` | `#243D30` |
| Feedback/warning | `#7D5A22` | `#E5C28E` |
| Feedback/warning-subtle | `#F7EFDF` | `#403624` |
| Feedback/danger | `#983E40` | `#F0B2B4` |
| Feedback/danger-subtle | `#FBECEE` | `#46292E` |

- Spacing tokens: `xs=4`, `sm=8`, `md=12`, `lg=16`, `xl=24`, `2xl=32`.
- Radius tokens: `sm=8`, `md=10`, `lg=14`.
- Typography primitives: Inter weights 400/500/600 and sizes 10, 11, 12, 14, 21, 23, 25, 28, 30.
- Named `Graphite/*` text styles include caption 10/15, metadata 11/16, label 12/16, body 14/21, section heading 21/27, page heading 23/28, panel heading 25/31, and phone heading 28/35 (size/line-height, px; use their named weights and letter spacing from Figma).
- The `size/display=30` primitive has no corresponding named Graphite text style in the inspected style list.

### Verified component and state inventory

- Buttons: Compact 38 and Touch 44, each with Default, Hover, Pressed, Focus, Disabled, and Loading states in both themes.
- Single-line inputs: Empty, Filled, Focused, Required Error, and Save Error in both themes.
- Multiline inputs: Empty, Filled, Focused, and Save Error in both themes.
- Label chip tones: Accent, Success, and Warning only.
- Error/warning/success banners; light/dark icons; default/selected navigation item; side/bottom sheets; centered/bottom neutral and warning dialogs; light/dark toast and skeleton variants; checked/unchecked checkbox.
- The Shared Labels page supplies feature-specific populated/empty/loading/load-failure lists, create/edit required-name and duplicate-name states, saving/save-failure states, and delete warning/deleting/delete-failure flows. These do not make those feature screens part of the base component scope.
- The shared domain-label contract supplies 20 symbolic color names, but the inspected Figma picker has only the three choices listed above.

## Planning calls

- Treat the `Graphite/*` styles and Graphite token collections as canonical. Do not use the unprefixed `Header 1`, `Header 2`, and `Body` styles as canonical without further design confirmation; they conflict with the Graphite hierarchy.
- Keep the unresolved display typography role out of generated semantic style mappings until Figma defines its complete style metrics.
- Keep Figma as an authoring/design source only. The committed JSON snapshots and generated native adapters are the reproducible build inputs.

## Out of scope

- Backend/domain/API changes, including changes to the 20 label-color identifiers.
- Product feature screens and flows, including shared-label CRUD, auth, board/task/column composites, and feature-specific empty/error copy.
- Automatic sheet/dialog breakpoint selection.
- Runtime token downloads, Figma CI access, offline caching, analytics, and authentication behavior.
- Manual accessibility acceptance or a formal WCAG conformance claim in these design-system changes.
