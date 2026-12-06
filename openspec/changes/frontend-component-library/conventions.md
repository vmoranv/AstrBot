# Conventions

本文件是 dashboard 前端的**风格与写法约定**，是 style guide 意义上的权威文档：风格问题上以此为准，不以个人偏好为准。

与 `design.md` 的分工：

- `design.md` 记录**决策与取舍**（为什么这样分层、为什么选这个工具、什么条件下会重新考虑）。
- 本文件记录**条文**（怎么命名、怎么写类型、怎么写样式）。这些条文大部分由 `dashboard/eslint.config.mjs` 与 Prettier 自动执行，写在这里是为了让 reviewer 有据可依。

原 `design.md` 的 D3 / D4 / D5 / D6 / D7 / D8 / D9 / D18 / D19 / D20 / D21 / D22 移入本文件，编号改为 C1–C12。对照表见文末。

---

## C1. Naming and file conventions

| 对象 | 规则 | 示例 |
| --- | --- | --- |
| 组件文件 | PascalCase，多单词 | `AppEmptyState.vue`、`UmoSelector.vue` |
| 目录 | kebab-case | `message-list/`（替换 `message_list_comps`） |
| L1 组件 | `App` 前缀 | `AppDialog`、`AppEmptyState` |
| Headless/通用基座 | `Base` 前缀 | `BaseFolderTree` |
| L2 组件 | 领域名，不加前缀 | `UmoSelector`、`ProviderSelectMenu` |
| composable | `useXxx.ts` | `useChatWorkbench.ts` |
| 类型 | `types.ts` | `folder/types.ts` |
| 变量 / 函数 / props | lowerCamelCase | `maxWidth`、`handleConfirm` |
| 类型 / 接口 / 枚举 | UpperCamelCase | `FolderNode`、`DialogSize` |
| 模块级常量 | CONSTANT_CASE | `MAX_RETRY_COUNT` |
| 测试文件 | `*.spec.ts` / `*.test.ts` | `AppDialog.spec.ts` |

SFC 内容顺序固定为：`template → script setup → style scoped`（与实测 158 个文件一致；`vue/block-order` 已按此配置）。

补充约定：

- 新组件用 `<script setup lang="ts">`，不再新增 Options API。
- 组件样式用 `<style scoped>`；覆盖 Vuetify 用 `:deep()` 并限制在根节点。
- 不在 SFC 中写品牌 hex 色；用 `rgb(var(--v-theme-*))` 或 `var(--astrbot-*)`。
- 组件名不与 Vuetify 同名冲突（不造 `Button.vue`）。
- 目录名用 kebab-case，不用 snake_case。
- `.ts` 模块用 named exports；不用 default export。
- 不用 `I` 前缀、不用无意义缩写（`usr`、`cfg`）。

**执行**：`vue/component-api-style`、`vue/multi-word-component-names`、`vue/component-name-in-template-casing`、`vue/enforce-style-attribute`、`vue/block-order`、`no-restricted-syntax`（`.ts` default export）。

## C2. Component API contract

**职责划分**

| 机制 | 用途 | 示例 |
| --- | --- | --- |
| props | 数据、行为、有限枚举变体 | `tone`、`loading`、`disabled` |
| slots | 结构、富文本、区域 | `#title`、`#actions`、`#empty` |
| events | 向外通知 | `@confirm`、`@update:modelValue` |
| `v-model` | 受控状态 | `v-model="open"` |
| expose | 命令式调用（少数） | `defineExpose({ open })` |

**受控 / 非受控**：支持可选受控——传 `modelValue` 即受控，不传则内部自管，但始终 `emit('update:modelValue')`。新 API 不用 `showXxx + update:showXxx`（现有可保留，修改时迁移）。Vue 3.3 下**不使用 `defineModel`**。

**状态内建**：数据驱动组件必须显式支持四态，而不是让调用方各写一套：

```ts
interface AsyncStateProps {
  loading?: boolean
  error?: string | null
  empty?: boolean
}
```

- `loading`：骨架/进度，保持容器高度不跳动。
- `empty`：统一 `AppEmptyState`。
- `error`：统一 `AppErrorState` + `retry` 事件。
- `disabled`：视觉 + 交互（含 `aria-disabled`）。

