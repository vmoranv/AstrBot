# Rollout

本文件记录 `frontend-component-library` 的**分阶段推进计划**：每个 Phase 的准入准出条件、负责人、回滚方式，以及多团队并行时的协调规则。

与 `design.md` 的分工：`design.md` 说"为什么这样设计"，本文件说"怎么落地、怎么验收、出问题怎么退"。任务清单本身在 `tasks.md`。

---

## 总体策略

- **5 个 Phase，59 个任务**。每个任务是一个独立 CL，默认 ≤ 400 行（D13）。
- **顺序不可交换**：Phase 0 的工具底座（1.0–1.5）必须先完成，否则 Phase 1 的验收无法执行（零组件测试 = 改动不可验证）。
- **每个 Phase 有准出条件**；不满足就不进下一个 Phase，即使任务都打了勾。
- **回滚单位是单个 CL**（`git revert`），不是整个 Phase。只有 Phase 0 的 lint 升级是不可逆的（依赖与 lockfile 已改），因此它单独成 CL。

## Phase 概览

| Phase | 目标 | 任务数 | 负责人 | 回滚 |
| --- | --- | ---: | --- | --- |
| 0 | 工具底座、删死代码、解开依赖环 | 21 | frontend-infra | 逐 CL 可回滚；1.1（lint 升级）单独 CL |
| 1 | L1 基座与交互统一 | 10 | L1 owner + 各 feature owner | 逐 CL 可回滚 |
| 2 | 共享层收敛与巨型组件拆分 | 9 | L2 owner + 各 feature owner | 逐 CL 可回滚 |
| 3 | 测试、CI 与指标 | 14 | frontend-infra | 逐 CL 可回滚；4.6b（格式化）单独 CL |
| 4 | 文档收尾与规范固化 | 5 | frontend-infra | 逐 CL 可回滚 |

---

## Phase 0 — 工具底座、删死代码、解开依赖环

**为什么必须先做**：零组件测试 + 无 lint 配置意味着任何组件改动都不可验证。Phase 0 建立"能验证"的能力，之后的迁移才有安全网。

### 准入条件

- 无（这是起点）。

### 任务分组与顺序

| 组 | 任务 | 说明 | 顺序 |
| --- | --- | --- | --- |
| A. 工具底座 | 1.0–1.5 | 测试运行器 → lint 升级 → 仓库覆盖 → a11y → hooks → 循环检查 | **必须按序** |
| B. 类型前置 | 1.3b、1.3c | `lib` 提到 ES2022；修 3 处类型问题 | A 之后 |
| C. 删死代码 | 1.6、1.7 | 3 个组件 + 689 行 i18n + `vue-i18n` 依赖 | 可与 A 并行 |
| D. 解依赖环 | 1.9–1.12 | 四节点闭环、`auth ↔ router`、`shared → feature`、类型泄漏 | C 之后（1.9 依赖 1.5 的循环检查） |
| E. 公共面与命名 | 1.13–1.17 | `shared/` barrel、`folder` 深层导入、目录改名、文档 | D 之后 |
| F. 治理落地 | 1.18 | `CODEOWNERS` + branch protection | **准出前必须完成** |

### 准出条件（全部满足才进 Phase 1）

| # | 条件 | 验证方式 |
| --- | --- | --- |
| 1 | `pnpm lint` 可运行且基线已记录 | Appendix B 的数字写入机器可读文件（任务 4.3 的前置） |
| 2 | `pnpm typecheck` 通过 | CI 绿 |
| 3 | `pnpm test:unit` 可运行并通过示例测试 | 任务 1.0 |
| 4 | `pnpm check:cycles` 报告 0 个环 | 任务 1.5 + 1.9 + 1.10 |
| 5 | `shared → feature` 反向依赖为 0 | `rg` 返回 0（任务 1.11） |
| 6 | 死代码已删（3 组件 + 689 行 + 1 依赖） | `rg` 返回 0（任务 1.6、1.7） |
| 7 | **`CODEOWNERS` 已写入具体的人**，且 branch protection 打开 required code-owner review | 任务 1.18 |
| 8 | Open Question 1、3、7、8 已决定 | 记录在 `design.md` |

