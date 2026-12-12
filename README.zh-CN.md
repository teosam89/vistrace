<p align="center">
  <img src="assets/logo.png" width="88" alt="Vistrace">
</p>

<h1 align="center">Vistrace</h1>

<p align="center">
  <b>把一个想法做成能用的软件，还能看着它一步步做出来。</b><br>
  在你自己电脑上运行的 AI 搭建工具：问清楚你要什么，订好计划，一步步做出来，<br>
  并把整个项目画成一张实时更新的架构图。
</p>

<p align="center">
  <a href="https://github.com/teosam89/vistrace/releases/latest"><img src="https://img.shields.io/github/v/release/teosam89/vistrace?label=%E4%B8%8B%E8%BD%BD&color=2563eb&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgM3YxMiIvPjxwYXRoIGQ9Ik02LjUgMTBsNS41IDUuNSA1LjUtNS41Ii8%2BPHBhdGggZD0iTTQgMTkuNWgxNiIvPjwvc3ZnPg%3D%3D" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20x64-1f2937?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHJlY3QgeD0iMiIgeT0iMiIgd2lkdGg9IjkuNSIgaGVpZ2h0PSI5LjUiLz48cmVjdCB4PSIxMi41IiB5PSIyIiB3aWR0aD0iOS41IiBoZWlnaHQ9IjkuNSIvPjxyZWN0IHg9IjIiIHk9IjEyLjUiIHdpZHRoPSI5LjUiIGhlaWdodD0iOS41Ii8%2BPHJlY3QgeD0iMTIuNSIgeT0iMTIuNSIgd2lkdGg9IjkuNSIgaGVpZ2h0PSI5LjUiLz48L3N2Zz4%3D" alt="Windows x64">
  <img src="https://img.shields.io/badge/Linux%20x64-preview-1f2937?logo=linux&logoColor=white" alt="Linux x64 preview">
</p>

<p align="center">
  <a href="https://vistrace.org"><b>官网 vistrace.org</b></a> · <a href="https://vistrace.org/download">下载</a>
</p>

<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b> · <a href="README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <img src="assets/demo.gif" width="920" alt="读书打卡小工具的架构图随着制作一块块亮起来，然后在做好的应用里看连续天数、热力图，再打一次卡">
</p>

> **当前状态：** 0.7.0 是当前版本。以 Windows 为主，另有 Linux 预览版。可以免费下载、免费使用；源代码不公开。

## 为什么是 Vistrace

AI 写代码很快，但你往往不知道它做了什么、为什么这么做、留下来安不安全。Vistrace 把整个过程摆在你眼前：

| | |
|---|---|
| **看得见** | 你的项目是一张由各个部分组成的实时地图，直接从代码读出来，不靠手画。计划中的部分先是虚线，做好一块就亮起一块。 |
| **你说了算** | 每一处修改都附一张大白话的说明卡片。你不点「采用」，就不会进你的项目；采用之后也能撤销。 |
| **用你自己的方式跑** | 用你已经在付费的订阅，或者 API key，每个角色还能用不同的引擎。 |
| **留在本机** | 在你自己的电脑上运行，不上报任何数据，key 存在系统的凭据管理器里。 |

<p align="center">
  <img src="assets/hero.zh-CN.png" width="920" alt="Vistrace 里一个项目的架构图，每个部分都已建成">
</p>

## 你能做什么

写下你的想法，Vistrace 会先弄清你想做哪一类东西，再提问、做计划，用一个一开始就能跑的起步模板往下做。想法不够清楚时，它会先问一个问题：「你最后想拿到的是？」

| 类型 | 是什么 |
|---|---|
| **网站和网页** | 给访客看东西，或者收集他们回答的网站。 |
| **小工具和应用** | 在浏览器里用、能把数据存下来的东西。 |
| **小游戏** | 不用安装，打开网页，几分钟玩一局。 |
| **网店** | 展示商品、接收订单、收款的网上商店。 |
| **硬件设备** | 一个收集读数的小设备，加一个看读数的页面。 |
| **视频** | 用代码做的影片、MV、发布宣传片或讲解视频。 |

**起步模板。** 每个模板都是一个测试过的小项目，第一天就能打开，后面的步骤再把它做成你的。