**变体用联合类型，不用布尔爆炸**：`tone?: 'default' | 'danger' | 'success'`，不用 `isDanger` / `isSuccess` / `isOutlined` 三个布尔。

**逃生舱**：L1/L2 组件必须提供至少一个受控逃生舱——透传 `class`/`style`、关键区域用 slots、复杂覆盖用具名 slot 而非第 15 个 prop。

**参考实现**见 `dashboard/src/components/ui/AppDialog.vue`（任务 2.1 创建）。它必须满足 `AGENTS.md` 第 9 条：标题 class 为 `text-h3 pa-4 pb-0 pl-6`，按钮用 `variant="text"` 或 `variant="tonal"`。

## C3. Design tokens and styling

**三层 token**：

| 层 | 例子 | 位置 |
| --- | --- | --- |
| Primitive | `--astrbot-blue-500: #3c96ca` | `scss/_variables.scss` |
| Semantic | `--astrbot-color-primary`、`--astrbot-radius-card` | `:root` / Vuetify theme |
| Component | `--app-dialog-radius`、`--app-menu-shadow` | 组件内部，默认引用语义层 |

现有 `--astrbot-radius-*` 是起点，需补颜色、间距、阴影、字号语义 token。

规则：

- 组件内颜色优先 `rgb(var(--v-theme-primary))` / `rgba(var(--v-theme-on-surface), .06)`。
- 圆角用 `var(--astrbot-radius-card|dialog|control|menu|pill)`。
- 间距优先 Vuetify 工具类（`pa-4`），自定义间距才用 token。
- 禁止 `!important`，除非覆盖 Vuetify 内部且 `:deep()` 无法解决；必须写注释说明原因。
- 动画时长统一（建议 `--astrbot-duration-fast: 160ms`、`--astrbot-duration-normal: 240ms`）。
- 暗色适配只依赖 `--v-theme-*` 与 `.v-theme--PurpleThemeDark`，不新增 `prefers-color-scheme`。

允许的例外：第三方渲染（markdown/mermaid/shiki）内部颜色、品牌 logo、集中管理的图表色板。

**执行**：`vue/enforce-style-attribute` 强制 scoped；hex / `!important` 存量由 `scripts/component-health.mjs` 计数（任务 4.3）。

## C4. Interaction patterns

| 模式 | 规范 |
| --- | --- |
| Dialog | 一律用 `AppDialog`；标题走 `#title`、操作走 `#actions`；危险操作默认 `persistent`；尺寸默认 480，表单 560，大内容 720+ 且 `scrollable` |
| Confirm | 统一 `useConfirmDialog()` / `askForConfirmation()`；禁止新增 `window.confirm`；富内容用声明式 `AppConfirmDialog`；取消 `variant="text"`，确认 `variant="tonal" color="error"` |
| Toast | 唯一入口 `useToast()`；禁止新增内联 `<v-snackbar>`；语义 `success/error/warning/info`，默认 3000ms |
| Empty/Loading/Error | 列表/网格用 `AppEmptyState`/`AppLoadingState`/`AppErrorState`；空状态含图标+说明+可选操作 |
| Table | 只读表可用 `<v-table>`，空态/加载/错误走统一三态组件；出现 ≥3 处带分页与行操作的表格时再按 D10 提升为 `AppDataTable` |
| Form | 新表单优先 `vee-validate + yup`（仓库已有依赖，13 处使用）；**存量表单不强制迁移**；提交 `loading` 与表单 `disabled` 联动防重复提交 |

`window.confirm` 归零包含 `src/utils/confirmDialog.ts:30` 的兜底分支：该兜底必须删除，改为在无法渲染确认框时抛出可捕获的错误（或直接走 `useConfirmDialog`），并在任务 2.5 的验收里写明。

**执行**：`no-restricted-properties`（`window.confirm`）、`vue/no-restricted-syntax`（内联 `v-snackbar`，先 `warn`）。

## C5. i18n contract

| 层 | 规则 |
| --- | --- |
| L1 `ui/` | **不 import `useI18n`**；文案通过 props 或 slot 传入（参考 `folder/*` 的 `labels`） |
| L2 `shared/` | 允许 `core.common.*`；feature 专属文案由调用方传入 |
| L3 feature | 使用本 feature 命名空间（如 `core.chat.*`） |
| L4 views | 不硬编码中文 |

