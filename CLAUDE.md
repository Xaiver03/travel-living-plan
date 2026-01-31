# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 📋 Repository Overview

**Project Type**: 旅居计划 (Travel Living Plan) - Personal Planning System
**Primary Language**: 中文 (Chinese)
**Document Formats**: LaTeX, Markdown
**Main Deliverable**: Professional LaTeX planning document (旅居计划书.pdf)

## 🎯 Project Purpose

制定详细的海外长期旅居计划,涵盖目的地分析、预算规划、行程安排、法律签证、健康安全、应急方案等全方位内容。项目采用 LaTeX 编写正式计划书,使用 Markdown 管理辅助资料和模板。

## 📁 Repository Structure

```
旅居计划/
├── 文档/                        # LaTeX 源文件和编译输出 ⭐ 核心
│   ├── 旅居计划书.tex          # 主文档 (1578行, 使用 XeLaTeX 编译)
│   ├── 编译说明.md              # LaTeX 编译指南
│   ├── 旅居计划书.pdf          # 编译输出的 PDF
│   └── *.aux, *.log, *.toc    # LaTeX 中间文件
├── 资料/                        # 目的地相关资料
│   └── 目的地资料模板.md        # 资料收集模板
├── 预算/                        # 预算管理
│   └── 月度预算模板.md          # 月度预算表格
├── 行程/                        # 时间规划
│   └── 详细行程安排.md          # 行程时间表
├── 准备清单/                    # 行前准备
│   └── 行前准备清单.md          # 准备事项清单
├── README.md                    # 项目说明
├── 项目完成报告.md              # 项目创建报告
├── 中国旅居城市全指南.md        # 35+ 国内旅居城市指南 (更新至2026-01-31)
├── CLAUDE.md                    # 本文件
├── LICENSE                      # MIT License
└── .gitignore                   # Git 忽略文件配置
```

## 🔧 Core Commands

### LaTeX 文档编译

**Standard Compilation** (需要编译两次以生成目录):
```bash
cd 文档
xelatex 旅居计划书.tex
xelatex 旅居计划书.tex
```

**Single Command**:
```bash
cd 文档 && xelatex 旅居计划书.tex && xelatex 旅居计划书.tex
```

**查看生成的 PDF**:
```bash
open 文档/旅居计划书.pdf
```

**清理中间文件** (可选):
```bash
cd 文档
rm -f *.aux *.log *.toc *.out *.synctex.gz
```

### LaTeX 环境依赖

**必需的编译器**: `xelatex` (NOT `pdflatex` - 中文文档必须使用 xelatex)

**必需的宏包**:
- `ctex` - 中文支持 (使用 `[UTF8,fontset=none]` 选项)
- `geometry` - 页面设置
- `titlesec` - 标题格式
- `enumitem` - 列表格式
- `graphicx` - 图片支持
- `hyperref` - 超链接
- `booktabs` - 三线表
- `multirow` - 表格多行合并
- `fancyhdr` - 页眉页脚
- `tikz` - 绘图
- `xcolor` - 颜色支持
- `setspace` - 行距设置
- `amsmath`, `amssymb` - 数学公式

**必需的中文字体** (macOS 系统字体):
- Songti SC (宋体) - 主字体
- PingFang SC (黑体) - 标题/加粗
- Kaiti SC (楷体) - 斜体
- STFangsong (仿宋) - 等宽字体

如果字体缺失,需要在 `.tex` 文件导言区修改 `\setCJKmainfont{...}` 等命令。

## 📝 Key Files Overview

### 文档/旅居计划书.tex (1578行)

**结构**:
1. 封面
2. 目录
3. 项目概述 (旅居目标、基本信息)
4. 目的地分析 (选择理由、挑战应对)
5. 详细时间规划 (行前准备、旅居阶段)
6. 预算规划 (月度预算、一次性支出)
7. 住宿与生活
8. 法律与签证
9. 健康与安全
10. 沟通与社交
11. 工作与学习
12. 应急方案
13. 总结与展望
14. 附录 (行李清单、紧急联系、有用资源)

**自定义内容**:
- 文档中包含大量 `[ ]` 占位符需要替换为实际内容
- 表格需要根据实际情况填写
- 可根据需要增删章节、调整表格列数

**页面设置**:
- 纸张: A4
- 字号: 12pt
- 页边距: 上下左右各 2.5cm
- 行距: 1.25 倍

### 中国旅居城市全指南.md (34KB)

包含25+国内旅居城市的详细指南,按地理区域划分:
- 西南地区: 成都、重庆、大理、玉溪、西双版纳等
- 江南地区: 苏州、扬州、镇江
- 中部地区: 武汉、柳州
- 西北地区: 西安、兰州
- 东北地区: 沈阳、大连、延吉
- 东南地区: 泉州、厦门、景德镇
- 华南地区: 湛江、北海
- 山东半岛: 青岛、烟台、威海

每个城市包含: 核心亮点、生活成本、交通便利性、适合人群、最佳季节等信息。

