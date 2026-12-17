# JC Open Skills

JC Open Skills 是 JC Skills 的公开精选版，包含 **29 个自研技能**，另收录 **223 个技能**。

[安装技能](#让-ai-安装技能) · [8 个套装](#按任务选套装) · [6 个单件工具](#单件工具) · [收录技能](#收录技能)

## 用三条工作记录写一句周报

装好[工作套](#工作套)后，把下面的记录换成自己的，发给 AI。

> 用 `jc-report` 给项目负责人写一句周报，说明问题解决到哪一步，什么时候上线。
>
> - 周一，发现用户连点两次「提交订单」会生成两笔订单。
> - 周三，修复了重复下单的问题。
> - 周五，测试通过，计划下周二上线。

**周报示例**　重复下单问题已修复并通过测试，计划下周二上线。

## 让 AI 安装技能

把这段话发给能在电脑上运行命令的 AI。安装工作套时需要先装易读输出套。

```text
请从 https://github.com/yht-4403/jc-open-skills 安装「工作套」。
先读 README。如果有依赖的套装，先装好它们。
把每个技能的完整目录复制到当前客户端的 skills 目录，跳过已有的同名目录。
装好后告诉我装了哪些、怎么用、还需要配置哪些工具。
```

- 安装**其他套装**时，把「工作套」换成下文任一套装名。
- **只装一个技能**时，用技能目录名替换「工作套」，例如 `jc-bookmarks`。
- **安装全部自研技能**时，把「工作套」换成「仓库根目录下所有以 `jc-` 开头的 29 个技能」。这种装法不包含产品体验套里的 `about-face-4` 和 `shape-dev-requirements`。

手动安装时，把含有 `SKILL.md` 的整个目录复制到客户端的技能目录。WorkBuddy 默认用 `~/.workbuddy/skills/`，Claude Code 用 `~/.claude/skills/`，Codex 用 `~/.codex/skills/`。

## 按任务选套装

### 易读输出套

- [精简回复](jc-no-ai-flavor-latest/) · 先给结论，保留影响判断的条件和下一步。
- [图解流程](jc-markdown-visual-writer-latest/) · 在 Markdown 里用 Mermaid 画出流程和结构。

### 产品体验套

- [目标导向设计](about-face-4/) · 先弄清谁在什么场景下使用产品，要完成什么任务。
- [开发需求](shape-dev-requirements/) · 在交给开发前，逐项确认业务目标、用户流程、范围和约束。
- [界面设计](jc-frontend-uiux/) · 先确定页面要放哪些信息、分几层、用几种颜色，完成后逐项检查。
- [页面重设计](jc-frontend-workflow/) · 先做独立原型，再分批迁入正式代码。
- [设计拆解](jc-design-teardown/) · 结合截图分析布局、配色、字体、动效和组件，整理成设计笔记。

### 通俗讲解套

先装[易读输出套](#易读输出套)。

- [讲解复杂机制](jc-plain-explainer/) · 用一个例子讲清每一步发生了什么、为什么这样做。
- [制作讲解页](jc-html-lecture/) · 把讲解做成 HTML 页面，标出没看懂的地方，继续追问。

### 学习套

- [学习地图](jc-learning-map/) · 画出一个领域的知识结构，标出难点和学习起点。
- [专题学习](jc-learning/) · 从地图里选一个知识点，逐步深入。

### 写作套

- [个人文风](jc-voice/) · 仓库提供脱敏示例。要模仿自己的文风，请在本地用亲笔写的文章替换 `references/` 里的样文。
- [网站文案](jc-site-copy/) · 为官网和落地页提炼重点、撰写文案。
- [整理笔记](jc-knowledge-capture/) · 把散落在对话里的想法整理成文档。
- [社交媒体短文](jc-daily-thought-social-publisher-v5/) · 把长文改写成适合社交平台发布的短文。

### 工作套

先装[易读输出套](#易读输出套)。

- [日报和周报](jc-report/) · 按读者关心的问题整理工作记录，分清已完成、已验证和计划中的事。
- [工作对接](jc-work-coordination/) · 写清当前情况、需要谁配合、下一步做什么。
- [方案决策](jc-decision-grade/) · 比较备选方案，列出取舍和需要拍板的事项。
- [跟进长期项目](jc-project-loop/) · 记录项目进展和待办，换个对话也能接着做。

### 调研套

- [查找解决方案](jc-find-standard-answer/) · 对照理论、成功案例和反例，说明解法在什么条件下适用。
- [公司调研](jc-company-research/) · 先确定调研要回答的问题，再决定查哪些资料、查多深。
- [录音转写](jc-audio-transcriber/) · 把多段录音合成一份逐字稿。默认使用本地语音识别，安装前请看[环境要求](jc-audio-transcriber/SKILL.md)。

### 技能工程套

- [创建技能](jc-skills-creator/) · 判断一项任务是否值得做成技能，编写正反例并评测。
- [管理技能](jc-skill-installer/) · 安装、启停、管理版本，在多个客户端之间同步。
- [发布技能](jc-skill-publisher/) · 发布前检查隐私信息，给技能分类并更新 README。

## 单件工具

- [整理浏览器收藏夹](jc-bookmarks/)
- [把日常英语做成词块卡片](jc-english-chunk-cards/)
- [制作品牌广告](jc-quiet-ad/)
- [编写客户使用指南](jc-client-howto-guide/)
- [拆解文章和课程中的概念](jc-concept-deconstruct/)
- [发布到飞书或腾讯文档](jc-rich-doc-publisher/) · 请先配置目标平台的工具，如飞书 CLI 或腾讯文档 MCP。

## 收录技能

- [gingiris 增长实战手册](gingiris-skills/) · 61 个技能，涵盖用户访谈、内容增长、SEO、GEO 和产品发布。
- [dbskill 内容方法论](dbskill/) · 35 个技能，涵盖内容创作、传播和拆解。
- [Matt Pocock 工程实践](mattpocock-skills/) · 41 个技能，涵盖测试驱动开发、代码评审和调试。
- 营销增长 · [定价策略](pricing-strategy/)、[SEO 检查](seo-audit/)。
- 软件工程 · [整洁架构](clean-architecture/)、[Playwright 测试](playwright-skill/)。
- 设计与动画 · [配色](better-colors/)、[界面评审](impeccable/)、[GSAP 动画](gsap-core/)。
- [广智销售宇宙](guangzhi-b2b-sales/) · 商机跟进、销售通话复盘和场景话术。

我们用[炼技 SkillForge](multi-source-skill-forge/) 把《广智销售宇宙》整理成了 4 个销售技能。你也可以用它从书、课程或播客里提炼技能，保留每个技能的原文依据。

## 来源与许可

Matt Pocock 系列来自 `mattpocock/skills`，GSAP 系列由官方提供。部分社区技能的原作者不详。

本仓库采用 [MIT 许可证](LICENSE)。收录技能如附有单独的许可说明，请一并查阅。
