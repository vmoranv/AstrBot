# Tasks

> 每个任务应是一个独立 PR/CL，默认目标 ≤ 400 行；超过则再拆。验证方式写在任务描述里。设计与决策见 `design.md`。
>
> 依赖顺序：1.0（测试运行器）→ 1.1（ESLint 9 + antfu）→ 1.2（仓库覆盖规则）→ 其余。Phase 1 的所有验收都依赖 1.0 与 1.1 已完成。

## 1. Phase 0 — 工具底座、删死代码、解开依赖环

### 工具底座（必须先做）

- [ ] 1.0 引入 Vitest 与 `@vue/test-utils`，新增 `test:unit` / `test:unit:watch` 脚本（verify: 本地 `pnpm test:unit` 可运行并通过一个示例组件测试；`package.json` 中存在两个脚本）
- [ ] 1.1 升级到 ESLint 9 + `@antfu/eslint-config`，建立 `dashboard/eslint.config.mjs`（**单独一个 CL，不混规则变更**）✅ **已完成**（分支 `chore/dashboard-antfu-eslint`）：移除 `eslint@8.48`、`eslint-plugin-vue@9.17`、`@vue/eslint-config-typescript`、`@vue/eslint-config-prettier`、`@rushstack/eslint-patch`；保留 `prettier` 并新增 `eslint-plugin-format`、`eslint-plugin-vuejs-accessibility`；`lint` 改为 `eslint .`，新增 `lint:fix`（verify: `pnpm lint` 可运行；`pnpm typecheck` 通过；`git diff` 中无 `--ext`；`stylistic` 确认关闭）
- [ ] 1.2 在 `eslint.config.mjs` 加仓库覆盖（每条规则配一个临时 fixture 验证命中后删除）✅ **已完成**：覆盖内容与实测基线见 `design.md` Appendix E；每条规则都用临时 fixture 验证过命中（Options API、`window.confirm`、非 scoped style、`any`、`console`、L1→L2、跨模块深层导入、`.ts` default export、缺返回类型），同模块内部导入确认放行（verify: fixture 已删除；`pnpm typecheck` 通过；基线 4358 errors / 1669 warnings 记录在 Appendix E）
- [ ] 1.3 启用 `vue: { a11y: true }` 并安装 `eslint-plugin-vuejs-accessibility` ✅ **已完成**（verify: 无 label 表单、`alt` 缺失会被报告；`no-autofocus` 与 Vuetify 行为冲突时在覆盖里 off 并记录原因）
- [ ] 1.3b **新增**：把 `tsconfig` 的 `lib` 提到 ES2022（`Object.hasOwn` 在 `chatPreferences.ts:76` 与 `ConversationHistoryPreview.vue:263` 使用），否则格式化 CL 之后 `pnpm typecheck` 会失败（verify: `pnpm typecheck` 通过）
- [ ] 1.3c **新增**：修复 `LocalPermissionMatrix.vue:174`（`TS1184: Modifiers cannot appear here`）、`ThemeAwareMarkdownCodeBlock.vue`（emits 类型不满足 `Record<string, any[]>`）、`OverviewStatus.vue:85`（`DynamicConfig[]` → `BotStatus[]` 断言需经 `unknown`）——这三处是 `eslint --fix` 之后才暴露的类型问题，说明格式化会改动模板/类型推断（verify: `pnpm typecheck` 通过）
- [ ] 1.4 加 `simple-git-hooks` + `lint-staged`：pre-commit 只跑暂存文件 `eslint --fix`、pre-push 跑 `pnpm typecheck`、commit-msg 校验 conventional commits（verify: 非法 commit message 被拒绝；类型错误阻止 push；`--no-verify` 逃生方式写入 `CONTRIBUTING.md`）
- [ ] 1.5 增加 `scripts/check-cycles.mjs`（静态 import 图 + 强连通分量）并接入 `pnpm check`（verify: 人为制造循环依赖能被报告并给出环路径；`src/i18n` 等已知死代码删除后基线为 0）

