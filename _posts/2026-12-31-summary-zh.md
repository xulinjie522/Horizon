---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 37 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Ladybird 独立浏览器引擎发布 Windows Alpha 版](#item-tech-news-1) ⭐️ 8.0/10
2. [终端模拟器可被转义序列指纹识别](#item-tech-news-2) ⭐️ 8.0/10
3. [glibc 曝出旧本地提权漏洞，据称可改语言设置取得 root](#item-tech-news-3) ⭐️ 8.0/10
4. [深入解析 USB-C 与 Power Delivery 兼容性陷阱](#item-tech-news-4) ⭐️ 7.0/10
5. [阿里发布 Qwen-Audio-4 系列，TTS 登两项榜首](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](#item-tech-news-7) ⭐️ 7.0/10
8. [中国 L2 组合驾驶辅助首个强制性国标将于 2027 年实施](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：多数官员预计还需进一步加息](#item-finance-news-1) ⭐️ 8.0/10
2. [市场监管总局发布外卖平台补贴规范十条](#item-finance-news-2) ⭐️ 8.0/10
3. [甲骨文拟借至多 157 亿美元购买 OpenAI 定制芯片](#item-finance-news-3) ⭐️ 7.0/10
4. [工信部与市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 独立浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

独立浏览器引擎 Ladybird 已发布 Windows 平台的 alpha 版，使 Windows 用户能够试用这一从零开发的非 Chromium 引擎。该版本仍处于早期测试阶段，现有材料没有给出具体版本号、系统要求或稳定版时间表。讨论主要围绕其在嵌入场景中的潜力，以及性能、内存占用和扩展兼容性等实际体验。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零独立开发的浏览器引擎，不基于 Blink、WebKit 或 Gecko，而是自行实现 HTML 解析、CSS、布局、JavaScript 和 WebAssembly 等核心部件，并依赖 HarfBuzz、Skia、ffmpeg、SQLite 等外部组件。据 Horizon 11 月 24 日的日报，Ladybird 当时发布了首个 alpha，提供无需用户自行编译的 macOS 和 Linux 安装包；此次 Windows alpha 是在此前平台支持基础上的扩展。

**「影响」** 对需要替代 Chromium 渲染栈的开发者来说，Windows alpha 提供了一个新的可测试选项，社区中已有人将其嵌入终端图形框架；但 alpha 定位意味着当前更适合评估和试验，而非作为生产环境的稳定依赖。

**「社区讨论」** 有评论者认为 Ladybird 是首个适合嵌入的非 Chromium 引擎，理由是性能、小运行时、API 和许可证，并称已把它用作终端图形框架的渲染后端。另有用户在 macOS 上报告，部分高强度 canvas 绘制和 WASM 乐器场景比 Chrome 慢，后者延迟约多 50–100 ms；还有用户报告打开五六个重站点时内存约 1.5 GB，关闭后快速回落。这些均属个人测试与主观评价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/alpha/">2026-11-24 — Ladybird browser engine reaches alpha with macOS and Linux builds</a></li>

</ul>
</details>

**标签**: `#browser engine`, `#open source`, `#Windows`, `#Ladybird`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [终端模拟器可被转义序列指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

一段会议演讲视频探讨了终端模拟器在接收数千字节精心构造的转义序列后可能泄露哪些信息，以及其处理转义序列和其他可观察行为如何被用于指纹识别。演讲还讨论了相关的隐私与安全影响，但现有材料未提供具体涉及的终端版本、检测准确率或公开代码等细节。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常支持一组用于控制颜色、光标位置等行为的转义序列，相关标准包括 ECMA-48、ANSI X3.64 和 ISO/IEC 6429。已有工具会通过查询终端的类型、尺寸和能力来识别终端并生成兼容的 terminfo 条目，例如 ttyscan。

**「社区讨论」** 有开发者表示自己已研究该问题多年，称可通过独特的 Unicode 字符宽度测量识别不自报身份的终端，而且光标位置报告（CPR）的自动响应时延是很好的识别指标；另有评论者认为自动探测终端能力的启发式方法并不可靠，属于不必要的隐私侵入，主张直接询问用户看到或希望看到什么。还有评论者称赞演示中的“client leak”部分，并询问指纹识别代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terminal_emulator">Terminal emulator - Wikipedia</a></li>
<li><a href="https://github.com/jquast/ttyscan">GitHub - jquast/ttyscan: Queries a terminal emulator for its ...</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape sequences`

---

<a id="item-tech-news-3"></a>
### [glibc 曝出旧本地提权漏洞，据称可改语言设置取得 root](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 8.0/10

据 sysxplore 转述，Linux 基础库 glibc 中存在一个据称潜伏 26 年的本地权限提升漏洞：普通用户可更改语言设置，借 UTF-7 字符集相关的报错信息处理以 root 权限写内存，从而无需密码取得 root。该说法称，Wakefield 的 AI 智能体在测试德语报错信息时发现了此问题，并在 Ubuntu、Debian、Fedora 等发行版上成功提权，编写利用程序的成本仅为“几分钱”。相关漏洞据称已于 12 月 8 日修复，未更新系统者应立即更新；但该帖未提供 CVE 编号、厂商公告或补丁链接，具体影响范围尚无法独立核实。

telegram · zaihuapd · 12月30日 05:37

**「背景」** 公开报道将该漏洞追踪为 CVE-2026-136270。其根源可追溯到 2000 年 11 月发布的 glibc 2.2，该版本加入了 UTF-7 字符编码支持，这一支持此后长期存在。

**「影响与处置」** 该问题已编号为 CVE-2026-136270：glibc 2.2 至 2.44 未对 OUTPUT\_CHARSET 环境变量做清理，并将其传入 AT\_SECURE 程序，因此能控制语言/字符集设置的本地普通用户可能借此提权。管理员应依据发行版安全公告升级 glibc，而不是只比对版本号——RHEL 8、Debian 11 等旧版本通过向后移植带入了攻击所依赖的 glibc 2.32、2.33 代码，测试中所有仍受支持的发行版都受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.neowin.net/news/a-26-year-old-linux-flaw-lets-attackers-gain-root-access-without-a-password/">A 26 - year -old Linux flaw lets attackers gain root access... - Neowin</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://ubuntu.com/security/CVE-2026-136270">CVE- 2026 -136270 | Ubuntu</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#AI-assisted security research`, `#patch management`

---

<a id="item-tech-news-4"></a>
### [深入解析 USB-C 与 Power Delivery 兼容性陷阱](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇技术长文梳理了 USB-C 与 Power Delivery 在现实使用中的兼容性细节，包括不合规充电器、线缆能力识别以及供电重新协商。文章将这些机制与日常充电和设备供电故障联系起来，属于解释性分析，并未发布新标准或新产品。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 充电并非接上线就会供电：充电器会先在 CC 引脚上检测设备的 5.1 kΩ 下拉电阻，确认连接后才开启供电，随后再协商电压和电流。多口充电器的功率分配则是动态的：插入或拔出设备会触发端口重新协商，其他端口可能短暂断电或重新分配功率。

**「实际影响」** 希望统一使用 USB-C 线缆的用户不能假定所有 USB-C 设备都能与合规 PD 充电器正常配合；评论建议保留一条 USB-A 转 USB-C 短线作为兼容手段，并使用工具确认线缆能力。

**「社区讨论」** 有评论者指出，一些廉价 USB-C 设备无法由合规 PD 充电器充电，问题涉及两个电阻，并建议用 USB-A 转 USB-C 线绕过。另有评论者推荐用于识别线缆能力的 macOS 工具 whatcable 和 Linux 项目 usbeehive/usbee，并分享了多口 Anker 240W 充电器在拔掉 MacBook 后重新协商所有端口、导致 HomePod mini 重启的经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/dibyaprakash_pradhan/your-usb-c-board-gets-no-power-from-a-c-to-c-cable-its-two-51-ko-resistors-156m">Your USB - C Board Gets No Power From... - DEV Community</a></li>
<li><a href="https://plugable.com/blogs/news/understanding-usb-c-charging-issues">Why Some USB - C Cables Won&#x27;t Charge Your Device (and the Fix)</a></li>
<li><a href="https://www.vecosys.com/usb-c-charger-wrong-wattage-fix/">USB - C Charger Wrong Wattage? Fix PPS, Cables, Port Sharing</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#power-delivery`, `#hardware-standards`, `#compatibility`, `#technical-explainer`

---

<a id="item-tech-news-5"></a>
### [阿里发布 Qwen-Audio-4 系列，TTS 登两项榜首](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

阿里巴巴于 12 月 30 日发布 Qwen-Audio-4 系列语音模型，涵盖实时交互（Live）、语音合成（TTS）和语音识别（ASR），并称部分后训练在自研平头哥真武 810 芯片上完成。公司宣称 TTS 模型在 Artificial Analysis 的语音合成和声音复刻两项榜单排名全球第一，支持 138 种语言和 24 种方言，中文错误率为 2.16%。三款模型已通过千问 AI 平台开放 API，其中 Live 价格低至每分钟 0.18 元；上述排名和指标均为阿里方面公布，尚未见到独立验证。

telegram · zaihuapd · 12月30日 07:04

**「背景」** 在 Qwen-Audio-4 之前，千问语音合成已有前代模型被下游使用：据 Horizon 11 月 27 日日报，开源项目 Libra-TTS 以 Qwen TTS-1.7B 为基础模型，经 SVD 压缩至 0.3B 参数并针对 16 种语言做后训练，面向端侧推理。此次发布的 Qwen-Audio-4 系列是在该前代模型之后推出的新一代产品线。

**「选型应以自有数据复核榜单优势」** 对开发者而言，三款模型已通过千问 AI 平台提供 API，Live 每分钟低至 0.18 元，可直接接入并按实际业务场景验证；但 Artificial Analysis 的语音合成与声音复刻两项第一分别来自 Speech Arena 盲测用户投票的 Elo 排名和盲测偏好，属于主观偏好结果，且第三方汇总称目前仅该榜投票量足够、与紧随其后的模型差距很小，因此选型时仍需用自有语料和方言场景复测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://i.redd.it/b676zb44zv3i1.png">2026-11-27 — Libra-TTS compresses Qwen-based speech model to 0.3B for 16 languages</a></li>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice">Text to Speech Leaderboard - Top AI Speech Models ...</a></li>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice">Controlled Voice Leaderboard - Top AI Voice Cloning Models ...</a></li>
<li><a href="https://www.benchleader.com/leaderboards/text-to-speech">Text-to-Speech Leaderboard (Dec 2026) | BenchLeader</a></li>

</ul>
</details>

**标签**: `#text-to-speech`, `#speech recognition`, `#multimodal AI`, `#AI chips`, `#Qwen`

---

<a id="item-tech-news-6"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型，支持文生图、图生图和多轮编辑。官方称，该模型经过 100 轮以上编辑后仍能保持像素级一致，可参考最多 10 张图片，并能原生输出 RGBA 透明图像、支持数十种语言的文字渲染。价格按张计算：输入每张 0.008 美元，1K 与 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。该帖未提供基准测试、架构细节或访问入口，因此上述能力均为官方说法。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 阿里云文档将 Qwen-Image-3.5 描述为把图像生成与编辑合一的统一模型，并称与前代相比推理明显更快、视觉一致性有所提升。这一代产品延续了单次请求最多使用 10 张参考图的能力，而本次发布进一步公布了多轮编辑一致性与按图计费信息。

**「影响」** 需要透明素材的设计团队可直接获得 RGBA 输出，从而减少后期抠图工作；按张计价也让批量生成成本更容易估算，但 2K 输出的单价是 1K 的两倍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen-image-3.5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**标签**: `#image-generation`, `#Qwen`, `#generative-ai`, `#model-release`, `#multimodal`

---

<a id="item-tech-news-7"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米宣布推出具身模型 Xiaomi-Robotics-2，并称其是国内首个“真实场景开箱即用”的具身模型。小米称，该模型在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率。在小米汽车工厂的拆料箱工位，该模型驱动两台机器人连续自主作业 20 小时，共折叠 3,294 个料箱；小米还表示，使用上一代五分之一的微调数据即可达到其全量数据下的表现。上述结果均为小米单方面公布，尚无独立验证或技术细节；小米计划后续开源该模型并提供 API 服务。

telegram · zaihuapd · 12月30日 11:40

**「此前进展」** Horizon 12 月 3 日日报曾报道，小米发布多视角生成与编辑模型 Xiaomi-Robotics-U1，并称用其生成的数据训练 Xiaomi-Robotics-1 后，可在每项任务仅有少量真实示范时把平均成功率从 11.1% 提升至 82.2%（小米自报、自建评测集）。更早前，小米已开源首代具身基座模型 Xiaomi-Robotics-1，其预训练使用约 10 万小时 UMI 轨迹；此次 Robotics-2 则转向真实工厂场景的连续自主作业，并声称用上一代五分之一的微调数据即可达到其全量数据表现。

**「对开发者的影响」** 对机器人开发者而言，若小米落实开源模型与 API 服务计划，可能以更少的微调数据适配新任务；但小米称五分之一微调数据即可达到上一代全量数据表现，这一结论仍来自厂商自述。当前尚未公布开源许可证、API 接入时间或硬件要求，因此还不能视为已经可用的开发资源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://card.weibo.com/article/m/show/id/2309405371737000247323">2026-12-03 — 小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1</a></li>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://www.zhixungeo.com/reports/xiaomi-robotics-1-open-source/">小 米 具 身 基座 模 型 Xiaomi - Robotics -1正式开源</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#benchmarks`, `#open source`

---

<a id="item-tech-news-8"></a>
### [中国 L2 组合驾驶辅助首个强制性国标将于 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，强制性国家标准《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）自 2027 年 1 月 1 日起实施，这是中国首个 L2 级组合驾驶辅助强制性国标。标准按功能分为基础单车道、基础多车道和领航驾驶辅助三类，并对驾驶员状态检测和人机交互作出明确规定，以厘清驾驶员与系统的责任边界。标准还将施工区域识别与响应、环岛通行等国内典型道路场景纳入试验场景，并规定了数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「标准背景」** 该标准由工业和信息化部组织制定并归口，已于 2026 年 6 月 27 日由国家市场监督管理总局、国家标准化管理委员会批准发布，实施日期定为 2027 年 1 月 1 日。中国汽车技术研究中心发布的应用指南将该标准与联合国技术法规 UN R171《关于批准车辆驾驶员控制辅助系统（DCAS）统一规定》相关联。

**「影响」** 对车企和辅助驾驶系统供应商而言，2027 年 1 月 1 日前需要使相关 L2 功能满足驾驶员状态检测、人机交互和数据记录等强制性要求，其施工区域识别与响应、环岛通行等功能还需按标准设定的国内道路试验场景接受验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wap.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>
<li><a href="https://www.catarc.org.cn/resources/file/2026/12/02/876818177192005.pdf">GB47955—2026 《智能网联汽车组合驾驶辅助系统安全要求》 应用指南</a></li>

</ul>
</details>

**标签**: `#automotive`, `#autonomous driving`, `#regulation`, `#standards`, `#China`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：多数官员预计还需进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都认为，在其基准情景下进一步上调联邦基金利率目标区间可能是合适的；有两位与会者表示，本次会议加息 50 个基点也有一定道理，但最终仍认为加息 25 个基点合适。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 该次会议已一致同意将联邦基金利率目标区间上调 25 个基点至 4%-4.25%，点阵图显示 2027 年至少还会加息两次。官员们还把既不刺激也不抑制增长的中性利率估值上调至 3.4%，较 9 月高 0.2 个百分点；他们判断通胀已近六年高于 2%目标，且向目标推进的进展已经停滞。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖平台补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家或外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前在 6 月，市场监管总局已就《外卖平台补贴行为规范十条》向社会公开征求意见；此次是正式发布。

**「影响」** 该规范直接约束外卖平台的补贴设计，商家和骑手在参与补贴活动时，将不再被强制要求参与，也不必承担平台转嫁的成本；补贴规则提前公开后，相关经营安排将更可预期。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://news.cnhubei.com/content/2026-06/20/content_20044287.html">新闻周刊丨 外 卖 平 台 ，不得如此“ 补 贴 ”！ -荆楚网-湖北日报网</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#platform economy`, `#food delivery`, `#competition policy`, `#merchants and gig workers`

---

<a id="item-finance-news-3"></a>
### [甲骨文拟借至多 157 亿美元购买 OpenAI 定制芯片](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士报道，甲骨文已安排向博通借款至多 157 亿美元，用于购买 OpenAI 的 Jalapeño 芯片，并可将芯片租给 OpenAI。相关公司未确认该安排，报道未点名借款方、出借方或芯片。

telegram · zaihuapd · 12月30日 07:31

**「背景」** 哈拉佩尼奥（Jalapeño）是 OpenAI 与博通合作设计的首款定制 AI 推理芯片，首批芯片计划于 2026 年底部署。

**「影响」** 若该安排落地，甲骨文将在为 OpenAI 建设数据中心的同时新增最多 157 亿美元借款；而其债务已被债券市场视为衡量 AI 数据中心建设风险的主要指标，标普全球评级也在 2026 年 7 月将其评级下调至仅比垃圾级高一级，因此持有甲骨文债券的投资者将直接面对更高的杠杆。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lzei1PMEVSRWh4dTRvWnlNZ2VTZ0FQAQ?hl=en-IN&amp;gl=IN&amp;ceid=IN:en">OpenAI and Broadcom unveil Jalapeño custom AI chip - Overview</a></li>
<li><a href="https://www.spheron.network/blog/openai-jalapeno-chip-gpu-cloud-inference-2026/">OpenAI Jalapeño Chip Explained: What OpenAI &#x27;s First Custom ...</a></li>
<li><a href="https://www.useluminix.com/reports/company-overviews/oracle-ai-debt-openai-contract">Oracle Debt and the OpenAI Contract: Late-2026 Update</a></li>

</ul>
</details>

**标签**: `#Oracle`, `#Broadcom`, `#OpenAI`, `#AI chips`, `#debt financing`

---

<a id="item-finance-news-4"></a>
### [工信部与市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工业和信息化部会同市场监管总局近期组织第三方机构专家，赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业开展优化账期管理现场督导调研，检查企业货款支付方式、管理机制和实际付款周期，督促其落实《保障中小企业款项支付条例》并及时支付供应商账款。工信部称，下一步将按“企业报送、专班核查、专家评议、公开发布”的思路，对汽车、动力电池企业账款支付情况开展常态化调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 2025 年 3 月，国务院公布修订后的《保障中小企业款项支付条例》，其中新增规定要求大型企业应自货物、工程或服务交付之日起 60 日内向中小企业支付款项。

**「影响」** 在 17 家重点车企已公开承诺供应商账期不超过 60 天的背景下，此次督导及后续常态化核查、公开发布，将使整车和动力电池企业的上游供应商（其中不少是中小企业）的回款周期受到更直接的约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nopss.gov.cn/n1/2025/0325/c432288-40446179.html">nopss.gov.cn/n1/ 2025 /0325/c432288-40446179.html</a></li>
<li><a href="https://k.sina.com.cn/article_7857201856_1d45362c001907kt6c.html">动 力 电 池 行 业 倡议“60...” | 新 浪网</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#auto industry`, `#supply chain finance`, `#EV batteries`, `#SME payments`

---