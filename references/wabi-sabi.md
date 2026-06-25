# 日式侘寂 / 和风 — Wabi-Sabi / Zen

## 设计提示词
Design a Wabi-Sabi inspired UI for a Qt desktop application. Use an earthy palette of off-white, ochre, ink black, and muted greens. Textures should mimic handmade paper and natural stone. Embrace asymmetry and imperfect alignment. Typography should use clean serif or calligraphic fonts. The overall feel should be calm, meditative, and warm.

## 配色方案
背景: #F5F0E0 | 卡片: #FAF5EB | 墨色: #2C2416 | 赭石: #C4956A | 墨绿: #5A6B46 | 朱红: #CC5544 | 纸纹理: rgba(0,0,0,0.03)

## Qt 落地要点
- QPixmap 加载纸纹理背景平铺
- 避免纯白，所有浅色带暖调
- 不对称布局用 QSpacerItem
- QFont serif 字体(Noto Serif SC)

