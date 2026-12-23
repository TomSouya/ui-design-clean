# ui-design · 前端 / UI 设计技能包

本仓库收纳 10 个前端 / UI 设计类技能。每个子目录是一个技能，入口均为 `SKILL.md`。

## 技能清单

| 技能 | 定位 | 典型调用时机 |
|---|---|---|
| `frontend-stack` | 路由器：决定每个阶段由谁 lead、谁 support、规则冲突谁优先 | 任何前端 UI 任务开始时 |
| `frontend-design` | 视觉方向、字体、避免模板感 | 新产品 UI / 产品级界面 |
| `design-taste-frontend` | 落地页 / 作品集 / 改版的「反 AI 味」设计与预检 | 营销页、作品集 |
| `emil-design-eng` | Emil Kowalski 的 UI 打磨：组件、动画决策、手感 | 动效手感、交互细节 |
| `ui-ux-pro-max` | UI/UX 规则书：风格、配色、字体、UX 规范、图表 | 选风格 / 配色 / 字体 / UX 审查 |
| `impeccable` | 设计命令集：shape/critique/audit/polish/harden 等（v4.5.0：scripts + reference + LICENSE/NOTICE；引擎二进制首次运行时下载） | 审查、打磨、收尾 |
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
   | Build | 项目组件库；无库且无风格词时走 `ui-from-10web` 或 `ui-upper`（二选一） | `style-choices`（只出皮肤变量）、`ui-ux-pro-max`（shadcn/Tailwind） |
   | Motion | `motion-vocabulary` | `emil-design-eng` |
   | Review | 见 SKILL.md 第 8 节 | — |

4. 收尾统一：桌面 + 移动截图 → `impeccable audit` → 有动效跑 motion 八项 → 修完重拍。

冲突裁决见 `frontend-stack/references/conflicts.md`；本安装的名称映射与降级见 `frontend-stack/references/local-install.md`。
九技能的完整交接链路（每阶段产物、交接记录、通过条件、断点降级）见 `frontend-stack/references/chain.md`。

## 来源与版本

- `frontend-stack`：基于 [JaimeJunr/claude-code-frontend-skills](https://github.com/JaimeJunr/claude-code-frontend-skills)（MIT，随附 `LICENSE`）的 `frontend-stack` 插件；已补齐上游 `reference-gallery.md`、`devtool-landing.md`、`landing-anatomy.md`、`settings-pages.md` 与 `agents/`，本地新增 `local-install.md`、`chain.md`。
- `impeccable`：上游 [pbakaus/impeccable](https://github.com/pbakaus/impeccable) `skill-v4.5.0` 的 `.claude/skills/impeccable` 全量（Apache 2.0，随附 `LICENSE` 与 `NOTICE.md`，后者含 ehmo/platform-design-skills 的 MIT 署名；该文件里的 `skill/reference/` 对应本仓库的 `impeccable/reference/`）。引擎二进制不随仓库，首次运行 `scripts/impeccable` 时自动下载；下载失败时按 `local-install.md` 的兜底直接读 `PRODUCT.md` / `DESIGN.md`。
- `ui-ux-pro-max`：同步自 JaimeJunr/claude-code-frontend-skills 中的 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) 镜像，含 `scripts/`、`data/`、`references/`（MIT）；未带上游 `scripts/tests/`。
- `frontend-design`：Anthropic 官方技能，附 `LICENSE.txt`。
- `style-choices`、`ui-from-10web`、`ui-upper`、`motion-vocabulary`：本仓库新增并随仓库维护；各自的「上游与边界」写在对应 `SKILL.md` 里，统一由 `frontend-stack` 路由。
- 命名：统一为小写 `ui-upper`（原 `UI-upper`）。

## 许可

根目录 `LICENSE`（MIT）覆盖本仓库新增内容；下列第三方目录保留各自许可，冲突时以各自的许可文件为准。

| 目录 | 许可 | 随附文件 |
|---|---|---|
| 仓库根（新增内容） | MIT | `LICENSE` |
| `frontend-stack` | MIT（JaimeJunr/claude-code-frontend-skills） | `frontend-stack/LICENSE` |
| `impeccable` | Apache License 2.0 | `impeccable/LICENSE`、`impeccable/NOTICE.md` |
| `ui-ux-pro-max` | MIT | `ui-ux-pro-max/LICENSE` |
| `frontend-design` | Apache License 2.0（Anthropic 官方技能） | `frontend-design/LICENSE.txt` |
| `design-taste-frontend`、`emil-design-eng` | 上游单文件技能，未随仓库附带许可文件 | — |
| `style-choices`、`ui-from-10web`、`ui-upper`、`motion-vocabulary` | MIT（按根 `LICENSE`） | — |

再分发时保留上表文件；Apache 2.0 的 `NOTICE.md` 不得删除或改写署名段。

## 安装

- 通用：把各技能目录平级复制到你的 Agent 技能目录（如 `~/.agents/skills/`、`~/.claude/skills/`），技能之间按 `<技能名>/...` 互相引用，必须平级放置。
- Perplexity Computer：每个技能目录打包为 zip，作为个人技能上传。
- 依赖：`ui-ux-pro-max` 需要 Python 3；`impeccable` 首次运行需联网下载引擎。

## 隐私与可移植性

- 仓库只含技能文本与公开数据，不含本地绝对路径、个人账号、私有服务地址或任何凭据。
- 示例配图使用公开占位服务（如 `picsum.photos`）或项目内 SVG；私有素材由使用者自备，不入库。
- 新增文件不要写入个人目录、内部接口地址、机器名；提交前用 `git diff --check` 与全文检索自查一遍。
