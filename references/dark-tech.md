# 深色科技 / 赛博朋克 — Dark Tech / Cyberpunk

## 设计提示词

Create a futuristic dark-themed UI design for a Qt desktop application. The color palette should feature deep charcoal backgrounds (#121212) with neon cyan (#00F0FF) and magenta accents. Use glowing borders on active panels and interactive elements. The layout should feel like a professional dashboard with modular grid panels. Include custom-styled scrollbars and sleek toggle switches. The aesthetic should be high-contrast and immersive.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景底色 | 深炭黑 | #121212 |
| 面板背景 | 暗灰 | #1E1E1E |
| 霓虹青 | 青色 | #00F0FF |
| 品红点缀 | 品红 | #FF00FF |
| 文字主色 | 冷白 | #E0E0E0 |
| 文字次要 | 灰 | #757575 |
| 边框发光 | 青/品 | #00F0FF |

## Qt 落地要点

- 利用 QSS border 配合 QGraphicsDropShadowEffect 实现霓虹发光
- QGraphicsDropShadowEffect 示例：
  auto glow = new QGraphicsDropShadowEffect();
  glow->setBlurRadius(20);
  glow->setColor(QColor(0, 240, 255));
  glow->setOffset(0, 0);
- 复杂图表考虑 QCustomPlot 或 Qt Charts 深色主题配置

