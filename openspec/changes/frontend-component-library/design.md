# Design: dashboard component library

| | |
| --- | --- |
| Author(s) | frontend-infra |
| Reviewers | （待指派：L1/L2 owner、feature owner 代表） |
| Status | Draft |
| Last updated | 2026-12-06 |
| Links | `conventions.md`（风格条文）、`rollout.md`（分阶段计划与回滚）、`specs/frontend-ui/component-library/spec.md`（可验收需求）、`audit.md`（现状审计） |

## Summary

`dashboard/` 有 214 个 Vue SFC、2.75 MB 源码，但组件没有明确的层归属：`shared/` 目录名义共享、实际只有 8 个组件被跨功能域复用，其余是配置渲染器的内部零件；对话框标题 class 被复制 117 次；存在 2 个真实模块环和 3 处 shared→feature 反向依赖；没有任何组件测试，也没有可执行的 ESLint 配置。

本设计建立 L0–L4 分层与单向依赖、组件公开 API 契约、复用准入规则（Rule of Three）、以及一条 `eslint` 命令承担的 lint + 格式化基线，并按 5 个 Phase 分阶段迁移。

**评审最需要知道的一个取舍**：本设计选择"先建立规则与工具、再分 40+ 个小 CL 迁移"，而不是一次性大重构。代价是过渡期会有一段新旧并存；换来的是每一步可独立回滚，且 Phase 0 就有可验证的 lint 基线。

## Context and scope

`dashboard/` 是一个中等规模的管理后台。本设计只覆盖 `dashboard/src` 的前端 UI 组件与样式，不涉及后端 API、`docs/` 用户文档与 Electron 桌面壳实现。

### Problem statement

组件没有层归属，`shared/` 名义共享但实际是配置渲染器的零件仓库；重复实现（117 处对话框标题、三套确认交互、22 处内联 snackbar）持续累积；两个真实模块环让相关组件无法独立编译与测试；没有组件测试，也没有可执行的 lint 配置——重构缺少安全网。完整证据与实测数字见 Appendix B。

### Current inventory

| 项 | 现状（实测） |
| --- | --- |
| 框架 | Vue `3.3.4`、`vue-router 4.2.4`、`pinia 2.1.6` |
| UI 基础库 | Vuetify `3.7.11`（Material 3），在 `plugins/vuetify.ts` 全量注册 |
| 语言 | TypeScript `5.1.6`；40 个 `.vue` 仍是 Options API |
| 主题 | `PurpleTheme` / `PurpleThemeDark`（`src/theme/*.ts`） |
| 样式 | 全局 SCSS（`src/scss`）+ 组件内 `<style scoped>`；199 个 style 块，178 个 scoped，20 个文件含非 scoped 块，4 个 `lang="scss"` |
| 国际化 | 自研 `src/i18n`（非 vue-i18n 运行时），`t(key)` + **4** 个语言包（`zh-CN` / `en-US` / `ru-RU` / `ja-JP`） |
| 状态 | 9 个 Pinia store；Toast 有独立 store |
| 规模 | **214 个 `.vue`，2.75 MB** |
| 共享目录 | `src/components/shared/` 下 **58 个 `.vue`** |
| Lint | ✅ 已接入 ESLint 9 + `@antfu/eslint-config`（分支 `chore/dashboard-antfu-eslint`） |
| 测试 | `tests/` 下 25 个 `.mjs` 逻辑测试，无组件级/渲染级测试，无测试运行器 |

### Problem detail

| # | 问题 | 证据（实测） | 影响 |
| --- | --- | --- | --- |
| 1 | 巨型组件 | `Chat` 99.7 KB、`SkillsSection` 87.4 KB、`VerticalHeader` 85.1 KB、`TraceDisplayer` 73.2 KB、`Settings` 71.8 KB | 难读、难测、难并行 |
| 2 | 共享层无 barrel | 12 个 feature 目录只有 `folder/index.ts` | 导入冗长、易漂移 |
| 3 | 两套配置渲染器并存 | `AstrBotConfig`（7 处）+ `AstrBotConfigV4`（3 处） | 双维护 |
| 4 | 对话框标题靠复制 | `text-h3 pa-4 pb-0 pl-6` 出现 **117 次 / 69 个文件** | 改一处要改 69 处 |
| 5 | Snackbar 与 Toast store 并存 | 22 个文件内联 `<v-snackbar>`；13 个文件用 `utils/toast`；4 个文件引用 `stores/toast`（含工具自身与 `App.vue`） | 提示行为不统一 |
| 6 | 确认交互三套写法 | `askForConfirmation` / `useConfirmDialog` 被 20 个文件使用，`$confirm` 插件 3 个实现点，其余自写 `v-dialog`；`window.confirm` 2 处（其中 1 处是 `utils/confirmDialog.ts` 的兜底） | 可访问性不一致 |
| 7 | Options API 混用 | **40/214** 个 `.vue` 无 `<script setup>` | 类型推断弱、风格分裂 |
| 8 | 样式硬编码 | SFC 中 **176 个 hex、1266 个 `rgb/rgba()`**；`.vue` 中 50 个文件用 `!important`（全 `src` 59 个） | 暗色/主题脆弱 |
| 9 | SFC 样式语言不统一 | 178 个 `<style scoped>`、20 个文件含非 scoped 块、仅 4 个 `lang="scss"` | 无法复用 SCSS 变量/mixin |
| 10 | 命名不规范 | `components/chat/message_list_comps/`（snake_case） | 与约定冲突 |
| 11 | 死代码 | `MessageListDEPRECATED`（51 KB）、`ItemCard`、`ItemCardGrid` 零引用；`src/i18n/{loader,validator}.ts` + `tools/index.ts` 共 689 行零引用 | 认知负担、构建噪声 |
| 12 | 无组件文档/示例 | 仅 `folder/README.md`（且其中文注释已乱码） | 靠读源码猜用法 |
| 13 | 无组件测试 | `tests/` 全为 `.mjs` 逻辑测试 | 重构无安全网 |
| 14 | API 风格不统一 | `folder/*` 用 `labels` 解耦 i18n；**26/58** 个 shared 组件直接 `useI18n()` | 复用边界不清 |
| 15 | 真实模块环 | `ProviderSelectMenu → AstrBotConfig → ConfigItemRenderer → ProviderSelector → ProviderSelectMenu`；`stores/auth.ts ↔ router/index.ts` | 无法独立编译/测试，初始化顺序敏感 |
| 16 | shared 反向依赖 feature | `shared/AgentConfigSelector → subagent/`、`shared/ProviderSelectMenu → provider/`、`shared/PersonaSelector → folder/`（含 `folder/types` 深层导入，共 9 个文件） | 分层规则落地即违规 |

### What already works

- `components/folder/`：**barrel + types + composable + README + `labels` 注入**，是模板级范式。
- `views/persona/*`：用薄包装器把 `personaStore` 接到 `folder/Base*`，实现业务与通用 UI 解耦。
- `main.ts` 的统一主题同步、`plugins/confirmPlugin.ts` 的命令式确认、`stores/toast.js` 的队列化提示：基础设施已存在，只是未被统一使用。
- Vuetify theme + `--astrbot-radius-*` 已有初步 token 层。
- `scripts/check-i18n-keys.mjs` 已在 CI 中检查语言包 key 完整性。
- ESLint 9 + `@antfu/eslint-config` 已接入（分支 `chore/dashboard-antfu-eslint`），有可执行的 lint 基线。

### Degree of constraint

本设计的解决方案空间被以下条件显著收窄。每一条都是**不可协商的既有事实**，不是可以讨论的选项：

| 约束 | 来源 | 对设计的影响 |
| --- | --- | --- |
| Vue `3.3.4` | `package.json` | `defineModel` 不可用；受控组件一律 `modelValue` + `update:modelValue`（C2）。升级 Vue 需要单独的 CL。 |
| Vuetify `3.7.11` 全量注册 | `plugins/vuetify.ts` | L0 就是 Vuetify，不自研原子组件（Non-Goal 1）。按需导入留作后续评估。 |
| `AGENTS.md` 第 9 条强制 dialog 标题 class | `AGENTS.md` | `text-h3 pa-4 pb-0 pl-6` 是仓库约定，`AppDialog` 必须照抄（实测 117 处已存在）。任何把 `text-h*` 判为弃用的 lint 规则都不能启用（已从基线移除 Vuetify v4 迁移规则）。 |
| 零组件测试 | `tests/` 只有 `.mjs` | 任何"移动/拆分/改写组件"的 CL 在 Phase 0 引入测试运行器之前无法验证。这是 Phase 0 必须先做 1.0 的原因。 |
| 40 个 Options API 文件 | 实测 | `vue/component-api-style` 设为 error 后 `pnpm lint` 不会全绿；必须走 ratchet 或目录级 override（D27）。 |
| 4 个语言包 | `src/i18n/locales` | 新增 key 必须同步 4 份，不是 5 份（C5）。 |
| 生成的 API client 边界无类型 | `src/api/generated` | `ts/no-unsafe-*` 家族报出数千处无法在不改 client 的前提下修复的命中，只能先关闭（D27）。 |
| 单一 Python 主仓库 + 单一 dashboard 消费方 | 仓库结构 | 不拆 npm 包、不做 monorepo（Alt D）；`changelogs/` + conventional commits 替代 changeset。 |
| `AGENTS.md` 强制 ruff / conventional commits / 英文注释与日志 | `AGENTS.md` | 规范优先级：`AGENTS.md` > 本设计 > 个人偏好。 |

**约束带来的两个直接结论**：

1. 设计必须**分阶段**，不能一次性重构 —— 因为零组件测试，任何大范围改动都不可验证。
2. 设计必须**允许过渡期双轨** —— 因为 40 个 Options API、117 处标题 class、22 处内联 snackbar 无法在一个 CL 里改完，而规则又必须先立起来才能防止继续恶化。

### Reference priority

本仓库的约束优先级：`AGENTS.md` 与仓库既有约定 > 本设计 > `conventions.md` > 个人偏好。外部公开的工程实践只作为背景参考，不构成组织内强制标准，本设计不逐条引用其来源。

---

## Goals / Non-Goals

### Goals

按优先级排序，均可度量：

1. **有清晰分层**：每个组件有唯一归属（L1/L2/L3/L4），依赖只能向下。
2. **复用可判定**：用规则（Rule of Three）而非直觉决定是否提升。
3. **API 可预期**：props 管行为、slots 管结构、events 命名统一，且向后兼容。
4. **样式可主题化**：颜色/圆角/间距来自 token，组件内不写品牌 hex。
5. **可治理**：有 owner、changelog、废弃流程与月度指标。
6. **可测**：L1/L2 组件有按 D16 分级的测试。
7. **变更可评审**：每个改动是 self-contained 的 small CL，评审按 D14–D15 执行。

### Engineering conformance targets

