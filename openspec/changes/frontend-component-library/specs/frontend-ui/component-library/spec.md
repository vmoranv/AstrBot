# Spec Delta

## Purpose

Dashboard 前端提供一套分层、可复用、可治理的 Vue 组件库，使组件边界、公开 API、主题样式、交互模式、复用准入与工程流程在整个 dashboard 内保持一致，并让每一次改动都可评审、可测试、可回滚。

## ADDED Requirements

### Requirement: Layered component ownership

Every UI component SHALL belong to exactly one layer: the base UI library (L0), business-agnostic primitives (L1 `ui/`), cross-feature domain components (L2 `shared/`), single-feature components (L3), or route-level views (L4). Imports SHALL only point to the same or a lower layer.

#### Scenario: A primitive depends on a feature

- **WHEN** an L1 component imports a Pinia store, API client, view, or another feature's private component
- **THEN** lint fails and the change is rejected in review

#### Scenario: A view duplicates shared structure

- **WHEN** the same UI structure appears in more than one view
- **THEN** it is moved to the lowest layer that can own it instead of being copied again

### Requirement: Reuse promotion threshold

A UI structure SHALL NOT be promoted into a reusable component before it has at least three real usages whose variation points can be expressed through a small, stable API.

#### Scenario: A structure reaches its second usage

- **WHEN** a structure is used a second time
- **THEN** it remains local until a third usage appears, unless the second usage cannot be delivered without extracting it

#### Scenario: Speculative abstraction

- **WHEN** a component or prop is introduced only for a hypothetical future use
- **THEN** review rejects it as over-engineering

### Requirement: Component public API contract

Reusable components SHALL separate responsibilities: props carry data, behavior, and bounded variants; slots carry structure and rich content; events notify the parent. Controlled state SHALL use `modelValue` with `update:modelValue`. Data-driven components SHALL expose explicit `loading`, `empty`, `error`, and `disabled` states rather than leaving each caller to rebuild them.

#### Scenario: A data-driven component is consumed by a new caller

- **WHEN** a caller renders a list, table, or panel that can be loading, empty, or failed
- **THEN** the component provides those states and the caller does not hand-roll them

#### Scenario: Variant flags multiply

- **WHEN** a component would need multiple mutually exclusive boolean props to express a variant
- **THEN** the variant is expressed as a single string union prop instead

#### Scenario: Advanced customization is needed

- **WHEN** a caller needs to customize a region beyond the provided props
- **THEN** the component exposes a named slot or accepts `class` / `style` instead of requiring a source change

### Requirement: Backward-compatible API evolution

Component props, events, and slots SHALL be treated as public API. Adding an optional prop, slot, or event is compatible; removing or renaming an existing API, changing its meaning, or silently changing a default is breaking and SHALL follow the deprecation lifecycle.

#### Scenario: A breaking change is proposed

- **WHEN** a component removes or renames a public prop, event, or slot without a deprecation period
- **THEN** review blocks the change until a deprecation path, owner, replacement, and removal version are recorded

#### Scenario: A compatible addition is made

- **WHEN** an optional prop, slot, or event is added
- **THEN** existing callers keep working and the addition is documented in the component README

### Requirement: Token-based theming

Component colors, radii, spacing, shadows, and animation durations SHALL come from design tokens or theme variables. Individual components SHALL NOT hard-code brand colors or feature-specific palettes.

#### Scenario: A component needs a theme color

- **WHEN** a component needs a color or radius
- **THEN** it references a semantic token or theme variable, and light/dark mode both update without component-level media queries

#### Scenario: A new color is required

- **WHEN** no existing token expresses the need
- **THEN** a semantic token is added first and the component references it, rather than inlining a hex value

### Requirement: Consistent interaction patterns

Dialogs, confirmations, notifications, async states, tables, and forms SHALL use the shared interaction primitives. New inline implementations of these patterns SHALL NOT be introduced.

#### Scenario: A dialog is added

- **WHEN** a feature opens a modal dialog
- **THEN** it uses the shared dialog primitive, passes its title and actions through the defined slots, and does not copy the title class or action layout

#### Scenario: A confirmation is requested

- **WHEN** the user must confirm an action
- **THEN** the shared confirmation primitive is used; `window.confirm` is not used

