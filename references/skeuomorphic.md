# 拟物化 / 工业控制 — Skeuomorphic / Industrial

## 设计提示词

Generate a skeuomorphic industrial control panel UI for a Qt application. The design should mimic real-world physical hardware with metallic textures, brushed aluminum backgrounds, and realistic plastic knobs. Buttons should have 3D bevels, inner shadows, and clear pressed/released states using linear gradients. Use digital-style fonts like LCD or Dot Matrix for data displays. The layout should be dense and functional.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 面板 | 拉丝铝 | #C0C0C0 |
| 背景 | 深灰 | #2C2C2C |
| 按钮面 | 渐变灰 | #E8E8E8 -> #B0B0B0 |
| 按钮按压 | 反转渐变 | #909090 -> #C0C0C0 |
| 指示灯红 | 红色 | #FF3333 |
| 指示灯绿 | 绿色 | #33FF33 |
| 液晶文字 | 亮绿 | #00FF41 |

## Qt 落地要点

- 高度依赖 QPainter 自定义绘制
- 重写 paintEvent 使用 linear-gradient、inset-shadow 效果
- QDial 用于旋钮控件，配合自定义样式
- 使用 setStyleSheet 无法实现的复杂效果需用 QProxyStyle