| 指标 | 现状（实测） | 3 个月目标 | 依据 |
| --- | ---: | ---: | --- |
| ESLint 配置可执行 | ✅ 已完成 | 保持 | D27 |
| Lint 警告数（基线 ratchet） | **1669 warnings / 4358 errors**（342/519 文件） | 不增加 | D27 |
| 未使用导出/依赖 | 未统计 | 报告可见 | D12 / D27 |
| CL 变更行数 p50 | 未统计 | ≤ 150 | D13 |
| CL 变更行数 p90 | 未统计 | ≤ 400 | D13 |
| 单 CL > 800 行 | 未统计 | 0（需评审预先同意） | D13 |
| 首次评审响应时间 | 未统计 | ≤ 1 个工作日 | D14 |
| 生产代码与测试同 CL | 未统计 | L1/L2 100% | D15 |
| Flaky tests | 未统计 | 0；发现后隔离 ≤ 5 天 | D16 |
| 新增 `any`（公开 API） | 未统计（存量 282 处） | 0 | C8 |
| 新增 `!important` | 未统计 | 0 | C9 |
| 弃用项具备 owner + deadline | 0% | 100% | D17 |
| API 变更同步更新文档 | 未统计 | 100% | D15 |
| L1 组件 changed-code coverage | 0% | ≥ 80%（诊断指标，非门禁） | D16 |
| Options API 组件数 | 40 | ≤ 15 | C8 |
| 内联 `<v-snackbar>` 文件数 | 22 | ≤ 5 | C4 |
| `window.confirm` 文件数 | 2 | 0（含 `utils/confirmDialog.ts` 兜底） | C4 |
| 复制式 dialog 标题 | 117 处 / 69 文件 | 0 | C4 |
| SFC 中 hex 颜色 | 176 | ≤ 50 | C3 |
| `.vue` 中 `!important` 文件数 | 50 | ≤ 20 | C3 |
| 非 scoped style 块文件数 | 20 | 0 | C9 |
| 无引用的 shared 组件 | 3 | 0 | D10 |
| 无引用的 i18n 模块行数 | 689 | 0 | D10 |
| 有测试的 L1 组件占比 | 0% | ≥ 80% | D16 |
| 真实模块环 | 2 | 0 | D24 |
| shared → feature 反向依赖 | 3 个文件 | 0 | D1 |

### Non-Goals

1. **不替换 Vuetify**：L0 保持 Material 3，不自研按钮/输入框等原子组件。
2. **不发布独立 npm 包**：单应用场景，暂不做 monorepo 包拆分。
3. **不重做视觉语言**：保持现有 Purple 主题外观，只统一结构与 token。
4. **不做一次性大重构**：按 small CL 分阶段迁移，保证每步可回滚。
5. **本阶段不引入可视化组件工作台**：先用 README + 测试覆盖入门需求（见 Alternatives C）。
6. **不改后端与 OpenAPI 契约**：组件库只消费现有 API 客户端。
7. **不追求 100% 测试覆盖**：覆盖率是诊断指标，不是目标（D16）。
8. **不引入第二个 lint 工具链**：lint 由 D27 的单一 ESLint 配置承担；格式化由 antfu 的 `formatters`（Prettier 插件）承担，不另起独立的格式化命令或 CSS linter。

---

## Decisions

### D1. Layering model

```text
┌──────────────────────────────────────────────┐
│ views/ (L4)          路由级页面，只做编排        │
├──────────────────────────────────────────────┤
│ components/<feature>/ (L3)  单功能域组件        │
├──────────────────────────────────────────────┤
│ components/shared/ (L2)     跨功能、领域相关     │
├──────────────────────────────────────────────┤
│ components/ui/ (L1)         无业务设计系统基座   │
├──────────────────────────────────────────────┤
│ Vuetify (L0)                Material 3 原子层   │
└──────────────────────────────────────────────┘
        依赖方向：只能向下 ▼（同层允许）
```

| 层 | 职责 | 允许依赖 | 禁止 |
| --- | --- | --- | --- |
| L0 | Material 原子组件、指令、theme | — | — |
| L1 `ui/` | 无业务组合基座 | Vue、Vuetify、`ui/` 内部、token | Pinia、API、业务 i18n key、feature 类型、L2/L3/L4 |
| L2 `shared/` | 跨功能领域组件 | Vue、Vuetify、L1、stores、`utils/` | 直接 `views/`、feature 私有组件 |
| L3 `<feature>/` | 单功能组件 | L1、L2、本 feature 内部、stores | 其他 feature 的私有组件 |
| L4 `views/` | 路由页面与编排 | 任意下层、**同级 views** | 内联可复用 UI 结构（>1 次即下沉） |

用 ESLint `no-restricted-imports` 的 `regex` 固化依赖方向（见 D27）。**同层导入是允许的**（例如 `views/PersonaPage.vue` 导入 `views/persona`），因此禁止规则必须按 `files` 分块，只对 `src/components/**` 生效。

### D2. Target directory layout

```text
src/components/
├── ui/                      # L1（新增）
│   ├── AppDialog.vue
│   ├── AppConfirmDialog.vue
│   ├── AppEmptyState.vue
│   ├── AppLoadingState.vue
│   ├── AppErrorState.vue
│   └── index.ts             # barrel
├── shared/                  # L2（现有，收敛后）
│   ├── StyledMenu.vue
│   ├── OutlinedActionListItem.vue
│   ├── UmoSelector.vue
│   ├── AstrBotConfig*.vue
│   ├── config/              # 配置渲染器内部 DSL（私有，不进 barrel）
│   └── index.ts             # 新增 barrel
├── folder/                  # L2 已有范式
├── chat/ config/ extension/ platform/ provider/ onboarding/ ...
└── ...
src/views/                   # L4
```

`AppPageHeader` / `AppToolbar` / `AppDataTable` / `AppSectionCard` **不在本阶段创建**：它们没有 ≥3 处真实使用方，违反 D10。只有当某个结构真的出现第三处时才按 D10 提升并新建。

### D10. Reuse admission and promotion

**决策树**：

```text
这段 UI 会被第二个地方用吗？
├─ 不会 → 留在 L3/L4
└─ 会 → 变化点是否可参数化？
   ├─ 否 → 先不要抽，保持复制（WET），记录在案
   └─ 是 → 已有 ≥3 处相似实现？
      ├─ 否 → 保持本地，等待第三例（Rule of Three）
      └─ 是 → 提升：
         1. 判断「无业务」→ L1 ui/，否则 → L2 shared/
         2. 定义最小 API（props/slots/events）
         3. 加 barrel 导出 + README 用法
         4. 迁移调用方（≤3 个 PR/CL）
         5. 删除旧实现
```

**提升检查清单**：≥3 处真实调用；不依赖单一 feature 私有类型/store；API 只含稳定概念；有 `loading/empty/error/disabled`；i18n 通过 props/slot 或公共 key；有最小示例；已删除旧实现。

**反模式**：为整洁抽一次性布局；用 `variant` 掩盖完全不同的结构；L1 里 import store/API；复制对话框标题约定；为"以后可能用到"提前抽象；**没有真实消费方的偏好项/配置项**（见 D25）。

### D11. Governance: ownership and decision rights

**决策权矩阵**（"谁决定"，不是"谁评审"）：

| 决策类型 | 谁决定 | 需要什么 | 分歧升级 |
| --- | --- | --- | --- |
| 新增 L1 组件 | L1 owner | ≥3 处真实使用方（D10）+ README + 测试 | frontend-infra 负责人 |
| 新增 L2 组件 | L2 owner + 首个使用方 | 同上 | frontend-infra 负责人 |
| 破坏性 API 变更 | L1/L2 owner | 弃用周期（C10）+ 迁移指南 + 通知下游 | 仓库 maintainer |
| Token 变更 | L1 owner | 明暗主题验证 | frontend-infra 负责人 |
| 弃用到期删除 | L1/L2 owner | 到期即删，不延期 | 仓库 maintainer |
| 新增 UI 依赖 | frontend-infra 负责人 | 书面理由 + 替代方案 | 仓库 maintainer |
| 放宽 lint 规则 | frontend-infra 负责人 | 失败 fixture 说明为何规则不适用 | 仓库 maintainer |
| 规范条文变更（C1–C12） | frontend-infra 负责人 | 同步更新 `conventions.md` 与 ESLint 覆盖 | 仓库 maintainer |

**所有权落地方式**：`CODEOWNERS` 是唯一强制机制，不是文档约定。

```text
# .github/CODEOWNERS —— catch-all 在前，具体路径在后（最后匹配者胜）
*                                   @AstrBotDevs/maintainers
/dashboard/src/components/ui/       @<l1-owner>
/dashboard/src/components/shared/   @<l2-owner>
/dashboard/eslint.config.mjs        @<frontend-infra-owner>
/dashboard/src/scss/                @<l1-owner>
```

配合 branch protection 打开 **required code-owner review**；只有这样 owner 才是"必须批准"而不是"被请求评审"。任务 1.18 负责落地。

**PR 门禁**：L1/L2 变更必须跑 `pnpm lint`、`pnpm typecheck`、`pnpm build`；Phase 3 起加 `pnpm test:unit`。新增共享组件必须附 README 与至少一个测试；引入新 UI 依赖需说明理由。

**版本与变更**：组件库跟随 dashboard 版本；破坏性变更记入 `changelogs/` 或组件 README。

**决策记录**：跨模块的取舍写入 `openspec/`；本设计即范例。

### D12. Metrics

跟踪 Goals 中 Engineering conformance targets 的全部指标，按月统计。用 `scripts/component-health.mjs` 统计 Options API 文件数、内联 snackbar、hex、`!important`、`any`、deprecated 引用、循环依赖数，输出到 PR 评论。

### D13. Change management: small CLs

**默认做法（可带理由偏离；大小由 reviewer 判断）**

- 一个 CL 只做一件事；默认不把"重构 + 行为变更 + 格式化"混在一起。
- 参考变更行数：**目标 ≤ 200 行**；**> 400 行**默认拆分，确需合并则要说明理由；**> 800 行**评审前先取得 reviewer 同意（reviewer 有权仅因过大而拒绝）。
- 文件分散度：同样的 200 行，集中在 1 个文件通常可接受，散落在 50 个文件通常过大——由 reviewer 结合上下文判断。
- 为什么取 200/400：SFC 与测试通常成对提交，200/400 更贴近本仓库实际；方向是"宁可小，不可大"。
- 整文件删除对 reviewer 来说接近一行变更，可以合并到相关的重构 CL。
- 每个 CL 应交付：可构建、lint/typecheck/test 通过、可独立回滚。
- 新增公共 API（组件/prop/composable）时，默认在同一 CL 内带上一个真实调用方，避免提交未使用 API。
- 测试与生产代码默认同一 CL；紧急修复可先合，测试随后单独补。
- 纯重构 CL 先行：如果重构能让后续实现更干净，先发 refactor-only CL，再发行为 CL。

> 以上是过程约定，不是 style guide。数字是参考，评审者用事实和上下文裁决，而不是机械套用。

**拆分策略**

1. 按层拆：先加 L1 组件 + 测试 + 一个调用方 → 再逐个 feature 迁移。
2. 按文件组拆：需要不同 reviewer 的文件分开（如"新增组件"与"迁移 7 个调用方"）。
3. 按 feature 拆：一次迁移一个功能域，避免 20 个页面同时改动。
4. Stacked CLs：后一个基于前一个，但每个都能独立评审；未合并前不要继续堆叠超过 3 层。

**CL 描述模板**

```text
<imperative one-line summary, <= 72 chars>

What: ...
Why: ...
Approach: ...
Risk / rollback: ...
Tests: pnpm lint / typecheck / test:unit
Design doc: openspec/changes/frontend-component-library/design.md
```

