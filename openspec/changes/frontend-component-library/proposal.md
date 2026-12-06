# Proposal

## Why

`dashboard/` 已有 **214 个 Vue SFC、2.75 MB 源码**，但没有显式的组件库边界与复用规则。实际承担共享职责的 `src/components/shared/` 有 58 个 SFC，却只有约 8 个被 ≥2 个功能域复用；其余多为配置渲染器的内部零件，目录语义与真实复用度不匹配。

重复与分叉已经在多个维度累积：

- 对话框标题 class `text-h3 pa-4 pb-0 pl-6` 被复制 **117 处 / 69 个文件**。
- **22** 个文件内联 `<v-snackbar>`，仅 13 个用 `utils/toast`，4 个直接引用 store。
- 确认交互存在三套写法：`askForConfirmation` / `useConfirmDialog`（20 个文件）、`$confirm` 插件、以及自写 `v-dialog`；`window.confirm` 2 处（其中 1 处是 `utils/confirmDialog.ts` 的兜底）。
- **40/214** 个 `.vue` 仍是 Options API，无 `<script setup>`。
- SFC 中 **176 个 hex 颜色、1266 个 `rgb/rgba()`**，**50** 个 `.vue` 文件使用 `!important`，20 个文件含非 scoped style 块。
- 两套配置渲染器 `AstrBotConfig` / `AstrBotConfigV4` 长期并存。
- 3 个零引用组件（`MessageListDEPRECATED` 约 51 KB、`ItemCard`、`ItemCardGrid`）与一套零引用 i18n 模块（`loader.ts` / `validator.ts` / `tools/index.ts`，共 689 行）。
- 存在真实模块环：`shared/` 内四个配置组件互相引用成闭环；`stores/auth.ts` 与 `router/index.ts` 双向依赖；`shared/` 有 3 个文件反向依赖 feature 目录。
- 12 个 feature 目录只有 `folder/` 有 barrel；`tests/` 只有 `.mjs` 逻辑测试，**没有组件级测试、没有测试运行器**。
- `package.json` 有 `lint` 脚本却**没有任何 ESLint 配置**，`pnpm lint` 实际不可用；CI 只跑 `i18n:check` 与 `build`。
- 仓库**没有 `CODEOWNERS`**，"owner" 只是文档里的一个词，没有任何强制机制。

组件数量和重复实现仍在增长，而重构缺少测试安全网。需要一套可执行的规范来同时约束**组件边界**和**变更过程**，否则半年后会再次堆积。

## What Changes

- 引入 **L0–L4 分层**：Vuetify（L0）→ `components/ui/`（L1）→ `components/shared/`（L2）→ `components/<feature>/`（L3）→ `views/`（L4）；依赖只能向下（同层允许），用 ESLint 固化。
- 定义组件**公开 API 契约**：props / slots / events 职责分离、可选受控 `modelValue`（Vue 3.3 下不用 `defineModel`）、`loading / empty / error / disabled` 四态、字符串联合变体、逃生舱。
- 建立 **design token 与样式规则**：颜色/圆角/间距/阴影/字号来自 token；禁止 SFC 内品牌 hex；`!important` 新增为零、存量递减；style 块必须 `scoped` 或 `module`。
- 统一**交互模式**：dialog、confirm、toast、empty/loading/error、table、form。
- 建立**复用准入规则**（Rule of Three）与提升检查清单；没有真实消费方的 prop / 配置项 / 偏好项一律不引入。
- 建立**评审与变更写法**：small CL（200/400/800 参考阈值）、评审维度清单、测试同 CL、重构单列、冲突升级、弃用生命周期。
- 建立**可执行的 lint 基线**：升级到 ESLint 9 + `@antfu/eslint-config` 单一配置（lint 与格式化都由它承担，不引入第二套工具），再叠加仓库覆盖（Vue 3 写法、层边界、公共面、scoped style、体积/复杂度）；配 `simple-git-hooks` + `lint-staged`。采用"预设 + 存量 warn + 新增 error + 基线 ratchet"，见 `design.md` 的 D27 与 Appendix E。
- 建立**所有权与决策权机制**：`CODEOWNERS` + branch protection 的 required code-owner review，加一张决策权矩阵（谁决定新增组件 / 破坏性变更 / token 变更 / 规则放宽），见 `design.md` D11。
- 建立**分阶段推进与回滚机制**：5 个 Phase，每个有准入准出条件、负责人、回滚方式、多团队并行协调规则与变更登记，见 `rollout.md`。
- 先解开 3 个真实依赖问题（配置组件闭环、`auth ↔ router`、`shared → feature`），否则层边界规则落地即红。
- 删除死代码（3 个组件 + 689 行 i18n 模块 + `vue-i18n` 依赖）、补 barrel、收敛配置渲染器、迁移 snackbar/confirm、拆分巨型组件。
- 引入组件测试（Phase 0 即引入运行器）、CI 门禁与组件健康指标。

## Capabilities

### New Capabilities

- `frontend-ui/component-library`: Dashboard 前端的分层、可复用、可治理组件库，覆盖组件边界、公开 API、主题样式、交互模式、复用准入、工程流程与生命周期治理。

### Modified Capabilities

- 无。仓库目前没有已登记的 capability spec，本变更以新增 capability 的形式建立基线。

## Impact

- **受影响代码**：`dashboard/src/components/**`、`dashboard/src/views/**`、`dashboard/src/scss`、`dashboard/src/plugins`、`dashboard/src/stores`、`dashboard/src/router`、`dashboard/src/composables`、`dashboard/src/i18n`、`dashboard/package.json`、`dashboard/eslint.config.mjs`（新增）、`dashboard/scripts`、`dashboard/tests`、`.github/CODEOWNERS`（新增）、`.github/workflows/dashboard-ci.yml`。
- **不受影响**：后端 API、`openspec/openapi-v1.yaml` 契约、`docs/` 用户文档、桌面壳实现。
- **工具链**：ESLint 8 → 9 + `@antfu/eslint-config`（移除 `@vue/eslint-config-*`、`@rushstack/eslint-patch`、独立格式化工具）；新增 Vitest、`simple-git-hooks`、`lint-staged`、`jscpd`、CI 指标脚本与 PR 模板；不拆分 npm 包。
- **文档**：本变更拆成 4 份——`design.md`（决策与取舍）、`conventions.md`（风格条文 C1–C12）、`rollout.md`（分阶段计划与回滚）、`specs/frontend-ui/component-library/spec.md`（可验收需求）；`audit.md` 记录现状审计。
- **风险**：代码库大、当前无组件测试，直接大重构易回归。缓解方式是按 CL 分阶段迁移、refactor-only 先行、每步可独立回滚；Phase 0 先引入测试运行器并删除死代码建立信心。完整风险表（含可能性、影响、触发后动作）见 `design.md` 的 Risks / Trade-offs。
- **阻塞项**：Phase 0 结束前必须确定 L1/L2 owner 的人选并写入 `CODEOWNERS`（Open Question 11）；无人担任则不进入 Phase 1。