### 回滚

- 1.0（Vitest）、1.3–1.17：逐 CL `git revert`，无副作用。
- **1.1（ESLint 9 + antfu）不可简单回滚**：它改了 `package.json` 与 lockfile。回滚方式是把 `eslint.config.mjs` 删掉、恢复 `package.json`、重新 `pnpm install`；但因为 Phase 0 之后的 CL 都假设新 lint 存在，实际不会回滚它。
- 1.9–1.12（解依赖环）：改动涉及 `shared/` 与 `stores/`，回滚前确认没有其他 CL 依赖新的导入路径。

### 风险与应对

| 风险 | 应对 |
| --- | --- |
| lint 升级后 `pnpm lint` 报 4358 errors，团队误以为"全红=阻塞" | 在 `CONTRIBUTING.md` 写明基线数字与 ratchet 策略；CI 用 `--max-warnings <baseline>` 而不是 `--max-warnings 0` |
| `vue/component-api-style` 对 40 个存量文件报 error | 走 ratchet 或目录级 override 降 warn；两者都要记录数字 |
| 解依赖环引入回归（配置页、登录跳转） | 1.9/1.10 各自附手工冒烟清单；1.10 的 `login()` 改动影响所有登录路径，必须全路径冒烟 |
| 无人担任 owner（Open Question 11） | **这是 Phase 0 的阻塞项**；无人担任则不进 Phase 1 |

---

## Phase 1 — L1 基座与交互统一

**目标**：建立 `ui/` 层的 5 个组件（Dialog / ConfirmDialog / Empty / Loading / Error），并把最明显的重复实现（对话框标题、确认交互、snackbar）迁到统一入口。

### 准入条件

- Phase 0 全部准出条件满足。

### 任务分组

| 组 | 任务 | 负责人 | 并行度 |
| --- | --- | --- | --- |
| L1 组件 | 2.1、2.4、2.5 | L1 owner | 串行（都改 `ui/`） |
| dialog 迁移 | 2.2（Config）、2.3（Platform） | 对应 feature owner | 可并行（不同目录） |
| confirm / toast 迁移 | 2.5、2.6、2.7 | 各 feature owner | 2.6 与 2.7 串行；跨 feature 可并行 |
| UI 偏好 | 2.9 | L1 owner | 独立 |
| 文档 | 2.8、2.10 | L1 owner | 最后 |

### 准出条件

| # | 条件 | 验证方式 |
| --- | --- | --- |
| 1 | `rg -n 'window\.confirm' dashboard/src` 返回 0 | 含 `utils/confirmDialog.ts` 兜底已删 |
| 2 | 内联 `<v-snackbar>` 文件数 ≤ 5（原 22） | `rg -l '<v-snackbar'` |
| 3 | 复制式 dialog 标题降到 ≤ 20 处（原 117） | `rg -o 'text-h3 pa-4 pb-0 pl-6'` |
| 4 | 每个 L1 组件有 README + 至少一个测试 | 抽查 |
| 5 | `pnpm lint` 基线未增长 | 对比 Phase 0 的记录 |
| 6 | `useUiPreferences` 只含 `themeMode` + `locale` | `rg` 确认无 `tablePageSize` / `toastDuration` / `density` 偏好 |

### 回滚

逐 CL `git revert`。注意 2.1 的 `AppDialog` 一旦有多个调用方，回滚 2.1 需要同时回滚 2.2/2.3——因此 2.1 之后不要再改 `AppDialog` 的公开 API，直到 2.2/2.3 全部合入。

### 风险与应对

