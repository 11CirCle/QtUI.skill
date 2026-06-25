# 现代极简 / 扁平化 — Modern Minimalist / Flat

## 设计提示词

Design a modern minimalist desktop application UI using Qt framework. The layout should be clean and spacious with ample whitespace. Use a light gray background (#F5F7FA) with pure white cards/panels featuring a subtle drop shadow (elevation 2dp). Primary action buttons should be solid blue (#007AFF) with rounded corners (8px radius). Typography should use a clean sans-serif font like Segoe UI or Roboto.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景底色 | 浅灰 | #F5F7FA |
| 卡片/面板 | 纯白 | #FFFFFF |
| 主按钮 | 蓝色 | #007AFF |
| 文字主色 | 深灰 | #1C1C1E |
| 文字次要 | 中灰 | #8E8E93 |
| 边框/分割线 | 浅灰 | #E5E5EA |
| hover 态背景 | 浅蓝 | #E3F2FD |

## Qt 落地要点

- QSS 多用 border-radius、background-color、padding
- 避免复杂渐变，保持渲染性能
- QPushButton { background-color: #007AFF; border: none; border-radius: 8px; padding: 10px 24px; color: white; font-size: 14px; }
- QPushButton:hover { background-color: #0066CC; }
- QPushButton:pressed { background-color: #0055B3; }