- 第一行是完整句子、祈使语气、能独立出现在 `git log` 中。
- 正文说明**为什么**、取舍、已知缺陷、回滚方式；链接设计文档或 issue。
- 不用"update code""fix bug"这类无信息标题。

**评审时效**

- Reviewer 首次响应：**≤ 1 个工作日**。
- Author 对评审意见的响应/修订：**≤ 1 个工作日**。
- 未完成的改动发 Draft PR，不占用 reviewer 时间。

**紧急变更**

- 允许先合入后补评审，但必须：标注 emergency、补测试、24 小时内补评审、在 changelog 记录。

### D14. Code review standard

**评审的首要目的是让代码库的整体 code health 持续变好**；reviewer 应在 CL"明确改善 code health"时批准，即使它不完美。不存在"完美代码"，只有"更好的代码"。

**评审时怎么判断**

- 批准线：CL 整体提升了可维护性、可读性、可理解性就倾向批准；不因个人偏好阻塞。
- 技术事实/数据压过观点；风格问题以 style guide（C1/C8/C9）为权威；style guide 未覆盖时与现有代码保持一致。
- Reviewer 对被测代码有 ownership：可以拒绝不想要的功能、过大的 CL、过度设计。
- 不要求作者打磨每个细节；追求**持续改进**，不追求完美。
- 非阻塞建议用 `Nit:` 前缀，明确"不强制"。
- 冲突解决：作者与 reviewer 先基于文档达成共识；仍不一致时升级到模块 owner，不做人身争论，也不让 CL 长期挂着。
- 默认看**每一行**人类编写的代码；生成代码/大数据文件可扫读。
- 不因为"测试代码"就接受复杂度；测试同样要可读、可维护。

### D15. Review checklist (what to look for)

这是**问题清单，不是勾选项**——每一条都要带着判断回答，且 D14 的"整体改善代码健康度就倾向批准"始终压在上面：

| 维度 | 本仓库对应的问题 |
| --- | --- |
| Design | 组件层级是否正确（L1/L2/L3）？是否与现有组件重复？是否应该提升而不是新建？ |
| Functionality | `loading/empty/error/disabled` 是否齐全？重复提交是否被阻止？键盘/焦点是否可用？i18n 是否缺失？边界情况？ |
| Complexity | props 是否 > 7？组件是否 > 300 行？是否在为不存在需求做抽象？是否违反 Rule of Three？ |
| Tests | 测试是否与代码同 CL？是否 small/hermetic？是否覆盖 API 契约与关键交互？是否依赖真实网络/时间？ |
| Naming | 是否多单词 PascalCase？L1 是否 `App*`？事件是否 `update:modelValue` / 过去式？是否有缩写？ |
| Comments | 公共导出是否有 JSDoc？TODO 是否有 owner？是否用注释掩盖复杂代码？ |
| Style | 是否符合 C8 / C9？是否有 `any`、`!important`、hex、Options API？ |
| Documentation | 组件 README/API 表是否更新？changelog 是否记录？弃用是否标注？ |
| Every Line | 是否有死代码、调试日志、注释掉的代码、未使用 import？ |

### D16. Testing strategy and test sizes

按**运行约束**而不是"单元/集成"来分级，因为最重要的是**速度与确定性**：

| 规模 | 约束 | 本仓库对应 | 典型耗时 |
| --- | --- | --- | --- |
| Small | 单进程、单线程；禁止真实网络/磁盘/数据库/阻塞调用；必须 hermetic | Vitest + `@vue/test-utils` + jsdom/happy-dom；mock store/API；fake timers | 毫秒级 |
| Medium | 单机；允许 localhost 网络、多进程、阻塞调用 | 页面级测试 + mock API + 真实 router/Pinia | 秒级 |
| Large | 可跨机器；真实服务/远程集群 | 对构建产物做端到端验证（本阶段不引入） | 分钟级 |

**规则**

- 优先写 small tests；测试套件的大部分应是 small。
- 所有测试必须 **hermetic**：自带 setup/teardown，不依赖执行顺序、共享数据库、真实时间、真实随机数。
- 测试必须会在代码坏掉时失败；不要写"永远通过"的断言。
- 不测试实现细节；优先通过 role/label/text 查询，避免只做 snapshot。
- 测试替身优先用 fake，不滥用 mock；跨网络边界用统一的 mock 层，而不是 mock 每个函数。
- Flaky test 是事故：发现后隔离（quarantine）并在 **5 天内**修复；不要靠自动重试掩盖。
- 覆盖率是诊断指标，不是门禁；L1/L2 的 changed-code coverage 目标 ≥ 80%，但不为凑行数写无意义断言。
- 测试与生产代码同 CL；紧急变更可事后 24 小时内补。
- 命名：`describe('AppDialog')`、`it('emits update:modelValue when the overlay is clicked')`。
- 现有 `.mjs` 逻辑测试保留；新组件测试用 Vitest，逐步统一。
- CI：Phase 3 起 `pnpm test:unit` 为必需。

**引入顺序**：Vitest 与 `test:unit` 脚本必须在 Phase 0 引入（见 tasks 1.0），否则 Phase 1 的验收无法执行。

### D17. Deprecation and migration

弃用条文的通用要求（`@deprecated` 元数据、兼容窗口、shim 规则）见 `conventions.md` C10。本节只记录**本仓库的具体弃用清单**与迁移顺序。

| 对象 | 决策 | 期限 | 迁移方 | 破坏性 |
| --- | --- | --- | --- | --- |
| `MessageListDEPRECATED.vue` | 无引用，直接删除 | Phase 0 | frontend-infra | 无（零引用） |
| `ItemCard.vue` / `ItemCardGrid.vue` | 无引用，直接删除 | Phase 0 | frontend-infra | 无（零引用） |
| `src/i18n/{loader,validator}.ts`、`tools/index.ts` | 无引用，直接删除 | Phase 0 | frontend-infra | 无（零引用） |
| `vue-i18n` 依赖 | 无引用，直接删除 | Phase 0 | frontend-infra | 无（零引用） |
| `window.confirm`（含 `utils/confirmDialog.ts` 兜底） | 禁止新增；存量迁移到 `useConfirmDialog()` | Phase 1 | 各 feature owner | 低（兜底删除需测试覆盖失败路径） |
| 内联 `<v-snackbar>` | 禁止新增；存量迁移到 `useToast()` | Phase 1–2 | 各 feature owner | 无（行为等价） |
| `AstrBotConfig` vs `AstrBotConfigV4` | 以 V4 为唯一实现；旧版加 shim + `@deprecated`，迁移 7 个调用方 | 1 个 minor 内 | L2 owner | **是**（公开 API） |
| Options API 新组件 | 禁止新增；存量逐步迁移 | 持续 | 各 feature owner | 无 |

**迁移顺序原则**：零引用的先删（无风险）→ 行为等价的替换（snackbar / confirm）→ 公开 API 收敛（配置渲染器，需要弃用周期）。

**多团队并行的协调规则**：`shared/` 的迁移按 feature 域串行，由 L2 owner 排序；同时进行的 `shared/` 迁移不超过 2 个。跨 feature 的公共组件变更必须先在 `rollout.md` 登记。

### D23. Knowledge sharing

- 大型改动先写设计文档（本设计模板），再拆 CL。
- 组件 README 是主要知识载体；示例必须可复制运行。
- 每月用 Goals 中 Engineering conformance targets 的指标做一次 code health 回顾。
- 评审意见沉淀为规则（ESLint 覆盖或 `conventions.md` 条文），而不是只修一次。
- **跨团队沟通**：破坏性 API 变更必须通知所有下游 feature owner；通知方式是在 `rollout.md` 的变更登记表里登记，并在 PR 描述里 `@` 受影响的 owner。

### D24. Module contract and adapter seam

- **每个层/feature 目录是一个"迷你包"**：`index.ts` 是唯一公共面；外部代码只从 `@/components/ui`、`@/components/shared`、`@/components/<feature>` 导入，不深层导入内部文件。
- **新建目录必须带 barrel；存量目录在迁移期内允许深层导入**，由任务 1.13（`shared/` barrel）与 1.14（迁移 `folder` 深层导入）先落地，其余目录按 Open Question 8 决定。现状：`src/components/` 下 12 个目录只有 `folder/` 有 `index.ts`；9 个文件深层导入 `@/components/folder/types`。
- **内部文件默认私有**：配置渲染器内部 DSL、`shared/config/*` 零件不进入 barrel；需要复用时先按 D10 提升。
- **`ui/` 是唯一的 Vuetify 适配层**：L1 暴露 AstrBot 语义（`tone`、`dense`、`loading`、`empty`），views/L2 不直接依赖 Vuetify 内部结构或私有 class；Vuetify 升级时只改 L1。
- **公共面变更即 API 变更**：新增/删除 barrel 导出按 C10 处理；新增导出必须在同一 CL 有真实调用方（D13）。
- **执行**：用 `no-restricted-imports` 的 `regex`（不用 gitignore 风格的 `group` + `!` 反选，见 D27）限制深层导入；存量先 `warn`，新增 `error`。

**必须先解开的三个真实依赖问题**（Phase 0 的前置条件，否则层边界规则落地即红）：

| 问题 | 位置 | 处理 |
| --- | --- | --- |
| 四节点闭环 | `shared/ProviderSelectMenu.vue:463` → `shared/AstrBotConfig.vue:5` → `shared/ConfigItemRenderer.vue:292` → `shared/ProviderSelector.vue:13` → 回到 `ProviderSelectMenu` | `ProviderSelector` 改为纯展示组件，由 `ConfigItemRenderer` 传入选择回调；切断 `ProviderSelector → ProviderSelectMenu` |
| store ↔ router 双向依赖 | `stores/auth.ts:4` 导入 `router`（`:57-76` 用于登录后跳转）；`router/index.ts:5` 导入 `useAuthStore`（路由守卫） | `login()` 返回结果，跳转交给调用方（view）执行；router 只读 `has_token()` |
| shared → feature 反向依赖 | `shared/AgentConfigSelector.vue:29` → `subagent/AgentConfigManager`；`shared/ProviderSelectMenu.vue:465` → `provider/ProviderChatCompletionPanel`；`shared/PersonaSelector.vue:35,38` → `folder/*` | 前两个下沉到各自 feature 目录或改用 slot 注入；`PersonaSelector` 改从 `@/components/folder`（barrel）导入 |

### D25. Typed UI preferences and token projection

**第一阶段只引入 `themeMode` 与 `locale`**：这两个字段已有真实消费方（`main.ts` 的 `setupThemeSync`、`src/i18n`）。`density`、`tablePageSize`、`toastDuration` 目前**没有消费方**（`density` 只作为 Vuetify prop 出现，不是偏好），按 D10 不得提前引入；等出现真实调用方再逐个加。

- **单一入口**：`useUiPreferences()` 管理 `themeMode`、`locale`；不复制大而全的 schema。
- **类型 + 默认值 + 版本**：`UiPreferences` 接口、`defaultUiPreferences` 常量、`version` 字段；读取时做最小迁移，读到非法值回落到默认值。
- **持久化 + 部署级覆盖**：`localStorage` key 带 namespace（`astrbot.ui.v1`）；应用启动时用 `defineUiPreferencesOverrides()` 合并部署默认值，再合并用户值。
- **投影到 token**：偏好变更只写 `:root` 的 `--astrbot-*` / Vuetify theme 变量，组件只消费 token，不直接读偏好 store；与 `main.ts` 的 `setupThemeSync` 合并为唯一主题入口，不新增第二套同步。
- **边界**：新增偏好必须有默认值、类型、迁移策略、文档与真实使用方。

