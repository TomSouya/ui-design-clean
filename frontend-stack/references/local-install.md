# 本机安装映射与降级

SKILL.md 是按上游「插件命名空间」写的（`taste:`、`impeccable:`、`ui-ux-pro-max:`…）。
本机是平级技能目录安装，且部分包只带了 SKILL.md，没带脚本与 reference。
**凡本文与 SKILL.md 的表格冲突，以本文为准。**

## 1. 名称映射

| SKILL.md 里的写法 | 本机实际 | 依赖状态 | 怎么调用 |
|---|---|---|---|
| `taste:design-taste-frontend`<br>`taste:redesign-existing-projects`<br>`taste:minimalist-ui`<br>`taste:industrial-brutalist-ui`<br>`taste:high-end-visual-design`<br>`taste:stitch-design-taste`<br>`taste:full-output-enforcement` | `design-taste-frontend` | 单文件，可用 | 全部作为同一个技能载入；表里说的「预设 / 模式」按它的章节找，不要当成独立技能名 |
| `impeccable:impeccable`（critique / audit / polish / harden / shape / onboard / clarify / adapt / optimize / distill / typeset / colorize / layout / bolder / quieter / delight / init / document / extract） | `impeccable` | 缺 `scripts/impeccable(.cmd)`、`reference/routing.md`、`reference/new-work.md`、`reference/craft-floor.md` | 跳过 launcher：直接读项目里的 `PRODUCT.md` / `DESIGN.md`，按 SKILL.md 的 Modes 与 Commands 段执行；模式名作为参数传入，不要当技能名 |
| `ui-ux-pro-max:ui-styling`<br>`ui-ux-pro-max:design-system`<br>`ui-ux-pro-max:brand`<br>`ui-ux-pro-max:design`<br>`ui-ux-pro-max:banner-design`<br>`ui-ux-pro-max:slides` | `ui-ux-pro-max` | 缺 `scripts/search.py` | 只当**规则书**用（Rule Categories、Query Contract、Before Delivering App UI），不当检索库；风格 / 配色 / 字体数据改用 `style-choices/references/*` 与 `UI-upper/references/style-presets.md` |
| `emil-design-eng:animate`<br>`emil-design-eng:review-animations`<br>`emil-design-eng:find-animation-opportunities`<br>`emil-design-eng:apple-design`<br>`emil-design-eng:mobile-native`<br>`emil-design-eng:prototype`<br>`emil-design-eng:pick-ui-library`<br>`emil-design-eng:ask-sonner` | `emil-design-eng` | 单文件，可用 | 按它的章节执行（动画决策框架、缓动、弹簧、组件原则），不要按子技能名去找 |
| `emil-design-eng:animation-vocabulary` | `motion-vocabulary`（本机新增） | 完整 | 动效选型、surface 准入、规格卡与审查；手感与实现仍由 `emil-design-eng` 负责 |
| `ux-research:ux-copy`<br>`ux-research:user-research`<br>`ux-research:research-synthesis` | 未安装 | — | 跳过。文案用 `impeccable` 的 clarify 段 + 项目自有文案；研究类需求如实说明未安装 |
| `taste-imagegen:*`<br>`emil-native:*`<br>`indie-dev-stack:indie-dev-stack` | 未安装 | — | 跳过。非 UI 请求直接做能做的那部分，并说明一次 |
| （上游没有）`style-choices` / `ui-from-10web` / `UI-upper` | 已安装，完整 | 有 references / assets | 见第 2 节；它们是本机的正式 lead，不是「表外技能」 |

## 2. 三套本地路由的分工

三者都能独自跑完全流程，**所以同一任务只让其中一个 lead**，另两个只能当 support。
三个同时 lead 会出现三套 token 互相覆盖，这正是「平均化」的来源。