新增 key 必须同时更新 **4** 个语言包（`scripts/check-i18n-keys.mjs` 已有检查，CI 已接入）；禁止拼接翻译句子，用带参数 `t(key, { name })`。

同时删除 `src/i18n/{loader.ts,validator.ts,tools/index.ts}`（689 行，零引用）与 `package.json` 里的 `vue-i18n` 依赖（仅 `src/i18n/types.ts:122` 一段注释掉的 `declare module` 引用它）。

## C6. Types

- 新组件用 `<script setup lang="ts">` + `defineProps<T>()` / `defineEmits<T>()`。
- 公共组件类型放组件内或同目录 `types.ts`；领域类型从单一来源导出。**领域类型不得从 `.vue` 文件导出后被 composable 导入**（现状：`src/composables/useProjects.ts:3` 从 `@/components/chat/ProjectList.vue` 导入 `Project`）——必须移到 `components/chat/types.ts` 并由 chat 的 barrel 导出。
- 禁止 `any` 作为对外 API 类型；需要宽松时用 `unknown` + 收窄。
- 对外 props / emits / slots 必须有类型；不用 `Function`、`Object`、`{}` 作为 API 类型。

具体写法见 C8。

## C7. Documentation contract

每个 L1/L2 组件至少提供：

1. **用途**：一句话说明。
2. **何时使用 / 何时不使用**。
3. **最小示例**（可直接复制）。
4. **Props / Slots / Events 表**（含默认值）。
5. **可访问性说明**。
6. **变更记录**（破坏性变更必须记录）。

`components/folder/README.md` 是现有范本（但其中文注释已乱码，需先修复），`ui/` 与 `shared/` 应补齐同等质量文档。文档与代码在**同一个 CL** 更新（C10）。

## C8. TypeScript style

适用于 `.ts` 文件与 `<script setup lang="ts">` 内部。

**命名**

- 变量 / 参数 / 函数 / 方法 / 属性：`lowerCamelCase`。
- 类 / 接口 / 类型 / 枚举 / 类型参数：`UpperCamelCase`。
- 模块级不可变常量：`CONSTANT_CASE`。
- 不用 `I` 前缀；不用无意义缩写；布尔变量用肯定语义（`isLoading`、`hasError`，避免 `notReady`）。

**模块与导入**

- 使用 named exports；**不使用 default exports**（Vue SFC 的编译产物除外）。现状有 12 个 `.ts` 文件用 `export default`，需按任务 4.10 迁移。
- 仅作为类型使用时用 `import type { Foo } from './foo'`。
- 优先 named imports；大 API 可用 namespace import；不使用 `namespace` 语法。
- 导入分组与排序交给 ESLint 的 `perfectionist/sort-imports`，不手写规则。
- 不用 `require()`；不用 `/// <reference>`。

**类型**

- 用 `unknown` 而不是 `any`；`any` 不得出现在公开 API。
- 无法避免 `any` 时，必须写 `// eslint-disable-next-line ts/no-explicit-any -- reason`。
- **导出函数/composable 必须有显式返回类型**：这是本仓库的**本地策略**，比通用实践更严，目的是让公开 API 的签名稳定、不随实现漂移。
- 对象形状优先 `interface`；联合/工具类型用 `type`。
- 不使用 `Function`、`Object`、`{}`；用具体签名、`Record<string, unknown>`。
- `catch` 变量用 `unknown`，先 `instanceof Error` 再访问 `message`。
- 不用 `@ts-ignore`；必须时用 `@ts-expect-error` 并写原因。
- 非空断言 `!` 仅在逻辑上已证明时使用；否则收窄类型。
- props 变体用字符串联合，不用 `enum`（对模板和序列化更友好）。

**JSDoc**

- 每个模块的顶层导出都要有 JSDoc（工具消费的符号除外）。
- 文件级说明用 `@fileoverview`。
- 公共函数用 `@param`、`@returns`、`@throws`（与 `AGENTS.md` 一致）。
- 注释解释"为什么"，不重复代码"做什么"。

**其他**

- 缩进/引号/分号/尾逗号**全部交给 Prettier**（`eslint.config.mjs` 的 `formatters`），不写进文档、也不另起独立的格式化命令。
- 不用 `console.log`；用项目 logger。
- 不用 `debugger`；提交前删除。
- 不用注释掉的代码；删除或恢复。

