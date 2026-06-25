# 自然 / 大地色系 — Nature / Earth Tone

## 设计提示词

Design a warm earthy UI for a Qt desktop application inspired by nature. Use an organic color palette based on warm browns, olive greens, cream whites, and muted terracotta accents. Backgrounds should feel soft and inviting using (#F5F0E8) for canvas and cream (#FAF6F0) for cards. Use subtle natural textures like fine linen overlays or warm paper grain. Typography should use friendly warm serif or rounded sans-serif fonts. Shadows should be warm-toned (brownish-gray) rather than cool gray.

## 配色方案

| 用途 | 颜色 | 色值 |
|------|------|------|
| 背景 | 米白 | #F5F0E8 |
| 卡片 | 奶油白 | #FAF6F0 |
| 主色（陶土） | 陶红 | #C0784A |
| 次要（橄榄） | 橄榄绿 | #7A9C6E |
| 深棕 | 深棕 | #4A3728 |
| 文字主色 | 暖黑 | #2C2420 |
| 边框 | 浅驼 | #E5D9CC |
| 阴影色 | 暖灰 | rgba(74,55,40,0.08) |

## Qt 落地要点

- 避免纯黑/纯白，所有颜色带暖调
- QSS 使用 warm gray (#8B7D72) 代替标准 gray
- QFrame 背景用浅渐变模拟纸纹理
- 阴影用 QGraphicsDropShadowEffect 设置暖色偏移

