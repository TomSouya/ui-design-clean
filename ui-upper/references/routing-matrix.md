# 维度路由表（Routing Matrix）

原则：**按设计维度取料，不按整页抄。** 每个维度必须带回可量化参数，否则视为没取。

## 主表

| 维度 | 主站 | 取什么（具体） | 落到代码 | 验收信号 |
|---|---|---|---|---|
| 页面骨架 / 首屏层级 | Landbook | 导航结构（左 logo + 居中 N 项 + 右 CTA）、首屏是左文右图还是居中大图、栅格 12 列、内容宽 1120–1200px、区块间距 64–128px | `.container{max-width}`、`grid-template-columns: repeat(12,1fr)`、section padding 变量 | 1440 下首屏无需滚动即见主 CTA |
| 首屏 Hero（单一区块深挖） | Landdding | 标题行数 ≤2、副标 1 行、主次 CTA 并排、下方视觉元素透视角度（常见 6°–10°）、文字与图的比例 | `h1` 字号 clamp、双按钮组、`transform: perspective(1200px) rotateX(8deg)` | 375px 下标题 ≤3 行、CTA 仍在首屏 |
| 字体方向 | Font In Logo | 目标行业前 3 个品牌 logo 的字型特征：几何/人文、字重 500–700、字距 -0.01~-0.03em、是否全大写 | `--font-display`、`font-weight`、`letter-spacing`、中文回退栈 | 中英文并排时视觉重量一致，无伪粗体 |
| 交互动效 / 微交互 | 60fps.design | 具体组件的进入/悬停/按下：时长、缓动、位移、交错 | CSS transition / `@keyframes`，见 interaction-library.md | DevTools 无掉帧，reduced-motion 下静止 |
| 3D / 氛围质感 | MotionSites | 光位（单侧 45°）、材质（玻璃/金属/磨砂）、运动速度、景深 | 1 处：CSS 3D 或 canvas，移动端降级静态 | 移动端首屏 LCP ≤ 2.5s |
| 图标 / OG 图 / 编辑感 | Recent | 图标线宽（1.5px 线性 vs 实心）、分享卡构图（标题占 60%）、编号/分隔符手法（01 / — / ✳） | inline SVG、`og:image`、编号排版 | 无图标风格混用；OG 卡在 1200×630 可读 |
| 快速成品站 | MotionSites Studio | 只在"先要可点 Demo"时用：选模板 → 填品牌/需求 → 出图文 → 导代码 | 作为起点，再按本表重写 token | 导出代码里无模板残留文案 |

## 一次典型路由（咖啡店首页）

```
布局   → Landbook：12 列 / 宽 1160 / 区块间距 96–128px / 导航 4 项 + 预约按钮
首屏   → Landdding：大标题 2 行（每行 ≤ 10 字）+ 1 行副标 + 双 CTA + 下方大图 8° 透视
字体   → Font In Logo（餐饮）：高对比衬线标题（Georgia / Songti SC）、正文人文无衬线、字距 -0.01em
交互   → 60fps.design：导航滚动态 200ms、卡片 hover 抬升 4px / 180ms、Tab 切换 200ms、按钮按下 scale .97 / 120ms（红线以 motion-vocabulary 为准）
3D     → 不启用（体验型品类靠摄影，不靠 3D）
图标/细节 → Recent：1.5px 线性图标、编号 01–03、短横线分隔
```

## 站点不可达时

- 403 / 需要登录 / 无法渲染：不要卡住，也不要编案例名。按该维度的"通用范式"实现，并在交付中标注：
`注：land-book.com 当前对自动化请求返回 403，布局参数按通用 SaaS/餐饮首屏范式给出，未取当期案例。`
- 只拿到首页缩略图、拿不到细节：只取"层级顺序"，不臆测具体间距。

## 移交外部 Agent 时的四段式模板

```
【参考】<维度>=<站点>：<3–5 个数字参数，逗号分隔>
【约束】技术栈 <现状>；零新增依赖；375px 不横滚；reduced-motion 关闭动效
【内容】产品 <名称>；一句话 <定位>；目标用户 <人群>；主色 <#hex>；文案用我给的
【验收】首屏 1 屏见主 CTA；字号 ≥4 级 clamp；正文对比 ≥4.5:1；无 console 报错
```