| 模板 | 一句话 | 风格 |
|---|---|---|
| 简单的网站 | 首页、关于页、菜单或价目表，什么都不存。 | |
| 带后台的网站 | 还能保存预约、订单、报名或留言的网站。 | |
| 内容网站 | 个人主页、博客、作品集或活动页。领域包：活动页、作品集。 | 编辑部、展柜、海报 |
| 应用 / 工具 | 记录工具、计算器、计划表或小工具，数据留在项目里。领域包：小生意、记账理财、健康、学习。 | 软糖日常、暗夜精密 |
| 表单收集 | 报名、问卷、回执或投票，有结果页，可导出 CSV。 | 文档式、一屏一问、活动报名卡 |
| AI 应用 | 替你去问 AI 模型的小应用；你借给它密钥之前，它用示例回答。 | 安静纸页、深夜专注 |
| 数据看板 | 把你自己的 CSV 文件变成关键数字、图表、筛选和表格。 | 纸质账本、夜间控制台 |
| 小游戏 | 在浏览器里玩的小游戏，有得分和最高分。 | 萤湖夜航（2D）、试车台（3D）、纸谷飞行（2.5D） |
| 温湿度传感器 | ESP32 固件、MQTT 消息服务、小后端和仪表盘；自带模拟传感器，没有硬件也能跑。 | |
| 用代码做的影片 | 预告片、产品演示或故事片，每个镜头一个文件夹。 | |
| 用代码做的发布宣传片 | 10 到 30 秒的产品或品牌宣传片，有动态文字和结尾卡。 | 色块海报、极简高级 |
| 用代码做的 MV | 卡着歌曲自己的节拍剪的音乐视频或歌词视频。 | 海报字、墨与纸、夜色电影、撞色卡点 |
| 用代码做的讲解视频 | 分章节的动画讲解，一张图表随讲解变换状态。 | 纸上图解、深色线路图 |

**风格**是某个模板的一种外观。你也可以让 AI 根据文字、一张图片或一个链接做一个自定义风格，存进「我的风格」，以后的项目也能用。

**动效。** 每个网页模板一开始就有真正的动效：首屏有开场，有滚动叙事或屏与屏之间的转场，还有鼠标悬停和按下的反馈。
- **分镜**是网页项目的第一步，画出每一屏，以及每一屏怎样变成下一屏。你采用之前什么都不会做，想改可以先让它重画。
- **动效步骤**随后把每一块动效做出来，默认用你的引擎能跑的最强模型（可以关掉）。
- **27 种版式**决定页面怎么排、文字怎么动，从一个巨大的字到报纸头版都有。你点一个才会生效。
- **动效检查**会在截图用的浏览器里打开页面、滚动、按下。步骤只在基本项出问题时才算失败：动效库能加载、页面没有报错、页面不是空白、分镜里的元素都在、动画确实让东西动了起来；其余只作为提示写在变更卡片上。
- 网页项目可以用 GSAP、three.js、Lenis 等常见的库，每个都是检查过的确定版本。

**视频。** 视频项目是用代码做出来的。做好之后，点「做成视频文件」，就会在你自己的电脑上把影片做成 MP4，随时可以停止。它需要的截图浏览器只在你同意后下载一次。

## 用 Vistrace 做出来的

下面每一件作品，都是从一段写下来的想法开始，用 Vistrace 一步步真实跑出来的。引号里是每个项目计划中记下的目标，里面的示例数据全部是虚构的。每个 GIF 都是从作品自己的循环录像里截的几秒；画面里的名字和文字是作品自己的。

### 网站

<p align="center">
  <img src="assets/made/festival.gif" width="30%" alt="潮汐电子音乐节">
  <img src="assets/made/watch.gif" width="30%" alt="ORBIT 智能手表">
  <img src="assets/made/coffee.gif" width="30%" alt="山野咖啡">
  <img src="assets/made/portfolio.gif" width="30%" alt="林夏 · 平面设计师">
  <img src="assets/made/finance.gif" width="30%" alt="余白 个人财务仪表盘">
  <img src="assets/made/sensor.gif" width="30%" alt="栖 · 智能家居面板">
</p>