| 风险 | 应对 |
| --- | --- |
| `AppDialog` 的 API 在迁移过程中反复调整，导致多个 CL 冲突 | 2.1 合入后冻结 `AppDialog` 的 props/slots；调整走新 CL 且必须等所有迁移 CL 合入 |
| 删 `confirmDialog.ts` 的 `window.confirm` 兜底后，无确认框环境下报错 | 2.5 必须有测试覆盖失败路径；兜底改为抛可捕获错误而不是静默 |
| snackbar 迁移改变提示时机/时长 | 2.6 先迁一个 feature 做样板，冒烟通过后再批量（2.7） |

---

## Phase 2 — 共享层收敛与巨型组件拆分

**目标**：收敛两套配置渲染器、把 `shared/` 内部零件归位、拆 4 个巨型组件。

### 准入条件

- Phase 1 准出条件满足。
- Open Question 1（配置渲染器方向）、2（`shared/config/` 位置）已决定。

### 任务分组

| 组 | 任务 | 负责人 | 并行度 |
| --- | --- | --- | --- |
| 配置渲染器 | 3.1–3.4 | L2 owner | **串行**（同一个组件族） |
| 巨型组件拆分 | 3.5、3.6（Chat）、3.7（SkillsSection）、3.8（VerticalHeader） | 各 feature owner | 可并行（不同文件） |
| 文档 | 3.9 | 各 owner | 最后 |

### 准出条件

| # | 条件 | 验证方式 |
| --- | --- | --- |
| 1 | `rg -n 'AstrBotConfig[^V]' dashboard/src` 只剩 shim | 任务 3.3 |
| 2 | shim 不复制逻辑，有 `@removeBy` + tracking issue | review |
| 3 | `shared/` 根目录不再堆放内部 DSL | 任务 3.4 |
| 4 | 4 个巨型组件各自拆出至少一个子组件，且子组件有测试 | 任务 3.5–3.8 |
| 5 | `pnpm lint` 的 `max-lines` warning 数下降 | 对比 Phase 1 |

### 回滚

逐 CL `git revert`。3.2 的 shim 是**新增**文件，回滚它会让 3.3 迁移的调用方失效——所以 3.2 与 3.3 要么一起回滚，要么都不回滚。

### 风险与应对

| 风险 | 应对 |
| --- | --- |
| 配置渲染器迁移破坏配置页（最核心页面） | 3.3 逐个调用方迁移，每迁一个冒烟一次；不批量迁 7 个 |
| 巨型组件拆分引入行为回归（Chat 99.7 KB） | 3.5/3.6 每个抽出区块都要有测试或等价验证；拆出的子组件先不改行为 |
| 多团队同时改 `shared/` 冲突 | 见下方"多团队协调规则" |

---

## Phase 3 — 测试、CI 与指标

**目标**：把测试与 lint 纳入 CI、建立健康指标、清理存量样式问题。

### 准入条件

- Phase 2 准出条件满足。
- Open Question 3（覆盖率门禁）、5（图表色板）、9（formatters 范围）已决定。

### 准出条件

| # | 条件 | 验证方式 |
| --- | --- | --- |
| 1 | CI 中存在 `pnpm lint`（只读）、`pnpm check:cycles`、`pnpm test:unit` 三步 | 任务 4.1、4.2 |
| 2 | `component-health.mjs` 输出与 `rg` 抽查一致，基线写入机器可读文件 | 任务 4.3 |
| 3 | SFC hex ≤ 50（原 176） | 任务 4.6 |
| 4 | `.vue` 中 `!important` 文件数 ≤ 20（原 50） | 任务 4.7 |
| 5 | 非 scoped style 块文件数 = 0（原 20） | 任务 4.8 |
| 6 | `.ts` 中 `export default` = 0（原 12） | 任务 4.10 |
| 7 | `pnpm lint` 的可自动修复项 = 0 | 任务 4.6b 之后 |
| 8 | `pnpm typecheck` 与 `pnpm build` 通过 | CI 绿 |

