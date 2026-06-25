# 新拟态 — Neumorphism

## 设计提示词

Design a Neumorphic (Soft UI) interface for a Qt desktop app. The background and widgets should share the same base color (#E0E5EC). Create depth using a combination of a light shadow (top-left) and a dark shadow (bottom-right) to make buttons and sliders appear extruded from the surface. Pressed states should look inset with inverted shadows. The design must be soft tactile and visually pleasing.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景/控件 | 灰白 | #E0E5EC |
| 亮影 | 白 | #FFFFFF |
| 暗影 | 灰 | #A3B1C6 |
| 按压背景 | 略深 | #D1D9E6 |
| 强调色 | 淡蓝 | #4A90D9 |
| 文字主色 | 深灰 | #505050 |
| 图标色 | 中灰 | #7A8BA3 |

## Qt 落地要点

- QSS 对多重阴影支持有限
- 通常需要自定义 QStyle 或重写 paintEvent
- QSS 近似方案：使用两层 QFrame 叠加模拟双阴影
- QPainter 实现：绘制时先画偏移亮影 + 偏移暗影 + 填充主体