### D26. Governance encoded as hooks

- **pre-commit**：只对暂存文件跑 ESLint（含 `--fix`）（秒级）；不跑全量构建。
- **pre-push**：跑 `typecheck`（可选 `build`）；紧急情况允许 `--no-verify` 并记录原因。
- **commit-msg**：conventional commits（`feat:`、`fix:`、`refactor:`、`docs:`、`chore:`…）。
- **CI**：`lint` + `typecheck` + `build` + `test:unit` + `metrics:components` + `check:circular`。
- **hook 工具**：用 `simple-git-hooks` + `lint-staged`（两者都在 `@antfu/eslint-config` 的 Lint Staged 章节里有现成配置），不引入第二套 hook 管理器。
- **原则**：规范必须是会失败的命令，而不是文档口号；存量违规先 `warn` + ratchet，新增违规 `error`。

### D27. Lint baseline: one config, one command

**先验事实（Phase 0 之前）**：`dashboard/package.json` 已有 `lint` 脚本与 ESLint 8.48 依赖，但仓库内没有 `.eslintrc*` 或 `eslint.config.*`，也没有独立的格式化配置。也就是说 `pnpm lint` 没有可执行的规则集。

**现状**：已落地，见 `dashboard/eslint.config.mjs` 与任务 1.1 / 1.2。

**决策：整个 dashboard 的 lint 由 `@antfu/eslint-config` 一个配置文件承担；格式化默认走 antfu 的 `formatters`（Prettier 插件）。**

理由：

- 一个配置覆盖 Vue / TS / 导入排序 / 未使用导入 / JSDoc / a11y，不需要自己维护几十条 preset 组合。
- **格式化默认交给 Prettier 插件**（`formatters` + `eslint-plugin-format`）：JS/TS/Vue 模板的代码风格由 Prettier 统一，`stylistic` 关掉以避免两套格式化规则互相覆盖；CSS/SCSS 与 `.vue` 的 `<style>` 块也由同一插件格式化。
- **Prettier 与 vue 布局规则必须二选一**：实测开启 `formatters` 后，`vue/html-indent`（4818 处）、`vue/singleline-html-element-content-newline`（1358 处）、`vue/html-self-closing`、`vue/max-attributes-per-line` 等规则会与 Prettier 争抢同一段空白。已在仓库覆盖中把这一组全部 `off`（见 Appendix E）。
- 因此**只保留 ESLint 一条命令**：格式化与 lint 都在 `eslint --fix` 里完成，不新增独立的 `format` 脚本、不新增 CSS linter。
- 样式语义问题（scoped、hex、`!important`）仍然由 ESLint 覆盖规则 + `component-health.mjs` 指标管——Prettier 只管排版，不管语义。
- 未使用导入/变量由配置内置的 `unused-imports` 覆盖，不需要额外工具。

**必须显式处理的版本前提**

| 项 | 现状 | 需要 |
| --- | --- | --- |
| ESLint | `8.48.0` | `^9.5.0`（antfu 要求 ESLint 9+ flat config） |
| `eslint-plugin-vue` | `9.17.0`（无 `vue/enforce-style-attribute`，该规则需要 ≥ 9.20） | 由 antfu 带入 `^10.x` |
| `@vue/eslint-config-typescript` | `11.0.3` | 移除（antfu 自带 TS 支持） |
| `@vue/eslint-config-prettier` | `8.0.0` | 移除（antfu `formatters` 已处理冲突） |
| `prettier` | `3.0.2` | **保留**（`formatters` 的实际格式化后端） |
| `eslint-plugin-format` | 未安装 | 新增（`formatters` 的插件层） |
| `@rushstack/eslint-patch` | `1.3.3` | 移除（eslintrc 时代产物） |
| `lint` 脚本 | `eslint . --ext ... --fix --ignore-path .gitignore` | `eslint .`（`--ext`/`--ignore-path` 是 eslintrc 选项，flat config 下不存在） |

**格式化与 lint 的分工（避免两套规则打架）**

| 关注点 | 归属 | 说明 |
| --- | --- | --- |
| 缩进 / 引号 / 分号 / 尾逗号 / 换行 / 属性折行 | Prettier（`formatters`） | `stylistic: false`；这些不再由 ESLint 规则检查 |
| Vue 模板结构（block 顺序、属性顺序、slot 命名） | ESLint `vue/*` | Prettier 不管结构 |
| 导入排序 | ESLint `perfectionist/sort-imports` | 与 Prettier 兼容（只改顺序，不改排版） |
| 未使用导入 / 变量 | ESLint `unused-imports` | 与 Prettier 兼容 |
| CSS / SCSS / `<style>` 块排版 | Prettier（`formatters.css`） | 语义规则仍由 ESLint + 指标脚本管 |
| Markdown / JSON / YAML 排版 | Prettier（`formatters.markdown` 等） | 按需开启 |

> 已知限制：`formatters` 通过 `eslint-processor-vue-blocks` 把 `.vue` 的 `<style>` 抽成虚拟文件交给 Prettier，因此 `vueIndentScriptAndStyle` 这类"整文件视角"的 Prettier 选项对 `<style>` 块不生效；`<style>` 块按独立 CSS 文件排版。模板与脚本块的缩进仍由 Prettier 的 Vue parser 处理，不受影响。

**规则矩阵**（antfu 默认提供 + 仓库覆盖）

| 关注点 | 来源 | 关键规则 | 策略 | 依据 |
| --- | --- | --- | --- | --- |
| Vue 正确性与风格 | antfu `vue` | `vue/essential` + `strongly-recommended` + `recommended`、`vue/block-order` | error | C8 / C9 |
| Vue 3 写法 | 仓库覆盖 | `vue/component-api-style: ['error', ['script-setup']]`、`vue/multi-word-component-names`、`vue/component-name-in-template-casing: PascalCase`、`vue/enforce-style-attribute: { allow: ['scoped', 'module'] }`、`vue/require-explicit-emits`、`vue/define-macros-order` | error（40 个存量 Options API 先用文件级 override + warn） | C1 / C8 |
| TypeScript | antfu `typescript` | `ts/no-explicit-any`、`ts/consistent-type-imports`、`ts/no-floating-promises`、`ts/no-misused-promises`、`ts/explicit-function-return-type`、`ts/no-non-null-assertion` | error；`any` 存量 warn | C8 |
| 导入排序 | antfu `perfectionist` | `perfectionist/sort-imports` | error（可自动修复） | C8 |
| 未使用代码 | antfu `unused-imports` | `unused-imports/no-unused-imports`、`unused-imports/no-unused-vars` | error（可自动修复） | D10 |
| 可访问性 | antfu `vue.a11y: true` | `vue-a11y/alt-text`、`anchor-has-content`、`aria-props`、`form-control-has-label`、`no-autofocus` | error；`no-autofocus` 视 Vuetify 行为决定是否 off | C9 |
| JSDoc | antfu `jsdoc` | `jsdoc/require-jsdoc`（顶层导出） | warn → 基线稳定后 error | C8 / C11 |
| 代码风格 | antfu `formatters`（Prettier） | 缩进、引号、分号、尾逗号、换行、属性折行、CSS/SCSS 排版 | error（`eslint --fix` 统一修复）；`stylistic: false` | C8 / C9 |
| 层边界与公共面 | 仓库覆盖 | `no-restricted-imports`（`regex`）、`no-restricted-properties`（`window.confirm`） | 新增 error，存量 warn | D1 / D24 |
| 内联 snackbar | 仓库覆盖 | `vue/no-restricted-syntax`（`VElement[name='v-snackbar']`） | warn（存量逐步迁移） | C4 |
| 体积 / 复杂度 | 仓库覆盖 | `max-lines`、`complexity`、`vue/max-props` | 先 `warn` | C12 |
| 重复与克隆 | 仓库脚本 | `scripts/reuse-radar.mjs` + `jscpd` | 报告 + 基线，不阻塞 | D29 |
| 循环依赖 | 仓库脚本 | `scripts/check-cycles.mjs` | error（基线 0） | D24 |

**接入注意**

- **插件前缀**：antfu 会把插件改名（`@typescript-eslint/*` → `ts/*`、`import-lite/*` → `import/*`、`@stylistic/*` → `style/*`）。覆盖规则与 `eslint-disable` 注释**必须用新前缀**。
- **`stylistic: false`**：格式化交给 Prettier 后必须关掉 stylistic，否则两套规则会互相改同一段空白。仓库覆盖里不要重新打开 `style/*` 排版规则。
- **`no-restricted-imports` 用 `regex`，不用 `group` + `!`**：ESLint 的 `patterns` 走 gitignore 语义，"父目录被排除时无法重新包含子文件"，`['@/components/*/**', '!@/components/*/index.ts']` 这类写法不可靠。改用 `regex: '^@/components/[^/]+/.+'` 精确表达"深层路径"，barrel 本身用 `paths` 白名单。
- **同层导入要放行**：禁止 `views` 的规则只对 `src/components/**` 生效，不能全局生效（`views/PersonaPage.vue` 与 `views/conversation/LegacyConversationPage.vue` 就是合法的同级导入）。
- **同模块内部导入也要放行**：公共面规则必须按源目录分块（`files: ['src/components/<feature>/**']` + `regex: '^@/components/(?!<feature>/)[^/]+/.+'`）。第一版用全局 `regex: '^@/components/[^/]+/.+'` 会把 `Chat.vue → chat/ChatSettingsDialog.vue` 这类合法同模块导入一起禁掉，实测误报 98 处。
- **ESLint 9 升级单独一个 CL**：不与规则变更混在一起（D13）。已完成，见 `dashboard/eslint.config.mjs` 与 tasks 1.1。
- **类型感知规则**：`typescript.tsconfigPath` 打开后 lint 会变慢，pre-commit 只跑暂存文件的非类型规则，类型规则放 pre-push / CI。**必须同时设 `filesTypeAware` 包含 `**/*.vue`**，否则 `ts/*` 类型规则会在 `.vue` 上抛 "requires type information" 而直接崩掉整个 lint。
- **`vue/valid-v-slot` 必须 `off`**：Vuetify 数据表用 `v-slot:item.name`，该规则会把它读成 modifier，实测误报 51 处。
- **Options API 存量**：`vue/component-api-style` 不能自动修复。对现有文件加目录级 override，随迁移逐个删除，而不是一次性全量改。
- **`v-html`**：确实需要时（Markdown 渲染）不要全局禁用规则；设为 `warn`，要求同 CL 写明 sanitize 来源。
- **规则也要 small CL**：一次只加一组规则 + fixture；规则变更同步更新本节和 `tasks.md`。
- **不引入实验性规则集**：任何标注 experimental 或不遵循 semver 的规则集都不进基线，与"每条规则都要有失败 fixture"的准入条件一致。本仓库的 slop 检查由 D30 的确定性规则 + 仓库脚本承担。

### D28. Architectural fitness functions

架构不是目录图，而是一组**可以被自动检查的属性**。每条属性都要有：信号、工具、阈值、失败动作、owner。没有检查的属性只是愿望，不是约束。