### 回滚

- 逐 CL `git revert`。
- **4.6b（格式化）单独 CL**，因为它会改写约 312 个文件。必须先完成 1.3b（`lib` 提到 ES2022）与 1.3c（修 3 处类型问题），否则 `pnpm typecheck` 会失败。

### 风险与应对

| 风险 | 应对 |
| --- | --- |
| 格式化 CL 的 diff 巨大，reviewer 无法逐行看 | 在 CL 描述里说明"本 CL 只含排版与导入顺序，无行为变更"；提供 `pnpm typecheck` + `pnpm build` 通过的证据；建议 reviewer 只抽查 10 个文件 |
| 移除 `!important` 破坏 Vuetify 覆盖 | 4.7 逐文件改，改完冒烟；优先改 `:deep()` 与 specificity |
| 覆盖率门禁成为阻塞 | Open Question 3 决定；默认覆盖率是诊断指标，不做门禁 |

---

## Phase 4 — 文档收尾与规范固化

**目标**：补齐组件索引、固化月度回顾、清理到期弃用项、把规范写进 `AGENTS.md`。

### 准入条件

- Phase 3 准出条件满足。

### 准出条件

| # | 条件 | 验证方式 |
| --- | --- | --- |
| 1 | `ui/` 与 `shared/` 的组件索引覆盖全部 L1/L2 组件，每项有 owner | 任务 5.1 |
| 2 | 月度回顾模板存在且包含 Goals 指标 | 任务 5.2 |
| 3 | `rg -n '@deprecated' dashboard/src` 只剩未到期项，每项有 owner + removeBy | 任务 5.3 |
| 4 | `AGENTS.md` 的前端条目与规范一致 | 任务 5.4 |
| 5 | `openspec validate frontend-component-library --strict` 通过 | 收尾 |

### 回滚

逐 CL `git revert`。

---

## 多团队协调规则

### 变更登记

破坏性 API 变更、token 变更、lint 规则变更必须在动手前登记到下表，由对应 owner 排序。

| 日期 | 变更 | 影响的 feature | 负责人 | 状态 |
| --- | --- | --- | --- | --- |
| （待填） | | | | |

### 并行限制

- `shared/` 的迁移按 feature 域**串行**，同时进行的不超过 2 个。
- `ui/` 目录同时只有一个 CL 在改（Phase 1 的 2.1/2.4/2.5 串行）。
- `eslint.config.mjs` 的规则变更同时只有一个 CL。
- 跨 feature 的公共组件变更（`shared/`、`ui/`、`folder/`）必须先登记。

### 冲突处理

1. 后到的 CL 让先到的 CL。
2. 若两个 CL 互相依赖，由对应 owner 决定合并顺序或改为 stacked CL（D13）。
3. 若涉及破坏性变更，走 C10 的弃用周期，不直接覆盖。

### 通知机制

- 破坏性 API 变更：在 PR 描述里 `@` 所有受影响的 feature owner，并在上表登记。
- lint 规则变更：通知所有开发者（会改变每个人的本地 `pnpm lint` 结果）。
- Phase 准出：通知全员，附基线数字对比。

---

## 月度回顾

每个 Phase 合并后按 `design.md` 的 Goals 指标做一次 code health 回顾。指标恶化时**先止血，再继续 Phase**：

| 指标 | 恶化时的动作 |
| --- | --- |
| lint 基线增长 | 暂停该区域的新功能，先把基线降回去 |
| 新增 `any` / `!important` / hex | 定位到 CL，要求补测试或改回 |
| 弃用项到期未删 | 冻结相关 feature 的新功能，先删 |
| flaky test | 隔离并在 5 天内修复；不靠自动重试掩盖 |
| 首次评审响应 > 1 工作日 | 检查是否 CL 过大或 reviewer 过载 |

指标仅用于改进流程，不用于个人排名。
