# Audit: frontend-component-library change vs. current repo

Audit of the `frontend-component-library` OpenSpec change. Every claim in the
proposal / design / spec / tasks was checked against the current `dashboard/`
code. A dependency scan covered 317 front-end modules (`.vue/.ts/.js/.mjs`).

What this repo does: AstrBot is a chat-bot platform with a Python (FastAPI)
backend and a Vue 3 / Vuetify dashboard. This change only targets the
dashboard's component library layering and governance. Assumed load: one
operator in a browser, served by one backend with concurrent sessions. The
real pressure on module boundaries comes from many people landing CLs in
parallel, not from request rate.

Status: all findings below are now reflected in `design.md`, `spec.md`,
`tasks.md` and `proposal.md`. This file records what was wrong and where the
fix landed.

## Must fix

1. **Real import cycle inside the shared module** (`dashboard/src/components/shared/{ProviderSelectMenu,AstrBotConfig,ConfigItemRenderer,ProviderSelector}.vue`)
   - **What this is:** `ProviderSelectMenu.vue:463` imports `AstrBotConfig` → `AstrBotConfig.vue:5` imports `ConfigItemRenderer` → `ConfigItemRenderer.vue:292` imports `ProviderSelector` → `ProviderSelector.vue:13` imports back `ProviderSelectMenu`. Four-node closed loop, confirmed by the dependency scan.
   - **Problem:** D24 calls L2 a public surface with private internal files. The cycle means these four components cannot be compiled or unit-tested independently, and the promise "upgrade Vuetify, change only L1" breaks here.
   - **Fix:** Make `ProviderSelector` a pure display component and pass the picker callback from `ConfigItemRenderer`; cut the `ProviderSelector → ProviderSelectMenu` edge. Landed as task 1.9; recorded in D24.
   - **If we skip it:** Phase 1/2 migrations hit circular-initialization bugs, and the cycle check starts with a red baseline.

2. **Store and router import each other** (`dashboard/src/stores/auth.ts:4` ↔ `dashboard/src/router/index.ts:5`)
   - **What this is:** `auth.ts` imports `{ router }` for post-login redirects (`:57-76`); `router/index.ts` imports `useAuthStore` for the guard. Two infrastructure modules form a bidirectional dependency.
   - **Problem:** The spec requires one-way module dependencies; here `router.beforeEach` and `auth.login` initialization order depends on load order.
   - **Fix:** `login()` returns a result, the caller (view) does `router.push`; router keeps only `has_token()` reads. Landed as task 1.10.
   - **If we skip it:** Any attempt to make auth a testable store cannot get past this cycle.

3. **L2 shared depends upward on L3 features** (`shared/AgentConfigSelector.vue:29`, `shared/ProviderSelectMenu.vue:465`, `shared/PersonaSelector.vue:35,38`)
   - **What this is:** `shared/AgentConfigSelector` imports `subagent/AgentConfigManager`; `shared/ProviderSelectMenu` imports `provider/ProviderChatCompletionPanel`; `shared/PersonaSelector` deep-imports `folder/BaseFolderItemSelector` and `folder/types`.
   - **Problem:** Directly violates D1 and the spec "Imports SHALL only point to the same or a lower layer."
   - **Fix:** Move the two feature-coupled selectors into their feature dirs or inject via slot; `PersonaSelector` imports from the `folder` barrel. Landed as task 1.11.
   - **If we skip it:** The layer-boundary rule fires broadly the day it lands, and the team adds legacy exceptions, turning D1 into a paper rule.

