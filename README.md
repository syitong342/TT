# 📚 Book Reader Skill (深度图书解读技能)

> OpenClaw/LobsterAI AgentSkill — 将任意一本书转化为结构化深度解读，含可交互可视化

一个强大的图书解读技能，支持7种模式：全面解读、快速摘要、逐章精读、主题分析、实践应用、学术评价。优先生成全书架构图，并提供两种交互式HTML可视化。

## ✨ 特性

- **🗺️ 全书架构图优先** — Mermaid mindmap 放射状思维导图，一屏纵览全书知识体系
- **📝 7种解读模式** — 从快速摘要到学术评价，覆盖全场景
- **🎯 实践应用导向** — 核心方法论提炼 + 场景化行动方案 + 个人清单 + 误区提醒 + 效果评估
- **🎨 文字突出重点** — 12种颜色Callout、`==关键词高亮==`、表格、折叠、进度条、标签索引
- **🖥️ 交互式仪表盘** — 深色主题HTML卡片式可视化（支柱展开、行动勾选、滚动动画）
- **🕸️ D3.js知识图谱** — 力导向关系图（拖拽节点、点击高亮关联、tooltip详情）

## 📁 文件结构

```
book-reader/
├── SKILL.md                              # 技能定义（模式、流程、输出格式、HTML规范）
└── references/
    ├── prompt-templates.md               # 完整提示词模板（6种模式 + 架构图）
    ├── analysis-frameworks.md            # 结构化分析框架（论证映射、布卢姆、费曼法等）
    ├── html-template.html                # 卡片式仪表盘HTML模板
    └── knowledge-graph-template.html     # D3.js知识图谱HTML模板
```

## 🎯 支持的模式

| 模式 | 触发词 | 产出 |
|:-----|:------|:-----|
| 全面解读（默认） | 仅提供书名 | 架构图+摘要+主题+实践+逐章+闪卡+延伸阅读+2个HTML |
| 快速摘要 | "简单说说" | 一句话概述 + 400-600字摘要 |
| 逐章精读 | "逐章解读" | 每章摘要+关键概念+逻辑衔接 |
| 主题分析 | "主题分析" | 3-5个核心主题+论证逻辑+交叉关系 |
| 实践应用 | "怎么用这本书" | 方法论+场景方案+个人清单+误区+评估 |
| 学术评价 | "评价如何" | 搜索批评观点和支持文献+来源链接 |

## 📖 案例演示

详见 `demo/` 目录：

- [`《驱动力》.md`](demo/《驱动力》.md) — 完整Markdown解读（含Callout、表格、高亮、折叠）
- [`《驱动力》可视化图谱.html`](demo/《驱动力》可视化图谱.html) — 卡片式交互仪表盘
- [`《驱动力》知识图谱.html`](demo/《驱动力》知识图谱.html) — D3.js力导向知识图谱

**书籍：** 《驱动力》丹尼尔·平克（Daniel H. Pink, 2009）

## 🚀 安装

将 `book-reader/` 目录放入你的 OpenClaw/LobsterAI 技能目录：

```bash
cp -r book-reader/ ~/Library/Application\ Support/LobsterAI/SKILLs/book-reader/
```

## 📋 使用方式

在 OpenClaw/LobsterAI 中直接说：

- "帮我深度解读《书名》"
- "逐章解读《书名》"
- "《书名》的核心观点是什么"
- "怎么应用《书名》的观点"

## 🎨 文字呈现规范

Skill内置6种Obsidian原生支持的突出重点方法：

1. **Callout信息框** — 12种颜色（note/info/abstract/tip/success/warning/danger/example等）
2. **概念卡片表格** — 结构化信息横向对比
3. **关键词高亮** — `==高亮文本==`（Obsidian黄色背景标记）
4. **进度条评级** — `████░░░░░ 3/5` 直观标记程度
5. **折叠补充** — `<details><summary>` 收纳细节
6. **标签索引** — `#标签` 建立可检索交叉索引

## 🔗 技术栈

- **Mermaid** — 架构图（mindmap语法）
- **D3.js v7** — 知识图谱（力导向布局，CDN加载）
- **原生JS** — 仪表盘交互（无框架依赖）
- **Markdown** — Obsidian原生Callout语法

## 📄 License

MIT
