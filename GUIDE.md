# JC Open Skills 技能目录

一个技能对应一个任务，套装把常配合使用的技能放在一起。点击名称即可查看使用说明。

## 按任务选套装

### 产品体验套

- [目标导向设计](about-face-4/) · 从用户目标推导交互流程。[设计方法](about-face-4/references/method.md)
- [需求分析](shape-dev-requirements/) · 确认前置条件、异常分支和验收标准。[需求问题树](shape-dev-requirements/references/requirement-question-tree.md)
- [界面设计](jc-frontend-uiux/) · 明确信息层次、操作提示和颜色用量，用[自查清单](jc-frontend-uiux/references/checklist.md)验收。[系统状态可见性](https://www.nngroup.com/articles/visibility-system-status/) · [可用性原则](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [页面拆解](jc-design-teardown/) · 分析界面结构、状态和操作反馈。
- [页面重设计](jc-frontend-workflow/) · 验证原型，逐步接入实际页面。

复现首页演示需要 Python 3。在仓库根目录运行[颜色检查脚本](jc-frontend-uiux/scripts/color_audit.py)，比较两种文字颜色在白底上的对比度。

```sh
python3 jc-frontend-uiux/scripts/color_audit.py contrast '#8F99AA' '#FFFFFF' '#566477' '#FFFFFF'
```

### 易读输出套

[精简表达](jc-no-ai-flavor-latest/)保留结论、条件和依据。[Markdown 可视化](jc-markdown-visual-writer-latest/)用图展示步骤和关系。

### 通俗讲解套

[概念讲解](jc-plain-explainer/)结合[原始材料](jc-plain-explainer/references/artifact-first-understanding.md)和[学习科学依据](jc-plain-explainer/references/learning-science-evidence.md)解释机制。[HTML 讲解](jc-html-lecture/)将内容整理成可交互页面。

### 学习套

[学习地图](jc-learning-map/)按[问题类型](jc-learning-map/references/map-patterns.md)安排练习。[专题学习](jc-learning/)用原始资料和迁移练习检查理解。

### 调研套

[录音转写](jc-audio-transcriber/)生成逐字稿。[公司调研](jc-company-research/)区分[事实、推断和待核实信息](jc-company-research/references/evidence-layers.md)。[方案调研](jc-find-standard-answer/)比较做法和适用范围。

### 工作套

[协作沟通](jc-work-coordination/)写对接说明，[方案比较](jc-decision-grade/)整理取舍，[项目记录](jc-project-loop/)跟进进度，[周报](jc-report/)汇总结果和计划。

### 写作套

[界面文案](jc-site-copy/)写按钮和提示语。[知识整理](jc-knowledge-capture/)归纳笔记。[社交媒体写作](jc-daily-thought-social-publisher-v5/)从长文中[提取单个话题](jc-daily-thought-social-publisher-v5/references/atomization-guide.md)。[个人文风](jc-voice/)可配合本地样文使用。

### 技能工程套

[创建技能](jc-skills-creator/)和[编写测试](jc-skills-creator/references/evals.md)，用[安装器](jc-skill-installer/)管理版本和客户端。使用[发布工具](jc-skill-publisher/)前，核对目标仓库、隐私信息和第三方材料的许可。

## 安装套装

把[首页安装指令](README.md#安装)里的技能名换成套装名，要求 AI 按本页复制对应的全部技能目录。工作套和通俗讲解套还需要易读输出套。产品体验套包含两个收录技能 `about-face-4` 和 `shape-dev-requirements`。

手动安装时，复制包含 `SKILL.md` 的完整目录。Codex、Claude Code 和 WorkBuddy 的个人技能目录分别是 `~/.codex/skills/`、`~/.claude/skills/` 和 `~/.workbuddy/skills/`。录音转写等技能还有独立的环境要求，详见对应说明。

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