## 🚀 Common Workflows

### 修改 LaTeX 文档

1. **阅读源文件**:
   ```bash
   # 查看文档结构
   less 文档/旅居计划书.tex
   ```

2. **编辑内容**:
   - 替换 `[ ]` 占位符为实际内容
   - 修改表格数据
   - 调整章节结构

3. **验证修改**:
   ```bash
   cd 文档
   xelatex 旅居计划书.tex && xelatex 旅居计划书.tex
   ```

4. **检查输出**:
   - 查看 `.log` 文件确认无错误
   - 打开 PDF 验证排版效果

### 更新城市指南

```bash
# 编辑城市指南
open 中国旅居城市全指南.md

# 或使用文本编辑器
nano 中国旅居城市全指南.md
```

## ⚠️ Important Notes

### LaTeX 编译常见问题

**问题1: 中文显示为乱码**
- **原因**: 使用了 `pdflatex` 而非 `xelatex`
- **解决**: 必须使用 `xelatex 旅居计划书.tex`

**问题2: 字体错误**
- **原因**: 系统缺少指定中文字体
- **解决**:
  - 安装缺失字体 (Songti SC, PingFang SC, Kaiti SC, STFangsong)
  - 或修改导言区字体配置

**问题3: 目录显示不正确**
- **原因**: 只编译了一次
- **解决**: 必须编译两次以生成正确的目录和交叉引用

**问题4: 表格超出页面**
- **解决**:
  - 调整表格列宽: `\begin{tabular}{p{3cm}p{5cm}p{4cm}}`
  - 或使用更小字体: `\small` / `\footnotesize`

**问题5: 宏包缺失**
- **解决**: 安装缺失的宏包
  - MacTeX: `sudo tlmgr install <package_name>`
  - MiKTeX: 会自动提示安装

### 文件格式说明

- **LaTeX (.tex)**: 正式计划书源文件,用于生成打印级 PDF
- **Markdown (.md)**: 辅助资料、模板、说明文档,易于编辑
- **PDF**: 最终输出,用于阅读和打印

### 内容填写原则

1. **占位符替换**: 将所有 `[ ]` 中的内容替换为实际信息
2. **表格填写**: 根据实际情况填写表格,保持格式一致
3. **灵活调整**: 可以根据需要增删章节、调整结构
4. **版本管理**: 建议使用 Git 管理不同版本

## 📦 Environment Setup

### macOS (推荐)

```bash
# 安装 MacTeX (包含完整的 TeX Live 发行版)
brew install --cask mactex

# 或手动下载安装
# 访问 https://www.tug.org/mactex/
```

### Linux (Ubuntu/Debian)

```bash
sudo apt-get update
sudo apt-get install texlive-xetex texlive-lang-chinese
```

### Windows

下载并安装:
- MiKTeX: https://miktex.org/ (自动安装缺失宏包)
- TeX Live: https://www.tug.org/texlive/

## 🎯 Project Statistics

- **Total Files**: 9 documents
- **LaTeX Source**: 1,578 lines
- **Project Size**: 752 KB
- **Cities Covered**: 25+ cities in comprehensive guide
- **Main Document**: 10 chapters + 3 appendices
- **Checklist Items**: 200+ items across all templates

## 💡 Development Tips

### 当需要添加新章节时

1. 在 `旅居计划书.tex` 中找到合适位置
2. 添加 `\section{新章节标题}`
3. 使用 `\subsection{子标题}` 和 `\subsubsection{三级标题}` 组织内容
4. 保持与现有章节的格式一致性

### 当需要调整表格时

1. 找到目标表格 (使用 `\begin{tabular}`)
2. 调整列定义: `{p{宽度}p{宽度}...}`
3. 保持 `\toprule`, `\midrule`, `\bottomrule` 三线表格式
4. 使用 `\\` 换行, `&` 分隔列

### 当需要添加图片时

1. 将图片文件放入 `文档/` 目录
2. 在 `.tex` 文件中添加:
   ```latex
   \begin{figure}[htbp]
       \centering
       \includegraphics[width=0.8\textwidth]{图片文件名.jpg}
       \caption{图片标题}
       \label{fig:label}
   \end{figure}
   ```

3. 编译时使用 `-shell-escape` 选项 (如果需要)

## 📚 Additional Resources

### LaTeX 学习
- [LaTeX 项目官网](https://www.latex-project.org/)
- [CTEX 宏包文档](https://ctan.org/pkg/ctex)
- [Overleaf 在线编辑器](https://www.overleaf.com/)

### 项目参考文档
- `README.md` - 项目概述
- `文档/编译说明.md` - 详细的编译指南和常见问题
- `项目完成报告.md` - 项目创建说明和使用步骤

---

**Last Updated**: 2026-01-30
**Project Created**: 2026-01-30
**LaTeX Compiler**: XeLaTeX (required for Chinese documents)
**Document Class**: article (12pt, a4paper)