### 删死代码（建立信心）

- [ ] 1.6 删除 `dashboard/src/components/chat/MessageListDEPRECATED.vue`（约 51 KB）与零引用的 `shared/ItemCard.vue`、`shared/ItemCardGrid.vue`（verify: 全仓 `rg` 无引用；`pnpm build` 通过）
- [ ] 1.7 删除 `dashboard/src/i18n/{loader.ts,validator.ts,tools/index.ts}`（689 行，零引用）与 `package.json` 中的 `vue-i18n` 依赖（仅 `src/i18n/types.ts:122` 注释引用）（verify: `rg -n 'I18nLoader|I18nValidator|generateMissingKeys|vue-i18n'` 在 `src`/`scripts`/`tests` 返回 0；`pnpm i18n:check` 与 `pnpm build` 通过；lockfile 已更新）
- [ ] 1.8 修复乱码注释与日志：`src/i18n/validator.ts`（若未随 1.7 删除则跳过）、`src/main.ts`、`src/i18n/types.ts`、`src/components/folder/index.ts` 的中文注释还原为正确 UTF-8；`main.ts` 的两条 `console` 日志改为英文（verify: 文件在编辑器中中文可读；`rg -n 'console\.(log|error)' src/main.ts` 只剩英文文案）

### 解开真实依赖环与反向依赖（层边界规则的前置条件）

- [ ] 1.9 切断四节点闭环：`shared/ProviderSelector.vue` 改为纯展示组件，由 `shared/ConfigItemRenderer.vue` 传入选择回调，删除 `ProviderSelector → ProviderSelectMenu` 的 import（verify: `pnpm check:cycles` 不再报告这四个文件；配置页 provider 选择手工冒烟）
- [ ] 1.10 解除 `stores/auth.ts ↔ router/index.ts` 双向依赖：`login()` 返回结果，登录后跳转交给调用方（view）执行；`router/index.ts` 只读 `has_token()`（verify: `pnpm check:cycles` 不再报告这两个文件；登录/安装/首次跳转手工冒烟）
- [ ] 1.11 消除 `shared → feature` 反向依赖：`shared/AgentConfigSelector.vue` 与 `shared/ProviderSelectMenu.vue` 的 feature 组件依赖改为下沉到对应 feature 目录或改用 slot 注入；`shared/PersonaSelector.vue` 改从 `@/components/folder`（barrel）导入（verify: `rg -n "from '@/components/(subagent|provider)/" src/components/shared` 返回 0；`rg -n '@/components/folder/' src/components/shared` 返回 0；相关页面手工冒烟）
- [ ] 1.12 把 `src/composables/useProjects.ts:3` 的 `type { Project }` 从 `chat/ProjectList.vue` 移到 `components/chat/types.ts` 并由 chat barrel 导出（verify: `rg -n "from '@/components/chat/.*\.vue'" src/composables` 返回 0；`pnpm typecheck` 通过）

### 公共面与命名

- [ ] 1.13 为 `dashboard/src/components/shared/` 增加 `index.ts` barrel，导出全部对外组件与类型；内部 DSL（`ConfigItemRenderer` 等）不进 barrel（verify: 从 `@/components/shared` 导入任意一个对外组件可编译；`pnpm build` 通过）
- [ ] 1.14 迁移 9 个深层导入 `@/components/folder/*` 的文件到 `@/components/folder`（verify: `rg -l '@/components/folder/' src` 返回 0；`pnpm typecheck` 通过）
- [ ] 1.15 将 `components/chat/message_list_comps/` 重命名为 `message-list/` 并更新全部导入（verify: `rg -n 'message_list_comps'` 返回 0；聊天页手工冒烟；`pnpm build` 通过）
- [ ] 1.16 在 `CONTRIBUTING.md` 记录组件目录约定与导入入口（verify: 文档包含 L0–L4 层级、barrel 用法、命名规则、`--no-verify` 说明；review 通过）
- [ ] 1.17 为 `shared/index.ts` 与现有 `folder/README.md` 补充 barrel 说明（verify: README 可在不读源码的情况下写出最小导入示例）
- [ ] 1.18 **新增（Phase 0 阻塞项）**：落地 `.github/CODEOWNERS`（catch-all 在前、`ui/`、`shared/`、`eslint.config.mjs`、`scss/` 的具体 owner 在后），并在 branch protection 打开 required code-owner review（verify: `CODEOWNERS` 中每个路径都指向具体的 GitHub 账号而非团队占位符；一个只改 `dashboard/src/components/ui/` 的 PR 必须由 L1 owner 批准才能合并；任务 1.18 的 owner 由 Open Question 11 决定）