| 属性 | 信号 | 工具 | 阈值 / 动作 |
| --- | --- | --- | --- |
| 分层 | 非法跨层导入 | `no-restricted-imports`（`regex`）+ `check-cycles.mjs` | 新增 0；存量 warn |
| 公共面 | 深层导入内部文件 | `no-restricted-imports`（`regex`） | 新增 0 |
| 无环 | import cycle | `scripts/check-cycles.mjs` | 0 |
| 重复 | clone 百分比、clone 对 | `jscpd`（Vue 分块） | ≤ 基线；新增超阈值失败 |
| 复用 | 组件被多少个功能域引用 | `scripts/reuse-radar.mjs` | 0 引用 = 死代码；≥3 域 = 提升候选 |
| 体积 | 文件/函数行数 | ESLint `max-lines` | 软预算 warn，硬阈值 error |
| 复杂度 | 圈复杂度 | ESLint `complexity` | ≤ 10；新增超标 error |
| 死代码 | 未使用导入/变量/导出 | ESLint `unused-imports` + `component-health.mjs` | 导入/变量 error；导出先报告 |
| API 兼容 | 删除/重命名公开导出 | review + changelog + C10 | 未走弃用周期即拒绝 |
| Token | 新增 hex / `!important` | `component-health.mjs` | 新增 0，存量递减 |
| 测试 | 生产代码与测试同 CL | CI + review | L1/L2 100% |
| Slop | D30 定义的可检测 tell | ESLint 规则 + 仓库脚本 | 新增 0 |

**落地原则**

- **每条检查都要能解释失败**：报出文件、行号、违规模式和修复方式；只能给一个分数的检查不作门禁。
- **重的检查降频**：分层/公共面/体积/复杂度每次 PR 跑；全量重复率、结构相似度每周或发布前跑。
- **基线是数字，不是形容词**：写进本设计的指标表或机器可读文件，变更基线要说明原因。
- **规则要有 owner**：没有 owner 的检查会在半年内变成"大家都知道但没人修"的噪音。
- **不能自动化的属性写成评审问题**：放进 Appendix D，而不是假装有检查。

### D29. Reuse radar: duplication and structural similarity

复用检查分两层，成本从低到高。两层都进 CI，但只做报告 + 基线，不阻塞。

**Layer 1：token 克隆（`jscpd`）**

- 配置：`minTokens: 70`、`minLines: 8`、`mode: mild`、`threshold` 设为当前基线（不要一上来设 0），`ignore` 排除测试、生成代码、i18n 文案。
- 输出 `console + json`，JSON 作为 CI artifact；**不提交** `jscpd-report.*` 到仓库（遵循 `AGENTS.md` 不新增报告文件）。

**Layer 2：结构指纹（`scripts/reuse-radar.mjs`）**

token 克隆抓不到"换了变量名/换了文案，但结构一样"的重复。结构指纹补这一层：

- 用 `@vue/compiler-sfc` 解析 SFC，用 `@vue/compiler-dom` 遍历 template AST。
- 归一化：标签名、静态 class（排序后）、slot 名、组件名、`v-if`/`v-for` 的**存在性**；丢弃文本、动态表达式、事件处理器、`:class` 的具体值。
- 对深度 2–4 的子树做 hash（如 SHA-256(JSON)），跨文件统计出现次数。
- 聚类报告：`hash`、出现次数、文件、所属功能域、示例片段、是否已有 L1/L2 组件。
- **候选判定**：同一结构出现在 ≥3 个文件或 ≥3 个功能域，才进入 D10 的提升检查；否则只记录，不催抽象。
- 典型目标：复制式 dialog 标题/底部操作区、内联 snackbar 包装、empty/loading/error 三态、table toolbar。

**误报处理**

配置 DSL、自动生成的 OpenAPI 客户端、测试 fixture、i18n 文案天然重复。用 `ignore` 精确排除，不要为了少数误报降低全局阈值；否则真正的重复也会被放过。

### D30. Slop detection: define the tells, then choose checks

**定义**：Slop 是"看起来合理、但没有存在理由"的代码或产物。它不按作者判定；检测的是**属性**，不是来源。

**本仓库认的可检测 tell**

- **投机抽象**：只有未来使用的 prop、配置项、层、接口；单实现接口；Service → Manager → Helper 链。
- **孤儿代码**：未使用导出/文件/依赖、没有路由的组件、没有调用方的 API。
- **假文档**：JSDoc 复述签名、示例跑不通、TODO 没有 owner 或 tracking issue。
- **吞错**：空 `catch`、只 `console.log` 的 `catch`、无理由 `as any` / `@ts-expect-error`。
- **复制逻辑**：identical functions、duplicated branches、克隆模板。
- **叙述型注释**：解释 what 而不解释 why，或大段注释掩盖难读的代码。
- **占位内容**：Lorem ipsum、"coming soon"、未接线的按钮、假的 loading。
- **通用模板化 UI**：无意义的渐变/玻璃拟态/三列卡片；按项目品牌规范判断，不靠"AI 味"感觉。

**确定性检查（blocking，全部由 ESLint 规则 + 仓库脚本承担）**

- `unused-imports/*`：未使用导入与变量。
- `ts/no-floating-promises`、`ts/no-misused-promises`、`ts/no-explicit-any`（公开 API）。
- `no-empty`（空 catch）+ `no-restricted-syntax`（匿名 TODO、`window.confirm`、复制式 dialog 标题 class）。
- `complexity`、`max-lines`、`vue/max-props`：投机抽象与过大组件的代理信号。
- `jscpd` + `reuse-radar.mjs`：跨文件/模板克隆。
- `component-health.mjs`：hex、`!important`、内联 snackbar、Options API、deprecated 引用。
- 评审清单：Appendix D 的"为什么需要它"。

**不做的事**

- 不引入任何只给分数、无法指出具体文件与行的工具作为门禁。
- 不引入 experimental、不遵循 semver 的规则集。
- 一条说不清原因的规则会被绕过；一个被绕过的门禁比没有门禁更糟。

---

## Alternatives Considered

每个方案都写明"什么条件下会重新考虑"，避免把替代方案写成稻草人。

### Alt 0：什么都不做（baseline）

- **是什么**：不建规范、不改 lint、不动组件。`shared/` 继续混放，`pnpm lint` 继续无规则可跑。
- **为什么有吸引力**：零成本，不阻塞任何功能开发，不会有过渡期双轨。
- **为什么输**：重复实现仍在增长（117 处标题 class、22 处内联 snackbar、3 套确认交互），两个模块环让相关组件无法独立测试，且**没有任何机制阻止继续恶化**——lint 不可执行意味着新增 `any`、hex、`!important`、Options API 都不会被发现。半年后同一批问题会再出现一次，届时修复成本更高。
- **什么条件下会重新考虑**：如果 dashboard 的开发活跃度降到接近零（连续两个季度无组件改动），则规范的成本大于收益，应当放弃本设计并归档。

### Alt A：整体换用第三方 Vue 设计系统

- **是什么**：把 Vuetify 换成另一个 Vue 组件库，自带完整设计系统。
- **为什么有吸引力**：组件覆盖全、表格/表单生态成熟，不必自己维护 token 与交互模式。
- **为什么输**：现有 214 个组件、4 个语言包、Purple 主题、Electron 桌面壳都基于 Vuetify；迁移成本远超收益，且要重做主题与暗色适配。Vuetify 是 `AGENTS.md` 之外的既有事实，不是可选项。
- **什么条件下会重新考虑**：如果 Vuetify 3 停止维护或出现无法绕过的安全/兼容问题，则需要重新评估 L0 选型——那时本设计的 L1 适配层（`ui/`）就是换库的隔离点，这正是 D24 要求"Vuetify 升级只改 L1"的原因。

### Alt B：维持扁平 `shared/`，只补 barrel 和文档

- **是什么**：不建分层，只给 `shared/` 加 `index.ts` 和 README。
- **为什么有吸引力**：改动最小、风险最低，一两个 CL 就能完成，且立刻改善导入体验。
- **为什么输**：无法解决"通用组件与配置内部零件混放""业务耦合进共享层"的根因；`shared/` 仍然会继续堆放新组件。实测 58 个 `shared` SFC 里只有 8 个被跨功能域复用，说明目录语义本身是错的。
- **什么条件下会重新考虑**：如果 Phase 0 之后发现分层规则的实际维护成本远超预期（例如 lint 边界规则频繁误报且无法收敛），则退回到这个方案并接受"shared 是杂物间"的现状。

### Alt C：引入可视化组件工作台

- **是什么**：引入一个可交互的组件浏览器（文档 + 视觉回归 + 交互调试）。
- **为什么有吸引力**：组件文档与示例可以自动生成，视觉回归能捕捉 token 改动导致的样式破坏。
- **为什么输**：当前没有组件测试基础，先上工作台会把成本花在工具链而非收敛重复实现上；Vue 3.3 + Vite 6 的组合也需要额外适配。
- **结论**：**推迟**，不是拒绝。
- **什么条件下会重新考虑**：L1 组件达到 5 个以上、且每个都有测试与 README 之后，再评估。此时组件契约已由测试固定，工作台带来的是增量价值而非基础价值。

### Alt D：抽成独立 npm 包 / monorepo

- **是什么**：把 `ui/` 与 `shared/` 抽成 workspace 包，用包系统强制边界。
- **为什么有吸引力**：边界由 `package.json` 的 `exports` 强制，不依赖 lint 规则；可跨项目复用。
- **为什么输**：只有一个消费方（dashboard），发布/版本/构建开销不划算；引入 workspace 会与 Python 主仓库的发布节奏脱节。
- **什么条件下会重新考虑**：出现第二个消费方（例如独立的移动端 H5 或另一个管理后台）时。

### Alt E：一次性大重构

- **是什么**：一个或几个大 CL 把所有组件按新分层重排、所有重复实现合并。
- **为什么有吸引力**：一次到位、无过渡期双轨、不需要维护兼容 shim。
- **为什么输**：214 个组件、零组件测试，回归风险高；单 CL 会远超 800 行；且会长期阻塞功能开发。零组件测试意味着改动无法验证，这是硬约束。
- **什么条件下会重新考虑**：如果 Phase 0 完成组件测试基础设施、且能抽出足够长的功能冻结窗口，则可以按 feature 域做"大"CL（但仍需控制在 800 行内并预先取得 reviewer 同意）。

### Alt F：直接沿用模板组件

- **是什么**：继续使用脚手架自带的组件，不重新归位。
- **为什么有吸引力**：零设计成本，视觉已经验证过。
- **为什么输**：模板组件命名/结构与 AstrBot 业务不匹配，已有大量分叉；继续沿用会加深"模板残留 + 业务分叉"的混合体。
- **什么条件下会重新考虑**：如果某个模板组件完全没有业务耦合且已满足 C1–C12 全部约定，可以保留原样，不必为了"归位"而重写。

### Alt G：自己手写 ESLint preset 组合

