# Bento Grid / 现代仪表盘 — Bento Layout

## 设计提示词

Design a Bento Grid-style dashboard interface for a Qt desktop application. The layout uses a modular grid of rounded cards with varying sizes and spans. Each card is a self-contained functional module (chart, table, stats, list). Cards have clean white or dark backgrounds (#FFFFFF / #1E1E2E) with subtle borders and hover lift effects. The grid should feel dense but organized with generous internal padding. Use consistent corner radius (12-16px) and subtle drop shadows at staggered elevations.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景 | 浅灰 | #F0F2F5 |
| 卡片 | 白 | #FFFFFF |
| 强调色（蓝） | 蓝色 | #4F6CF7 |
| 强调色（绿） | 翠绿 | #22C55E |
| 警告色 | 橙 | #F59E0B |
| 文字主色 | 深蓝灰 | #1E293B |
| 文字次要 | 蓝灰 | #64748B |
| 卡片边框 | 浅灰 | #E2E8F0 |
| hover 高亮 | 淡蓝 | #EEF2FF |

## Qt 落地要点

- 使用 QGridLayout 实现灵活的卡片网格
- 每张卡片用 QFrame 设置 border-radius: 12px + shadow
- 卡片 hover 效果：QGraphicsDropShadowEffect 增加 blur radius
- 不同尺寸跨列通过 setColumnSpan / setRowSpan 实现
- QScrollArea 包裹整个网格以支持滚动