> Open Question 8 决定是否在本阶段补齐其余 11 个 feature 目录的 barrel；若决定补齐，追加任务 1.19（逐目录加 `index.ts` 并迁移深层导入，按目录拆 CL）。

## 2. Phase 1 — L1 基座与交互统一

- [ ] 2.1 新增 `ui/AppDialog.vue`、`ui/index.ts` 与 `AppDialog.spec.ts`，并在一个真实页面接入（verify: 单元测试覆盖 `modelValue` / `update:modelValue` / slots；该页面使用 `AppDialog`；`pnpm test:unit` 通过）
- [ ] 2.2 将 Config 页面全部 dialog 迁移到 `AppDialog`（verify: 该目录不再出现复制式标题 class；手工冒烟打开/关闭/提交；`pnpm test:unit` 通过）
- [ ] 2.3 将 Platform 页面全部 dialog 迁移到 `AppDialog`（verify: 同 2.2）
- [ ] 2.4 新增 `ui/AppEmptyState.vue`、`AppLoadingState.vue`、`AppErrorState.vue` 及测试，并接入一个列表页（verify: 三态可切换；测试覆盖 slot 与 `retry` 事件；`pnpm test:unit` 通过）
- [ ] 2.5 新增 `ui/AppConfirmDialog.vue`，迁移全部 `window.confirm` 到统一确认 API，**并删除 `src/utils/confirmDialog.ts` 的 `window.confirm` 兜底分支**（改为抛出可捕获错误或直接走 `useConfirmDialog`）（verify: `rg -n 'window\.confirm' dashboard/src` 返回 0；测试覆盖取消/确认与兜底失败路径；`pnpm test:unit` 通过）
- [ ] 2.6 选一个 feature，把内联 `<v-snackbar>` 迁移到 `useToast()`（verify: 该 feature 不再内联 `<v-snackbar>`；提示行为手工冒烟；`pnpm test:unit` 通过）
- [ ] 2.7 按 feature 迁移其余内联 `<v-snackbar>`（verify: `rg -l '<v-snackbar' dashboard/src` 文件数从 22 降到 ≤5；`pnpm build` 通过）
- [ ] 2.8 为 2.1–2.7 新增/修改的 L1 组件补齐 README（用途、何时使用/不使用、示例、props/slots/events 表、a11y、changelog）（verify: 每个 L1 组件都有 README；review 通过）
- [ ] 2.9 引入 `useUiPreferences()`，**只含 `themeMode` 与 `locale`**（`density` / `tablePageSize` / `toastDuration` 无真实消费方，按 D10 不引入），持久化 + 部署级覆盖 + 投影 CSS 变量（verify: 刷新后偏好保持；`:root` 变量随偏好更新；`main.ts` 仍只有一条主题同步路径；`pnpm test:unit` 覆盖默认值/非法值/迁移/持久化）
- [ ] 2.10 为 L1/L2 顶层导出补 JSDoc，并统一 TODO 格式 `TODO(owner): reason (issue)`（verify: 抽查 10 个顶层导出均有 JSDoc；无匿名 TODO；review 通过）