#### Scenario: A notification is shown

- **WHEN** the UI needs to report success, error, warning, or info
- **THEN** the shared toast entry point is used instead of a new inline snackbar

### Requirement: Internationalization boundary

Business-agnostic L1 components SHALL NOT import the i18n runtime; they SHALL receive user-facing text through props or slots. New translation keys SHALL be present in every supported language pack, and sentences SHALL NOT be assembled by concatenation.

#### Scenario: A shared primitive needs a label

- **WHEN** an L1 component needs a label or message
- **THEN** the caller supplies it through props or slots, and the component remains usable in any locale

#### Scenario: A new key is added

- **WHEN** a feature adds a translation key
- **THEN** all supported language packs contain the key and the i18n check passes

### Requirement: Naming and file conventions

Component files SHALL use multi-word PascalCase; directories SHALL use kebab-case; L1 components SHALL use the `App` prefix; variables, functions, and props SHALL use lowerCamelCase; types and interfaces SHALL use UpperCamelCase; module-level constants SHALL use CONSTANT_CASE. snake_case directory names SHALL NOT be added.

#### Scenario: A new component directory is created

- **WHEN** a contributor adds a component directory
- **THEN** the directory uses kebab-case and the component file uses multi-word PascalCase

### Requirement: Type safety for public API

New components SHALL use `<script setup lang="ts">`. Public props, emits, and slots SHALL be typed. `any` SHALL NOT appear in a public API; `unknown` plus narrowing SHALL be used when a type is genuinely open.

#### Scenario: A typed component is added

- **WHEN** a new reusable component is written
- **THEN** it uses `<script setup lang="ts">`, typed props/emits, and no `any` in its public surface

#### Scenario: An existing Options API component is edited

- **WHEN** a contributor modifies an Options API component
- **THEN** new Options API components are not introduced and the touched component is migrated when the change is already substantial

### Requirement: Semantic templates and accessibility

Templates SHALL use semantic elements for their purpose. Clickable `div` elements SHALL NOT be used in place of buttons or links. Interactive elements SHALL have accessible names, dialogs SHALL manage focus and support Escape unless explicitly persistent, and state SHALL NOT be conveyed by color alone.

#### Scenario: An icon-only button is added

- **WHEN** a control shows only an icon
- **THEN** it has an `aria-label` or equivalent visible text

#### Scenario: A modal dialog is opened

- **WHEN** a dialog is displayed
- **THEN** focus is managed, Escape closes it unless `persistent` is set, and the dialog has an accessible title

### Requirement: Component documentation

Every L1 and L2 component SHALL have documentation covering its purpose, when to use and when not to use it, a minimal copyable example, the props/slots/events table with defaults, accessibility notes, and a change record. Documentation SHALL be updated in the same change as the code.

#### Scenario: A shared component is promoted

- **WHEN** a component is promoted to L1 or L2
- **THEN** its README exists and is linked from the barrel export or component index

#### Scenario: A public API changes

- **WHEN** a prop, event, slot, or default changes
- **THEN** the component documentation and change record are updated in the same change

### Requirement: Co-changed, hermetic tests

Production changes SHALL include tests in the same change. Component tests SHALL be small tests: single process, hermetic, with no real network, real time, shared mutable state, or execution-order dependence. Tests SHALL fail when the behavior they cover breaks, and flaky tests SHALL be quarantined and fixed within five days.

#### Scenario: A component behavior is added

- **WHEN** a component gains or changes behavior
- **THEN** a test that fails when that behavior breaks is added in the same change

#### Scenario: A test depends on the environment

- **WHEN** a test needs network, real timers, or shared state
- **THEN** it uses fakes or an in-memory boundary and remains hermetic

### Requirement: Small, independently reviewable changes

Each change SHALL deliver one logical change. Refactoring, behavior changes, and formatting SHALL NOT be mixed. Changes SHOULD stay near 200 lines, SHALL be split above 400 lines unless justified, and SHALL require prior reviewer agreement above 800 lines. A change that introduces a public API SHALL include at least one real caller in the same change.

#### Scenario: A large migration is proposed

- **WHEN** a change would touch many features at once
- **THEN** it is split by layer or by feature into changes that each build, pass checks, and can be reverted independently

