# JC Open Skills

JC Open Skills 是 JC Skills 的公开精选版，包含 **29 个自研技能**，另收录 **223 个技能**。

[安装技能](#让-ai-安装技能) · [8 个套装](#按任务选套装) · [6 个单件工具](#单件工具) · [收录技能](#收录技能)

## 下单超时后的页面设计

假设一位买家在地铁上买鞋。点了「提交订单」几秒后，页面提示「请求超时，请重试」。他照着提示又点了一次，到站后才发现自己买了两双。

> 用产品体验套帮我改下单页。订单已经创建，手机却没收到结果，原来的提示是「请求超时，请重试」。请写出新的提示和按钮文案，说明点了以后会发生什么，再给一个能复现问题的验收用例。

用 Alan Cooper 等人在《About Face 4》里讲的[目标导向设计](about-face-4/references/method.md)，先回到买家第二次点击前的那一刻。他只想买一双鞋，眼下最想知道的是第一单成了没有。如果[开发需求](shape-dev-requirements/)只写「提交后禁用按钮三秒」，三秒后网络还没恢复，他依旧得猜。按[系统状态可见性](https://www.nngroup.com/articles/visibility-system-status/)这条原则改[下单页](jc-frontend-uiux/)，关键在于区分**手机没收到结果**和**系统确认下单失败**。结果未知时，页面提示「暂时无法确认下单结果」，按钮改成「查询这笔订单」。查到订单就打开详情，只有确认订单未创建且可以重试时，才让买家重新提交。

**验收用例**　让服务器创建订单，模拟手机没收到回复。网络恢复后点「查询这笔订单」，应当看到原来的订单号。再查后台，这次购买应当只生成一笔订单。如果同一次提交的请求到达服务器两次，还要单独验证服务器会不会重复建单。

## 让 AI 安装技能

把这段话发给能在电脑上运行命令的 AI，装好后就能试上面的例子。

```text
请从 https://github.com/yht-4403/jc-open-skills 安装「产品体验套」。
先读 README，按套装说明安装所需技能。
把每个技能的完整目录复制到当前客户端的 skills 目录，跳过已有的同名目录。
装好后告诉我装了哪些、怎么用、还需要配置哪些工具。
```

把「产品体验套」换成下文的套装名，也可以写单个技能的目录名，如 `jc-bookmarks`。安装[工作套](#工作套)或[通俗讲解套](#通俗讲解套)前，请先装[易读输出套](#易读输出套)。

要装**全部自研技能**，请指定「仓库根目录下所有以 `jc-` 开头的 29 个技能」。产品体验套还用到两个收录技能 `about-face-4` 和 `shape-dev-requirements`，按前缀安装时需要另装。

手动安装时，把含有 `SKILL.md` 的整个目录复制到客户端的技能目录。WorkBuddy 默认用 `~/.workbuddy/skills/`，Claude Code 用 `~/.claude/skills/`，Codex 用 `~/.codex/skills/`。

## 按任务选套装

### 产品体验套

沿着[目标导向设计](about-face-4/)里的异常场景再走一步，就会发现查单方案还缺一个条件。**手机连订单号都没收到，怎么查这一单？** 按[需求问题树](shape-dev-requirements/references/requirement-question-tree.md)先确认系统能否在提交前生成一个请求编号，之后凭这个编号查回对应的订单。如果目前只能凭订单号查询，就得把这个缺口写进需求。

[界面设计](jc-frontend-uiux/SKILL.md)借用了 Don Norman 在《设计心理学》里讲的「意符」，也就是告诉人们哪里能点、点了会怎样的线索。试着把「查询这笔订单」换成一个环形箭头，给第一次来的人看五秒。要是他分不清点下去会查订单还是再买一双鞋，就该保留按钮文字。这里可以同时用上 [Nielsen 的两条可用性原则](https://www.nngroup.com/articles/ten-usability-heuristics/)。按极简设计的原则删掉重复的说明，按识别优于回忆的原则保留能看懂的操作名称。

这套技能把动手前的取舍写成一份**设计预算**。以查单页为例，信息上保留订单状态、商品和查单入口，层次上先用留白和字重区分主次，颜色上把红色留给已确认的失败，同时用文字写明原因。画完后对照[设计自查清单](jc-frontend-uiux/references/checklist.md)逐项决定删除、替换或保留。提示字太淡，就用[颜色检查脚本](jc-frontend-uiux/scripts/color_audit.py)测量文字和背景的对比度，改完再测一次。

如果要改整套下单流程，先[拆解参考页面](jc-design-teardown/)，对照截图看按钮从可点击到等待、超时的变化，再按[页面重设计流程](jc-frontend-workflow/)做独立原型。用模拟数据走通各个状态后，把确认过的按钮样式和交互规则分批迁入正式页面，接上真实接口再验收。

### 易读输出套

「目前只查到一笔订单。第二次点击有没有发出请求，还得看手机端的记录。」这条[简短回复](jc-no-ai-flavor-latest/)先说查到了什么，再说还缺什么证据。如果同事要接着排查，用 [Mermaid 画时序图](jc-markdown-visual-writer-latest/)，把点击、发出请求、生成订单和收到回复分别画出来，缺记录的地方标成未知。

### 通俗讲解套

要[讲清下单为什么会超时](jc-plain-explainer/)，可以把同一次提交的手机端记录和服务器日志脱敏后交给 AI。先在日志里找出订单创建时间，再在时序图上标出手机停止等待的时刻，最后让读者自己指出哪条记录能证明订单已经生成。这种[对照原始材料的讲法](jc-plain-explainer/references/artifact-first-understanding.md)借鉴了布鲁纳关于动作、图像和符号的[表征理论](jc-plain-explainer/references/learning-science-evidence.md)。还没看懂的地方，可以在 [HTML 讲解页](jc-html-lecture/)里标出来，下一次只补这一段。

### 学习套

如果你想学会排查这类问题，用[学习地图](jc-learning-map/)把下单过程拆成几个环节，再按[问题地图](jc-learning-map/references/map-patterns.md)给故障分类。同样是「没看到订单」，请求没发出去和订单已生成但回执丢了，第一步要查的记录就不同。选中自己分不清的环节，[专题学习](jc-learning/)会带你读原始资料，再换一道题练习。比如发消息时网络断了，怎样判断对方有没有收到？

### 调研套

要判断哪种做法值得借鉴，可以先把访谈[转成逐字稿](jc-audio-transcriber/)，找出买家第二次点击前看见的提示。再做[公司调研](jc-company-research/)，把能从竞品页面看到的行为、对实现方式的推断和仍待确认的事[分开记录](jc-company-research/references/evidence-layers.md)。从截图上看到按钮变灰，推断不出后台怎样处理重复请求。要[比较解决方案](jc-find-standard-answer/)，还得找成功和失败的案例，逐个检查断网、刷新、重新打开页面后各自会发生什么。录音转写默认使用本地语音识别，安装前请看[环境要求](jc-audio-transcriber/SKILL.md)。

### 工作套

给开发写[对接消息](jc-work-coordination/)要带上复现步骤和预期结果，给负责人做[方案比较](jc-decision-grade/)要讲清只改提示语还会漏掉哪些情况。把待验证的场景和每次的结果记进[项目记录](jc-project-loop/)，周五再从记录里写[周报](jc-report/)。比如「重复下单问题已修复并通过测试，计划下周二上线」。这里的「计划」要留下，负责人需要知道现在的买家是否还会遇到这个问题。

### 写作套

[界面文案](jc-site-copy/)先看读者此刻要做什么。买家只需要知道「暂时无法确认下单结果」和「查询这笔订单」。团队要复盘，才把旧提示、误点经过和改动依据[整理成笔记](jc-knowledge-capture/)。想写成[社交媒体短文](jc-daily-thought-social-publisher-v5/)，可以从笔记里[挑一个问题](jc-daily-thought-social-publisher-v5/references/atomization-guide.md)来讲，比如「买家照着提示操作，怎么就多买了一双鞋」。要沿用自己的[写作风格](jc-voice/)，请在本地用自己写的文章替换 `references/` 里的脱敏样文。

### 技能工程套

如果团队经常漏测「下单成功，手机没收到结果」，可以把这次遗漏写成[测试用例](jc-skills-creator/references/evals.md)。在两次独立对话里给 AI 同一份需求，其中一次多加一句「请检查请求超时后订单已经创建的情况」。如果一句提醒就能稳定补上遗漏，保留这条提示就够了。如果换个场景仍然漏测，再[创建技能](jc-skills-creator/)，用同一批用例比较直接提问、加一句提醒和加载技能的结果。定稿后可以[管理版本并同步到多个客户端](jc-skill-installer/)。[公开发布](jc-skill-publisher/)前，先核对目标仓库，检查样例中的隐私信息和第三方材料的许可。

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