## 3. Phase 2 — 共享层收敛与巨型组件拆分

- [ ] 3.1 决定 `AstrBotConfig` 与 `AstrBotConfigV4` 的收敛方向，并记录到设计文档/README（verify: 决策有 owner、替代方案、移除版本；review 通过）
- [ ] 3.2 为旧版 `AstrBotConfig` 增加委托到 V4 的 shim 和 `@deprecated` 元数据（verify: shim 不复制逻辑；`@removeBy` 与 tracking issue 存在；`pnpm build` 通过）
- [ ] 3.3 迁移 7 个 `AstrBotConfig` 调用方到 `AstrBotConfigV4`（verify: `rg -n 'AstrBotConfig[^V]' dashboard/src` 只剩 shim；手工冒烟配置页；`pnpm test:unit` 通过）
- [ ] 3.4 将配置渲染器内部零件移动到明确的子目录（`shared/config/`）并更新 barrel（verify: `shared/` 根目录不再堆放内部 DSL；`pnpm build` 通过）
- [ ] 3.5 从 `Chat.vue` 抽出 composer 区块为独立 L3 组件（verify: `Chat.vue` 行数下降；composer 有单元测试；聊天发送/附件/快捷键手工冒烟）
- [ ] 3.6 从 `Chat.vue` 抽出 message list 区块（verify: 列表渲染/滚动/消息操作有测试或等价验证；`Chat.vue` 进一步下降；手工冒烟）
- [ ] 3.7 按职责拆分 `extension/SkillsSection.vue`（verify: 每个子组件单一职责；至少一个单元测试；页面功能手工冒烟）
- [ ] 3.8 将 `layouts/full/vertical-header/VerticalHeader.vue` 拆为菜单/操作/用户区（verify: 导航、搜索、通知、用户菜单手工冒烟；`pnpm build` 通过）
- [ ] 3.9 为 3.5–3.8 的拆分结果更新相关 README/组件文档（verify: 新组件有用途与 props/slots/events 说明；review 通过）

## 4. Phase 3 — 测试、CI 与指标

