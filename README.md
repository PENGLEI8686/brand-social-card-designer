# Brand Social Card Designer / 品牌风格社交配图设计师

[中文](#中文) | [English](#english)

## 中文

品牌风格社交配图设计师是一款面向内容创作者的 Skill。它可以把定稿文案、短视频脚本、报告摘要、知识框架或方法论内容，转化成一组统一风格、手机端可读、可渲染为 PNG 的社交媒体轮播配图。

内置 77 套视觉风格，包括 Apple、Nike、Airbnb、Starbucks、Stripe、Linear 等知名品牌设计系统萃取出的风格参数，以及 2 套原创风格。你可以直接指定品牌名，也可以让 Skill 根据内容场景推荐 3-5 个适合的风格。

### 它适合做什么

- 小红书 / Instagram / LinkedIn / X 等平台的轮播配图
- 知识卡片、方法论拆解、报告摘要配图
- 短视频脚本的分镜式视觉大纲
- 个人 IP 或内容栏目的统一视觉系列
- 需要品牌感，但不想每次从零调配色和版式的内容工作流

### 核心能力

- **77 套品牌风格**：每套包含 CSS 色彩变量、情绪关键词、色调方向、字体方向、圆角规范和版式气质。
- **两种出图模式**：支持 AI 生图 + HTML 排版的混合模式，也支持无需生图能力的纯 HTML 模式。
- **自动拆页压缩**：把长文、脚本或报告压缩成 4-8 页视觉大纲。
- **移动端优先排版**：标题字号、正文密度、语义换行和底部留白都按手机阅读优化。
- **交付前质检**：检查标题、密度、组件溢出、强调色、风格一致性和图像融合效果。

### 安装

推荐使用 npx 一键安装：

```bash
npx github:PENGLEI8686/brand-social-card-designer
```

安装完成后，重启 Codex，或在 Codex app 中使用 `Force Reload Skills`。

如果已经安装过旧版本，可以覆盖安装：

```bash
npx github:PENGLEI8686/brand-social-card-designer -- --force
```

如果不想使用 npx，也可以直接 clone 到 skills 目录：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/PENGLEI8686/brand-social-card-designer.git ~/.agents/skills/brand-social-card-designer
```

### 使用示例

```text
使用 $brand-social-card-designer，把这篇文章做成 7 张小红书轮播配图，风格用 Stripe。
```

```text
使用 $brand-social-card-designer，把这份报告摘要做成一组知识卡片，帮我推荐 3 个适合的品牌风格。
```

### 注意

本 Skill 借鉴的是品牌配色、字体方向、氛围和视觉系统参数，不生成品牌 logo、产品 UI 或商标化素材。具体商业使用请自行确认素材和品牌合规要求。

## English

Brand Social Card Designer is a Codex Skill for turning polished drafts, short-form video scripts, report summaries, knowledge frameworks, and methodology content into cohesive mobile-first social carousel cards.

It includes 77 visual styles: extracted design parameters from well-known brand systems such as Apple, Nike, Airbnb, Starbucks, Stripe, and Linear, plus two original styles. You can specify a style directly, or ask the Skill to recommend 3-5 suitable styles based on your content.

### What It Is For

- Social carousel cards for Instagram, LinkedIn, X, Xiaohongshu, and similar platforms
- Knowledge cards, framework explainers, and report summary visuals
- Visual outlines for short-form video scripts
- Consistent visual systems for personal brands and content columns
- Brand-inspired layouts without rebuilding colors, typography, and spacing from scratch

### Features

- **77 brand-inspired visual styles**: each style includes CSS color variables, mood keywords, tonal direction, typography direction, corner radius rules, and layout character.
- **Two rendering modes**: AI image + HTML hybrid mode when image generation is available, or pure HTML mode when it is not.
- **Content compression and pagination**: convert long-form material into a 4-8 page visual outline.
- **Mobile-first layout**: optimize title size, body density, semantic line breaks, and vertical spacing for phone reading.
- **Pre-delivery QA**: check title readability, page density, component overflow, accent color usage, style consistency, and image integration.

### Installation

Recommended one-line install:

```bash
npx github:PENGLEI8686/brand-social-card-designer
```

After installation, restart Codex or use `Force Reload Skills` in the Codex app.

To overwrite an existing installation:

```bash
npx github:PENGLEI8686/brand-social-card-designer -- --force
```

You can also clone the repository directly:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/PENGLEI8686/brand-social-card-designer.git ~/.agents/skills/brand-social-card-designer
```

### Example Prompts

```text
Use $brand-social-card-designer to turn this article into seven Instagram carousel cards in a Stripe-inspired style.
```

```text
Use $brand-social-card-designer to convert this report summary into a set of visual knowledge cards. Recommend three suitable brand styles first.
```

### Note

This Skill uses brand-inspired color, typography, mood, and layout parameters. It does not generate brand logos, product UI, or trademarked assets. Please verify asset licensing and brand compliance before commercial use.