- **是什么**：用 `eslint:recommended` + `eslint-plugin-vue` + `typescript-eslint` + a11y + JSDoc 等 flat preset 手工组合。
- **为什么有吸引力**：每条规则都可控、可解释，不依赖第三方个人配置的风格取向。
- **为什么输**：需要自己维护六组 preset 的版本兼容。实测写出来的第一版踩了三个坑：`vue/enforce-style-attribute` 需要 plugin ≥ 9.20（仓库锁 9.17）、`eslint-plugin-import` 未安装、`no-restricted-imports` 的 gitignore 反选在语义上不可靠。
- **什么条件下会重新考虑**：如果 antfu 的规则取向与本仓库长期冲突、且覆盖成本超过手写 preset 的维护成本，则 fork 或手写。

### Alt H：把格式化交给独立命令（`prettier --write`）

- **是什么**：ESLint 只管语义，`prettier --write` 单独跑格式化。
- **为什么有吸引力**：格式化命令独立、速度快、IDE 集成简单；Prettier 的排版决策比 ESLint stylistic 更稳定。
- **为什么输**：需要两套命令与两套 hook（`eslint --fix` + `prettier --write`），pre-commit 顺序错了就会互相覆盖；CI 也要跑两条命令。
- **结论**：拒绝"独立命令"，但**采用 Prettier 本身**——通过 antfu `formatters` 挂在同一条 `eslint --fix` 上。
- **什么条件下会重新考虑**：如果 `eslint --fix` 的耗时成为 pre-commit 瓶颈（当前全量 lint 需要数十秒），则把格式化拆成独立命令以缩小 pre-commit 的范围。

### Alt I：ESLint 之外再配独立的 CSS linter

- **是什么**：引入专门的 CSS/SCSS linter 处理 `<style>` 块。
- **为什么有吸引力**：CSS 语义规则（选择器复杂度、属性合法性）比 ESLint 覆盖得全。
- **为什么输**：多一套工具与配置；对 `.vue` 的 `<style>` 支持还要额外配置包配合；与 Prettier 排版规则容易冲突。
- **什么条件下会重新考虑**：如果 `component-health.mjs` 的 hex / `!important` 计数无法覆盖实际出现的 CSS 语义问题（例如需要检测无效属性或选择器冲突），则引入。

### Alt J：引入强制的风格认证流程

- **是什么**：要求组件变更通过某种"可读性认证"才能合入。
- **为什么有吸引力**：能强制统一风格，避免"每个人一套写法"。
- **为什么输**：对当前团队规模过重，容易变成瓶颈；风格已由 C1–C12 + ESLint 覆盖，人工认证的增量价值低。
- **什么条件下会重新考虑**：如果 ESLint 覆盖无法收敛风格分歧（例如命名与结构类争议反复出现），则在 L1/L2 层引入 owner 认证。

---

## Risks / Trade-offs

| 风险 | 可能性 | 影响 | 缓解 | 触发后的动作 |
| --- | --- | --- | --- | --- |
| 无测试的大范围组件改动导致回归 | 高 | 高 | Phase 0 先引入测试运行器；每个迁移 CL 附测试；无测试的迁移不合并 | 停止该 Phase，回滚到上一个绿点，改为先补测试 |
| 过渡期双轨（新旧组件并存）长期化 | 中 | 中 | 每个弃用项必须有 `@removeBy` + tracking issue；月度回顾检查到期项 | 冻结该区域的新功能，先删到期项 |
| antfu 规则变更导致 lint 基线漂移 | 中 | 中 | 锁定版本；升级单独 CL 并 review diff；无法接受的规则用覆盖关掉 | 回退到上一个锁定版本，或 fork 配置 |
| ESLint 9 升级破坏现有脚本/编辑器 | 低 | 中 | 升级单独 CL（已完成）；`--ext`/`--ignore-path` 已移除 | — |
| 规范过重拖慢小改动 | 中 | 低 | 区分"默认做法"与"建议"；`Nit:` 非阻塞；只有 L1/L2 要求完整流程 | 降级该规则为 warn 或移入 review 清单 |
| `eslint --fix` 一次性改写 312 个文件并破坏 typecheck | 已发生 | 中 | 格式化单独成 CL（任务 4.6b），先完成 1.3b/1.3c | 回滚格式化 CL，先修类型问题 |
| 多个团队同时迁移 `shared/` 造成冲突 | 中 | 中 | `shared/` 的迁移按 feature 域串行；`CODEOWNERS` 保护 `shared/` 与 `ui/` | 由 L2 owner 排序，暂停后到的迁移 |
| 无人担任 L1/L2 owner，治理失效 | 中 | 高 | Phase 0 结束前必须写入 `CODEOWNERS`（任务 1.18） | 暂停 L1/L2 的新增，指定代理 owner |

---

## Cross-cutting Concerns

### Privacy

本设计不引入新的数据流：组件库只消费现有 API 客户端，不新增网络请求、不新增持久化。唯一的新持久化是 `useUiPreferences()` 的 `localStorage`（key `astrbot.ui.v1`），只存 `themeMode` 与 `locale`，**不含任何用户身份或业务数据**。因此不需要隐私评审，也不需要 threat model。

### Cost

无基础设施成本。新增 devDependencies：`@antfu/eslint-config`、`eslint-plugin-format`、`eslint-plugin-vuejs-accessibility`、`vitest`、`@vue/test-utils`、`simple-git-hooks`、`lint-staged`、`jscpd`。成本体现在两处：

- **CI 时间**：类型感知 lint 使 `pnpm lint` 从秒级变为数十秒。缓解：pre-commit 只跑暂存文件的非类型规则，类型规则放 pre-push / CI。
- **维护成本**：antfu 是个人配置，需要在升级时 review diff。

### Rollout and rollback

分阶段推进，每个 Phase 有准入准出条件、负责人与回滚方式，详见 `rollout.md`。要点：

- 每个 Phase 的 CL 都能独立回滚（`git revert` 单个 CL）。
- 破坏性 API 变更走 C10 的弃用周期，不直接删除。
- 格式化（任务 4.6b）单独成 CL，因为它会改写 312 个文件，混在功能 CL 里无法 review。

### Accessibility

- 图标按钮必须有 `aria-label` 或 `title`。
- Dialog 必须可 Esc 关闭（`persistent` 除外）并管理焦点。
- 状态不能只用颜色表达，需配文字/图标。
- 表单控件必须有 label；错误信息与字段关联（`aria-describedby`）。
- L1 组件 README 增加 a11y 段。
- 新组件至少验证键盘路径与屏幕阅读器名称。

### Theming and dark mode

- 只通过 Vuetify theme + semantic token 适配明暗；禁止组件内 `@media (prefers-color-scheme)`。
- 新增颜色先加 semantic token，再加 component token，最后才在组件里引用。
- 主题切换的唯一入口保持在 `main.ts` 的 `setupThemeSync`。

### Performance and bundle size

- Vuetify 当前全量注册，短期保留；后续评估按需导入（`vite-plugin-vuetify` 已具备条件）。
- 重型依赖（Monaco、mermaid、shiki）继续走 `LazyMonacoEditor` 等懒加载路径。
- 共享组件禁止在顶层 import 重型库；需要时动态 import。
- 组件测试不引入真实重型依赖；用轻量 fake。

### Security

- 插件/聊天内容渲染继续走现有 sanitize（DOMPurify）与 `HtmlGenUiNode` 边界。
- L1/L2 组件不得新增 `v-html`；确需渲染富文本时复用已有的安全渲染组件。
- 组件库不直接拼接 URL；统一走现有 API 客户端与工具函数。
- 不在组件中存储 token/密钥；不把敏感信息写进日志。

### Testing and CI

- Phase 0 引入测试运行器；Phase 3 起把组件测试纳入 CI；L1 changed-code coverage ≥ 80%（诊断）。
- 保持现有 `scripts/select_tests.py` 的按影响选择策略；前端测试接入不影响后端流程。
- 新增 `pnpm test:unit`，PR 模板标注必须运行的检查。
- Flaky test 进入 quarantine 列表，5 天内修复。

### i18n and localization

- 见 `conventions.md` C5。L1 完全解耦 i18n 是硬约束，避免"共享组件只能用于中文界面"。
- 语言包新增 key 的检查继续由 `scripts/check-i18n-keys.mjs` 把关（CI 已接入）。
- 新增语言时验证布局溢出（德语/俄语长文本）。

### Compatibility

- 组件必须兼容 Vue 3.3.4（不能用稳定版之前的 `defineModel`）。
- 兼容现代 Chromium / Firefox / Safari，以及 Electron 桌面壳。
- 不引入依赖 `window` 顶层副作用的模块级代码（测试环境友好）。
- 不新增仅 Node 可用的 API 到浏览器组件。

### Developer experience

- `ui/index.ts`、`shared/index.ts` 提供稳定导入出口。
- ESLint 覆盖：禁止 `window.confirm`；禁止 `components/ui` 反向依赖 `views`/`shared`；对 Options API 新文件告警；禁止新增 `any`/`!important`（逐步 ratchet）。
- 组件 README 与示例尽量可复制粘贴。
- CL 模板与 PR 模板内置 D15 检查清单。

### Engineering telemetry

- CI 统计：CL 大小、测试耗时、flaky 率、新增 `any`/`!important`/hex、deprecated 引用数。
- 月度回顾 Goals 指标；指标恶化时先止血，再继续功能开发。
- 指标仅用于改进流程，不用于个人排名。

---

## Open Questions

每条都写明"谁决定"与"何时需要答案"，避免问题在评论线程里丢失。

| # | 问题 | 决定人 | 何时需要 |
| --- | --- | --- | --- |
| 1 | `AstrBotConfig` 与 `AstrBotConfigV4` 的收敛方向：以 V4 为唯一实现并给旧版 shim，还是按配置 schema 分流？ | L2 owner | Phase 2 开始前（任务 3.1） |
| 2 | `shared/config/` 子域是否需要在目录层面独立（如 `components/config-runtime/`），避免与 `components/config/` 混淆？ | L2 owner | 任务 3.4 之前 |
| 3 | 覆盖率是否作为 CI 门禁（changed-code 80%），还是只做报告？ | frontend-infra 负责人 | Phase 3 开始前 |
| 4 | 组件库是否需要英文文档（当前 `folder/README.md` 为中文；`AGENTS.md` 要求代码注释/日志用英文）？ | frontend-infra 负责人 | 任务 2.8 之前 |
| 5 | 图表/第三方渲染的色板是否纳入 token 体系，还是保持独立色板文件？ | L1 owner | 任务 4.9 之前 |
| 6 | CL 大小阈值是否采用"目标 200 / 硬上限 400"，还是更严？ | frontend-infra 负责人 | Phase 1 开始前 |
| 7 | `any` 禁令是"只约束新增/修改代码"，还是一次性清理存量（282 处）？ | frontend-infra 负责人 | Phase 1 开始前 |
| 8 | 是否在 Phase 0 就补齐 11 个 feature 目录的 barrel，还是按需（先 `shared/` + `folder/`）？ | frontend-infra 负责人 | Phase 0 结束前 |
| 9 | `formatters` 的开启范围：只开 `css`（含 `.vue` 的 `<style>` 块），还是同时开 `html` / `markdown`？ | frontend-infra 负责人 | 任务 4.6b 之前 |
| 10 | `scripts/check-cycles.mjs` 是否需要额外依赖，还是只用已安装的 `@vue/compiler-sfc` + `es-module-lexer` 手写？ | frontend-infra 负责人 | 任务 1.5 之前 |
| 11 | 谁担任 L1 owner 与 L2 owner？（`CODEOWNERS` 需要具体的人） | 仓库 maintainer | **Phase 0 结束前（阻塞项）** |

