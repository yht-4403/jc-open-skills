<h1 align="center">
  <img src="https://assets.onlybuiltcounts.cn/jc/github/jc-open-skills/jc-open-skills-logo-7060f0f2a945.webp" width="320" alt="JC Open Skills">
</h1>

<p align="center"><strong>别再每次跟 AI 干活，都从头叮嘱同一堆规矩了。</strong></p>

用 AI 写周报，每次都得提醒「先讲结果，区分测试通过和正式上线」。做界面设计，总要重复「别只写『请重试』，得区分网络超时和下单失败」。**JC Open Skills** 把这些工作中反复用到的方法、检查清单、研究依据和反例，打包成可以装进 **Codex、Claude Code 和 WorkBuddy** 的 AI 技能（Skill）。

这里是 **JC Skills 的公开精选版**，有 **29 个自研技能**和 **223 个精选收录技能**。装好以后，把材料和目标交给 AI，让它按技能里的方法干活、对照清单自查。

[为什么可信（元方法论）](#底层元方法论jc-find-standard-answer) · [一个例子看懂 8 大套装](#一个例子看懂-8-大套装) · [让 AI 安装](#让-ai-安装技能) · [单件工具](#单件工具) · [完整目录](GUIDE.md)

---

## 为什么这套 Skill 不是“野路子 Prompt”？

只写一句「请用专业的方式优化页面」，AI 很难知道该改哪里，你也很难判断它改得好不好。我做这个仓库时，给自己立了一条规矩。**每个自研技能都要有可靠的原始依据（书籍、研究或工程实践），也要能用具体案例验证。**

### 底层元方法论（`jc-find-standard-answer`）

[`jc-find-standard-answer`](jc-find-standard-answer/) 是我用来打磨其他技能的「元技能」。遇到棘手问题，我会先用它找到这个领域已有的解法，弄清它们各自适用的条件。

就拿「下单超时后，怎样避免买家重复下单」来说，从找解法到写成技能，我会分四步走。

1. **找理论，也找成功和失败案例。** 既看行业里做得好的产品，也找用了同样办法却没解决问题的案例。
2. **拆解极端条件。** 断网了怎么办？刷新了怎么办？重新打开页面呢？服务器已经创建订单，手机却没收到回复呢？
3. **把[证据分层](jc-company-research/references/evidence-layers.md)。** 分清亲眼看到的页面行为、对后台实现的推断和仍待确认的事。看见提交按钮变灰，还得查接口说明或测试记录，才能判断后台会不会拦截重复请求。
4. **把解法写成可检查的标准。** 把容易漏掉的情况写进测试用例，用 [`jc-skills-creator`](jc-skills-creator/) 对比直接提问、加一句提醒和加载技能三种做法的结果。

> 如果加一句提醒就能稳定解决问题，留着这句话就够了。换个场景又漏掉关键条件，才值得把判断方法和反例写进技能。

---

## 一个例子看懂 8 大套装

假设一位买家在手机上买鞋，提交订单后看到 **「请求超时，请重试」**。他照着提示又点了一次，结果**买了两双**。

遇到这个问题，按你要做的事选一套就行。

| 套装 | 解决什么问题 | 方法与参考 |
| :--- | :--- | :--- |
| **[产品体验套](#产品体验套完整演示)** | 改下单流程、提示语和按钮，写验收用例 | 《About Face 4》目标导向设计、《设计心理学》中的意符、Nielsen 可用性原则 |
| **[易读输出套](#易读输出套)** | 给同事发测试反馈、画清问题时序图 | 先说结论，再标明未知项，用 Mermaid 画图 |
| **[通俗讲解套](#通俗讲解套)** | 讲清为什么超时了却还生成了订单 | [布鲁纳的表征理论](jc-plain-explainer/references/learning-science-evidence.md)、原始日志对照 |
| **[学习套](#学习套)** | 学会排查此类故障，举一反三到其他场景 | [问题地图](jc-learning-map/references/map-patterns.md)、迁移练习 |
| **[调研套](#调研套)** | 整理访谈，看竞品怎么处理重复请求 | 证据分层、[`jc-find-standard-answer`](jc-find-standard-answer/) |
| **[工作套](#工作套)** | 写开发对接消息、方案对比、项目周报 | 区分已修复、测试通过和计划上线 |
| **[写作套](#写作套)** | 改界面文案、整理复盘笔记、拆成社媒短文 | 按页面任务写文案、[从长文提取选题](jc-daily-thought-social-publisher-v5/references/atomization-guide.md) |
| **[技能工程套](#技能工程套)** | 把漏测的场景写进团队可复用的技能 | 对照评测、多端同步、脱敏发布 |

---

### 产品体验套（完整演示）

把买家遇到的问题和页面原文直接丢给 AI。

> 我们的下单页一超时就提示「请求超时，请重试」。有时订单已经创建，手机却没收到结果，买家再点一次就会重复下单。请用产品体验套检查这段流程，写出新的提示和按钮文案，说明点了以后会发生什么，再给一个验收用例。

**加载套装后，AI 给出的方案应该包含这几项。**

* **从目标推流程。** 按 [《About Face 4》的目标导向设计](about-face-4/)，买家只想买一双鞋，再点之前最想知道的是「第一单成了没有」。如果[需求](shape-dev-requirements/)只写「提交后禁用按钮三秒」，三秒后网络还没恢复，他还是得猜。
* **区分「不知道结果」和「确认失败」。** 按[系统状态可见性](https://www.nngroup.com/articles/visibility-system-status/)原则，结果未知时提示「暂时无法确认下单结果」，按钮改成「查询这笔订单」。查到订单就打开详情，只有确认订单未创建且可以重试时，才让买家重新提交。
* **找出隐藏的缺口。** 手机连订单号都没收到，怎么查？顺着[需求问题树](shape-dev-requirements/references/requirement-question-tree.md)检查查询条件。例如，能否在提交前先生成请求编号，之后凭它查回这次提交的结果？
* **用设计预算和脚本自查。** Don Norman 在《设计心理学》里讲的[意符](jc-frontend-uiux/SKILL.md)，是让人知道哪里能点、点了会怎样的线索。对照 [Nielsen 可用性原则](https://www.nngroup.com/articles/ten-usability-heuristics/)，如果环形箭头让人分不清是查订单还是再买一双，就保留按钮文字。[设计界面](jc-frontend-uiux/)时先定好信息、层次和颜色预算，画完按[自查清单](jc-frontend-uiux/references/checklist.md)逐项删改，再用 [`color_audit.py`](jc-frontend-uiux/scripts/color_audit.py) 实测对比度。
* **给出可执行的验收用例。** 模拟服务器已建单、手机没收到回复的情况。网络恢复后，点「查询这笔订单」应查回原订单号，后台也应只有一笔订单。另测同一请求到达服务器两次时会不会重复建单。

<p align="center">
  <a href="https://assets.onlybuiltcounts.cn/jc/github/jc-open-skills/jc-contrast-65ac08222567.mp4"><img src="https://assets.onlybuiltcounts.cn/jc/github/jc-open-skills/jc-contrast-7c812d2eef74.webp" width="100%" alt="运行界面设计技能的颜色检查脚本，调整文字颜色并重新测量对比度"></a>
</p>

[观看 10 秒演示](https://assets.onlybuiltcounts.cn/jc/github/jc-open-skills/jc-contrast-65ac08222567.mp4) · [复现颜色检查](GUIDE.md#产品体验套) · [拆解参考页面](jc-design-teardown/) · [页面重设计](jc-frontend-workflow/)

<details>
<summary><b>展开看其余 7 个套装怎么处理同一个下单超时问题</b></summary>

#### 易读输出套

先用[简短的测试反馈](jc-no-ai-flavor-latest/)说清查到了什么、还缺什么证据。比如「这次复测只查到一笔订单。第二次点击有没有发出请求，还得看手机端记录」。再用 [Mermaid](jc-markdown-visual-writer-latest/) 画出点击、发请求、建单、收回复的时序图，缺记录处标为未知。

#### 通俗讲解套

把脱敏后的手机端记录和服务器日志交给 AI，[对照原始材料](jc-plain-explainer/references/artifact-first-understanding.md)在图上标出建单时刻和手机停止等待的时刻。让读者自己指出哪条记录证明订单已经生成，再[解释为什么超时和建单成功能同时发生](jc-plain-explainer/)。看不懂的地方在 [HTML 讲解页](jc-html-lecture/)里标出来，下次只补这段。

#### 学习套

用[学习地图](jc-learning-map/)把下单拆成几个环节，给故障分类。选中薄弱环节后用[专题学习](jc-learning/)读原始资料，再换题练习。比如发消息时断网了，怎么判断对方收到没有？

#### 调研套

把访谈[转成逐字稿](jc-audio-transcriber/)，找出买家第二次点击前看到的提示。做[公司调研](jc-company-research/)时，把竞品可见行为与后台推断分开记录。再用 [`jc-find-standard-answer`](jc-find-standard-answer/) 比较断网、刷新、重开页面后的处理方式。录音转写默认本地识别，见[环境要求](jc-audio-transcriber/SKILL.md)。

#### 工作套

给开发写[对接消息](jc-work-coordination/)时带上复现步骤，给负责人写[方案比较](jc-decision-grade/)时讲清只改提示语还会漏掉什么。根据[项目记录](jc-project-loop/)写[周报](jc-report/)时，记得保留「**计划**下周二上线」这样的关键状态词。

#### 写作套

用[界面文案](jc-site-copy/)写面向买家的提示，把改动依据整理成[复盘笔记](jc-knowledge-capture/)，从中[挑一个问题写成社媒短文](jc-daily-thought-social-publisher-v5/)，比如「买家照着提示操作，怎么就多买了一双鞋？」要沿用[个人写作风格](jc-voice/)时，用自己的文章替换本地 `references/` 里的脱敏样文。

#### 技能工程套

把这次漏测写成[测试用例](jc-skills-creator/references/evals.md)，对比直接提问、加一句提醒和加载技能的表现。用评测结果[改进技能](jc-skills-creator/)，再[同步到多个客户端](jc-skill-installer/)，检查隐私与许可后[公开发布](jc-skill-publisher/)。

</details>

---

<a name="安装"></a>

## 让 AI 安装技能

把这段话发给能在电脑上运行命令的 AI，例如 Codex、Claude Code 或 WorkBuddy。

```text
请从 https://github.com/yht-4403/jc-open-skills 安装「产品体验套」。
先读 README.md 和 GUIDE.md，按套装说明找到全部技能目录和依赖。
把每个技能的完整目录复制到当前客户端的 skills 目录，跳过已有的同名目录。
装好后告诉我装了哪些、怎么用、还需要配置哪些工具。
```

* 把「产品体验套」换成[技能目录](GUIDE.md)里的任意套装名，或单个技能目录名（如 `jc-find-standard-answer`、`jc-bookmarks`）。
* 安装**工作套**或**通俗讲解套**前，请先装**易读输出套**。
* 安装**全部自研技能**时，请指定「仓库根目录下所有以 `jc-` 开头的 29 个技能」。产品体验套还需另装 `about-face-4` 和 `shape-dev-requirements`。
* 手动安装时，把含 `SKILL.md` 的完整目录复制到对应位置。WorkBuddy 用 `~/.workbuddy/skills/`，Claude Code 用 `~/.claude/skills/`，Codex 用 `~/.codex/skills/`。

---

## 单件工具

* [整理浏览器收藏夹](jc-bookmarks/)
* [把日常英语做成词块卡片](jc-english-chunk-cards/)
* [制作品牌广告](jc-quiet-ad/)
* [编写客户使用指南](jc-client-howto-guide/)
* [拆解文章和课程中的概念](jc-concept-deconstruct/)
* [发布到飞书或腾讯文档](jc-rich-doc-publisher/)（需先配置飞书 CLI 或腾讯文档 MCP）

## 收录技能（223 个）

* [gingiris 增长实战手册](gingiris-skills/) · 61 个技能（用户访谈、内容增长、SEO、GEO、产品发布）
* [dbskill 内容方法论](dbskill/) · 35 个技能（内容创作、传播与拆解）
* [Matt Pocock 工程实践](mattpocock-skills/) · 41 个技能（TDD、代码评审、调试）
* 营销增长 · [定价策略](pricing-strategy/)、[SEO 检查](seo-audit/)
* 软件工程 · [整洁架构](clean-architecture/)、[Playwright 测试](playwright-skill/)
* 设计与动画 · [配色](better-colors/)、[界面评审](impeccable/)、[GSAP 动画](gsap-core/)
* [广智销售宇宙](guangzhi-b2b-sales/) · 商机跟进、销售通话复盘与场景话术（由 [炼技 SkillForge](multi-source-skill-forge/) 提炼，保留原文依据）

## 来源与许可

Matt Pocock 系列来自 `mattpocock/skills`，GSAP 系列由官方提供，部分社区技能原作者不详。本仓库采用 [MIT 许可证](LICENSE)，收录技能如附带单独许可，请一并查阅。[查看来源与许可说明](GUIDE.md#来源与许可)
