# Material Design 3 / Material You（Google 风格）

## 设计提示词

Design a Material Design 3 interface for a Qt application. Use large rounded corners (16-28px) for cards and containers. Implement dynamic color theming from a seed color generating a full tonal palette. Elevation should be expressed through shadows at different dp levels. Use the M3 typography scale with icon-filled navigation. Components should follow Material 3 spec: Filled/Outlined/Text buttons, segmented controls, navigation drawers, bottom app bars. The layout should be responsive.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景 | 暖白 | #FFFBFF |
| 主色（紫） | 紫色 | #6750A4 |
| 主色容器 | 淡紫 | #EADDFF |
| 次要色 | 蓝紫 | #625B71 |
| 卡片表面 | 白 | #FFFFFF |
| 文字主色 | 深黑 | #1C1B1F |
| 轮廓边框 | 灰 | #CAC4D0 |
| 置高强调 | 阴影 | 4-6dp |

## Qt 落地要点

- 使用 QGraphicsDropShadowEffect 模拟 elevation 层级
- QPushButton 通过 QSS 设置 border-radius: 20px 实现药丸形状
- 卡片使用 QFrame 设置 background + shadow 的组合
- 扁平控件使用 border: 1px solid 的 Outlined 样式
- Material 3 动态配色需要自定义调色板生成逻辑