> 第 1、3、7、8、11 项必须在 Phase 1 开始前确认；第 11 项是 Phase 0 的准出条件。

---

## Document history

| 日期 | 变更 |
| --- | --- |
| 2026-12-06 | 初稿：L0–L4 分层、组件 API 契约、Rule of Three、lint 基线、30 条决策 |
| 2026-12-06 | 审计后修订：修正实测基线数字、加入 3 个依赖环与 689 行死代码的处理、lint 工具链改为 `@antfu/eslint-config` |
| 2026-12-06 | ESLint 9 + antfu 实际落地；记录实测 lint 基线（4358 errors / 1669 warnings）与 4 个配置修正 |
| 2026-12-06 | 结构重组：风格条文移入 `conventions.md`（C1–C12）；新增 metadata、Summary、Degree of constraint、Privacy、Cost、Rollout、风险表、文档历史；Alternatives 增加 Alt 0 与 revisit 条件；D11 改为决策权矩阵 + `CODEOWNERS`；分阶段计划移入 `rollout.md` |

---

## References

**工具文档**

- `@antfu/eslint-config`：https://github.com/antfu/eslint-config
- ESLint flat config：https://eslint.org/docs/latest/use/configure/configuration-files
- ESLint `no-restricted-imports`（含 `regex` 与 gitignore 语义说明）：https://eslint.org/docs/latest/rules/no-restricted-imports
- eslint-plugin-vue 规则列表：https://eslint.vuejs.org/rules/
- jscpd：https://jscpd.dev/
- Vue 3 文档（`<script setup>`、组件 API）：https://vuejs.org/
- Vuetify 3 文档（主题 CSS 变量、按需导入）：https://vuetifyjs.com/

**仓库内既有约定**

- `AGENTS.md`：构建/测试命令、对话框标题 class、ruff 格式化、conventional commits、注释与日志用英文。
- `dashboard/src/components/folder/`：barrel + types + composable + README + `labels` 注入的现有范式。

---

## Appendix A: shared 组件清单（按外部引用排序）

```text
StyledMenu 8 | UmoSelector 7 | AstrBotConfig 7 | OutlinedActionListItem 5
AstrBotConfigV4 3 | UmoDisplay 3 | ReadmeDialog 3
WaitingForRestart 2 | PluginPlatformChip 2 | EmojiPicker 2 | DashboardTwoFactorDialog 2
ProxySelector 2 | QrCodeViewer 2 | ConsoleDisplayer 2 | LogExportButton 2 | LanguageSwitcher 2
PypiMirrorSelector 1 | StorageCleanupPanel 1 | ProviderSelectMenu 1 | ThemeAwareMarkdownCodeBlock 1
PluginSetSelector 1 | TraceDisplayer 1 | PersonaForm 1 | UninstallConfirmDialog 1
UpgradeRecoveryDialog 1 | Logo 1 | BackupDialog 1 | ChangelogDialog 1 | ConfigItemRenderer 1
ExtensionCard 1 | DesktopUpdateProgress 1
其余（多为 ConfigItemRenderer / AstrBotConfig 内部零件）0–2
死代码：ItemCard、ItemCardGrid、MessageListDEPRECATED
```

> "外部引用"不含 `shared/` 内部互引；许多 0 引用组件仍被 `ConfigItemRenderer` 消费，属于"配置渲染器的内部 DSL"，不应再对外宣称通用。

## Appendix B: Evidence and measurement

