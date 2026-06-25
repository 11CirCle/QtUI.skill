# Fluent Design（微软 Fluent 风格）

## 设计提示词

Design a Fluent Design UI for a Qt desktop application following Microsoft's Fluent 2 design language. The interface should use translucent acrylic backgrounds for sidebars and title bars with Mica-like material effects. Use Reveal lighting highlights on interactive elements. Apply rounded square geometries for buttons and cards. The color palette should follow Windows 11 conventions: neutral gray backgrounds with semantic accent colors. Typography uses Segoe UI Variable. Navigation should use a left sidebar with icons and labels.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景 | 浅灰 | #F2F2F2 |
| 亚克力面板 | 半透 | rgba(242,242,242,0.8) |
| 强调色（蓝） | 蓝色 | #0067C0 |
| 标题栏 | 透明亚克力 | rgba(237,235,233,0.85) |
| 卡片/面板 | 白 | #FFFFFF |
| 文字主色 | 深黑 | #1B1B1F |
| 分割线 | 浅灰 | #E0DFDF |
| 悬停高亮 | 浅蓝 | #D7ECFF |

## Qt 落地要点

- Windows 下使用 DwmSetWindowAttribute + DwmExtendFrameIntoClientArea 实现亚克力效果
- QPushButton 设置 border-radius: 4px 实现圆角直角
- QGraphicsOpacityEffect 用于实现面板透明度
- QSS 中 border: 1px solid rgba(0,0,0,0.06) 模拟 Fluent 边框

