---
title: Antigravity Spectrum · Typora 主题验收样例
theme: antigravity-light / antigravity-dark
ratio: 90% Canvas · 8% Soft Aurora · 2% Pure Spectrum
---

# Antigravity Spectrum · 视觉排版测试

欢迎体验 **Antigravity Light（空气极光）** 与 **Antigravity Dark（深空像素）** 双模 Typora 主题。按 <kbd>Ctrl</kbd> + <kbd>,</kbd> 可在设置中微调，按 <kbd>Ctrl</kbd> + <kbd>/</kbd> 可预览源码模式。行内代码如 `antigravity.applyTheme("spectrum")`，以及 ==荧光高亮文本==、~~删除线文本~~ 与 [参考母版链接](https://antigravity.google)[^1]。

[TOC]

## 1. 引言与五色光谱提示框

> 90% 中性纯净画布留白 + 8% 极克制边缘极光光晕 + 2% 高纯度六阶光谱点睛，确保长文阅读与技术写作零疲劳。

> [!NOTE]
> **引力蓝 · Note**：用于架构背景、核心机制说明与常规补充。

> [!TIP]
> **生机绿 / 翡翠青 · Tip**：推荐在日间使用 `Antigravity Light`，夜间或终端配对使用 `Antigravity Dark`。

> [!IMPORTANT]
> **棱镜紫 / 星云紫 · Important**：严格满足 WCAG AA 对比度约束，避免高饱和色充当大面积底色。

> [!WARNING]
> **日光黄 / 像素黄 · Warning**：打印导出 PDF 时，主题会自动隐藏顶部光晕与卡片阴影，保持纯净纸张排版。

> [!CAUTION]
> **赤焰红 / 电光粉 · Caution**：请勿直接覆盖系统默认主题文件，自定义主题均存放于 `Typora/themes` 目录。

## 2. 六阶光谱代码高亮

```typescript
// Antigravity Spectrum — 6-step syntax token showcase
import { createTheme, type PaletteMode } from "@antigravity/spectrum";

interface ThemeSpec {
  readonly id: string;
  mode: PaletteMode;
  contrastMin: number;
}

export async function launchWorkspace(spec: ThemeSpec): Promise<boolean> {
  const accent = spec.mode === "dark" ? "#5ea2ff" : "#1a63db";
  const tokens = createTheme({ ...spec, accent, ratio: [90, 8, 2] });
  if (spec.contrastMin < 4.5) {
    throw new Error(`Contrast ${spec.contrastMin} violates WCAG AA`);
  }
  console.log(`Loaded ${tokens.id} (${spec.mode})`);
  return true;
}
```

## 3. 核心色板对照表

| 视觉角色 | Light · 空气极光 | Dark · 深空像素 | 语义用途 |
| :--- | :--- | :--- | :--- |
| 画布背景 | `#fbfcfe` | `#0b0e14` | 90% 主阅读画布 |
| 侧边栏 | `#f3f5f9` | `#07090d` | 大纲与文件树 |
| 主正文 | `#171a21` | `#e6ecf5` | 高对比度正文 |
| 主交互 | `#1a63db` | `#5ea2ff` | 链接、焦点、选中 |
| 关键字 | `#6f38c5` | `#c084fc` | 代码关键字与标签 |
| 成功 / 字符串 | `#177548` | `#34d399` | 字符串与成功态 |

## 4. 任务清单与公式

- [x] 提取 `antigravity-palette-master.html` 双模六阶光谱与中性灰阶
- [x] 完成 `antigravity-light.css` 与 `antigravity-dark.css` 全组件样式覆盖
- [ ] 在 Typora 菜单「主题」中分别切换浅色/深色实机浏览

行内公式：$\text{CR}(L_1, L_2) = \frac{L_1 + 0.05}{L_2 + 0.05} \ge 4.5$

$$
\text{Ratio} = 0.90 \cdot \text{Neutral} + 0.08 \cdot \text{Aurora} + 0.02 \cdot \text{Spectrum}
$$

## 5. Mermaid 全图表渲染测试

### 5.1 流程图（含子图与圆角节点）

```mermaid
flowchart LR
    A(["Antigravity Palette Kit"]) --> B["提取 90-8-2 Tokens"]
    subgraph Targets["目标主题产物"]
        direction TB
        C["Typora Light / Dark"]
        D["Pebrel 4 套终端主题"]
    end
    B --> C
    B --> D
    C --> E(("WCAG AA 实测通过"))
    D --> E
```

### 5.2 时序图（Sequence）

```mermaid
sequenceDiagram
    participant U as User
    participant T as Typora 1.13
    participant M as Mermaid Engine
    U->>T: 切换 Antigravity Dark
    T->>M: 读取 --mermaid-theme: dark
    Note over T,M: 叠加 Antigravity 节点与连线样式
    M-->>U: 返回深空蓝高对比 SVG
```

### 5.3 六阶光谱饼图（Pie）

```mermaid
pie showData
    title Antigravity Spectrum 视觉占比参考
    "引力蓝 · 交互" : 34
    "棱镜紫 · AI/关键字" : 22
    "生机绿 · 成功/字符串" : 18
    "日光黄 · 提醒/数字" : 12
    "赤焰红 · 警告/标签" : 8
    "冰晶青 · 类型/元信息" : 6
```

---

[^1]: 配色母版来源于 `20261222-antigravity-palette-kit/antigravity-palette-master.html`。