#### Scenario: A new public API is added

- **WHEN** a new component, prop, or composable is introduced
- **THEN** the same change contains a real caller, so no unused API is merged

### Requirement: Review standard and escalation

Review SHALL approve a change when it definitely improves overall code health, even if it is not perfect. Reviewers SHALL evaluate design, functionality, complexity, tests, naming, comments, style, documentation, and every changed line, and SHALL use `Nit:` for non-blocking suggestions. The first review response SHOULD occur within one business day.

#### Scenario: A change is functionally correct but stylistically imperfect

- **WHEN** a change improves code health and follows the documented style without introducing new debt
- **THEN** it may be approved with non-blocking `Nit:` comments instead of being blocked for perfection

#### Scenario: A reviewer disagrees on preference

- **WHEN** the disagreement is about style not covered by the style guide
- **THEN** existing codebase consistency decides, and unresolved conflicts escalate to the module owner

### Requirement: Deprecation lifecycle

Every deprecated component, prop, event, or slot SHALL carry `@deprecated`, an owner, a replacement, a removal version or date, and a tracking issue. Deprecated API SHALL be removed at its deadline; permanent compatibility layers SHALL NOT be maintained. A shim SHALL delegate to the replacement and SHALL NOT duplicate logic.

#### Scenario: An API is deprecated

- **WHEN** an API is marked deprecated
- **THEN** its documentation carries a deprecation banner and new references are flagged by tooling

#### Scenario: The removal deadline arrives

- **WHEN** the recorded removal version is reached
- **THEN** the deprecated code and its documentation are deleted

### Requirement: Code health and dead code elimination

Components and structures with zero references SHALL be removed. Commented-out code, debug logging, unused imports, and anonymous TODOs SHALL NOT be merged. TODOs SHALL name an owner and a tracking reference.

#### Scenario: An unreferenced component is found

- **WHEN** a component has no importers and no dynamic reference
- **THEN** it is deleted in a dedicated change rather than kept indefinitely

### Requirement: Governance and measurable health

L1 components SHALL be owned by the frontend infrastructure owner; L2 components SHALL be co-owned by the owner and the first consumer; L3 components SHALL be owned by the feature owner. Component health metrics — hard-coded colors, inline snackbars, Options API files, unreferenced components, and new `any` / `!important` usages — SHALL be surfaced in changes and reviewed monthly. Introducing a new UI dependency SHALL require a documented rationale.

#### Scenario: A shared component has no clear owner

- **WHEN** a component is promoted to L2
- **THEN** an owner is recorded before the change is merged

#### Scenario: A health metric regresses

- **WHEN** a metric such as inline snackbars, `!important` files, or unreferenced components worsens
- **THEN** the regression is addressed before new feature work continues on that area

### Requirement: Module public surface

Every newly created layer or feature directory SHALL expose exactly one public entry point (`index.ts`). Existing directories SHALL be migrated to the same shape before their internal files are treated as private. Code outside a module SHALL import only from that entry point and SHALL NOT import internal files by deep path. The `ui/` layer SHALL be the only adapter to Vuetify; layers above L1 SHALL NOT depend on Vuetify internal classes or undocumented behavior.

#### Scenario: A deep import is added

- **WHEN** code imports a file inside another module by path instead of importing the module's public entry point
- **THEN** the layer-boundary check fails for new code, or warns for existing code, and review requires the import to move to the public surface

#### Scenario: Vuetify is upgraded

- **WHEN** the Vuetify version changes
- **THEN** only the `ui/` adapter layer may need changes, and components above L1 keep their public API

#### Scenario: A symbol is exported

- **WHEN** a component or type is added to a public entry point
- **THEN** the same change contains a real caller, so no unused public API is merged

### Requirement: Typed UI preferences

UI preferences SHALL be defined by a typed schema with versioned defaults. Stored values SHALL be validated and SHALL fall back to defaults when malformed or older than the supported version. Preferences SHALL be persisted under a namespaced key. Preference changes SHALL be projected to CSS variables, and components SHALL consume tokens rather than reading the preference store directly. A preference SHALL NOT be added without a real consumer.

#### Scenario: Stored preferences are invalid

