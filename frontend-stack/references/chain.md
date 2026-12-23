# 九技能完整链路

`SKILL.md` 的表格回答「该用谁」，本文件回答「谁在什么时候把什么交给谁」。
三条硬规则：每个阶段只有一个 lead；每阶段最多两个 support；交接靠文件，不靠记忆。

「九技能」指除 `frontend-stack` 自身以外的 9 个技能：`impeccable`、
`frontend-design`、`design-taste-frontend`、`style-choices`、`ui-from-10web`、
`ui-upper`、`ui-ux-pro-max`、`motion-vocabulary`、`emil-design-eng`。

## 1. 九个技能各自的位置

| 技能 | 域 | 可 lead 的阶段 | 主要 support 用途 | 阶段产物 |
|---|---|---|---|---|
| `impeccable` | 审查 / 打磨 / 收尾 | Diagnose、Review、Polish | Build 的新页规格（`reference/new-work.md`） | `DESIGN.md`、audit 报告、修复清单 |
| `frontend-design` | 视觉方向 | Direction（产品 UI） | Review 的反模板自查 | 方向陈述 + 版式 / 字体 / 层级决策 |
| `design-taste-frontend` | 反 AI 味营销页 | Direction（营销 / 落地页） | Review 的 pre-flight 清单 | 三个 dial + 区块结构 + 页面代码 |
| `style-choices` | 风格候选 | Direction（无风格关键词、要多方向比较） | Build 的皮肤变量 | 3 个候选 + 距离分 + 10 个 CSS 变量 |
| `ui-from-10web` | 可溯源建站 | Build（要来源、要规格卡） | Direction 的参考板 | 决策清单 → 维度路由表 → 规格卡 → 代码 → 自检 |
| `ui-upper` | 一句话建站 + 交互配方 | Build（一句话需求）、交互与微动效 | Motion 的交互参数 | 6 行 brief → 原型 + token → 6 行规格表 → 代码 |
| `ui-ux-pro-max` | 规则与数据 | 不单独 lead 页面 | 配色 / 字体 / UX / stack 检索（概念之后） | 检索结果、`design-system/*/MASTER.md` |
| `motion-vocabulary` | 动效权威 | Motion | Review 的动效八项检查 | 动效规格卡（分类 / 配额 / 选型 / 降级） |
| `emil-design-eng` | 手感与实现 | Motion 的 support；单点打磨时可 lead | 组件打磨、动画库选型 | 动画决策表 + 实现代码 + 审查表 |

「可 lead」是上限，不是义务。单个组件、单处样式、≤ 1 屏页面由域主直接做，
不进流水线（`SKILL.md` 第 7 节的「小任务旁路」）。

同一阶段只允许一个 lead：`style-choices`、`ui-from-10web`、`ui-upper` 同时 lead
会产出三套 token；`motion-vocabulary` 与 `emil-design-eng` 同时给配额会互相覆盖。

## 2. 五阶段流水线