| 结论 | 实测值 | 测量方式 |
| --- | ---: | --- |
| SFC 数量 / 体积 | 214 / 2.75 MB | `Get-ChildItem -Recurse -Filter *.vue` |
| 非 `<script setup>` 的 SFC | 40 | `rg --files-without-match '<script setup' -g '*.vue'` |
| `shared/` 下 SFC | 58 | 同上，限定目录 |
| `shared/` 中直接 `useI18n` 的文件 | 26 | `rg -l 'useI18n' src/components/shared` |
| `<v-dialog>` 出现次数 | 122 | `rg -o '<v-dialog'` |
| 复制式 dialog 标题 class | **117 处 / 69 文件** | `rg -o 'text-h3 pa-4 pb-0 pl-6'` / `rg -l` |
| 内联 `<v-snackbar>` 文件数 | 22 | `rg -l '<v-snackbar'` |
| 用 `utils/toast` 的文件数 | 13 | `rg -l 'utils/toast'` |
| 引用 `stores/toast` 的文件数 | 4（含工具自身与 `App.vue`） | `rg -l 'stores/toast'` |
| `window.confirm` 文件数 | 2（含 `utils/confirmDialog.ts` 兜底） | `rg -l 'window\.confirm'` |
| SFC 中 hex / `rgb(a)` | 176 / 1266 | `rg -o` 限定 `*.vue` |
| `.vue` 中用 `!important` 的文件数 | 50（全 `src` 59） | `rg -l '!important'` |
| style 块总数 / scoped / `lang="scss"` | 199 / 178 / 4 | `rg -o '<style[^>]*>'` |
| 含非 scoped style 块的文件数 | 20 | 逐文件解析 `<style>` 标签 |
| SFC 顺序为 `template` 在前的文件数 | 158（`script` 在前 55） | 逐文件比较标签位置 |
| `.ts` 中使用 `export default` 的文件数 | 12 | `rg -l 'export default' -g '*.ts'` |
| 显式 `any` / `as any` 出现次数 | 282 | `rg -o ':\s*any\b|as any'` |
| `console.log` 出现次数 | 44 | `rg -o 'console\.log'` |
| 死代码组件 | 3 | 全仓引用检索为 0 |
| 死代码 i18n 模块行数 | 689（270 + 387 + 32） | `Get-Content | Measure-Object -Line` |
| 语言包数量 | 4（`zh-CN` / `en-US` / `ru-RU` / `ja-JP`） | `src/i18n/locales` 目录 |
| `en-US` 语言包 JSON 文件数 | 36 | 递归统计 |
| `i18n/loader.ts` 注册模块数 | 31（缺 stats / command / knowledge-base/*） | `rg -c "name: '"` |
| 深层导入 `@/components/folder/*` 的文件数 | 9 | `rg -l '@/components/folder/'` |
| 有 `index.ts` 的 feature 目录数 | 1 / 12 | `Get-ChildItem -Recurse -Filter index.ts` |
| ESLint / 独立格式化 配置文件 | 0 / 0 | `Get-ChildItem -Force` |
| CI 中运行的 dashboard 检查 | `i18n:check` + `build` | `.github/workflows/dashboard-ci.yml` |

## Appendix C: rule → enforcement

每条规则都要有执行点。没有自动检查的属性必须标为 **review only**，不能声称"已强制"。

| 规则 | 位置 | 执行方式 | 类型 |
| --- | --- | --- | --- |
| L0–L4 分层，依赖只向下 | D1 | `no-restricted-imports`（regex，按源目录分块）+ `check-cycles.mjs` | 自动 |
| 同层 / 同模块内部导入合法 | D1 / D24 | 同上（负向先行断言放行） | 自动 |
| 组件公开 API 契约（四态、联合变体、逃生舱） | C2 | `vue/max-props` + review | 半自动 |
| 复用准入（Rule of Three） | D10 | `reuse-radar.mjs` 报告候选；提升与否靠 review | review only |
| 公共面（barrel，禁止跨模块深层导入） | D24 | `no-restricted-imports`（regex） | 自动 |
| L1 不得依赖 L2/L3/L4/stores | D1 | `no-restricted-imports`（`src/components/ui/**`） | 自动 |
| 无 import 环 | D24 | `scripts/check-cycles.mjs` | 自动 |
| Options API 禁止新增 | C1 | `vue/component-api-style` | 自动 |
| 组件多单词 PascalCase | C1 | `vue/multi-word-component-names` | 自动 |
| 目录 kebab-case | C1 | review | review only |
| SFC 块顺序 `template → script → style` | C1 | `vue/block-order` | 自动 |
| style 必须 scoped 或 module | C9 | `vue/enforce-style-attribute` | 自动 |
| 禁止 `window.confirm` | C4 | `no-restricted-properties` | 自动 |
| 禁止新增内联 `<v-snackbar>` | C4 | `vue/no-restricted-syntax`（warn，存量迁移中） | 自动（warn） |
| 公开 API 禁 `any` | C8 | `ts/no-explicit-any`（warn，存量 477 处） | 自动（warn） |
| 显式返回类型 | C8 | `ts/explicit-function-return-type` | 自动 |
| `import type` | C8 | `ts/consistent-type-imports` | 自动 |
| `.ts` 禁 default export | C8 | `no-restricted-syntax` | 自动 |
| 未使用导入 / 变量 | C8 | `unused-imports/*` | 自动 |
| 导入排序 | C8 | `perfectionist/sort-imports` | 自动 |
| 禁 `console.log` / `debugger` | C8 | `no-console`（warn）+ `no-debugger` | 自动 |
| 禁 `@ts-ignore` | C8 | `ts/ban-ts-comment` | 自动 |
| 顶层导出 JSDoc | C8 / C11 | `jsdoc/*` + review | 半自动 |
| 语义 HTML / a11y | C9 | `vue-a11y/*` | 自动 |
| 排版（缩进 / 引号 / 分号 / 换行） | C8 / C9 | Prettier（`formatters`） | 自动 |
| 组件 ≤300 行 / 复杂度 ≤10 | C12 | `max-lines` / `complexity`（warn） | 自动（warn） |
| 禁止新增 hex / `!important` | C3 | `component-health.mjs` 计数 + review | 半自动 |
| 禁止 L1/L2 新增 `v-html` | C9 | review | review only |
| 弃用元数据完整（owner / replacement / removeBy） | C10 | review + `component-health.mjs` 统计 `@deprecated` | 半自动 |
| API 兼容（只做增量、语义稳定） | C10 | review + changelog | review only |
| 文档与代码同 CL | C11 | PR 模板 | review only |
| 测试与生产代码同 CL | D16 | CI + review | 半自动 |
| 测试 hermetic / flaky 5 天内修 | D16 | CI 报告 + quarantine 清单 | 半自动 |
| 覆盖率 ≥80%（诊断） | D16 | 报告，不做门禁 | 报告 |
| small CL（200/400/800） | D13 | PR 模板 + reviewer 判断 | review only |
| 评审时效 ≤1 工作日 | D14 | 团队约定 | review only |
| 决策权归属 | D11 | `CODEOWNERS` + branch protection | 自动（任务 1.18） |
| Token 语义层完整 | C3 | `component-health.mjs` + review | 半自动 |
| 跨团队变更登记 | D23 / `rollout.md` | 变更登记表 | review only |

## Appendix D: CL / PR checklist（可直接复制）

```markdown
## Design
- [ ] 组件层级正确（L1 ui / L2 shared / L3 feature / L4 view）
- [ ] 没有与现有组件重复；符合 Rule of Three
- [ ] 没有 over-engineering；没有为"以后可能用"加抽象或配置项

## Functionality
- [ ] loading / empty / error / disabled 四态齐全
- [ ] 防止重复提交；键盘与焦点可用
- [ ] i18n key 在 4 个语言包中完整；无硬编码中文
- [ ] 边界情况已考虑

## Complexity
- [ ] props ≤ 7；组件 ≤ 300 行；函数 ≤ 50 行
- [ ] 没有深层嵌套；命名清晰
- [ ] 没有注释掉的代码/死代码/调试日志

## Tests
- [ ] 测试与生产代码同 CL
- [ ] small tests 为主；hermetic；不依赖真实网络/时间/顺序
- [ ] 测试会在代码坏掉时失败
- [ ] 覆盖 API 契约与关键交互

## Naming
- [ ] 组件多单词 PascalCase；L1 用 App 前缀
- [ ] 变量/函数 lowerCamelCase；类型 UpperCamelCase；常量 CONSTANT_CASE
- [ ] 事件命名统一（update:modelValue / confirm / cancel / retry）

## Comments & Docs
- [ ] 注释解释 why；公共导出有 JSDoc
- [ ] TODO 有 owner 和 issue
- [ ] README / API 表 / changelog 已更新
- [ ] 弃用项有 @deprecated + owner + replacement + removeBy

## Style
- [ ] 无新增 any、!important、品牌 hex、Options API、内联 snackbar
- [ ] <script setup lang="ts">；<style scoped>
- [ ] 语义化 HTML；可访问性属性齐全

## Process
- [ ] 一个 CL 只做一件事；refactor 与 behavior 分离
- [ ] ≤ 400 行（超过已拆分或说明理由）
- [ ] lint / typecheck / build / test:unit 通过
- [ ] CL 描述包含 what/why/risk/rollback
- [ ] 可独立回滚
```

## Appendix E: Tooling 落地片段（示意）

> 以下为规则示意，落地时合并到 `dashboard/eslint.config.mjs`。存量违规先用 `warn` + ratchet，新增违规用 `error`。

**`dashboard/eslint.config.mjs`（已落地，以仓库文件为准）**

```js
import antfu from '@antfu/eslint-config'

export default antfu(
  {
    // 格式化交给 Prettier 插件；stylistic 必须关掉，否则两套规则会互相改同一段空白
    stylistic: false,
    formatters: {
      // CSS / SCSS / LESS 以及 .vue 的 <style> 块
      css: true,
    },
    vue: {
      a11y: true,
      overrides: {
        'vue/component-api-style': ['error', ['script-setup']],
        'vue/multi-word-component-names': 'error',
        'vue/component-name-in-template-casing': ['error', 'PascalCase'],
        'vue/enforce-style-attribute': ['error', { allow: ['scoped', 'module'] }],
        'vue/block-order': ['error', { order: ['template', 'script', 'style'] }],
        'vue/require-explicit-emits': 'error',
        'vue/define-macros-order': ['error', { order: ['defineProps', 'defineEmits'], defineExposeLast: true }],
        'vue/html-button-has-type': 'error',
        'vue/no-restricted-syntax': ['warn', {
          selector: "VElement[name='v-snackbar']",
          message: 'Use useToast() instead of an inline <v-snackbar>.',
        }],
        // Vuetify 数据表的 v-slot:item.name 会被读成 modifier（实测误报 51 处）
        'vue/valid-v-slot': 'off',
        // 排版归 Prettier；这组规则会与它争抢同一段空白（实测 4818 + 1358 + … 处）
        'vue/html-indent': 'off',
        'vue/html-closing-bracket-newline': 'off',
        'vue/html-closing-bracket-spacing': 'off',
        'vue/html-quotes': 'off',
        'vue/html-self-closing': 'off',
        'vue/max-attributes-per-line': 'off',
        'vue/multiline-html-element-content-newline': 'off',
        'vue/singleline-html-element-content-newline': 'off',
        'vue/first-attribute-linebreak': 'off',
        'vue/no-multi-spaces': 'off',
        'vue/no-spaces-around-equal-signs-in-attribute': 'off',
        'vue/mustache-interpolation-spacing': 'off',
        'vue/block-tag-newline': 'off',
        'vue/html-comment-content-newline': 'off',
        'vue/html-comment-content-spacing': 'off',
        'vue/html-comment-indent': 'off',
        'vue/padding-line-between-blocks': 'off',
        'vue/padding-line-between-tags': 'off',
        'vue/new-line-between-multi-line-property': 'off',
        'vue/v-slot-style': 'off',
      },
    },
    typescript: {
      tsconfigPath: 'tsconfig.json',
      // 必须包含 **/*.vue，否则 ts/* 类型规则会在 .vue 上抛 "requires type information"
      filesTypeAware: ['**/*.?([cm])ts', '**/*.?([cm])tsx', '**/*.vue'],
      overrides: {
        'ts/no-explicit-any': 'warn',
        'ts/consistent-type-imports': ['error', { prefer: 'type-imports' }],
        'ts/explicit-function-return-type': ['error', { allowExpressions: true, allowHigherOrderFunctions: true }],
        'ts/no-non-null-assertion': 'warn',
      },
      overridesTypeAware: {
        'ts/no-floating-promises': 'error',
        'ts/no-misused-promises': 'error',
        'ts/switch-exhaustiveness-check': 'error',
        // 生成的 API client 在边界上没有类型，这组规则报出数千处无法在不改 client
        // 的前提下修复的命中；等 client 有类型后再打开
        'ts/no-unsafe-assignment': 'off',
        'ts/no-unsafe-argument': 'off',
        'ts/no-unsafe-call': 'off',
        'ts/no-unsafe-member-access': 'off',
        'ts/no-unsafe-return': 'off',
        'ts/no-unsafe-type-assertion': 'off',
        'ts/strict-boolean-expressions': 'off',
        'ts/promise-function-async': 'off',
        'ts/no-unnecessary-type-assertion': 'off',
      },
    },
    ignores: ['src/api/generated/**', 'dist/**'],
  },

  // D1 / D24：公共面。按源目录分块，只禁止"跨模块深层导入"，
  // 同模块内部（含子目录）导入保持合法。用 regex，不用 group + `!`。
  ...['chat', 'config', 'conversation', 'extension', 'folder', 'onboarding',
    'overview', 'platform', 'plugins', 'provider', 'shared', 'subagent',
  ].map(feature => ({
    files: [`src/components/${feature}/**/*.{ts,tsx,vue}`],
    rules: {
      'no-restricted-imports': ['error', {
        patterns: [{
          regex: `^@/components/(?!${feature}/)[^/]+/.+`,
          message: 'Import from the module barrel (@/components/<name>), not a deep path.',
        }],
      }],
    },
  })),

  // src/components 之外（views / composables / stores / layouts）一律走 barrel
  {
    files: ['src/**/*.{ts,tsx,vue}'],
    ignores: ['src/components/**'],
    rules: {
      'no-restricted-imports': ['error', {
        patterns: [{
          regex: '^@/components/[^/]+/.+',
          message: 'Import from the module barrel (@/components/<name>), not a deep path.',
        }],
      }],
    },
  },

  {
    files: ['src/**/*.{ts,tsx,vue}'],
    rules: {
      'no-restricted-properties': ['error', {
        object: 'window',
        property: 'confirm',
        message: 'Use useConfirmDialog() instead of window.confirm.',
      }],
      'max-lines': ['warn', { max: 300, skipBlankLines: true, skipComments: true }],
      'complexity': ['warn', 10],
      'no-console': ['warn', { allow: ['warn', 'error'] }],
    },
  },

  // C8：.ts 模块用 named exports（.vue 的编译产物 default export 不受影响）
  {
    files: ['src/**/*.ts'],
    rules: {
      'no-restricted-syntax': ['error', {
        selector: 'ExportDefaultDeclaration',
        message: 'Use named exports in .ts modules.',
      }],
    },
  },

  // D1：L1 不得依赖 L2 / L3 / L4 / stores
  {
    files: ['src/components/ui/**/*'],
    rules: {
      'no-restricted-imports': ['error', {
        patterns: [
          { regex: '^@/components/(shared|folder|[^/]+)(/|$)', message: 'L1 must not import L2 or L3.' },
          { regex: '^@/views(/|$)', message: 'L1 must not import L4.' },
          { regex: '^@/stores(/|$)', message: 'L1 must not import stores.' },
        ],
      }],
    },
  },
)
```

> **迁移期注意**：`vue/component-api-style` 对 40 个存量 Options API 文件是 error。Phase 0 的 `pnpm lint` 因此不会全绿；要么按 D27 的 ratchet 用 `--max-warnings` / 记录 error 基线，要么给存量文件加目录级 override 降为 `warn` 并随迁移逐个删除。两种做法都要在 4.3 的基线文件里记下数字。

**实测基线（`pnpm lint` 全量）**

| 项 | 数值 |
| --- | ---: |
| 扫描文件 | 519 |
| 有问题的文件 | 342 |
| errors | 4358 |
| warnings | 1669 |
| 可自动修复的 errors | 2943 |
| 可自动修复的 warnings | 761 |

Top 规则：`format/prettier` 1828、`vue/attributes-order` 715、`ts/no-explicit-any` 477、`perfectionist/sort-imports` 426、`unused-imports/no-unused-vars` 334、`ts/explicit-function-return-type` 215、`complexity` 212、`vue/component-api-style` 153、`ts/no-floating-promises` 150、`no-restricted-imports` 132、`max-lines` 88、`vue/block-order` 55、`no-console` 52。

> **`--fix` 不能整体执行**：`eslint . --fix` 会改写 312 个文件，并让 `pnpm typecheck` 从通过变成 4 个文件报错（`LocalPermissionMatrix.vue` 的 `TS1184: Modifiers cannot appear here`、`ThemeAwareMarkdownCodeBlock.vue` 的 emits 类型、`OverviewStatus.vue` 的断言、`chatPreferences.ts` / `ConversationHistoryPreview.vue` 的 `Object.hasOwn`）。按 D13，格式化必须单独成 CL，并且要先修 `lib` 目标（`Object.hasOwn` 需要 ES2022）。

**`scripts/check-cycles.mjs`（示意）**

```js
// 用 @vue/compiler-sfc + es-module-lexer 解析静态 import，构建有向图，
// Tarjan 找强连通分量；输出环路径与文件行号；存在环时 exit(1)。
// 动态 import() 单独记录为 warning，不计入环判定。
```

**`package.json` scripts**

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "typecheck": "vue-tsc --noEmit",
    "test:unit": "vitest run",
    "test:unit:watch": "vitest",
    "check:cycles": "node scripts/check-cycles.mjs",
    "metrics:components": "node scripts/component-health.mjs",
    "check": "pnpm lint && pnpm typecheck && pnpm check:cycles"
  },
  "simple-git-hooks": {
    "pre-commit": "pnpm lint-staged",
    "pre-push": "pnpm typecheck",
    "commit-msg": "node scripts/check-commit-msg.mjs"
  },
  "lint-staged": {
    "*": "eslint --fix"
  }
}
```

> 迁移期 `lint` 在 CI 用 `--max-warnings <baseline>` 而不是 `0`；基线稳定后再收紧到 `0`。

**CI 指标脚本（骨架）**

```js
// scripts/component-health.mjs（示意）
// 统计：Options API 文件数、内联 <v-snackbar>、hex、!important、非 scoped style 块、
//       显式 any、deprecated 引用、循环依赖数
// 输出 Markdown 表格到 PR 评论；超过记录基线时失败。
```

> 这些规则是 C8 / C9 / Cross-cutting: Developer experience 的执行层；规则变更也应走 small CL，并同步更新本设计。
