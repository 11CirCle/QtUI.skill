# 蒸汽波 / 复古未来 — Vaporwave / Synthwave

## 设计提示词
Design a Vaporwave UI for a Qt desktop application. Use dark purple-blue background with neon pink and cyan accents. Include grid-line floor perspective effects, retro 80s sun gradients, and CRT scan line overlays. Typography should use retro-futuristic fonts. Elements should feel nostalgic yet futuristic.

## 配色方案
背景: #1A0B2E | 网格: #2D1B4E | 霓虹粉: #FF6AD5 | 霓虹青: #00FFFF | 落日渐变: #FF6AD5-#FFB86C-#00FFFF | 文字: #E0E0FF

## Qt 落地要点
- QLinearGradient 实现渐变
- QGraphicsDropShadowEffect 霓虹发光
- 自定义 paintEvent 绘制透视网格
- QTimer 实现光标闪烁

