# 检测与应对人工智能滥用

[Anthropic](https://www.anthropic.com) 于 2026 年 9 月 10 日发布的威胁情报报告 *Detecting and countering misuse of AI* 简体中文网页阅读器。

- **在线阅读**：<https://klarkxy.github.io/anthropic-ai-misuse-zh/>

## 核心特性

- **报告全文中文译本**：涵盖网络攻击、影响力行动、监视、常规武器、生物风险、诈骗与非法蒸馏等全部章节（专有名称、GTG 编号、恶意软件名与失陷指标保留原文）。
- **阅读体验增强**：支持章节目录导航、全文检索、字号调节与本地阅读进度保存。
- **原页对照与资料下载**：支持 154 页英文原页对照浏览、失陷指标一键复制及英文原文 PDF 下载。

## 本地运行

```bash
npm install
npm run dev
```

## 构建与检查命令

```bash
npm run build:pages   # GitHub Pages 静态站点构建（输出 dist/client）
npm run typecheck     # TypeScript 类型检查
npm run lint          # ESLint 检查
npm test              # 运行单元测试
```

## 版权说明

原文版权归 Anthropic 所有。本仓库提供的是便于阅读的中文译本与网页界面，不代表 Anthropic 官方译本。
