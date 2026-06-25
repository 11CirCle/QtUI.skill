# Qt 界面设计器 - Qt UI Designer Skill

> 一个 Codex Skill，帮你快速设计 Qt 桌面应用界面，从风格选择到 HTML 预览再到 Qt 实现代码，一站式搞定。

[![Codex Skill](https://img.shields.io/badge/Codex-Skill-4F46E5?style=flat-square)](https://codex.ai)
[![Qt](https://img.shields.io/badge/Qt-6.x-41CD52?style=flat-square&logo=qt)](https://www.qt.io)
[![Styles](https://img.shields.io/badge/Styles-20-FF6B6B?style=flat-square)](#)
[![Language](https://img.shields.io/badge/Language-Chinese-FFB347?style=flat-square)](#)

## 简介

Qt 界面设计器是一个面向 Qt 桌面应用开发者的设计辅助工具。当你在支持 Skill 机制的 AI 工具（如 Codex）中描述你的应用场景时，它会自动激活：

- 先了解你的应用类型
- 根据场景精准推荐 2-3 种最合适的风格
- 生成 HTML 交互预览，真实模拟 Qt 应用界面效果
- 附带可直接使用的 QSS 样式表和 Qt 实现代码

## 快速体验

直接在对话中对 AI 这样说：

> 帮我设计一个 Qt 应用的界面，深色科技风，给视频剪辑软件用的

或者：

> 我想给我的工控面板做个 UI，帮我看看什么风格合适

## 安装配置

### Codex（桌面版）

Codex 会自动发现 ~/.codex/skills/ 目录下的 Skill。两种方式安装：

**方式 A：直接复制**

将 qt-ui-designer 文件夹复制到 Codex 的 skills 目录即可。

**方式 B：符号链接（推荐，方便后续更新）**

Windows（管理员 PowerShell）：
```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.codex\skills\qt-ui-designer" -Target "C:\path\to\qt-ui-designer"
```

macOS / Linux：
```bash
ln -s /path/to/qt-ui-designer ~/.codex/skills/qt-ui-designer
```

安装后重启 Codex，提到设计界面、Qt 主题等关键词时 Skill 会自动触发。

### Claude Code

在全局配置中添加一行引用：

- Windows: %APPDATA%\Claude\claude.md
- macOS / Linux: ~/.claude/claude.md

```markdown
Qt 界面设计工具集位于 /path/to/qt-ui-designer，当涉及 Qt 桌面应用界面设计时，读取 SKILL.md 并按工作流程操作。
```

配置后在任何项目中使用 Claude Code，提到 Qt 界面设计它都会自动加载。

### 其他 AI 工具

- OpenCode: 在 ~/.config/opencode/instructions.md 添加类似引用
- Cursor: 在 .cursorrules 中引用
- 通用: 对话中直接粘贴 SKILL.md 内容或说明文件位置

## 完整风格列表

| # | 风格 | 适用场景 | 特点 |
|---|------|----------|------|
| 1 | 现代极简 / 扁平化 | 工具类、后台管理、企业软件 | 白底灰卡，蓝色主按钮，大量留白 |
| 2 | 深色科技 / 赛博朋克 | 音视频、监控面板、游戏 | 深色底加霓虹青蓝/品红，发光边框 |
| 3 | 玻璃拟态 / 毛玻璃 | 音乐播放器、系统设置 | 半透明毛玻璃面板，模糊背景 |
| 4 | 拟物化 / 工业控制 | 工控上位机、仪器仪表 | 金属纹理、3D 浮雕按钮、液晶字体 |
| 5 | 新拟态 | 智能家居、健康 App | 同色双阴影，按压内凹效果 |
| 6 | Fluent Design | Windows 11 应用、设置面板 | 亚克力毛玻璃、Reveal 光效 |
| 7 | Material Design 3 | 跨平台工具、笔记 | 大圆角卡片、动态配色 |
| 8 | 复古终端 / CRT | 开发者工具、日志浏览器 | 黑底绿字、CRT 扫描线 |
| 9 | 自然 / 大地色系 | 健康 App、户外、环境监测 | 暖棕/橄榄/米白，低饱和配色 |
| 10 | Bento Grid / 仪表盘 | SaaS 后台、数据分析 | 模块化卡片网格，信息紧凑有序 |
| 11 | Apple 极简 / Cupertino | 质感控、Mac 风格 | 透明玻璃导航，圆角矩形 |
| 12 | 粗野主义 / Brutalism | 实验项目、工作室品牌 | 粗边框大字重，反主流 |
| 13 | 日式侘寂 / 和风 | 冥想、日记、文化 | 米白赭石，不对称自然质感 |
| 14 | 蒸汽波 / Vaporwave | 复古音乐、创意工具 | 粉紫渐变，霓虹落日 |
| 15 | 极地 / 冰雪 | 天气、冷调数据工具 | 冰蓝雪白，冷光渐变 |
| 16 | 街头 / 涂鸦 | 社交、城市指南 | 霓虹色块，粗旷字体 |
| 17 | 手绘 / 涂鸦插画 | 儿童、教育、画板 | 手写字体，彩色涂鸦 |
| 18 | 奢华 / 高端 | 金融、会员系统 | 深色底加金色点缀 |
| 19 | 薄荷清新 | 办公、效率、健康 | 薄荷绿清爽风格 |
| 20 | 孟菲斯 / Memphis | 创意工作室、个性工具 | 几何色块高饱和 |

## 技术实现

- SKILL.md: 核心指令，定义触发条件和工作流程
- references/: 每个风格的详细设计参数、配色方案、Qt 实现要点
- HTML 预览: 单页 HTML，内嵌样式，引用 lucide 图标 CDN
- QSS 代码: 每个风格提供可直接使用的 Qt 样式表

## 许可

MIT License

---

Made for Qt developers.