- [ ] 4.1 将 `pnpm test:unit` 加入 PR CI 必需检查（verify: CI 配置中存在该步骤；故意破坏一个测试可让 CI 失败）
- [ ] 4.2 在 `.github/workflows/dashboard-ci.yml` 增加只读 `pnpm lint`（不带 `--fix`）与 `pnpm check:cycles` 步骤（verify: CI 中存在两个步骤；人为引入深层导入/循环依赖会让 CI 失败）
- [ ] 4.3 新增 `scripts/component-health.mjs`，统计 Options API 文件数、内联 snackbar、hex、`!important`、非 scoped style 块、显式 `any`、deprecated 引用；基线数字写入 `design.md` Appendix B 与机器可读文件（verify: 本地运行输出 Markdown 表；数值与 `rg` 抽查一致；基线文件存在）
- [ ] 4.4 将组件健康指标接入 PR 评论或定时报告（verify: 一个测试 PR 能看到指标输出；超过基线时有明确提示）
- [ ] 4.5 增加 PR/CL 模板，内置 `design.md` Appendix D 的检查清单（verify: 新建 PR 自动带出清单；reviewer 可按清单勾选）
- [ ] 4.6 分批把 SFC 中的品牌 hex 替换为 token（verify: `rg -o '#[0-9a-fA-F]{3,8}\b' -g '*.vue' dashboard/src` 计数从 176 降到 ≤50；暗色模式手工冒烟）
- [ ] 4.6b **新增**：单独一个格式化 CL 执行 `pnpm lint:fix`（会改写约 312 个文件），**必须先完成 1.3b / 1.3c**，并在同一个 CL 里跑通 `pnpm typecheck` 与 `pnpm build`（verify: `pnpm lint` 的可自动修复项降到 0；`pnpm typecheck` 通过；`pnpm build` 通过；diff 只含排版与导入顺序，不含行为变更）
- [ ] 4.7 分批移除 SFC 中的 `!important`（verify: `rg -l '!important' -g '*.vue' dashboard/src` 文件数从 50 降到 ≤20；覆盖 Vuetify 的地方改用 `:deep()` 或提高 specificity）
- [ ] 4.8 把 20 个含非 scoped style 块的文件改为 `scoped`（verify: 逐文件解析 `<style>` 标签，非 scoped 块数为 0；受影响页面手工冒烟）
- [ ] 4.9 在 `scss/_variables.scss` 补齐 semantic token（颜色、间距、阴影、字号、动画时长）并记录到设计文档（verify: 新增 token 在明暗主题下都生效；组件不再新增硬编码颜色）
- [ ] 4.10 迁移 12 个使用 `export default` 的 `.ts` 文件到 named exports（verify: `rg -l 'export default' -g '*.ts' dashboard/src` 返回 0；`pnpm typecheck` 与 `pnpm build` 通过）
- [ ] 4.11 引入 `jscpd`（v5），配置 `.jscpd.json`：`minTokens: 70`、`minLines: 8`、`mode: mild`、`threshold` 取当前基线、`ignore` 排除测试/生成代码/i18n；`reporters: [console, json]`，JSON 作为 CI artifact 不入库（verify: 复制式 dialog 标题被报告；`minTokens: 50` 的 import 块噪音不出现；基线数字写入 `design.md` 指标表）
- [ ] 4.12 实现 `scripts/reuse-radar.mjs`：用 `@vue/compiler-sfc` + `@vue/compiler-dom` 提取 template，归一化标签/class/slot/`v-if`/`v-for` 存在性后对深度 2–4 子树做 hash，聚类 ≥3 文件或 ≥3 功能域的结构（verify: dialog 标题与内联 snackbar 包装进入候选清单；`jscpd` 报不出的结构变体能被识别）
- [ ] 4.13 增加 slop 确定性检查（ESLint 覆盖 + 仓库脚本）：匿名 TODO、空 catch、无理由 `as any`/`@ts-expect-error`、`v-html` 无 sanitize 说明、复制式标题 class；每条用 fixture 验证（verify: 每类 tell 都有失败样例；`pnpm lint` 通过；不引入任何只给分数的门禁）

## 5. Phase 4 — 文档收尾与规范固化

- [ ] 5.1 为 `ui/` 与 `shared/` 生成组件索引（用途 + 导入路径 + owner）（verify: 索引覆盖全部 L1/L2 组件；链接可达；每个组件有 owner）
- [ ] 5.2 将组件健康指标、CL 大小、评审时效写入月度回顾模板（verify: 模板存在且包含 Goals 指标；下一次回顾实际使用）
- [ ] 5.3 清理过渡期 `@deprecated` 项，确认到期项已删除（verify: `rg -n '@deprecated' dashboard/src` 只剩未到期项；每项都有 owner 与 removeBy）
- [ ] 5.4 更新 `AGENTS.md` 的前端约定，指向本 change 的 spec/design（verify: `AGENTS.md` 中前端条目与规范一致；review 通过）
- [ ] 5.5 在 `CONTRIBUTING.md` 与 PR 模板写入：跨模块/不可逆变更先写设计记录；重复评审意见转为 lint 规则（verify: 文档与模板可检索到两条约定；下一次评审实际引用）

## Workflow follow-up

- 在开始 Phase 1 前，先确认 `design.md` Open Questions 第 1、3、7、8 项（配置渲染器方向、覆盖率是否门禁、`any` 存量策略、feature barrel 补齐范围）。
- 全部任务完成后运行 `openspec validate frontend-component-library --strict`，再执行 `openspec archive frontend-component-library`，把 delta spec 合并进 `openspec/specs/frontend-ui/component-library/spec.md`。
- 每个 Phase 合并后按 `design.md` 的指标做一次 code health 回顾；指标恶化时先止血，再继续 Phase。