- **WHEN** local storage contains an unknown value, a wrong type, or an older version
- **THEN** the default is used, the value is repaired, and the UI still renders

#### Scenario: A preference changes at runtime

- **WHEN** the user changes theme, density, or locale
- **THEN** the corresponding `:root` variables update through the single theme-sync path

#### Scenario: A speculative preference is proposed

- **WHEN** a preference has no real consumer
- **THEN** review rejects it as over-engineering

### Requirement: Governance encoded in tooling

Repository hooks and CI SHALL enforce the process rather than rely on documentation alone. Pre-commit SHALL lint and format staged files; pre-push SHALL run type checking; commit messages SHALL follow conventional commits; CI SHALL run lint, type check, build, unit tests, component metrics, and a circular-dependency check. A bypass SHALL be allowed only when the reason is recorded in the change.

#### Scenario: A commit message is invalid

- **WHEN** a commit message does not follow conventional commits
- **THEN** the commit is rejected with the expected format

#### Scenario: Type checking fails

- **WHEN** type checking reports an error
- **THEN** the push is blocked, unless the author bypasses the hook and records the reason

#### Scenario: A circular dependency is introduced

- **WHEN** a change creates an import cycle
- **THEN** CI fails and reports the cycle

### Requirement: Lint rule baseline

Lint SHALL run from a single shared, version-controlled configuration locally and in CI. The configuration SHALL be the repository's chosen preset plus repository-specific overrides; it SHALL cover Vue correctness and component style, TypeScript, accessibility, layer boundaries, scoped styles, and unused code. Repository-specific rules SHALL require a failing fixture. Existing violations SHALL be baselined and SHALL NOT increase.

#### Scenario: A new Options API component is added

- **WHEN** a `.vue` file outside the documented migration list uses the Options API
- **THEN** lint reports an error and points to `<script setup>`

#### Scenario: A deep import crosses a public surface

- **WHEN** code imports an internal file instead of the module's `index.ts`
- **THEN** the layer-boundary check reports an error naming the public entry point

#### Scenario: A style block is not scoped

- **WHEN** a component adds a top-level style block that is neither `scoped` nor `module`
- **THEN** lint reports an error

#### Scenario: A rule has no failing fixture

- **WHEN** a repository-specific lint rule is proposed without a fixture that fails without it
- **THEN** review rejects the rule until the fixture exists

#### Scenario: The warning baseline grows

- **WHEN** the number of lint warnings exceeds the recorded baseline
- **THEN** CI fails and the change must fix the regression or update the baseline with a reason

### Requirement: TypeScript module style

`.ts` modules and `<script setup lang="ts">` blocks SHALL use named exports, except for the compiled default export of a Vue SFC. Exported functions and composables SHALL declare explicit return types as a repository-local policy; type-only imports SHALL use `import type`; public types SHALL use `unknown` rather than `any`. Top-level exports SHALL have JSDoc. `@ts-ignore`, `console.log`, `debugger`, and commented-out code SHALL NOT be merged.

#### Scenario: A module is added

- **WHEN** a `.ts` module is created
- **THEN** it uses named exports and its top-level exports have JSDoc

#### Scenario: A type escape hatch is needed

- **WHEN** `any` or an error suppression is unavoidable
- **THEN** an inline reason is recorded and the suppression is limited to the smallest scope

### Requirement: Readability and size budgets

Components SHALL have a single responsibility. Component files SHOULD stay within the documented template, script, and total-size budgets; functions SHOULD stay within the complexity budget; a component above the hard threshold SHALL be split or SHALL carry a documented justification. Review SHALL reject abstractions that exist only for hypothetical future use.

#### Scenario: A component exceeds the hard threshold

- **WHEN** a component exceeds the agreed hard size threshold
- **THEN** it is split, or the change records why it cannot be split yet

#### Scenario: A speculative abstraction is proposed

- **WHEN** a prop, option, or layer exists only for a future use that is not required now
- **THEN** review rejects it

### Requirement: Scoped styles and CSS hygiene

Component styles SHALL be scoped. Vuetify overrides SHALL use `:deep()` limited to the component root. New `!important` SHALL NOT be introduced, and existing uses SHALL decrease. Component-level global styles and broad global selectors SHALL NOT be added. Colors SHALL reference tokens; literal hex SHALL appear only in token definitions or documented third-party exceptions.

