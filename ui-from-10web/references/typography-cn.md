# 中文排版：断行、孤行、字体回退

这份文件只解决中文页面特有的塌陷。断行问题不是文案问题，是**列宽与断行控制**的问题。

## 1 先算宽度，再写文案

中文没有空格，浏览器按字符硬切，所以「差一点」就会有一个字被挤到下一行。

```
一行字数 ≈ 容器内容宽 ÷ 字号
安全字数 ≈ 一行字数 × 0.92
```

例：容器 469px、字号 14px → 33.5 字/行 → 安全 30 字。写 34 字必然出孤行。

规则：

- 定列宽时先算安全字数，再写文案；不要写完文案再等它断。
- 网格布局里，段落列宽 ≥ 目标字数 × 字号 × 1.08。
- 同一段在 1440 / 1024 / 768 三个宽度下都要复算，不能只测最大宽度。

## 2 三条断行控制

```css
p, li, dd, figcaption, figcaption { text-wrap: pretty }  /* 避免末行孤字 */
h1, h2, h3 { text-wrap: balance }                        /* 标题两行等长 */
.lede { max-width: 30em; text-wrap: balance }            /* 副文案限宽 */
```

`text-wrap: pretty` 只处理最后一行的孤字，**救不了容器本身太窄**。容器太窄必须改列宽或改文案。

需要固定断句时用 `<br>`，但要能关掉：

```html
<p>豆单每周三更新，售完不补。<br class="d">吧台默认 1:15，也可按口味重调。</p>
<style>@media (max-width:768px){ .d{display:none} }</style>
```

## 3 孤行、寡行与标点

- 末行只剩 1–2 个字 → 算孤行，必须改：加宽容器 / 删 2–3 字 / 手动断句。
- 段落最后一行不能只有标点。
- 行首禁则：`，。、；：！？）」』】` 不出现在行首；行尾不能是 `（「『【`。
- 开启中文断行规则：`line-break: strict; word-break: normal; overflow-wrap: anywhere;`（最后一条只给长 URL/英文串用）。

## 4 字体栈与回退

```css
--font-sans: -apple-system, "PingFang SC", "Hiragino Sans GB",
             "Microsoft YaHei", "Source Han Sans SC", sans-serif;
--font-serif: Georgia, "Songti SC", "SimSun", "Source Han Serif SC", serif;
--font-mono: "Cascadia Mono", Consolas, "Sarasa Mono SC", monospace;
```

- **Georgia / Times 没有中文**，中文会掉到 SimSun，字重和重心都对不上。用衬线标题时必须实拍对比，别只看英文。
- Windows 的 SimSun 偏细、偏小，同字号下比 PingFang 视觉小一档；标题可以补 0.5–1px 或加 100 字重。
- 不要外链字体做正文；中文子集动辄几 MB，首屏会抖。

## 5 字号、行高、字距

- 正文 16–18px，行高 1.7–1.9；14px 只用于注释与标签。
- 标题 `clamp()` 的上限按字数定：5–8 字标题 ≤ 3.8rem，超过就容易在 1440 下折成两行。
- 中文标题字距 `0 – .04em`；负字距会挤压笔画，不要用。
- 数字与英文用 `font-variant-numeric: tabular-nums`；中英之间手动留一个空格。

## 6 验收

1. 4 个 hero 副文案在 1440 / 1024 / 768 下都不出现孤行。
2. 任意段落末行 ≥ 3 字，且不是标点。
3. `scrollWidth === clientWidth`（无横向滚动）。
4. sticky 头下的锚点跳转不被遮挡（`scroll-margin-top`）。
5. 衬线标题在 Windows 上与 macOS 各看一次。
6. 放大到 200% 后不重叠、不截断。
