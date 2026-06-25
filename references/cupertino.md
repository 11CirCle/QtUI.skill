# Apple 式极简 / Cupertino

## 设计提示词
Design an Apple-inspired minimalist UI for a Qt desktop application. Use transparent glass navigation bars, SF-style typography, rounded rectangle containers, and seamless transitions. Backgrounds should use layered glass panels with blur effects. Avoid visible borders or dividers; use subtle spacing and shadows for separation. Colors should follow the Apple HIG: white/light gray backgrounds with accent colors used sparingly.

## 配色方案
背景: #F5F5F7 | 玻璃面板: rgba(255,255,255,0.72) | 强调色: #007AFF | 文字主色: #1D1D1F | 分割线: rgba(0,0,0,0.06) | 深色模式底: #1C1C1E

## Qt 落地要点
- QWidget 设 WA_TranslucentBackground
- QGraphicsBlurEffect 或平台原生模糊 API
- QSS border-radius: 12px 统一圆角
- 避免显式边框 border: none

