# 孟菲斯 — Memphis / 80s Geometric

## 设计提示词
Design a Memphis-style UI for a Qt desktop application inspired by the 1980s Memphis Group. Use bold geometric patterns: polka dots, squiggly lines, checkerboards, and abstract shapes. Color palette features teal, hot pink, canary yellow, and red with black and white for contrast. The interface should feel playful, artistic, and nostalgic.

## 配色方案
背景: #F5F5F5 | 群青: #00A8B5 | 热粉: #FF1493 | 明黄: #FFD700 | 红: #E63946 | 黑白装饰: #000000/#FFFFFF | 文字: #2A2A2A

## Qt 落地要点
- 自定义 paintEvent 绘制几何装饰
- QSS 纯色块高饱和配色
- QPixmap 平铺波点/条纹
- 避免渐变

