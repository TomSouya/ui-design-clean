# impeccable（本机补充说明）

- 上游：impeccable v4.5.0，Apache 2.0。
- 本机是「平级技能目录」安装，随包的只有 `SKILL.md`；
  `scripts/impeccable(.cmd)` 启动器与 `reference/*.md` 执行手册未随包提供。
- 降级运行方式（与 `frontend-stack/references/local-install.md` 一致）：
  1. 跳过 launcher，直接读项目根的 `PRODUCT.md` / `DESIGN.md`，不臆造缺失内容。
  2. 按 `SKILL.md` 的 **Modes** 与 **Commands** 段执行；命令名作为参数使用，不当作独立技能名。
  3. 新增界面 / 替换视觉世界：按 `SKILL.md` 的「How to design」+ `frontend-stack/references/identity-flow.md`。
  4. 编辑前先落实下面的质量地板。
- 质量地板（摘自 `SKILL.md` 核心原则）：
  - 全力以赴、不偷工，交付必须完整。
  - 大胆、独特、优秀；不做安全、平庸的模板。
  - 有限轮次校验：截图 + 缺陷扫描一次批量，修完最多再确认一轮即停。
- 命令 → 本机执行：

  | 命令 | 本机做法 |
  |---|---|
  | `shape` / `critique` / `audit` / `polish` / `harden` / `typeset` / `colorize` / `layout` / `clarify` / `adapt` / `optimize` / `distill` / `bolder` / `quieter` / `delight` / `onboard` / `init` / `document` / `extract` | 按 `SKILL.md` 对应语义在项目内直接执行（无独立 reference 文件） |
  | `live` / `generate` | 需浏览器工具；无工具时在交付里写明「live 未执行」 |

> 注：本 README 是为补齐单文件安装的操作说明，不代表上游 `reference/` 的原始内容；
> 如需完整手册，请从上游 impeccable 仓库同步对应版本的 `reference/` 与 `scripts/`。
