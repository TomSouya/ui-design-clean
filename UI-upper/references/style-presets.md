# 风格原型（Style Presets）

用 Step 2 的判据选 1 个原型，直接用它的 token；**只允许 2 处个性化**（换强调色、换衬线体）。
每个原型都给了"数字版"描述，可以直接抄进代码。

---

## A · Editorial Warm（编辑式暖调）

**适合**：咖啡/餐饮、民宿酒店、艺廊、买手店、个人工作室、需要"到店/预约"的高体验品类。
**情绪目标**：安抚、放慢、可信、有手作感。

```css
:root {
  --bg: #f4efe6;          /* 奶油纸 */
  --surface: #fbf7f0;
  --ink: #23180f;         /* 深烘棕，不用纯黑 */
  --muted: #7a6a5b;
  --accent: #b4552d;      /* 焦糖砖红 */
  --line: rgba(35, 24, 15, 0.12);
  --radius: 2px;          /* 近乎直角，靠留白而非圆角 */
  --font-display: Georgia, "Songti SC", "SimSun", serif;
  --font-body: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
  --space-section: clamp(72px, 9vw, 128px);
  --max: 1160px;
}
```

版式：左侧大字标题 + 右侧竖排小字信息；图片占满一列，配编号（01/02/03）与短横线分隔；几乎不用卡片阴影，用 1px 细线。
动效：进入 450ms 淡入 + 轻微上移 12px；hover 只改文字颜色与下划线，不做抬升。
禁忌：不用霓虹色、不用玻璃拟态、不用无衬线大标题、不堆圆角。

---

## B · Clinical Minimal（临床极简）

**适合**：SaaS、工具、B 端产品、文档站、金融。
**情绪目标**：准确、克制、可依赖。

```css
:root {
  --bg: #ffffff;
  --surface: #f7f7f5;
  --ink: #111111;
  --muted: #6b6b6b;
  --accent: #1f5eff;
  --line: #e6e6e2;
  --radius: 10px;
  --font-display: "Helvetica Neue", "PingFang SC", sans-serif;
  --font-body: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
  --space-section: clamp(64px, 7vw, 112px);
  --max: 1120px;
}
```

版式：12 列栅格、左文右图、数据用等宽字体、表格化对比；标题与正文对比 3 倍以上。
动效：150–200ms，只做透明度与 2px 位移；不做过场动画。
禁忌：不用衬线、不用渐变背景、不用夸张大字（会显得不专业）。

---

## C · Technical Dark（技术暗色）

**适合**：AI 产品、开发者工具、开源项目、硬件。
**情绪目标**：精密、前沿、有点"实验室感"。

```css
:root {
  --bg: #0b0b0c;
  --surface: #141416;
  --ink: #f2f1ec;
  --muted: #9a9a94;
  --accent: #d8ff3e;      /* 或品牌色，仅 1 个 */
  --line: rgba(255, 255, 255, 0.09);
  --radius: 14px;
  --font-display: Georgia, "Songti SC", serif;  /* 衬线反差是记忆点 */
  --font-body: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
  --space-section: clamp(80px, 9vw, 136px);
  --max: 1180px;
}
```

版式：暗底 + 单一强调色 + 一处光效；代码块/终端片段做质感；数字用衬线放大。
动效：可加 1 处环境动效（粒子/光斑/缓慢视差），其余全部 ≤ 300ms。
禁忌：强调色超过 1 个、发光边框满地跑、动效超过 1 处。

---

## D · Playful Bold（活泼粗野）

**适合**：活动页、潮牌、游戏、面向 Z 世代的 C 端产品。
**情绪目标**：点燃、想分享。

```css
:root {
  --bg: #fff8e7;
  --surface: #ffffff;
  --ink: #141414;
  --muted: #5f5f5f;
  --accent: #ff4d2e;
  --accent-2: #2e6bff;
  --line: #141414;        /* 硬边框 */
  --radius: 0;
  --font-display: "Arial Black", Impact, "PingFang SC", sans-serif;
  --font-body: -apple-system, "PingFang SC", sans-serif;
  --space-section: clamp(56px, 7vw, 104px);
  --max: 1200px;
}
```

版式：超大字号（clamp 上限 ≥ 6rem）、硬边框 2px、贴纸式倾斜元素（-2deg ~ 2deg）、高饱和小面积撞色。
动效：弹性 300ms `cubic-bezier(.34,1.56,.64,1)`，hover 抖动 ±2deg。
禁忌：低饱和莫兰迪、细线极简、满屏灰色（会显得没精神）。

---

## 原型速查

| 品类 | 原型 | 强调色建议 | 记忆点 |
|---|---|---|---|
| 咖啡 / 餐饮 / 民宿 | A | 砖红、赭石、橄榄 | 大图 + 编号排版 |
| SaaS / 工具 / 金融 | B | 单一蓝或黑 | 数据对比表 |
| AI / 开发者工具 | C | 荧光黄绿或品牌色 | 一处 3D 或光效 |
| 活动 / 潮牌 / 游戏 | D | 高饱和撞色 | 超大字号 + 贴纸 |

**混用禁令**：A+C 会让你同时想要"暖纸感"和"暗科技"，结果两边都不成立；确实要暗色餐饮，请选 C 但把强调色换成暖橙，并注明这是有意偏移。