**执行**：`ts/no-explicit-any`（warn）、`ts/consistent-type-imports`、`ts/explicit-function-return-type`、`ts/no-non-null-assertion`（warn）、`no-restricted-syntax`（default export）、`no-console`（warn）、antfu `jsdoc`。

## C9. HTML / CSS / Vue template style

**语义与结构**

- 按用途使用 HTML 元素：标题用 `<h1>–<h6>`、段落用 `<p>`、链接用 `<a>`、按钮用 `<button>`/`<v-btn>`。
- 禁止可点击的 `<div>`；必须用按钮或链接，并支持键盘。
- 表单控件必须有 `<label>` 或 `aria-label`；图片必须有 `alt`。
- 保持结构（template）、表现（scoped style）、行为（script）分离；不在模板写内联事件逻辑或大段样式。

**命名**

- class 名表达用途，不用表现型名字：`.dialog-actions` 而不是 `.red-right`。
- 间距/颜色优先用 Vuetify 工具类和 token；组件私有 class 用 kebab-case，必要时加组件前缀。
- 避免不必要的 `id`；需要时用连字符（`user-profile`），不用 camelCase；脚本用 `ref` 或 `data-*`。

**格式**

- 模板/HTML 属性引号、缩进、换行**交给 Prettier**（`formatters`）；结构类规则（block 顺序、属性顺序）由 `vue/*` 管。
- 自闭合组件保持 `<Foo />`。

**CSS**

- 必须 `<style scoped>`（或 `<style module>`）；禁止组件内全局样式。
- 覆盖 Vuetify 用 `:deep()`，限制在组件根节点；不要用宽泛的全局选择器。
- 避免 `!important`；优先用 specificity 或 `:deep()`；确需时写注释说明。
- 避免用类型选择器限定 class（`ul .example`），除非必要；避免 `#id` 选择器，优先 class。
- 颜色用 token/变量；hex 仅允许出现在 token 定义或第三方渲染例外中。
- 必须写 hex 时用 3 位简写（`#ebc` 而非 `#eebbcc`）。
- 使用简写属性。
- 不用 CSS hacks 或 UA 探测。
- 移动端优先；至少在 360px 宽度下验证。

**可访问性（模板层）**

- 图标按钮必须有 `aria-label` 或可见文本。
- Dialog 必须管理焦点、支持 Esc 关闭（`persistent` 除外）。
- 状态不能只用颜色表达；配文字或图标。
- 动态语言切换时更新 `<html lang>`。
- 不用 `tabindex > 0`；保持自然 Tab 顺序。

**执行**：`vue/enforce-style-attribute`、`vue-a11y/*`（`vue: { a11y: true }`）、`component-health.mjs`（hex / `!important` / 非 scoped 计数）。

## C10. Public API compatibility and deprecation

把组件的 props / events / slots 当作**公开 API**：

- **只做增量变更**：新增可选 prop / 新 slot / 新 event 是兼容的；删除、重命名、改变语义、静默改默认值都是破坏性变更。
- **命名稳定**：props 用 lowerCamelCase，模板中用 kebab-case；事件用 `update:modelValue`、`confirm`、`cancel`、`retry`；布尔 prop 用肯定语义。
- **语义稳定**：`loading` 只表示进行中，`disabled` 只表示不可交互，`error` 只表示失败；不复用为其他含义。
- **版本与文档**：破坏性变更必须走弃用周期（D17），并在 changelog 与组件 README 记录；每个公开 prop/event/slot 都要有文档。
- **兼容窗口**：弃用 API 至少保留 1 个 minor；到期删除。
- **校验**：开发环境对非法 props 发 warning；不做静默类型转换。
- **逃生舱**：提供 `class`/`style` 透传与具名 slot；不要让调用方只能改源码。
- **评审**：新增 L1/L2 公共 API 需在 PR 描述中说明用途、替代方案、兼容性；props > 7 个触发设计评审。

**每个弃用项必须包含**

```ts
/**
 * @deprecated Use `AstrBotConfigV4` instead.
 * @owner frontend-infra
 * @replacement AstrBotConfigV4
 * @removeBy v4.31.0
 * @see https://github.com/AstrBotDevs/AstrBot/issues/...
 */
```

