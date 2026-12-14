# 交互库（Interaction Library）

来源口径：60fps.design 的动效节奏（时长/缓动/幅度），落到纯 CSS。
两条缓动就够：进入 `cubic-bezier(.22,1,.36,1)`，状态切换 `cubic-bezier(.4,0,.2,1)`。
参数只作参考；时长红线、动效配额与选型以 `motion-vocabulary` 为准。

| # | Pattern | 时长 | 缓动/曲线 | 幅度与细节 | 实现要点 |
|---|---|---|---|---|---|
| 1 | 按钮按下 | 120ms | ease-out | `scale(.97)`，松手回 1 | `:active{transform:scale(.97)}`，加 `transition: transform 120ms` |
| 2 | 按钮 hover | 180ms | 状态切换 | 背景色阶差 6–8% 或亮度 +6 | 只改 `background`/`border-color`，不要位移 |
| 3 | 链接下划线 | 200ms | 状态切换 | 下划线从左向右 100% 宽 | `background-size: 0→100%` 或 `::after{transform:scaleX()}` |
| 4 | 卡片 hover | 180ms | 进入曲线 | `translateY(-4px)`，阴影 0 8px 24px → 0 16px 40px | 同时改 border-color，避免只飘不落地 |
| 5 | 列表交错进入 | 单个 320ms + 50ms×n | 进入曲线 | 单个位移 ≤ 16px，透明度 0→1 | `animation-delay: calc(var(--i) * 50ms)`，末项 ≤450ms |
| 6 | 首屏标题进入 | 450ms | 进入曲线 | 位移 12–20px，模糊 4px→0（可选） | 只做一次，`animation-fill-mode: both` |
| 7 | 导航滚动态 | 200ms | 状态切换 | 背景由透明 → 82% 不透明 + 1px 底边 + blur(14px) | `scroll` 监听加 `passive:true`，只切 class |
| 8 | Tab / 分段切换 | 260ms | 状态切换 | 指示条滑动，内容淡入 160ms | 指示条用 `transform: translateX()` 而非改 left |
| 9 | 抽屉 / 弹层 | 240ms | 进入曲线 | 位移 24px + 遮罩 opacity 0→.5 | `prefers-reduced-motion` 下改为瞬时显示 |
| 10 | 折叠面板 | 240ms | 状态切换 | 高度 0 → auto（用 grid-template-rows 1fr 技巧） | 避免 `height` 过渡导致的跳帧 |
| 11 | 表单聚焦 | 180ms | 状态切换 | 边框变为强调色，无外发光或仅 2px offset | `:focus-visible` 才加 outline |
| 12 | Toast 反馈 | 进 240 / 出 200ms | 进入曲线 | 位移 16px + opacity，停留 2s | `role="status"`，不抢焦点 |
| 13 | 页面/区块转场 | 300–450ms | 进入曲线 | 交叉淡入或 16px 上移，不做整屏位移 | 只用于同页锚点跳转，不做全站路由动画 |
| 14 | 图片揭示 | 450ms | 进入曲线 | clip-path 或遮罩从下往上 100% | 与 IntersectionObserver 配合，只播一次 |

## 选择规则

1. 用户说了什么就只做什么：说"按钮点击"就做 1+2；说"页面切换"就做 8+13；没说的不加。
2. 动效数量、分类与配额以 `motion-vocabulary` 为准：块内表达型 ≤3（硬）、页总表达型 ≤10（软，超出双签）、功能型按需；同一视觉焦点只留一个表达型。
3. 所有动效必须能被 `prefers-reduced-motion: reduce` 一次性关掉：

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .001ms !important;
    transition-duration: .001ms !important;
    animation-iteration-count: 1 !important;
  }
}
```

## 反例（做了反而显廉价）

- 每个区块都 `fade-up`：节奏全一样，等于没节奏
- hover 同时位移 + 缩放 + 变色 + 发光：四个信号互相淹没
- 缓动全用 `ease` / `linear`：没有加速感，像 PPT
- 单项动效 > 450ms 且挡住主 CTA：用户会以为页面卡住
