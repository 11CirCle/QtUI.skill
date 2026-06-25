# 复古终端 / CRT 风格 — Retro Terminal / CRT

## 设计提示词

Design a retro terminal-inspired UI for a Qt application. Use a dark background (#0D1117) with phosphor green (#00FF41) or amber (#FFB000) text. Apply pixel-style or monospace fonts like JetBrains Mono or Fira Code. Include CRT scanline overlay effects (horizontal lines), screen curvature vignette, and blinking cursor animations. UI elements should feel functional and minimal with tight spacing. Buttons should have pixel-perfect single-pixel borders. Include ASCII-art style separators.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景 | 深黑 | #0D1117 |
| 绿字 | 磷光绿 | #00FF41 |
| 琥珀字 | 橙黄 | #FFB000 |
| 边框 | 暗绿 | #003B1F |
| 扫描线 | 黑透 | rgba(0,0,0,0.12) |
| 高亮 | 亮绿 | #39FF14 |
| 文字次要 | 暗绿 | #008026 |
| 警告/错误 | 橙/红 | #FF6B00 / #FF0044 |

## Qt 落地要点

- 使用 QFont 设置 monospace 字体，等宽字符间距
- 扫描线效果：在 paintEvent 中绘制水平透明线条
- 屏幕曲率：使用 QPainter 绘制径向渐变的暗角遮罩
- QTextEdit 实现终端仿真，定制闪烁光标
- 避免使用圆角，所有控件 border-radius: 0