- `@deprecated` + `@owner` + `@replacement` + `@removeBy`（版本或日期）+ tracking issue。
- README / 组件文档顶部加弃用横幅，并删除"推荐用法"中的旧路径。
- 用 `no-restricted-imports` 对**新增引用**告警，让 IDE 直接提示替代方案。
- **Compulsory deprecation**：到期必须删除；不允许"永久兼容层"。
- 迁移工具：优先 codemod / ESLint autofix；至少提供逐步骤迁移指南。
- shim 只能委托到新实现，不能复制逻辑；shim 生命周期 ≤ 1 个 minor。

**本仓库的具体弃用项**见 `design.md` D17。

## C11. Documentation, comments and change records

- **注释**：解释 why，不解释 what；代码能自解释时不要加注释。
- **JSDoc**：所有顶层导出、公共 composable、公共工具函数必须有 JSDoc；文件级用 `@fileoverview`。
- **TODO**：`// TODO(owner): reason (issue link)`；禁止匿名 TODO。
- **组件文档**：L1/L2 必须有 README，包含用途、何时使用/不使用、示例、API 表、a11y、changelog。
- **设计文档**：跨模块或不可逆决策写入 `openspec/`；`design.md` 即范例。
- **CL 描述**：作为永久历史，必须写清 what/why/risk；不要只写"fix"。
- **同步更新**：行为、API、构建、测试方式变化时，**同一 CL** 更新文档；删除代码时同步删除文档。
- **不新增报告文件**：遵循 `AGENTS.md`，不提交 `*_SUMMARY.md` 一类一次性报告。
- **修复乱码注释**：`src/i18n/validator.ts`、`src/i18n/tools/index.ts`、`src/main.ts`、`src/i18n/types.ts`、`src/components/folder/index.ts` 中的中文注释已按 GBK 解码后写成 UTF-8，需还原；日志按 `AGENTS.md` 改英文。

## C12. Readability and complexity budgets

目标是**让读者更快理解代码**。落到组件库：

- 组件职责单一；一个组件只解决一个问题。
- 规模预算（软约束）：template ≤ 150 行、script ≤ 200 行、单文件 ≤ 300 行；超过 500 行必须拆分或给出理由。
- 函数 ≤ 50 行；嵌套 ≤ 3 层；优先 early return。
- 圈复杂度阈值建议 ≤ 10。
- 不做过度设计：不添加"以后可能用"的 prop、配置项、抽象层。
- 组合优于继承；新代码不用 mixin。
- 删除前先理解（Chesterton's Fence）；Boy Scout Rule 只清理本次触及的代码。
- 没有规则时，与现有代码保持一致；一致性优先于个人风格。
- 不用注释掉的代码、死代码、未使用 import。

**执行**：`max-lines`（warn，300）、`complexity`（warn，10）、`vue/max-props`、`unused-imports/*`。

---

## 编号对照表（原 design.md → 本文件）

| 原编号 | 原标题 | 现位置 |
| --- | --- | --- |
| D3 | Naming and file conventions | C1 |
| D4 | Component API contract | C2 |
| D5 | Design tokens and styling | C3 |
| D6 | Interaction patterns | C4 |
| D7 | i18n contract | C5 |
| D8 | Types | C6 |
| D9 | Documentation contract | C7 |
| D18 | TypeScript style | C8 |
| D19 | HTML / CSS / Vue template style | C9 |
| D20 | Public component API compatibility | C10 |
| D21 | Documentation and comments | C11 |
| D22 | Readability and complexity | C12 |

留在 `design.md` 的决策：D1（分层）、D2（目录布局）、D10（复用准入）、D11（治理）、D12（指标）、D13（small CL）、D14（评审标准）、D15（评审清单）、D16（测试分级）、D17（弃用生命周期与本仓库弃用清单）、D23（知识共享）、D24（模块契约）、D25（UI 偏好）、D26（hook 治理）、D27（lint 基线）、D28（适应度函数）、D29（复用雷达）、D30（slop 检测）。

## Lint 配置

实际配置在 `dashboard/eslint.config.mjs`，本文件不复制。实测基线见 `design.md` Appendix B，配置落地片段见 Appendix E。