#### Scenario: An unscoped style block is added

- **WHEN** a component adds a style block without `scoped`
- **THEN** review blocks it

#### Scenario: A Vuetify override is needed

- **WHEN** a component overrides Vuetify internals
- **THEN** it uses `:deep()` at the component root instead of a broad selector

#### Scenario: A new `!important` is added

- **WHEN** a change adds `!important`
- **THEN** lint flags it and the change must justify it or remove it

### Requirement: Documentation, comments, and change records

Comments SHALL explain why rather than what. Top-level exports, public composables, and public utilities SHALL have JSDoc. TODOs SHALL name an owner and a tracking reference. Each change SHALL describe what changed, why, and the risk; one-off report files SHALL NOT be added.

#### Scenario: An anonymous TODO is added

- **WHEN** a TODO lacks an owner or a tracking reference
- **THEN** review blocks it

#### Scenario: Behavior or API changes

- **WHEN** behavior, API, build, or test procedure changes
- **THEN** the same change updates the affected documentation and change record

### Requirement: Knowledge sharing and design records

Changes that span modules, cross layers, or are hard to reverse SHALL have a design record before implementation. Component READMEs SHALL remain the primary usage reference and SHALL contain runnable examples. Recurring review feedback SHALL become a lint rule or a documented guideline instead of being fixed once.

#### Scenario: A cross-module change is proposed

- **WHEN** a change spans modules or is hard to reverse
- **THEN** a design record exists before the code is written

#### Scenario: The same review comment recurs

- **WHEN** the same review comment is made more than once
- **THEN** it is converted into a lint rule or a documented guideline

### Requirement: Architectural fitness functions

Every architectural property in this spec SHALL have an automated check with a named signal, tool, threshold, failure action, and owner. A property without a check SHALL be treated as a review question, not a constraint. Checks SHALL report file, line, and repair guidance; a check that reports only a score SHALL NOT be a merge gate. Baselines SHALL be recorded as numbers and SHALL NOT regress without a documented reason.

#### Scenario: A property has no check

- **WHEN** an architectural rule is stated but no automated check exists for it
- **THEN** it is listed as a review question and is not claimed as enforced

#### Scenario: A baseline regresses

- **WHEN** a recorded check baseline worsens
- **THEN** CI fails and the change either fixes the regression or updates the baseline with a reason

### Requirement: Reuse and duplication checks

Reuse SHALL be judged by measured signal, not intuition. Token-level clones SHALL be detected across Vue blocks and TS/JS with a copy-paste detector using an explicit, non-zero baseline. Structural similarity SHALL be computed from normalized SFC template subtrees, ignoring text and dynamic expressions. A structure SHALL become a promotion candidate only when it appears in at least three files or three feature domains. Report artifacts SHALL NOT be committed to the repository.

#### Scenario: A structure repeats across features

- **WHEN** the same normalized template structure appears in three or more feature domains
- **THEN** it is reported as a promotion candidate and evaluated under the reuse admission rule

#### Scenario: A small duplication is flagged

- **WHEN** a clone falls below the configured token or line threshold
- **THEN** it is not reported as a candidate

#### Scenario: A detector writes a report

- **WHEN** a duplication check produces a report file
- **THEN** the file is emitted as a CI artifact or temporary output and is not committed

### Requirement: Slop detection

Slop SHALL be defined as code with no justification for existing, independent of who wrote it. Detectable tells — speculative abstractions, orphan code, fake documentation, swallowed errors, copied logic, placeholder content, and ungrounded visual defaults — SHALL be enforced by deterministic checks with failing fixtures. A gate SHALL report a specific, explainable violation with file and line rather than an opaque score.

#### Scenario: A speculative abstraction is added

- **WHEN** a prop, option, layer, or interface exists only for a future consumer
- **THEN** review rejects it under the readability and size budgets

#### Scenario: A swallowed error is introduced

- **WHEN** a change adds an empty catch block or an unexplained error suppression
- **THEN** a deterministic check reports the file and line and the change is blocked

#### Scenario: A heuristic score is produced

- **WHEN** a tool reports only an aggregate score without a named violation
- **THEN** the result is reported for inspection and does not block the change
