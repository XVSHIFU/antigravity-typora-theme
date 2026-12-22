# Antigravity — Typora 主题（明 / 暗双模）

> A clean, modern Typora theme pair (`Antigravity Light` + `Antigravity Dark`) built around the **90-8-2 Prismatic Aura & Dark Pixel** color system.

[![License: MIT](https://img.shields.io/badge/License-MIT-1a63db.svg)](./LICENSE)
[![Typora](https://img.shields.io/badge/Typora-1.13.x%20Tested-6f38c5.svg)](https://typora.io)
[![Symmetry](https://img.shields.io/badge/Light%20%2F%20Dark-238%20Paired%20Blocks-177548.svg)](#六质量基线)
[![LINUX DO](https://img.shields.io/badge/LINUX%20DO-社区-f5a623?logo=discourse&logoColor=white)](https://linux.do)

一套面向长文写作与技术文档的 **Typora 明暗双模主题**：浅色 **空气极光（Prismatic Aura）** `antigravity-light.css` 与深色 **深空像素（Dark Prismatic Pixel）** `antigravity-dark.css`。遵循 **90% 纯净中性画布 + 8% 极克制顶部空气极光 + 2% 高纯度六阶光谱点缀**，明暗两份样式表保持 **238/238 选择器区块逐条同序完全对称**、零悬空变量、零外部网络请求。

- **适配环境**：Windows Typora **1.13.x** 实测（含「一体化 / Seamless」窗口样式与 24px 标题栏对齐修复；含 macOS seamless 兼容规则，macOS/Linux 未实机测试）
- **零外部 CDN 依赖**：纯本地 CSS，优先命中现代无衬线字体（`Noto Sans SC` / `Inter` / `PingFang SC`）与中文等宽编程字体（`Maple Mono` / `Cascadia Code` / `JetBrains Mono`），无网络阻塞
- **全组件与 Mermaid 深度定制**：原生 `--mermaid-theme` 明暗切换，覆盖 Flowchart、Sequence、State、Class（`class` / `classDiagram`）、ER 与六阶光谱 Pie 饼图
- **打印 / PDF 导出安全**：深色主题在 `@media print` 下自动全量覆写 `:root` 变量为高对比白纸黑字，避免白字隐身或大黑块

![Antigravity Light & Dark Overview](screenshots/overview.png)

---

## 一、安装与启用

### 文件构成

| 文件 | 说明 |
| :--- | :--- |
| `antigravity-light.css` | 浅色主题 · 空气极光（Prismatic Aura） |
| `antigravity-dark.css` | 深色主题 · 深空像素（Dark Prismatic Pixel，与浅色 238 区块完全对称） |
| `preview-sample.md` | 综合排版验收样例（标题、TOC、五色 Alert、代码高亮、表格、公式、Mermaid） |

### 安装步骤

1. 前往 [Releases](https://github.com/XVSHIFU/antigravity-typora-theme/releases/latest) 下载 `antigravity-typora-theme.zip` 并解压（或直接下载仓库中的两个 `.css` 文件）。
2. 在 Typora 中打开 **文件 → 偏好设置 → 外观 → 打开主题文件夹**，将 `antigravity-light.css` 与 `antigravity-dark.css` 复制到该目录：
   - **Windows**：`%APPDATA%\Typora\themes\`
   - **macOS**：`~/Library/Application Support/abnerworks.Typora/themes/`
   - **Linux**：`~/.config/Typora/themes/`
3. 重启 Typora，在顶部菜单 **主题** 中选择 **`Antigravity Light`** 或 **`Antigravity Dark`**。

> [!TIP]
> **强烈建议开启「一体化」窗口样式**：偏好设置 → 外观 → 窗口样式 → **一体化**（切换后重启 Typora），标题栏、顶部 1.5px 光谱细丝、侧边栏与正文画布将融为一体。

---

## 二、实机预览

### 浅色 · Antigravity Light（空气极光）

![Antigravity Light Reading](screenshots/light-reading.png)

![Antigravity Light Code and Table](screenshots/light-code-table.png)

![Antigravity Light Math and Mermaid](screenshots/light-mermaid.png)

### 深色 · Antigravity Dark（深空像素）

![Antigravity Dark Reading](screenshots/dark-reading.png)

![Antigravity Dark Alerts](screenshots/dark-alerts.png)

![Antigravity Dark Code and Table](screenshots/dark-code-table.png)

![Antigravity Dark Mermaid](screenshots/dark-mermaid.png)

---

## 三、90-8-2 设计语言与核心色板

核心约束：**高饱和光谱色绝不充当大面积底色**；正文与交互文本全部满足 WCAG 2.1 AA（≥ 4.5:1）。

| 视觉角色 | Antigravity Light（空气极光） | Antigravity Dark（深空像素） | 用途 |
| :--- | :--- | :--- | :--- |
| 画布背景 `--bg-color` | `#fbfcfe` | `#0b0e14` | 90% 主阅读画布 |
| 侧边栏 `--side-bar-bg-color` | `#f3f5f9` | `#07090d` | 大纲与文件树 |
| 浮空卡片 `--card-bg-color` | `#ffffff` | `#131720` | 代码块、表格、TOC |
| 主正文 `--text-color` | `#171a21` | `#e6ecf5` | 高对比正文 |
| 主交互 `--accent-color` | `#1a63db` | `#5ea2ff` | 链接、选中、焦点 |
| 关键字 `--code-keyword-color` | `#6f38c5` | `#c084fc` | 语法关键字、Important |
| 字符串 `--code-string-color` | `#177548` | `#34d399` | 字符串、Tip |
| 数字 `--code-number-color` | `#b46900` | `#ffe047` | 数字常量、Warning |
| 警示/标签 `--code-tag-color` | `#c72d28` | `#f04c8a` | 标签、错误、Caution |
| 类型 `--code-type-color` | `#136578` | `#22d3ee` | 类型与属性 |

---

## 四、字体与排版说明

主题**不强制捆绑大型字体包**，保持纯单文件 CSS 轻量无依赖：

- **正文 / 标题栈**：`"Noto Sans", "Noto Sans SC", "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "HarmonyOS Sans SC", "Microsoft YaHei", sans-serif`
- **代码等宽栈**：`"Maple Mono Normal NF CN", "Maple Mono NF CN", "Cascadia Code", "JetBrains Mono", "Fira Code", "SF Mono", Consolas, "Sarasa Mono SC", monospace`

在 Windows 上推荐安装免费的 [Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC) 与 [Maple Mono NF CN](https://github.com/subframe7536/maple-font)（或系统自带 `Cascadia Code`），可获得与预览图一致的现代无衬线与中文等宽对齐体验；未安装时也会平滑回退至系统字体。

---

## 五、自定义入口

所有核心色值、列宽、字体与 Mermaid 配色均集中在文件顶部 `:root` 中：

| 定制目标 | 修改变量 / 规则 |
| :--- | :--- |
| 替换主强调色 | `--accent-color`、`--accent-text-color`、`--accent-hover-color` |
| 替换正文 / 代码字体 | `--font-heading`、`--font-body`、`--font-mono` |
| 调整正文最大列宽 | `#write { max-width: 840px; }`（宽屏断点 `900px`） |
| 调整代码高亮 | `--code-keyword-color` / `--code-string-color` / `--code-number-color` / `--code-symbol-color` / `--code-type-color` |
| 调整 Mermaid 图风 | `--diagram-bg-color`、`--mermaid-node-color`、`--mermaid-node-border-color`、`--mermaid-line-color` |

---

## 六、质量基线

- **结构对称**：`antigravity-light.css` 与 `antigravity-dark.css` 均经过静态脚本校验，**238/238 选择器区块逐条同序完全一致**、括号 100% 平衡、零悬空 CSS 变量。
- **Mermaid 导出兼容**：每份文件仅保留唯一一处 `--mermaid-theme` 声明，兼顾渲染与导出查找逻辑。
- **打印与表格回归**：深色模式 `@media print` 自动切换为全量纸面浅色变量；表格单行内代码列内置 `max-width` + `overflow-wrap: anywhere` 防撑宽；引用与 5 类 GitHub Alert 统一采用内缩圆角胶囊彩条。

---

## 七、致谢

感谢 [**LINUX DO**](https://linux.do) 社区的交流与反馈。

> LINUX DO 是一个真诚、友善、团结、专业的技术社区。*Where possible begins.*

---

## License & Attribution

- 本仓库主题样式与文档采用 [MIT License](./LICENSE) 开源，Copyright © 2026 **XVSHIFU**。
- 工程避坑思路致谢开源 Typora 主题 [Clay](https://github.com/chaun-yi7/Clay) 的公开实践经验。
- 视觉配色灵感源自 Google Antigravity 的公开页面视觉语言，本项目为独立社区作品，与 Google 无任何隶属或背书关系。
