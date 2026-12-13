---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 36 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [OpenAI 预印本据称证明 abc 猜想，社区关注 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 mt\_wifi 驱动被指可绕过 WPA2/WPA3 认证](#item-tech-news-2) ⭐️ 8.0/10
3. [博客作者用 GPU 图像比对发现阿尔茨海默病论文重复用图](#item-tech-news-3) ⭐️ 7.0/10
4. [SemiAnalysis 分析：美国数据中心建设会缺人吗](#item-tech-news-4) ⭐️ 7.0/10
5. [TRACE Act 提案拟要求下载 Qwen 前登记手机号](#item-tech-news-5) ⭐️ 7.0/10
6. [研究人员公开 iOS 沙箱逃逸漏洞 Hotd0g，称尚未修复](#item-tech-news-6) ⭐️ 7.0/10
7. [SECOM 涉 101 万张序列号可预测证书，遭 Mozilla 通报](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [华为徐直军：2026 年营收或首破 1 万亿元，升腾发货超百万](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 预印本据称证明 abc 猜想，社区关注 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

托管在 openai/math GitHub 仓库、路径标注 2026 年 12 月 11 日的预印本《The abc conjecture》已发布，相关讨论将其视为对 abc 猜想的证明；可获得的元数据中没有论文正文，因此该证明是否成立尚未得到独立确认。abc 猜想是数论中长期未决的问题，评论者称配套 Lean 证明约 10 万行，其中 abc 部分约 2.7 万行、Transcendence 部分约 7 万行，均不含 mathlib。评论还提到同一批材料涉及扩展黎曼猜想等形式化结果，但这些范围和结论来自社区转述，而非已核实的论文内容。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想讨论的是互素整数满足 a+b=c 时，c 与 abc 的不同素因子乘积之间可能有多大的差距。此前 Horizon 11 月 22 日日报曾报道，Lean Prover Community 博客展示了黎曼猜想的 Lean 形式验证；11 月 21 日日报则记录了 Levent Alpöge 与 Claude 合作、并称已在不引入额外假设的情况下形式化广义黎曼猜想的声明。这两项均属尚待独立检验的声明，但可以解释为何当前讨论会把 abc 猜想、ERH 与 Lean 形式证明放在一起比较。

**「影响」** 若评论所述 Lean 代码确实公开且可编译，形式化验证研究者的审查工作将主要落在代码上：约 10 万行（不含 mathlib）的规模意味着需要检查编译、依赖和公理假设，复现与审计成本不低，不能仅凭预印本标题判断结论成立。

**「社区讨论」** 评论者一方面把约 10 万行 Lean 代码视为可审查的实质工作，另一方面质疑 Levent Alpöge 先预告已解决相关问题却未发布结果。pelican0 还称同一批材料给出了扩展黎曼猜想的另一条证明，并感叹三周内出现两次 RH 证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://leanprover-community.github.io/blog/posts/riemann-hypothesis/">2026-11-22 — Lean post presents Riemann Hypothesis formal verification</a></li>
<li><a href="https://alpo.ge/remark.pdf">2026-11-21 — Levent Alpöge claims Claude-assisted proof of Generalized Riemann Hypothesis</a></li>

</ul>
</details>

**标签**: `#abc conjecture`, `#Lean`, `#formal verification`, `#AI for mathematics`, `#number theory`

---

<a id="item-tech-news-2"></a>
### [联发科 mt\_wifi 驱动被指可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

12 月 12 日，安全研究人员 Mohammed al-Ramadany 在 oss-security 公开称，他在 GL.iNet GL-MT6000 路由器上测试发现，利用联发科 mt\_wifi 驱动漏洞无需密码即可接入 WPA2 或 WPA3 网络，还可恢复 WPA3 会话密钥或在认证前触发路由器重启。他表示自己检查过的固件均未修复，但披露未列出完整受影响型号或补丁版本，因此实际影响范围仍取决于具体设备和配置。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** 此次问题出在 MediaTek 的 mt\_wifi 接入点驱动，而不是开源 mt76 驱动：公开披露称 mt\_wifi 不使用 hostapd，而是在内核内完成认证、四次握手、SAE 与 WPS，因此受影响的是运行该驱动的路由器和 AP 固件。披露者是在 GL.iNet GL-MT6000、固件 4.11.4（mt\_wifi 7.6.7.1）上通过空口测试，并称发布前未与厂商协调。

**「影响与应对」** 对使用受影响 mt\_wifi 驱动的设备而言，WPA2/WPA3 口令不再是可靠的接入门槛：公开测试在 GL.iNet GL-MT6000、固件 4.11.4、驱动 7.6.7.1 上通过无线方式完成，攻击者无需知道密码即可接入，或触发认证前重启。由于缺陷位于闭源驱动，修复要依赖联发科及设备厂商发布固件；在补丁到位前，用户应核对厂商公告并考虑关闭无线或隔离不可信客户端，而仅更换 Wi-Fi 密码并未被证明能缓解该绕过。目前公开验证仅限该测试型号，其他采用 mt\_wifi 的设备是否受影响仍需厂商确认。

**「社区讨论」** 评论者指出，联发科芯片在路由器和接入点中极为常见，OpenWrt 也广泛支持相关硬件，因此担忧影响面可能很大；也有人追问 UniFi、TP-Link Omada、Firewalla、MikroTik 等产品是否使用该驱动。另有评论者回忆，过去曾有 WPS 漏洞在 WPS 关闭时仍可利用，最终由厂商通过固件更新修复，并以此提醒“功能关闭”未必等于不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 ...</a></li>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more</li>
<li>MediaTek&#x27;s closed Wi-Fi driver can skip WPA2 and WPA3 checks · freenode</li>
<li>MediaTek Router Flaws Break WPA3 in 10 Seconds — Chip Dispatch</li>

</ul>
</details>

**标签**: `#Wi-Fi security`, `#MediaTek`, `#WPA3`, `#vulnerability disclosure`, `#embedded networking`

---

<a id="item-tech-news-3"></a>
### [博客作者用 GPU 图像比对发现阿尔茨海默病论文重复用图](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 在个人博客中报告，他用 GPU 将同一研究者不同论文中的图像区域逐一相互比对，寻找经过裁剪、缩放、旋转、镜像、重新着色和对比度反转后仍相同的像素，从而在阿尔茨海默病研究论文中找出重复使用的图片。这是博客作者的个人调查结果，不是同行评审发表或独立复核的结论；就现有材料看，文中未提供检测论文总数等量化数据。博客同时指出方法局限：被撤稿的论文往往已丢失图像文件，许多 NIH 作者手稿也从未附上图片文件，因此可比对的范围受可用素材限制。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 阿尔茨海默病研究中的图像问题并非首次出现：2022 年《科学》杂志报道，一篇 2006 年发表于《自然》、支持 β-淀粉样蛋白（Aβ\*56）假说的 influential 论文存在图像操纵嫌疑，期刊随后发布“关注声明”，作者 Sylvain Lesné 同年辞去明尼苏达大学终身教职。当时已有专家指出，图像识别软件让这类旧有问题更容易被发现——一项 2016 年的研究估计，1995 至 2014 年间 40 种期刊的论文中约 3.8% 含有可疑图像，其中至少一半疑似刻意操纵。此次博客所做的事，正是把这条图像取证思路从人工比对与专用工具推进到 GPU 穷举匹配。

**「实际影响」** 对研究诚信核查而言，这意味着图像复用筛查可以向自动化、按作者批量比对的方向推进，比人工逐篇看图更省力；但匹配结果只是候选线索，仍需人工判读是复用、误用还是正常重复，且结论受图像文件是否可得制约，撤稿论文与部分 NIH 手稿恰恰最容易缺图。

**「社区讨论」** 一位自述 h-index 为 35 的阿尔茨海默病研究者（nswizzle31）反驳 HN 上常见说法，认为并非一两篇造假论文把领域带上“淀粉样蛋白”这条死路，淀粉样蛋白的致病证据是医学中重复验证最多的发现之一。另有评论者（zmmmmm）预计 AI 迟早会对全部论文做系统性诚信审查，fc417fc802 则追问能否不按作者过滤、直接做全库图像两两比对，并指出撤稿论文缺图是障碍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.science.org/content/article/potential-fabrication-research-images-threatens-key-theory-alzheimers-disease">Potential fabrication in research images threatens key theory ...</a></li>
<li><a href="https://www.medicalnewstoday.com/articles/alzheimers-study-controversy-what-does-it-mean-for-future-research">Alzheimer&#x27;s study controversy: Where do we go from here? Alzheimer’s: Alleged image manipulation in seminal paper ... Explaining the amyloid research study controversy | Alzheimer ... Lessons from Alzheimer&#x27;s research | British Dental Journal The Amyloid Hypothesis: Progress and Controversy Alzheimer’s scientist resigns after university finds ‘data ...</a></li>
<li><a href="https://www.bmj.com/content/378/bmj.o2041">Alzheimer’s: Alleged image manipulation in seminal paper ...</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#image-forensics`, `#ai-for-science`, `#gpu-computing`, `#alzheimers-research`

---

<a id="item-tech-news-4"></a>
### [SemiAnalysis 分析：美国数据中心建设会缺人吗](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

SemiAnalysis 于 12 月 12 日发布的分析把劳动力列为美国数据中心扩建的关键瓶颈，并维持 2027 年是施工活动拐点的判断。文章给出的规模依据是：美国关键 IT 容量将从 2025 年底的 39 GW 增至 2030 年的 269 GW，2028–29 年的项目储备将成为行业史上最大的建设潮。为减少对稀缺本地工种的依赖，运营商正转向模块化施工，例如 Nvidia 近期发布的 DSX POD 预制模块；SemiAnalysis 称 xAI 的峰值用工人数约为同行的二分之一至三分之一，工厂集成机架和电力设备是主要原因。由于原文内容被截断，该分析对劳动力缺口的具体测算与最终结论未能完整呈现。

rss · Semianalysis · 12月12日 08:22

**「背景」** 数据中心建设高度依赖本地稀缺的熟练工种，例如电工、管道工和暖通技术人员；这类工人通常按地区调配，很难随项目跨州大规模迁移。SemiAnalysis 此前已在《Datacenters 2027》和《LEGO Datacenters》两篇文章中判断 2027 年是建设活动加速的拐点，并讨论了把施工从工地转移到工厂的模块化路径；本文顺着这条线索，追问人力供给能否跟上。

**「施工排期与用工约束」** 对计划在 2027–2029 年上线的数据中心项目，劳动力瓶颈会直接转化为排期和成本风险：开发商和总包方需要更早锁定预制模块、工厂集成机架与电力设备的产能，以减少对当地稀缺工种的现场依赖；SemiAnalysis 称 xAI 的峰值用工约为同行的 1/2 至 1/3。作为外部参照，JPMorgan 的分析指出 2027 年计划完工的容量中逾 60% 尚未开工，电力、长交付周期组件和熟练劳动力共同构成约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techgolly.com/news/us-data-center-bottleneck-why-americas-massive-ai-infrastructure-build-out-is-falling-way-behind-schedule">US Data Center Bottleneck: Why America&#x27;s Massive AI Infrastructure...</a></li>

</ul>
</details>

**标签**: `#datacenters`, `#AI infrastructure`, `#labor shortage`, `#construction`, `#industry analysis`

---

<a id="item-tech-news-5"></a>
### [TRACE Act 提案拟要求下载 Qwen 前登记手机号](https://maccus.fr/en/trace-act-open-weight-models/) ⭐️ 7.0/10

一项名为 TRACE Act 的美国众议院法案提案，可能要求 Hugging Face 和 GitHub 等平台在用户下载受覆盖的中国开源权重模型前收集姓名和电话号码，量化副本也包括在内。目前消息只给出了法案名和大致要求，尚未说明法案的正式状态、适用模型清单、执行方式和生效时间，因此这仍是提案层面的合规风险，而非已经生效的法律。直接受影响的是通过这些平台获取 Qwen 等中国开源模型的开发者，以及承载下载的开源托管平台。

reddit · r/LocalLLaMA · mawcopolow · 12月12日 08:10 · [社区讨论](https://www.reddit.com/r/LocalLLaMA/comments/1yiyudc/trace_act_could_demand_your_phone_number_for_a/)

**「背景」** Horizon 12 月 11 日的日报曾报道，美国两党议员于 12 月 9 日提出 TRACE Act 草案，要求 GitHub、Hugging Face 等代码与模型托管平台核验并登记上传或下载特定 AI 模型、智能体及黑客工具的用户身份；适用范围包括与中国、伊朗、朝鲜等“受关注国家”相关的材料，以及达到美国商务部设定能力阈值的模型，未落实要求的平台将面临处罚。此次讨论的焦点在于，该草案的登记要求会涉及姓名、电话等个人信息，并把量化副本一并纳入覆盖范围。

**「影响」** 若该提案成为法律并按描述执行，开发者在下载受覆盖模型前必须向托管平台提供姓名和手机号，量化版本也不能绕过；这会改变 Hugging Face、GitHub 等平台现有的匿名下载流程，并要求平台收集和保管这些个人信息。现阶段更实际的做法是核对法案文本与覆盖清单，而不是按已生效规则调整访问方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools">2026-12-11 — US bipartisan TRACE Act would impose KYC checks on open-source AI platforms</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#open-weight models`, `#privacy`, `#open source`, `#Qwen`

---

<a id="item-tech-news-6"></a>
### [研究人员公开 iOS 沙箱逃逸漏洞 Hotd0g，称尚未修复](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

安全研究人员 lostfnm 于 12 月 11 日在 GitHub 公开了名为 Hotd0g 的 iOS 沙箱逃逸漏洞，称应用可借此越权读写其他应用的部分数据。研究者称该漏洞影响 iOS 15.0 至 27.3 RC，并已于 2026 年 7 月 24 日向苹果报告，公开时仍未修复。上述版本范围、影响和修复状态均来自研究者单方面说法，尚未获得独立验证或苹果确认。

telegram · zaihuapd · 12月12日 01:13

**「背景：iOS 应用沙箱」** iOS 依靠沙箱机制为每个应用分配独立的数据容器，应用默认只能读写自己的容器，跨应用访问需要经系统授权或共享接口。所谓“沙箱逃逸”，就是绕过这层隔离去触碰其他应用的数据。按披露者的说法，该漏洞早在 2026 年 7 月 24 日就已报告给苹果，但公开时仍未修复，因此目前只有研究者的单方面描述，尚无独立验证或补丁可用。

**「影响」** 若漏洞属实，依赖 iOS 沙箱隔离的跨应用数据保护将可被绕过，利用该漏洞的应用可能接触其他应用的部分数据；在苹果确认或发布修复前，开发者和用户难以根据现有公开信息判断实际暴露范围。

**标签**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#mobile security`, `#Apple`

---

<a id="item-tech-news-7"></a>
### [SECOM 涉 101 万张序列号可预测证书，遭 Mozilla 通报](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 在 Bugzilla 上通报日本 CA 运营商 SECOM Trust Systems，指其部分签发环境以进程启动时间作为随机数生成器的种子来生成证书序列号，使序列号可被复现，受影响证书约 101 万张。通报称问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日提交报告，SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响；截至 11 月 30 日，仍有 143,179 张受影响证书处于有效状态。需要注意，序列号可预测并不等同于私钥泄露或证书被冒用，其直接问题是序列号唯一性与随机性不符合 CA 基线要求。上述数字与时间点均来自 Mozilla 通报及据此转述的二手摘要，尚无独立验证。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 证书序列号是 CA 在签发证书时写入的公开标识，依赖方用它在证书和吊销信息中对应具体证书；它并不是私钥，也不保密。公共信任体系通常要求 CA 以足够随机的来源生成序列号，避免出现可预测、可复现或重复的值。Mozilla 等浏览器厂商通过根证书计划审查成员 CA 的签发实现，并可对违规行为公开通报。

**「影响」** SECOM 已接受 Mozilla 的认定，将吊销受影响的 TLS 订阅者证书；仍在使用这些证书的站点运营者应在 2026 年 12 月 19 日前完成更换或重签，以免客户端吊销检查失败导致服务中断。该缺陷是证书序列号可预测，并不等同于私钥泄露。

<details><summary>参考链接</summary>
<ul>
<li>2104473 - SECOM: Delayed revocation of TLS and S/MIME subscriber certificates with predictable serial numbers Bug #2096366</li>
<li>SECOM Certificates to Be Revoked by December 19, 2026: Affected CAs and Steps - SmartScope</li>

</ul>
</details>

**标签**: `#CA security`, `#certificate issuance`, `#TLS`, `#Mozilla`, `#random number generation`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** Sean Goedecke 提出，软件缺陷不像运行速度或内存占用那样是程序的纯粹客观事实，而是程序与使用、维护它的人之间关系的产物。这个视角要解释的是：为什么同一行为会被一方视为精心设计，却被另一方当作缺陷。

**「方案」** 他以自己花数天优化引导流程为例：删去用户无权交互的阶段后，界面更简洁，却收到“看不到设置 Y”的间歇性视觉缺陷报告，最终团队回退，等于把功能当成缺陷修好。由此他论证功能可以成为缺陷，功能缺失也可以成为缺陷——用户只关心目标能不能完成，不关心开发者是没做还是做失败了。对 Linux 等专业软件，还存在“是你用错了”的缺陷，只有足够熟练的用户才有权判定；而崩溃、500 错误等“明显缺陷”，也只是因为大家一致同意它们算缺陷。谁有权定义缺陷随项目规模变化：小项目由开发者裁定，稍大的项目要看用户预期，大公司则由所有者决定，经理和重要客户能重新定义“缺陷”，企业合同的需求通常也会压过免费用户。作者据此认为无人能写出无缺陷代码，因为那要求开发者、老板和用户对程序应该是什么完全一致；减少“明显缺陷”仍值得做，但缺陷不会消失。

**「启示」** 作者的结论是，缺陷管理本质上是协调人对程序行为的期望与权力，而非单纯的技术排错；承认这一点，能帮助工程师理性看待缺陷报告，也对 AI 能否消除软件缺陷保持合理预期。

**标签**: `#software engineering`, `#bug reports`, `#user expectations`, `#product management`, `#social construction`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [华为徐直军：2026 年营收或首破 1 万亿元，升腾发货超百万](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

华为轮值董事长徐直军称，公司 2026 年营收有望首次突破 1 万亿元人民币，整体表现好于预期。他还称，2026 年升腾芯片发货量已超过 100 万颗、高于年初预期，并预计未来五年升腾有望增长 10 倍、芯片接近每年更新一代且每代算力翻倍。

telegram · zaihuapd · 12月12日 06:17

**「背景」** 升腾是华为的 AI 芯片产品线；据 IDC 估算，2025 年华为在中国出货约 81.2 万张用于 AI 计算的加速卡，约占市场五分之一，为此次“突破百万”的发货量提供了此前基数。

<details><summary>参考链接</summary>
<ul>
<li>Huawei Ascend AI Chips: The Complete Guide | Clarigital</li>

</ul>
</details>

**标签**: `#Huawei`, `#Ascend`, `#AI chips`, `#revenue forecast`, `#China tech`

---