- **潮汐电子音乐节** — 内容网站 · 海报 — 「做一个活动网页：6 个场景的竖向滚动叙事，一片用代码画出的 3D 海浪贯穿全页」
- **ORBIT 智能手表** — 简单的网站 — 「一款叫 ORBIT 的高端智能手表的发布网页」
- **山野咖啡** — 简单的网站 — 「为虚构的精品咖啡品牌做一个只有一页的品牌官网，更像一件动效作品：开场动画、随滚动推进的叙事场景、跟着鼠标走的光影和粒子效果」
- **林夏 · 平面设计师** — 内容网站 · 编辑部 — 「虚构的独立视觉设计师的单页滚动叙事作品集，重点是三维卡片叙事和滚动动效」
- **余白 个人财务仪表盘** — 内容网站 · 编辑部 — 「一张 three.js 玻璃银行卡在固定的 3D 舞台里，随竖向滚动依次变出余额、本月支出、分类、预算、储蓄目标和账单」
- **栖 · 智能家居面板** — 内容网站 · 展柜 — 「一个全屋传感器看板网页，只做网页，用演示数据，不接真实设备」

### 网店

<p align="center">
  <img src="assets/made/sneaker.gif" width="30%" alt="鞋柜 SNKR">
  <img src="assets/made/flower.gif" width="30%" alt="花间集 Bloom Studio">
</p>

- **鞋柜 SNKR** — 带后台的网站 — 「一家卖全新正品潮牌球鞋的网店，重点是炫彩的动效和交互体验；客人选鞋选码提交订单，店主再联系收款发货」
- **花间集 Bloom Studio** — 内容网站 · 展柜 — 「一个只在浏览器里展示的花店网站作品，靠开场动画、3D 花束、滚动叙事和丰富的微交互打动观众；网店和库存后台都只是用假数据做的视觉演示」

### 小游戏

<p align="center">
  <img src="assets/made/runner.gif" width="30%" alt="落日公路">
  <img src="assets/made/td.gif" width="30%" alt="纸谷守卫">
  <img src="assets/made/rhythm.gif" width="30%" alt="节拍灯塔">
</p>

- **落日公路** — 小游戏 · 试车台（3D） — 「一个 3D 赛车跑酷网页小游戏」
- **纸谷守卫** — 小游戏 · 纸谷飞行（2.5D） — 「一个 2.5D 纸艺风格的塔防网页小游戏」
- **节拍灯塔** — 小游戏 · 萤湖夜航（2D） — 「一个节奏音游网页小游戏」

### 视频

<p align="center">
  <img src="assets/made/promo-film.gif" width="30%" alt="ORBIT 宣传短片">
  <img src="assets/made/dataviz-film.gif" width="30%" alt="海边小城的一年">
</p>

- **ORBIT 宣传短片** — 用代码做的发布宣传片 · 极简高级 — 「ORBIT 智能手表的产品宣传短片，20 到 30 秒」
- **海边小城的一年** — 用代码做的讲解视频 · 纸上图解 — 「一部 30 秒、无声的横屏数据动画：虚构海边小城从一月到十二月的气温、游客和用电，以大号数字和中文字体排版为主，浅色、只有一个强调色」