| Lead | 什么时候 | 产出 | 不要用来 |
|---|---|---|---|
| `style-choices` | 没有风格关键词；要在多个视觉方向之间横向比较；给已有页面换气质 | 3 个候选 + 距离分 + 每个的风险；落地为 10 个 CSS 变量 + 风格动效候选（配额与选型见 motion-vocabulary） | 信息架构、业务流程、多步交互 |
| `ui-from-10web` | 每个决策都要有来源；要规格卡；要一次给完整可运行代码 | 决策清单 → 维度路由表 → 规格卡 → 代码 → 自检 | 已有确定设计稿只差切图 |
| `UI-upper` | 只有一句话，需要 6 行 brief；要按维度取料；要交互与微动效配方 | 6 行 brief → 原型 + 3 条理由 + token → 6 行规格表 → 代码 | 只需要审查、不需要新方向 |

组合规则：

- Direction 用 `style-choices`，Build 用 `ui-from-10web`，Motion 用 `motion-vocabulary` 定配额、选型与规格卡，`UI-upper` 的 `interaction-library.md` 只做参数参考，`emil-design-eng` 校手感与实现。这是三者同时在场时唯一不打架的顺序。
- `style-choices` 是「风格句」工具，只管像不像模板，不解决好不好用；选完必须回到 `ui-from-10web` 或 `UI-upper` 做结构与自检。
- `ui-from-10web` 的 10 个站与 `UI-upper` 的 7 个站有重叠（Design Spells ≈ 60fps.design），同一维度只取一个，不要两边都取。
- `motion-vocabulary` 不进这张表：它不是页面级路由，只在 Motion 阶段出现，是动效分类、配额、选型与准入的唯一权威；手感与实现仍归 `emil-design-eng`。

## 3. Lightweight mode

满足任意两条就走这里：没有 `DESIGN.md`、没有 `package.json`、单文件 HTML、页面 < 3 屏。

1. 跳过 SKILL.md 第 1 节的「读现场」，直接进第 2 节，但只答 Job 与 Surface，Stack 记为「无」。
2. Direction 用 `style-choices` 的三问打分（最多 3 个选择题），不要现场造一套 design system。
3. Build 用 `ui-from-10web` 的六步，tokens 直接写在页面 `:root` 里，不生成 `design-system/`。
4. 交付里写明「按假设推定」，列出假设；不要声称有品牌依据。

## 4. 小任务旁路

单个组件、单处样式修改、≤ 1 屏的页面：**不分类、不查表、不建 DESIGN.md**。
直接由域主执行，然后只跑第 8 节的收尾（截图 + 对比度 + 溢出）。
分类成本不得高于改动本身。

## 5. 截图门降级

没有浏览器 / 截图工具时：

1. 明说「截图门未通过」，不得声称通过。
2. 可用静态检查替代一部分：横向溢出（`scrollWidth > clientWidth`）、文字断行、对比度、焦点可见性。
3. 静态检查不能替代视觉证据；交付里分开写「已检查」与「未验证」。

## 6. 上游未随安装提供的文件

| 缺失文件 | 影响 | 替代 |
|---|---|---|
| `references/reference-gallery.md` | 没有现成参考板 | 用 `identity-flow.md` 第 2 步自建；来源取 `ui-from-10web` 的 10 站与 `UI-upper` 的 7 站 |
| `references/devtool-landing.md` | 开发者工具落地页的专属规格缺失 | 用 `ui-from-10web` 的「首屏结构」维度 + `UI-upper` 的 6 行规格表 |
| `references/landing-anatomy.md` | 落地页解剖缺失 | 用 `ui-from-10web` 的区块顺序（主张 → 证据 → CTA）+ `UI-upper` 的「唯一主行动」约束 |
| `impeccable/reference/new-work.md` | 新页面的构建细则缺失 | 按 `identity-flow.md` 第 7 节 + `ui-from-10web` 第 4 步执行 |
| `plugins/impeccable/agents/impeccable-finish-reviewer.md` | 收尾审查 agent 未安装 | 直接在会话内跑：截图对比 → 对比度/键盘/溢出检查 → 修复后重拍 |

## 7. 迁移核对补充

- `frontend-stack:design-director`、`frontend-stack:ui-reviewer` 两个子 agent 未随包提供：SKILL.md 第 4 节中凡把 lead 指到这两个 agent 的行，改为在会话内直接按该行语义执行（等价动作），不要声称已调用 agent。
- `impeccable` 仍为单文件安装：按其 `SKILL.md` 的 Modes / Commands 段执行即可，详见 `impeccable/README.md`。
