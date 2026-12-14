# ui-design · 前端 / UI 设计技能包

本仓库收纳 10 个前端 / UI 设计类技能，源自本机 `C:\Users\张梓材\.trae-cn\skills`，
整理后装到技能主目录 `C:\Users\张梓材\.agents\skills`。每个子目录是一个技能，入口均为 `SKILL.md`。

## 技能清单

| 技能 | 定位 | 典型调用时机 |
|---|---|---|
| `frontend-stack` | 路由器：决定每个阶段由谁 lead、谁 support、规则冲突谁优先 | 任何前端 UI 任务开始时 |
| `frontend-design` | 视觉方向、字体、避免模板感 | 新产品 UI / 产品级界面 |
| `design-taste-frontend` | 落地页 / 作品集 / 改版的「反 AI 味」设计与预检 | 营销页、作品集 |
| `emil-design-eng` | Emil Kowalski 的 UI 打磨：组件、动画决策、手感 | 动效手感、交互细节 |
| `ui-ux-pro-max` | UI/UX 规则书：风格、配色、字体、UX 规范、图表 | 选风格 / 配色 / 字体 / UX 审查 |
| `impeccable` | 设计命令集：shape/critique/audit/polish/harden 等（v4.5.0 完整版：scripts + 32 reference） | 审查、打磨、收尾 |
| `ui-from-10web` | 每个决策可溯源到 10 个灵感站点，产出规格卡 + 可运行代码 | 需要「来源可查」的建站 |
| `ui-upper` | 维度路由器：一句需求 → 6 行 brief → 按维度取规格 → 代码 | 只有一句话的建站请求 |
| `style-choices` | 一句风格词换视觉方向，21 套风格打分 | 没有风格关键词 / 要多方向比较 |
| `motion-vocabulary` | 动效词表：分类、配额、选型、规格卡 | 需要「加点高级动画」时 |

## 路由流程（frontend-stack）

1. 读现场：找 `PRODUCT.md` / `DESIGN.md` / tokens / 组件库。
2. 分类请求：Job（新建 / 改造 / 审查 / 单一工艺 / 素材）× Surface（营销 / 产品 / 组件 / 移动 / 原生）× Stack 信号。
3. 分阶段，每阶段只载一个 lead + 最多两个 support：

   | 阶段 | Lead | Support |
   |---|---|---|
   | Diagnose（改造） | `impeccable`（critique） | `impeccable`（audit） |
   | Direction | 无品牌走 identity flow；产品用 `frontend-design`；营销用 `design-taste-frontend`；无风格词用 `style-choices` | `ui-ux-pro-max`（概念之后） |
   | Build | 项目组件库；营销新页可走 `ui-from-10web` 或 `ui-upper` | `ui-ux-pro-max`（shadcn/Tailwind） |
   | Motion | `motion-vocabulary` | `emil-design-eng` |
   | Review | 见 SKILL.md 第 8 节 | — |

4. 收尾统一：桌面 + 移动截图 → `impeccable audit` → 有动效跑 motion 八项 → 修完重拍。

冲突裁决见 `frontend-stack/references/conflicts.md`；本机映射与降级见 `frontend-stack/references/local-install.md`。

## 来源与版本

- `impeccable`：同步自上游 `pbakaus/impeccable` 的 `skill-v4.5.0`，含 `SKILL.md` + `scripts/impeccable(.cmd)` + 32 个 `reference/*.md`。
- 其余技能：源自本机 `C:\Users\张梓材\.trae-cn\skills`。
- 命名：统一为小写 `ui-upper`（原 `UI-upper`）。

## 安装

将各技能目录复制到 `C:\Users\张梓材\.agents\skills\`（平级技能目录），即可被加载。