4. **A whole parallel i18n module is dead code (689 lines)** (`src/i18n/loader.ts` 270, `validator.ts` 387, `tools/index.ts` 32)
   - **What this is:** `I18nLoader`, `I18nValidator`, `generateMissingKeys` are only re-exported by `tools/index.ts`; nothing consumes them. The live path is `translations.ts:9` + `composables.ts:44`.
   - **Problem:** `loader.ts:29-66` registers 31 modules while `en-US` alone has 36 JSON files (missing stats, command, knowledge-base/*), so it is wrong even if used. Two i18n implementations coexisting is the exact "dual track" anti-pattern the doc lists.
   - **Fix:** Delete all three files plus the `vue-i18n` dependency. Key checking is already done by `scripts/check-i18n-keys.mjs` (CI runs it). Landed as task 1.7.
   - **If we skip it:** Newcomers assume `I18nLoader` is current and add keys to its stale registry, which CI never checks.

5. **The lint proposal could not run as written** (`design.md` old Appendix E, old `tasks.md` 1.8/1.12/1.13)
   - **What this is:** `vue/enforce-style-attribute` needs eslint-plugin-vue ≥ 9.20 (repo pins 9.17); `import/no-default-export` and `no-internal-modules` come from `eslint-plugin-import`, which is not installed; the three other plugins were not installed either; the `no-restricted-imports` negation pattern (`@/components/*/**` + `!…/index.ts`) is unreliable under gitignore semantics; `vue/block-order` was configured `['script','template','style']` while C1 requires template first; the `@/views/*` ban was global and would have flagged two legitimate same-layer imports.
   - **Problem:** Phase 0 would stall on "rule not found", and the first wiring of the ratchet would fail on 158 files.
   - **Fix:** Switch the whole lint toolchain to `@antfu/eslint-config` (ESLint 9 + flat config), which supplies Vue / TS / imports / unused code / JSDoc / a11y in one config; use `regex` instead of gitignore patterns; scope the `views` ban to `src/components/**`; align block order with C1. Landed as D27, Appendix E, tasks 1.1–1.3.
   - **If we skip it:** The governance layer stays a document.

6. **Vuetify v4 migration rules were configured as "deprecation" rules** (old `design.md:784`)
   - **What this is:** `no-deprecated-typography`, `no-legacy-grid-props`, `no-elevation-overflow`, `no-deprecated-snackbar` belong to the v3→v4 migration preset, not to the base deprecation set. `no-deprecated-typography` flags `text-h1…text-h6`.
   - **Problem:** The repo has 124 `text-h3` usages, 117 of which are the dialog-title class mandated by `AGENTS.md` rule 9, and C2's `AppDialog` reference implementation uses it too.
   - **Fix:** Drop the Vuetify plugin entirely from the baseline; the v4 migration rules are noted as "enable when upgrading Vuetify". Landed in D27.
   - **If we skip it:** CI goes red on day one, or someone edits `AGENTS.md` to make it pass.

## Should fix

7. **Baseline numbers in the doc were wrong** (old `design.md:52,1165,1167,403`, `proposal.md:9`)
   - **What this is:** dialog title class recorded as 25, actually **117 occurrences / 69 files**; languages recorded as 5, actually **4**; `lang="scss"` recorded as 0, actually 4; hex recorded as 181, actually 176; non-scoped style blocks recorded as 21, actually 20 files.
   - **Problem:** The ratchet sets `--max-warnings` from these numbers; a baseline off by 4.7× makes CI fail on first wiring or get quietly loosened.
   - **Fix:** Rewrote Appendix B and the Goals table with measured values. C5 now says 4 language packs.
   - **If we skip it:** The "no new regressions" gate is built on wrong numbers.

8. **Phase 1 acceptance depended on a test runner that did not exist yet** (old `tasks.md:24-30` vs `:49`)
   - **What this is:** Tasks 2.1–2.7 verified with `pnpm test:unit`, but Vitest and the script only arrived in Phase 3.
   - **Problem:** Phase 1 verification could not run as written.
   - **Fix:** Moved Vitest to task 1.0, the first task of Phase 0.
   - **If we skip it:** The team writes code first and adds tests later — the opposite of the spec's co-changed test rule.

9. **Seven Open Questions were unanswered while tasks assumed the answers** (old `design.md:1049-1066`)
   - **What this is:** Renderer direction, test runner, coverage gate, preferences timing, hook choice, ESLint version, and gate-vs-report were all open; 3.2/3.3 hard-coded "V4 only + shim".
   - **Problem:** A wrong guess wastes all of Phase 2.
   - **Fix:** Test runner, hook tool, and ESLint version are now decided (Vitest, `simple-git-hooks` + `lint-staged`, ESLint 9 + antfu). Remaining open questions reduced to 10, with 1/3/7/8 flagged as blocking Phase 1.
   - **If we skip it:** Mid-course direction changes create the "long-term dual track" this change exists to eliminate.

10. **`useUiPreferences` proposed five fields, three without consumers** (old `tasks.md:32`)
    - **What this is:** `tablePageSize`, `toastDuration` have zero references; `density` appears only as a Vuetify prop, not as a preference.
    - **Problem:** The spec says "A preference SHALL NOT be added without a real consumer", and D25 says the same.
    - **Fix:** Task 2.9 now introduces only `themeMode` and `locale`. D25 documents why the other three are deferred.
    - **If we skip it:** The spec's first rule is violated by the spec's own task list.

11. **A type leaks from a feature component into a composable** (`src/composables/useProjects.ts:3`)
    - **What this is:** `useProjects()` imports `type { Project } from '@/components/chat/ProjectList.vue'`, taking a domain type out of an SFC.
    - **Problem:** C6 wants domain types exported from a single source; today the type lives in the component, welding the composable to chat.
    - **Fix:** Move `Project` to `components/chat/types.ts`, export from the chat barrel. Landed as task 1.12.
    - **If we skip it:** Splitting `Chat.vue` drags the type along and causes a chain of edits.

12. **The barrel rule had no migration path for 11 of 12 directories** (spec vs old `tasks.md:9`)
    - **What this is:** The spec said every layer and feature directory SHALL expose `index.ts`; only `shared/` had a task. Nine files deep-import `@/components/folder/*`.
    - **Problem:** The boundary rule would be violated on day one.
    - **Fix:** Spec now says new directories must have a barrel and existing ones migrate before their internals are treated as private; tasks 1.13 and 1.14 cover `shared/` and the `folder` deep imports; Open Question 8 decides the remaining 11 directories.
    - **If we skip it:** Rules land as violations and get disabled.

13. **"Named exports only" and "JSDoc on top-level exports" had no tool or task** (old `design.md:615,1189`)
    - **What this is:** Both were stated as enforced; neither the rule matrix nor the tasks installed anything for them. 12 `.ts` files use `export default`.
    - **Problem:** Rules with no execution point.
    - **Fix:** `.ts` default export is now a `no-restricted-syntax` override (task 1.2) with a migration task (4.10); JSDoc is covered by antfu's `jsdoc` config plus task 2.10.
    - **If we skip it:** Monthly reviews count them as "governed" while nobody checks.

14. **`window.confirm` zero-target hit the shared confirm utility** (old `tasks.md:28`)
    - **What this is:** `src/utils/confirmDialog.ts:30` uses `window.confirm` as its fallback, and 20 files call it.
    - **Problem:** The acceptance condition could not be met without silently deleting a degradation path.
    - **Fix:** Task 2.5 now explicitly removes the fallback and requires a test for the failure path.
    - **If we skip it:** Either the acceptance is edited or a fallback disappears unnoticed.

15. **C4 mandated `vee-validate + yup` for all forms** (old `design.md:392`)
    - **What this is:** `vee-validate` is used in 1 file, `yup` in 13.
    - **Problem:** A "unify interaction patterns" rule quietly became a form-library migration with no task and no dependency rationale.
    - **Fix:** C4 now says new forms prefer `vee-validate + yup`, existing forms are not forced to migrate.
    - **If we skip it:** Phase 2 grows a large unplanned form rewrite.

16. **No formatter config existed, and the `lint` script carried eslintrc-only flags** (old `design.md:135,642,773`)
    - **What this is:** No `.prettierrc*`, `prettier.config.*` or `.editorconfig` exists; the `lint` script used `--ext` / `--ignore-path`, which do not exist under flat config.
    - **Problem:** Formatting had no landing point, and the script would break the moment ESLint 9 landed.
    - **Fix:** Formatting now runs through antfu's `formatters` (Prettier plugin) on the same `eslint --fix` path, with `stylistic: false` so two formatters cannot fight; `@vue/eslint-config-prettier` is removed, `prettier` is kept as the backend; `lint` / `lint:fix` split. Landed in D27 and task 1.1.
    - **If we skip it:** Formatting depends on each developer's local setup and diffs get noisy.

## Nice to have

17. **Mojibake comments in i18n and entry files** (`src/i18n/validator.ts:1-4`, `tools/index.ts:1`, `main.ts:8-20`, `types.ts:113-122`, `src/components/folder/index.ts`)
    - **What this is:** Chinese comments in these files were decoded as GBK then written as UTF-8; `main.ts:79,93` logs are garbled too.
    - **Problem:** C11 says comments explain "why"; garbled comments explain nothing, and garbled logs are hard to diagnose.
    - **Fix:** Re-decode those files and make the logs English. Landed as task 1.8; C11 lists the affected files.
    - **If we skip it:** Nobody can read the intent — though task 1.7 deletes most of it.

18. **CI does not run lint** (`.github/workflows/dashboard-ci.yml:91-104`)
    - **What this is:** CI runs only `i18n:check` and `pnpm build`.
    - **Problem:** "Governance in tooling" had no landing point.
    - **Fix:** Task 4.2 adds a read-only `pnpm lint` and `pnpm check:cycles` step.
    - **If we skip it:** All lint rules rely on manual review.

19. **Four L1 components were listed in the target layout with no task and no caller** (old `design.md:230-237`)
    - **What this is:** `AppPageHeader`, `AppToolbar`, `AppDataTable`, `AppSectionCard` appeared only in the directory diagram.
    - **Problem:** Conflicts with Rule of Three and with "a new public API ships with a real caller".
    - **Fix:** Removed from D2 with a note that they are created only when a third real usage appears; C4 now says `AppDataTable` is promoted on demand.
    - **If we skip it:** Readers treat the diagram as a backlog.

20. **Toast / confirm counts were ambiguous** (old `design.md:53-54`)
    - **What this is:** "3 files use the store" is actually 4 including the utility itself and `App.vue`; `$confirm` matches 7 files including 4 locale JSONs.
    - **Problem:** Migration tasks state "from N down to M" and cannot be verified.
    - **Fix:** Appendix B records the measured values with the counting rule stated.
    - **If we skip it:** The migration targets cannot be checked.

Verdict: the architecture plan is sound and the external references were accurate, but the lint proposal could not execute as written, three real module cycles / upward dependencies existed, one whole dead i18n module remained, and the baselines plus Phase ordering were wrong. Findings 1–6 are now fixed in the design, spec, tasks and proposal; nothing in `dashboard/` has been changed yet.

Lean: -689 lines (delete `i18n/loader.ts` + `validator.ts` + `tools/index.ts`), -1 dependency (`vue-i18n`), -4 dev dependencies (the two `@vue/eslint-config-*` packages, `@rushstack/eslint-patch`, and the `eslint-plugin-vue` pin that antfu replaces), -1 standalone formatter, plus ~15 duplicated lines in `main.ts` collapsed to one boot path.

Not checked: the Python backend modules, OpenAPI contract, `docs/`, the Electron desktop shell, Vuetify plugin and store internals — all outside this diff's scope. The cycle scan covered 317 front-end modules but only static imports; dynamic `import()` and runtime registration were not semantically verified. The antfu-based config in Appendix E was not executed: that needs `pnpm install` with ESLint 9, which changes the lockfile.