| 阶段 | 触发 | Lead | Support | 读什么 | 交出什么 | 通过条件 |
|---|---|---|---|---|---|---|
| 0 读现场 | 所有非小任务 | `frontend-stack` 自身 | — | `PRODUCT.md` / `DESIGN.md` / tokens / 组件库 / `package.json` | 现场清单 + 冲突项 | 已有系统的值原样沿用；无系统则标注「按假设推定」 |
| 1 Diagnose | 任务是「改」 | `impeccable`（critique） | `impeccable`（audit） | 现有页面、截图、现有 `DESIGN.md` | 问题清单（按严重度）+ 证据 | 每条问题都有页面位置，不写「感觉不高级」这类无证据结论 |
| 2 Direction | 新建，或任何「不好看 / AI 味」投诉 | 无品牌 → identity flow；产品 → `frontend-design`；营销 → `design-taste-frontend`；无风格词 → `style-choices` | `ui-ux-pro-max`（概念之后）、`ui-from-10web`（参考板）、`ui-upper`（维度参考） | 参考板、`references/reference-gallery.md`、`ui-from-10web/references/10-sites.md`、`ui-upper/references/routing-matrix.md` | `DESIGN.md`（风格句、配色、字体、圆角、无禁用项）+ 用户选定方向 | 方向能承载主内容（结构不合格直接淘汰）；用户明确选了一个 |
| 3 Build | 始终 | 项目组件库；无库且无关键词时 `ui-from-10web` 或 `ui-upper`（二选一） | `style-choices`（皮肤变量）、`ui-ux-pro-max`（shadcn/Tailwind）、`impeccable`（new-work） | `DESIGN.md` + 产物规格 | 可运行页面 / 组件 + 自检清单 | 只用 `DESIGN.md` 里的语义变量，不新增第二套 token |
| 4 Motion | 有位移、有状态反馈、点名动效 | `motion-vocabulary` | `emil-design-eng`；`ui-upper/references/interaction-library.md` 只作参数参考 | `DESIGN.md`、`motion-vocabulary/references/*` | 规格卡（效果名、属性、时长、缓动、降级） | 配额合规、有 reduced-motion 静态等价、不劫持滚动 |
| 5 Review | 任何面向用户的交付 | `impeccable`（audit）或 `agents/ui-reviewer.md` | `design-taste-frontend`（pre-flight）、`ui-from-10web`（验收清单）、`motion-vocabulary`（八项） | 桌面 + 移动截图、规格卡、`DESIGN.md` | 结论（ship / fix / rebuild / recapture）+ 缺陷清单 | 桌面与移动截图均有；修完重拍；缺证据就写明未验证 |

## 3. 交接物契约

每个阶段结束，在计划或 `DESIGN.md` 里追加一段 `Handoff`，只写四行：

```text
阶段：Direction
Lead：style-choices
产物：DESIGN.md#direction、tokens 片段
未决：hero 是否用 3D（待用户确认）
```

- 下游只读上游产物，不重新加载上游技能；上一阶段的意见冲突留到 Review 处理。
- `DESIGN.md` 是唯一事实来源；`ui-ux-pro-max --persist` 与 `docs/brand-guidelines.md`
  只在用户明确要求时生成，且取值必须与 `DESIGN.md` 一致。
- 动效只有 `motion-vocabulary` 能定配额与时长红线；`emil-design-eng` 只决定
  「要不要动」与怎么实现。
- Review 只产出结论与缺陷，不顺手改方向；要改方向就回到 Direction，并记录原因。

## 4. 交接断点与降级

| 断点 | 降级做法 | 不得做的事 |
|---|---|---|
| 没有 `impeccable` 引擎 / 子 agent | 按 `agents/ui-reviewer.md` 或 `impeccable/reference/degraded/finish-reviewer.md` 在会话内执行 | 声称已调用未安装的 agent |
| 没有浏览器 / 截图工具 | 静态检查溢出、对比度、焦点，并写明「截图门未通过」 | 把静态检查当视觉证据 |
| 没有 Python | `ui-ux-pro-max` 只读 `references/quick-reference.md` 与 `references/pro-rules.md` | 编造未经检索的配色 / 字体结论 |
| 只有一句话需求 | `ui-upper` 的 6 行 brief 起步，Direction 与 Build 合并 | 直接抄参考站整页 |
| 产品没有品牌 | `references/identity-flow.md` 全流程 | 用预设风格冒充品牌 |
| 项目已有 `DESIGN.md` | 按它执行，只做范围内扩展 | 另起一套视觉世界（除非投诉明确指向身份） |

## 5. 链路外

`ux-research`、`taste-imagegen`、`emil-native`、`indie-dev-stack` 未随本仓库安装：
遇到对应请求时按 `SKILL.md` 第 5 节处理，跳过并说明一次，不要临时杜撰技能名。

非 UI 问题（产品策略、定位、后端架构、商业化）不属于这条链路，
交给 `indie-dev-stack`（若已安装），否则直说超出范围。
