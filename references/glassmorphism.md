# 玻璃拟态 / 毛玻璃 — Glassmorphism

## 设计提示词

Design a Glassmorphism UI interface for a Qt application. The background should feature a blurred colorful abstract gradient. Foreground panels and dialogs must use semi-transparent white/black backgrounds (opacity 0.6) with a strong background-blur effect and a thin semi-transparent white border (1px) to define edges. Use soft diffused shadows. The overall feel should be elegant airy and modern.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景 | 彩色渐变 | #667eea -> #764ba2 |
| 玻璃面板 | 半透明白 | rgba(255,255,255,0.6) |
| 玻璃边框 | 半透明白 | rgba(255,255,255,0.3) |
| 文字主色 | 深灰 | #2D3436 |
| 阴影 | 扩散柔影 | rgba(0,0,0,0.1) |
| 强调色 | 浅紫 | #A29BFE |

## Qt 落地要点

- 这是 Qt 的难点。Windows 下使用 DwmEnableBlurBehindWindow
- macOS 下使用 NSVisualEffectView 嵌入 QMacCocoaViewContainer
- Qt 6 中考虑 QQuickWidget 配合 ShaderEffect 实现实时模糊
- QWidget 设置 WA_TranslucentBackground 属性