到 [vistrace.org 的作品墙](https://vistrace.org/#made)看它们完整地动起来。

## 架构

<p align="center">
  <img src="assets/architecture.zh-CN.svg" width="920" alt="左右对比。普通做法：你直接给 AI agent 写提示词，中间什么都没有，代码边做边被直接改。用 Vistrace：你只说想法、最后点采用；Vistrace 在你自己的电脑上问到清楚为止、拆成小步骤、每一步在独立副本里做、自动检查并由另一个 AI 把关、用大白话的变更卡片说明、还有实时架构图和花费上限；写代码的还是同样的 AI agent；你的代码只有你点采用才会改。">
</p>

**和 Claude Code、Codex、OpenCode 这些比，有什么不一样？** 它们和 Vistrace 不是二选一：Claude Code 和 Codex 就是 Vistrace 里真正动手写代码的执行者，Vistrace 补的是它们周围那一层。

<p align="center">
  <img src="assets/comparison.zh-CN.svg" width="920" alt="对比表：Claude Code、Codex、OpenCode、Kiro、Hermes Agent、WorkBuddy 和 Vistrace，分六行比较：是什么、动手之前、改动落在哪、自动检查和审查、你看到什么、用你现有的订阅。Vistrace 是本地应用，调度你已有的编程 agent；需求挖掘问清楚，规划者拆成小步骤；每一步在独立的 git 副本里，你点采用才进项目；每一步自动检查并由独立的评估者审查；你看到大白话的变更卡片和从代码读出来的架构图；直接驱动你已装好的 Claude Code 和 Codex。">
</p>

— 表示我们读过的官方资料（2026 年 12 月）里没有写到，不代表没有这个功能。

## 怎么运作

<p align="center">
  <img src="assets/how-it-works.zh-CN.svg" width="920" alt="Vistrace 怎么运作：你写下想法，需求挖掘分几轮提问，规划者拆成步骤，执行者逐步制作并经过自动检查和评估者把关，你从变更卡片采用每个改动">
</p>

1. **在首页写下你的想法**，用你自己的话就行。Vistrace 会弄清它是哪一类项目：网站、应用、游戏、网店、设备还是视频。
2. **回答几轮问题。** 需求挖掘把你的回答整理成计划，并指出你没想到的地方和互相矛盾的地方。
3. **勾选要做的步骤。** 规划者把计划拆成一个接一个的小步骤。
4. **看着它做。** 每一步都在一份独立的项目副本里做；做完自动检查，再由评估者对照你的要求把关。
5. **采用，或者不要。** 每一步都有一张大白话的变更卡片。采用后架构图上对应的部分就会亮起；改了主意可以撤销。

<p align="center">
  <img src="assets/dig.zh-CN.png" width="360" alt="需求挖掘用大白话问你问题，用的是你写想法时的语言">
  &nbsp;
  <img src="assets/change-card.zh-CN.png" width="360" alt="变更卡片：这一步改了什么、要注意什么，都是大白话">
</p>

**然后一直改下去。** 项目按带编号的迭代往前走：第一次做出来是迭代 1，之后每一轮修改是下一次。顶栏的铅笔可以用一句话记下一个想法或一个问题（想法箱），开始下一次迭代时由你挑要带进去的。一次迭代结束后，Vistrace 会写下大白话的说明；整次迭代也可以撤销。

整个工作流、每个角色、每条安全规则，在应用里的 **设置 › 工作流** 都画得清清楚楚。

## 用 Vistrace 做的：刷一刷

<p align="center">
  <img src="assets/app-feed.png" width="30%" alt="视频流：一屏一条视频，右侧是点赞、评论和分享">
  <img src="assets/app-comments.png" width="30%" alt="评论抽屉">
  <img src="assets/app-profile.png" width="30%" alt="作者主页和作品网格">
</p>

「刷一刷」是一个仿短视频的网页应用，从一句话开始，全程用 Vistrace 做出来：

> 刷一刷：一个仿短视频应用，可以上下滑着看视频、点赞、评论、看作者主页；视频是我自己的作品，我会放在 media 文件夹里

- **需求挖掘**问了两轮，把 24 个决定写进计划。
- **规划者**把计划拆成 3 个阶段、7 个部分。本页最上面的动图回放的就是它们一块块做出来的过程。
- **14 个步骤**做完、检查过、被采用，每一步都有自己的变更卡片：
  - 前七步做出视频清单、视频流、作者名和文案、右侧按钮列、评论抽屉、作者主页和底部导航；
  - 后七步统一成深色外观，让横屏视频在竖屏里完整显示，在电脑上显示成居中的手机宽度，加上示范评论，换掉起步模板留下的文字，让作者主页最后一排作品不被底部导航挡住，并给新加的作品写上评论；
  - 另有一步没通过项目自己的测试，没有进入项目。
- **一共用了大约 380 次 AI 回复**，用的是 Claude 订阅额度。
- **手工做的**只有一件事：管理视频片段（分两批放进 12 段）和一份写着标题、文案和点赞数的简短清单。所有页面和每一行代码都来自 Vistrace 的步骤。

视频片段都是作者自己的短片作品。「刷一刷」是一个短视频类的原创示范，与任何平台无关。

## 功能

- **从想法开始的首页**：一句话或一个示例想法就能开始；能接着上次的做，也能看到哪些事在等你。
- **实时架构图**：从你的代码读出来（package.json、Docker Compose、PlatformIO 等），时间线能回放架构是怎么一步步长出来的。每条线都用大白话写明两个部分的关系，比如「读写数据」；需要你处理的部分，以及上次来过之后有变化的部分，都有标记。
- **第一天就能跑的起步模板**：网站、应用、表单、AI 应用、数据看板、小游戏、物联网传感器和四种视频，每个都有自己的风格，见上面的「你能做什么」。物联网模板自带模拟传感器，不用任何硬件就能看到实时仪表板。
- **先让你过目的动效**：分镜步骤、动效步骤和动效检查，另有 27 种版式可选。
- **迭代和想法箱**：项目按带编号的迭代一直改下去，改了主意可以撤销整次迭代。
- **视频一键做成 MP4**：在「做好了！」卡片上点一下，在你自己的电脑上完成。
- **每个角色用任何引擎**：需求挖掘、规划者、执行者、评估者、总结者、复盘，各自选引擎、模型和思考程度。可选的模型都来自各家官方接口。
- **每一步都要你点头**：变更卡片、需要时看改动对比、撤销，每一步都有记录。
- **花费由你控制**：
  - 每个订阅都有每天的上限：Claude 按 AI 回复的轮数算，Codex 按调用次数算；
  - 付费 API 有单个任务和每天的上限；
  - 每次调用开始前都会先检查上限。
- **看得见的工作流**：内置工作流的整张图：每个角色读什么、交出什么，哪些保护永远关不掉。
- **可以关掉的可选角色**：评估者、总结者和复盘可以关掉，对所有项目或只对一个项目都行；新手模式下只能关复盘。固定保护一直开着。
- **自定义角色**：从角色库一键加上安全审查员、测试建议、文档补全等角色，或者自己写。
  - 审查型角色可以把一步打回去，建议型只提意见；
  - 补做型可以在这一步自己的范围内改文件，只在开发者项目里开放；
  - 加之前可以先拿过去的任务试一下。
- **三种语言**：简体中文、繁体中文、English，内置使用说明。

<p align="center">
  <img src="assets/workflow.zh-CN.png" width="920" alt="设置 › 工作流：五个阶段、每个阶段谁做什么，以及固定保护">
</p>

## 引擎

| 引擎 | 怎么付费 | 说明 |
|---|---|---|
| Claude Code | 你的 Claude 订阅 | 在 Claude Code 里登录一次就行；可选的模型和思考程度会自动列出。 |
| Codex | 你的 ChatGPT 订阅 | Codex 桌面应用或命令行都可以；用一次性的设备码登录。 |
| OpenAI API | API key，按 token 计费 | 价格已预先填好，可以自己改。 |
| DeepSeek、Kimi 等兼容接口 | API key，按 token 计费 | 走 Vistrace 自己的执行循环。 |

可以混着用，比如用一种引擎做计划、另一种动手做、第三种来审查。

## 安装

1. 从 [Releases](https://github.com/teosam89/vistrace/releases/latest) **下载** `Vistrace-Setup-<版本>.exe`。

2. **双击打开。** Windows 可能会弹出蓝色的「Windows 已保护你的电脑」，这是因为 Vistrace 还是新软件，还没有做代码签名。点 **更多信息**，再点 **仍要运行**。

<p align="center">
  <img src="assets/install/smartscreen-1.zh-CN.png" width="400" alt="Windows 已保护你的电脑：点「更多信息」">
  <img src="assets/install/smartscreen-2.zh-CN.png" width="400" alt="再点「仍要运行」">
</p>

3. **安装。** 勾选 **我已阅读并同意《Vistrace 许可协议》**，再点 **安装**。它只装在你自己的 Windows 账户里，不需要管理员权限，会在桌面放一个图标。

<p align="center">
  <img src="assets/install/installer-ready.zh-CN.png" width="520" alt="勾选同意许可协议，再点安装">
</p>

4. **设置。** 第一次打开 Vistrace 时，会有一个简短的向导带你设置：
   - 选语言；
   - 选要用的 AI。选 Claude 订阅或 ChatGPT 订阅时，如果电脑上还没装对应的程序，Vistrace 会帮你装好并登录。也可以直接粘贴一个 API key，比如 DeepSeek 或 Kimi；
   - 选项目放在哪里。

<p align="center">
  <img src="assets/install/wizard-choose-ai.zh-CN.png" width="400" alt="选一个 AI 来帮你做">
  <img src="assets/install/wizard-claude-ready.zh-CN.png" width="400" alt="Claude Code 已装好并登录">
</p>

5. **写下你的想法。** 就这样。

**平时**双击桌面上的 Vistrace 图标就能打开。运行时，时钟旁边会有一只猫头鹰，右键点它可以打开或退出 Vistrace。

**更新：** 有新版本时，侧栏底部会提示。点 **下载并安装**，Vistrace 会自己更新、重新打开，你的项目、设置和 key 都不会动。有步骤正在进行时，它不会更新。不想让它检查，可以在 **设置 › 关于** 里关掉。

<p align="center">
  <img src="assets/install/update-dialog.zh-CN.png" width="640" alt="有新版本：下载并安装">
</p>

**卸载：** 打开 Windows **设置 › 应用 › 已安装的应用 › Vistrace**，点卸载。你的项目和设置都会保留。

**需要：**
- Windows 10 或 11（x64），而且是只有你自己用的电脑（几个 Windows 账户共用的电脑暂时还不适用）；
- 下面任选一个：Claude 订阅、ChatGPT 订阅，或者一个 API key。

其他东西，包括 Git 和 Node.js，安装包里都带了。

<details>
<summary>想用免安装的便携版？</summary>

改下载 `vistrace-win-x64-<版本>.zip`，解压到任意位置，双击 **Start Vistrace** 就能打开，双击 **Stop Vistrace** 停止。便携版不会检查更新：要更新时，先停止它，再替换整个文件夹。你的项目和设置都会保留。

</details>

<details>
<summary>Linux（预览版）</summary>

从 [Releases](https://github.com/teosam89/vistrace/releases/latest) 下载 `vistrace-linux-x64-<版本号>.tar.gz`，解压到你自己的文件夹，在里面运行 `./start-vistrace.sh`；`./stop-vistrace.sh` 停止。它会像 Windows 版一样在应用内自动更新。要删除，在终端里运行 `./vistrace uninstall`。

需要：64 位 Linux，glibc 2.28 或更新（Ubuntu 20.04、Debian 10 及更新），并装好 `git`。key 存在系统钥匙串（GNOME Keyring 或 KWallet）里；没有钥匙串时，可以用环境变量设置 key。暂时没有托盘图标和桌面通知。已在 WSL 和 Debian 10 上测过，还没在真正的 Linux 桌面上试过。

</details>

## 隐私与安全

- **只在本机：** 应用运行在 `127.0.0.1`，不会暴露给你的网络。
- **不会多发任何数据出去：** 只有你选的引擎的模型调用、需求挖掘的联网查资料、给它新建的项目安装依赖，你自己发起的登录，以及安装版每天一次的匿名新版本检查（可以关掉）。没有数据上报，也没有统计分析。
- **key** 存在 Windows 凭据管理器里（Linux 上是系统钥匙串），从不写进文件。
- **更新都有签名：** 每次更新都经过签名，签名或文件对不上的更新，Vistrace 一律拒绝。
- **相互隔离：** 每一步都在自己的项目副本里做，只能改自己那部分文件，碰不到项目的 git 历史；超出范围的修改会被改回去。
- **绝不烧录硬件：** 物联网项目一直用模拟传感器，直到你自己去烧录设备。

## 常见问题

**为什么 Windows 说「已保护你的电脑」？**
Vistrace 还是新软件，还没有做代码签名，所以 Windows SmartScreen 不认识它。点 **更多信息**，再点 **仍要运行** 就行。安装包请只从本页的 Releases 下载。

**Vistrace 开源吗？**
不开源。可以免费下载、免费使用，但源代码不公开。下载包里附有它用到的开源组件的许可证。

**要花钱吗？**
Vistrace 本身免费。AI 做事用的是你自己的订阅或 API 账号。

**我的代码会离开我的电脑吗？**
只有你选的引擎做事需要的那部分，和你直接用那个引擎是一样的。

**有 macOS 或 Linux 版吗？**
Linux 有预览版，见「安装」里的「Linux（预览版）」。macOS 在计划中。

**不会编程能用吗？**
能，它就是为这样的人设计的。开发者可以打开开发者模式，看到更多细节、做更多控制。

## 反馈

发现 bug 或有想法？请开一个 [issue](https://github.com/teosam89/vistrace/issues)，写上你的 Vistrace 版本号（在设置里能看到），以及你原本期待发生什么。

## 许可

Vistrace 可以免费用于个人和商业用途，但不得再分发、转售或反向工程。完整条款见 [LICENSE](LICENSE.md)；下载包里的 `THIRD-PARTY-LICENSES.txt` 列出了它包含的开源组件。

「刷一刷」示范里的视频片段版权归 小政zzzzz 所有。

<p align="center">由 <b>小政zzzzz</b> 制作</p>

<p align="center">
  <a href="https://star-history.com/#teosam89/vistrace&Date"><img src="https://api.star-history.com/svg?repos=teosam89/vistrace&type=Date" width="560" alt="Star 历史"></a>
</p>
