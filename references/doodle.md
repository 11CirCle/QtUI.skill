# 手绘 / 涂鸦插画 — Doodle / Hand-drawn

## 设计提示词
Design a hand-drawn doodle-style UI for a Qt desktop application. Use sketch-like imperfect lines, handwriting-style fonts, and playful rounded widgets with uneven edges. Colors should be bright and cheerful with pastel backgrounds and saturated accents. The interface should feel friendly, creative, and approachable.

## 配色方案
背景: #FFF8E7 | 卡片: #FFFFFF | 描线: #4A4A4A | 粉彩粉: #FFB5C2 | 阳光黄: #FFD93D | 薄荷绿: #6BCB77 | 天蓝: #4D96FF

## Qt 落地要点
- QSS border: 2px dashed 模拟手绘线
- 重写 QPushButton paintEvent 画不均匀圆角
- QPainterPath 绘制不规则形状

