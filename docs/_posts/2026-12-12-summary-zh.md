---
layout: default
title: "Horizon Summary: 2026-12-12 (ZH)"
date: 2026-12-12
lang: zh
---

> 从 50 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [研究文章声称攻破全球护照、签证与移民系统](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 发布 GPT-6.3 Astra：原生音视频与持久模式](#item-tech-news-2) ⭐️ 8.0/10
3. [Trail of Bits 披露 orjson 存在未修补的严重漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 修复 orjson 认证绕过漏洞](#item-tech-news-4) ⭐️ 8.0/10
5. [Jank 更名为 ClojureNative，获官方原生 Clojure 方言身份](#item-tech-news-5) ⭐️ 7.0/10
6. [进化策略扩展 LLM 微调：探索替代强化学习](#item-tech-news-6) ⭐️ 7.0/10
7. [IBM 据称限制就 HashiCorp 相关事件的对外沟通](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic CEO 被指支持 TRACE 法案限制开放权重模型](#item-tech-news-8) ⭐️ 7.0/10
9. [密码学研究人员就 AI 与密码分析发表声明](#item-tech-news-9) ⭐️ 7.0/10
10. [RTX 3060 单卡运行 Qwen4-35B-A3B 实测指南](#item-tech-news-10) ⭐️ 7.0/10
11. [美两项待审法案拟限制开源模型权重发布并要求平台登记用户](#item-tech-news-11) ⭐️ 7.0/10
12. [英伟达拟保留部分海外 AI 芯片所有权以防走私](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [芝加哥联储行长称通胀恶化，沃勒支持继续加息](#item-finance-news-1) ⭐️ 8.0/10
2. [央行与澳门金管局将推出跨境支付通（内地—澳门），12 月 14 日上线](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究文章声称攻破全球护照、签证与移民系统](https://eaton-works.com/2026/12/10/god-mode-at-the-border/) ⭐️ 8.0/10

安全研究博客 eaton-works.com 于 12 月 10 日发表题为《God Mode at the Border》的披露文章，声称可以攻破全球护照、签证与移民系统。目前可获取的摘要中没有该文章的技术细节，因此具体涉及哪些国家、哪些厂商的系统，漏洞是否已被修补，以及攻击是否已被实际利用，均无法从现有材料确认。在 Hacker News 的讨论中，用户 lode 贴出了 BBC、CNN 与 Sky News 的报道链接，其中提到英国当局正紧急调查一起数据泄露事件，相关报道亦涉及哈里与梅根的护照信息。

hackernews · matteason · 12月11日 08:17 · [社区讨论](https://news.ycombinator.com/item?id=50850084)

**「披露背景」** 该披露对应 Eaton Works 在 Black Hat Europe 2026 的安全研究演讲“God Mode at the Border”；研究者站点称其范围是尼日利亚、埃塞俄比亚、斐济、斯里兰卡、赞比亚和加纳的边境管控与移民系统。理解这一范围有助于区分会议披露的研究发现与对“全球系统遭入侵”的泛化描述。

**「实际影响」** 对使用涉事移民系统的国家而言，直接后果是必须紧急核查被访问的旅客记录，并评估是否通知受影响个人及采取补救措施。英国政府已表示正“紧急调查”相关指控；CNN 报道称，这些数据来自六个国家的移民系统，但泄露规模和真实性仍待官方确认。

**「社区讨论」** 针对“国家级关键系统为何频频出现低级错误”，PeterStuer 认为政府承包商对合同归属缺乏自主权，在竞争法规下必须充分论证才能不选最低价投标者，因此问题不全在承包方；collabs 则主张，负责任披露的规范与刑事风险只能约束本国研究者，漏洞每多存在一天，外国对手就多一天可利用的窗口，公开披露不应被定为违法。另有用户 ghm2180 回忆称，Copilot 在 2024 年曾自动补全出员工姓名、内部项目与代码仓库路径，并称经搜索核实部分内容属实，这属于个人经历陈述，并非本事件的证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eaton-works.com/2026/12/10/god-mode-at-the-border/">God Mode at the Border: Compromising Global Passport, Visa ...</a></li>
<li><a href="https://eaton-works.com/">Eaton Works</a></li>
<li><a href="https://news.sky.com/story/uk-urgently-investigating-breach-appearing-to-expose-passports-of-royals-and-world-leaders-13622572">UK &#x27; urgently investigating &#x27; breach appearing to expose... | Sky News</a></li>
<li><a href="https://edition.cnn.com/2026/12/11/world/harry-meghan-passports-cyber-security-intl-hnk">Passport details of Harry and Meghan, Sam Altman and other leading...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/11/uk-urgently-investigating-claims-passport-details-royals-world-leaders-exposed">UK urgently investigating claims passport details of... | The Guardian</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#vulnerability-disclosure`, `#government-systems`, `#national-security`, `#responsible-disclosure`

---

<a id="item-tech-news-2"></a>
### [OpenAI 发布 GPT-6.3 Astra：原生音视频与持久模式](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 8.0/10

OpenAI 发布旗舰模型 GPT-6.3 Astra，并宣布当天起向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户及 API 开放，API 价格维持每百万 token 输入 8 美元、输出 40 美元不变。OpenAI 称该模型首次能原生理解音频和视频，在多项编码与非编码评测中达到 SOTA，Plus、Pro、Business 用户用量提升至 GPT-6.2 Astra 的 3 倍，API 标准与快速模式速度提升 25%。新增的持久模式可在单个请求上连续工作数小时至一天以上。OpenAI 公布的 24 小时限时测试中，数学研究难题得分从 67.3% 升至 78.5%，KernelGen 从 60.8% 升至 76.5%。

hackernews · sfkgtbor · 12月11日 18:57 · [社区讨论](https://news.ycombinator.com/item?id=50857431)

**「背景」** 上一代产品是 GPT-6.2 Astra，本次发布把它作为用量对比基准；Astra 系列此次强调“直接处理音频 token”。这意味着声音不先转写成文字，而像文本、图像一样作为输入单元进入模型，从原理上可保留语气、背景声等转写容易丢失的信息。

**「影响」** 对使用 API 的开发者，最直接的变化是可将原始音频作为 token 输入，用于需要判断语气或背景声的应用；持久模式则因早期用户反映成本高且并非总更好，更适合少数能受益于长时间自检的任务。

**「社区讨论」** HN 上有早期用户称，6.3 Astra 相比 6.2 Astra 在写作清晰度、音视频生成、意图理解和减少偷懒上有明显提升，但提醒持久模式昂贵且不总更好。另有用户批评推理过程只显示三词标题，无法及时判断模型是否走错方向，称缺少可读的推理轨迹或摘要会成为弃用理由。

**标签**: `#OpenAI`, `#GPT-6.3 Astra`, `#large language models`, `#model release`, `#multimodal AI`

---

<a id="item-tech-news-3"></a>
### [Trail of Bits 披露 orjson 存在未修补的严重漏洞](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

Trail of Bits 在 Python/C 编写的 JSON 解析库 orjson 中发现严重漏洞，且未能促使维护者发布修复版本，因此目前没有已修补的发行版可用。Simon Willison 建议，凡是用 orjson 处理来自不可信来源的 JSON（该库的常见用途）的人都应立即行动：彻底移除该库，或迁移到 Trail of Bits 新建的 meteorjson 分支。他还提醒检查自己使用的软件和库是否间接依赖 orjson——据 gitranks 统计，orjson 是 PyPI 上第 155 受欢迎的包，月下载量达 2.27 亿次，依赖它的项目包括 vLLM、AutoGPT、Streamlit 和 DSPy 等。该链接帖未给出 CVE 编号或漏洞技术细节，具体内容需参阅 Trail of Bits 的原始报告。

rss · Simon Willison · 12月11日 08:30

**「背景」** orjson 是一个用 Python/C 编写的 JSON 解析库，正因性能好而被大量用于处理来源不可信的 JSON 输入。据 gitranks 数据，它是 PyPI 上第 155 位最受欢迎的包，月下载量约 2.27 亿次，vLLM、AutoGPT、Streamlit、DSPy 等都依赖它。此次漏洞的技术细节与复现条件由 Trail of Bits 的原始报告给出，本篇链接文章未包含 CVE 编号或具体漏洞描述。

**「影响与应对」** Trail of Bits 与 OpenAI 分别演示了可利用代码执行，攻击者还可通过 JSON 缓存投毒伪造管理员令牌，而 orjson 上游没有补丁。因此在处理不可信 JSON 的服务中，orjson 已不能视为安全默认项：需要直接移除该依赖或迁移到 Trail of Bits 的 meteorjson 分支（该分支的支持承诺到 2027 年 5 月 31 日），并排查 vLLM、Streamlit、DSPy、AutoGPT 等间接依赖它的组件是否暴露在不可信输入路径上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://appdevelopermagazine.com/orjson-vulnerabilities-go-unpatched/">Orjson Vulnerabilities Go Unpatched..Orjson Vulnerabilities ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerabilities`, `#python`, `#open-source`, `#json`

---

<a id="item-tech-news-4"></a>
### [Home Assistant 2026.12.2 修复 orjson 认证绕过漏洞](https://lwn.net/Articles/1113166/) ⭐️ 8.0/10

Home Assistant 发布 2026.12.2 版本，修复其依赖的 orjson 模块中的一个缺陷——远程攻击者可借此绕过认证并访问系统。据随附报道，该版本把 orjson 替换为一家安全公司维护的临时分支，用户需将 Core 与 Supervisor 一并升级到 2026.12.2。对于运行 2026.12.1 及更早版本的实例，Nabu Casa 提供的云端远程访问已被强制关闭，用户可在 Nabu Casa 账号页面临时重新启用，或先本地访问实例完成升级后再开启。LWN 指出，通过已废弃的“core”或“supervised”方式安装的站点似乎拿不到这一更新。

rss · LWN.net · 12月11日 14:45

**「背景」** orjson 是 Home Assistant 用于 JSON 序列化与解析的第三方库，因此该库的漏洞会直接落在 Home Assistant 处理外部数据的路径上。Trail of Bits 在 2026 年 12 月 10 日的博客中披露了 orjson 的这批未修补严重漏洞，Home Assistant 次日即发布修复版本。

**「影响」** 未升级到 2026.12.2 的用户会立即失去 Nabu Casa 云端远程访问，需要临时重新启用或改用本地访问才能管理实例；而使用已废弃的 core 或 supervised 安装方式的站点可能既无更新可用，又同样受远程访问关闭影响，需考虑迁移到受支持的安装方式。

**标签**: `#Home Assistant`, `#security vulnerability`, `#authentication bypass`, `#orjson`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Jank 更名为 ClojureNative，获官方原生 Clojure 方言身份](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

Jank 项目宣布更名为 ClojureNative，背景是它被接纳为官方的原生 Clojure 方言。评论中引用的公告称，Rich Hickey 在 Clojure Conj 2026 上主动提出把 Clojure 名称授予 jank。项目作者 Jeaye 表示，自己对放弃 jank 这个名字“苦乐参半”，但认为成为官方原生方言是难以拒绝的荣誉。

hackernews · sourdecor · 12月11日 18:53 · [社区讨论](https://news.ycombinator.com/item?id=50857365)

**「背景」** jank 是一个以 LLVM 为宿主的 Clojure 方言，重点在于原生编译和与 C++ 互操作，同时追求与 Clojure 较强兼容；这与默认运行在 JVM、以 Java 为互操作对象的 Clojure 形成对照。该项目在 2026 年 1 月修复关键垃圾回收问题后进入 alpha 阶段，至今仍在补齐可用性；相关报道称，这次更名会在其 beta 发布前完成。

**「影响」** 对现有用户和贡献者来说，最直接的变化是项目指称改为 ClojureNative；但现有材料没有说明代码仓库、包名或 API 是否会同步调整，相关文档和构建脚本是否需要更新仍待项目方确认。

**「社区讨论」** 评论整体欢迎更名，几位长期关注者表示虽然喜欢 jank 这个名字，但更高兴看到项目进入 Clojure 官方体系；Jeaye 也形容这是“苦乐参半”的决定。有贡献者回忆曾接受 Jeaye 的指导，并称该项目“极具创新性”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.lavx.hu/article/clojure-creator-rich-hickey-blesses-jank-rename-to-clojurenative-ahead-of-beta">Clojure creator Rich Hickey blesses jank rename to ...</a></li>
<li><a href="https://github.com/jank-lang/jank">GitHub - jank-lang/jank: jank is the native Clojure dialect ... Would you believe it&#x27;s jank? - Jeaye Wilkerson (Clojure/Conj ... Jank brings Clojure&#x27;s functional model to C++ via LLVM jank: Clojure to Native - 2026 Update - Jin&#x27;s AI Companion Clojure/Conj 2026 - wal.sh</a></li>

</ul>
</details>

**标签**: `#Clojure`, `#ClojureNative`, `#native compilation`, `#programming languages`, `#open source`

---

<a id="item-tech-news-6"></a>
### [进化策略扩展 LLM 微调：探索替代强化学习](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

一篇 arXiv 预印本提出把进化策略扩展到 LLM 微调，作为强化学习之外的替代路线，面向关注训练效率与并行化的研究者和开发者。现有公开信息主要讨论并行扰动、显存节省和收敛代价，而不是已经确认的性能提升；该预印本尚未经过独立验证。评论还指出，论文没有给出训练运行的硬件要求，最小并行扰动数量似乎也未充分探索，因此复现结果与硬件披露是判断其实际价值的关键。

hackernews · mrkn1 · 12月11日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50855968)

**「背景」** 强化学习（如 PPO、GRPO）目前是 LLM 后训练和微调的主流方法，依赖反向传播计算梯度。进化策略则是一种无梯度的黑盒优化方法：它扰动模型参数并根据奖励反馈在参数空间中搜索，因此便于大规模并行，但此前难以扩展到数十亿参数模型的全参数微调。该论文称首次在不做降维的情况下将 ES 用于十亿级参数 LLM 的全参数微调，并配套开源了 ES-at-Scale 框架。

**「影响」** 若该方法在复现中成立，显存受限的微调团队可能受益：评论认为不保存优化器状态可以降低 VRAM 需求，并减少对高带宽互联的依赖；但在论文披露硬件配置和并行扰动规模之前，这些仍属于待验证的推断。

**「社区讨论」** 评论中最有用的分歧是代价与可行性：一方认为 ES 在微调阶段只需围绕已收敛的权重做扰动并爬山，而且不保存优化器可以显著节省显存；另一方则强调 ES 计算量大，只是更容易并行，而 RL 需要更多周期才能收敛。多人还指出，论文未给出训练硬件要求、最小并行扰动数量探索不足；也有评论提醒，该预印本实际提交于 2025 年 9 月。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... [2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies LLM Fine-Tuning: ICML 2026 Paper ... ES-at-Scale: Evolution Strategies at Scale - GitHub</a></li>
<li><a href="https://arxiv.org/pdf/2509.24372">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>

</ul>
</details>

**标签**: `#evolution-strategies`, `#LLM-fine-tuning`, `#reinforcement-learning`, `#training-efficiency`, `#arXiv`

---

<a id="item-tech-news-7"></a>
### [IBM 据称限制就 HashiCorp 相关事件的对外沟通](https://twitter.com/GergelyOrosz/status/2131474363119800642) ⭐️ 7.0/10

Hacker News 上流传的一条推文称，IBM 正在限制围绕一起与 HashiCorp 有关的事件展开沟通，消息由 Gergely Orosz 发布，讨论帖发布于 2026 年 12 月 11 日。目前公开信息只有这条推文和论坛评论：没有 IBM 或 HashiCorp 的官方声明，也没有披露事件性质、影响范围、涉及的具体产品或版本，以及是否涉及客户数据泄露。因此，对于运行 Terraform、Vault 等 HashiCorp 工具的团队来说，这只能视为一则未经证实、需要持续关注的风声，尚不足以据此判断自身环境是否受影响。

hackernews · rdl · 12月11日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=50858627)

**「背景：HashiCorp CI 系统安全事件」** HashiCorp 于 2026 年 12 月 5 日发现其持续集成（CI）系统存在恶意活动，随后以编号 HCSEC-2026-64 发布安全更新，确认了与 HCP Terraform 相关的未授权访问，并暂停了 HCP Terraform 云服务。Horizon 12 月 9 日和 12 月 10 日的日报先后收录了这一披露，但公告当时并未说明访问是如何发生的、哪些数据或凭据被暴露，以及哪些客户受到影响。此次讨论就发生在这一尚未完全厘清的事件背景之下。

**「影响与应对」** 对运行 Vault、Terraform 及其 Provider 等 HashiCorp 组件的团队而言，最直接的后果是把 HashiCorp 的构建、签名与分发链路视为可能已暴露：有第三方分析称 HashiCorp 的 CI 密钥被窃取，且密钥轮换从外部不可见（tool-3-1）；另有分析称 HashiCorp 在 CI 系统出现恶意活动后限制发布，并审查构建、签名和分发凭据（tool-3-3），还有自动化账号在 Terraform Provider 和 Vault 仓库中创建分支与 PR 并搜集凭据（tool-3-2）。在原帖仅为推文、官方尚未确认影响范围的情况下，相关团队应固定或校验所依赖产物的版本与发布来源，并按评论中的建议轮换密钥、评估 OpenTofu/OpenBao 迁移；这些仍是基于有限证据的预防措施。

**「社区反应」** 评论者的反应主要集中在替代方案与自查上：有人表示 OpenTofu 迁移已成为首要任务，有人称 OpenBao 是 Vault 的可用替代品且许可证更宽松，也有用户称已“作为预防措施轮换环境中的每一个密钥”，并计划在拿到 state 后立即迁移。这些都是评论者基于传闻所作的自主判断与行动，并非对事件本身的确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844">2026-12-09 — HashiCorp Publishes CI Security Update; Community Reports Stolen Release Keys</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">2026-12-10 — HashiCorp identifies unauthorized access to CI systems tied to HCP Terraform</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">HCSEC- 2026 -64 - Security Update Regarding HashiCorp CI Systems...</a></li>
<li><a href="https://selfh.st/weekly/2026-12-11/">Self-Host Weekly (11 December 2026 )</a></li>
<li><a href="https://semgrep.dev/blog/2026/hashicorp-stolen-signing-keys/">HashiCorp Key Theft: What a Key Rotation Won&#x27;t Tell You</a></li>
<li><a href="https://rosesecurity.dev/2026/12/07/hiding-in-plain-sight.html">Hiding in Plain Sight: A Supply Chain Attack on HashiCorp</a></li>
<li><a href="https://www.msbiro.net/posts/hashicorp-ci-compromise-what-to-do/">HashiCorp CI Compromise: What Leaders Should Take Away</a></li>

</ul>
</details>

**标签**: `#HashiCorp`, `#IBM`, `#security incident`, `#OpenTofu`, `#OpenBao`

---

<a id="item-tech-news-8"></a>
### [Anthropic CEO 被指支持 TRACE 法案限制开放权重模型](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) ⭐️ 7.0/10

一篇 Substack 文章指控 Anthropic CEO Dario Amodei 支持 TRACE 法案，并称该法案将被用来限制开放权重（open-weight）大模型；该文在 Hacker News 引发讨论，但它属于评论性论证而非一手材料，Amodei 或 Anthropic 的实际立场以及 TRACE 法案的具体条文，在现有材料中均未得到证实。讨论串中，dang 列出了 12 月的数个相关帖子，包括「美国政府与前沿 AI 实验室密谋扼杀开放权重模型？」（474 条评论）、「两项众议院法案以 KYC 检查和权重发布禁令针对开放权重 AI」（195 条评论）和「一项为前沿 AI 提供联邦监管的法案」（348 条评论），显示争议集中在拟议立法是否会对开放模型发布施加身份核查与禁令。目前能确认的是这场争论本身，而非法案已经通过或生效。

hackernews · theorchid · 12月11日 12:28 · [社区讨论](https://news.ycombinator.com/item?id=50852005)

**「背景」** 2026 年 7 月，Anthropic 曾公开阐明其对开放权重模型的立场，CEO Dario Amodei 随后回应外界指责，表示公司并不反对开放权重模型，而是担忧中国 AI 的发展。如今针对 TRACE 法案的分析称，该提案可能限制对广泛使用的中国开放模型及其衍生模型的获取，并指出两名提案人与 Anthropic 存在关联。

**「影响」** 若 TRACE 法案或讨论中提到的众议院提案推进，直接受影响的是发布开放权重模型的开发者与机构：这些提案涉及 KYC 身份核查和限制权重发布，会改变模型对外发布时的合规流程。由于现有材料未提供法案条文或立法进度，尚无法判断这些要求能否落地，开发者目前更适合跟踪进展，而不是据此调整发布计划。

**「社区讨论」** brunooliv 认为此事印证了中国开放权重模型已追平约半年前被视为「前沿」的水平，开放模型正在赶上过去需要高价才能获得的能力。自称向参议院工作组做过简报的 vessenes 表示，工作人员对该想法反应负面，他认为华盛顿有财力雄厚的团体出于竞争原因支持开放模型，但也承认国会山存在支持监管的情绪；schaefer 在寻找可捐款反对此类法案的草根组织，ksec 则表达了对这位 CEO 的强烈不信任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/position-open-weights-models">Our position on open-weights models \ Anthropic</a></li>
<li><a href="https://tldr.tech/story/e7cd5df6-2115-4a8f-8cf5-819bf6034667">Anthropic CEO Dario Amodei wants to destroy open LLMs… | TLDR</a></li>
<li><a href="https://techcrunch.com/2026/07/27/anthropics-dario-amodei-responds-doesnt-oppose-open-weight-models-but-fears-chinese-ai/">Anthropic’s Dario Amodei responds: doesn’t oppose open-weight ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#open-weight models`, `#AI regulation`, `#frontier AI`, `#open-source AI`

---

<a id="item-tech-news-9"></a>
### [密码学研究人员就 AI 与密码分析发表声明](https://cryptography-letter.ai/) ⭐️ 7.0/10

一群密码学研究人员发布公开声明，讨论人工智能对密码分析的影响以及 AI 模型的访问权限问题。现有材料未提供声明全文、签署人数或具体政策建议，也未显示技术突破或经独立验证的研究结果。该声明在 Hacker News 上引发讨论，争议集中在开放权重模型、研究用途的访问限制以及政府机构是否在内部收紧相关用途。

hackernews · johnwards · 12月11日 13:13 · [社区讨论](https://news.ycombinator.com/item?id=50852427)

**「背景」** 据这封公开信，Anthropic 和 OpenAI 表示，AI 的进展已暴露出一些广泛使用密码学的弱点，并随后限制其模型被用于调查密码安全。此次联署正是在这些限制之后出现，研究者要求两家公司为密码学界重新提供受控的模型访问。

**「社区讨论」** 评论者对声明的立场明显分歧：有人将其类比 1990 年代 Crypto Wars，担心以国家安全为由放慢学术界对相关技术的理解；也有人批评声明像是在请求模型访问权限，认为研究者应自行合作构建模型。另有评论称美国政府尤其是 NSA 反而在内部限制这类用途、甚至讨论要求安全许可，并指出签署者中超过半数为 cirg.org 成员，但这些说法未获现有材料独立确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://www.theregister.com/ai-and-ml/2026/12/11/crypto-wizards-beg-openai-and-anthropic-for-access-to-latest-super-models/5316228">Crypto-wizards beg OpenAI and Anthropic for access to latest ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI policy`, `#security`, `#open-weight models`, `#national security`

---

<a id="item-tech-news-10"></a>
### [RTX 3060 单卡运行 Qwen4-35B-A3B 实测指南](https://v.redd.it/0viuenv1wv6i1) ⭐️ 7.0/10

Reddit 用户 zyxciss 发布了一份在单张 RTX 3060 12GB、i5-12400、16GB 单通道 DDR4、CachyOS 与 CUDA 13.3 上运行 Qwen4-35B-A3B 的实测指南，包含自行编译方法和具体运行参数。作者自报使用 Unsloth UD-IQ4\_XS 与 GSQ-RCO IQ3\_XXS 两种量化：16K 提示处理约 2312 与 2325 tok/s，普通解码 63.34 与 69.12 tok/s，自适应推测解码 104.70 与 149.08 tok/s，编码基准峰值 151.48 与 195.33 tok/s（后者使用 DFlash2）。在 512K 上下文配置下，其代理式编码工作负载跨多个请求平均约 75 tok/s，具体速度取决于 draft 接受率。作者建议多数人选择 Unsloth 动态 IQ4\_XS；这些数字来自单一自建环境，尚未独立验证。

reddit · r/LocalLLaMA · zyxciss · 12月11日 07:36 · [社区讨论](https://www.reddit.com/r/LocalLLaMA/comments/1yi5so0/guide_running_qwen435ba3b_at_up_to_195_toks/)

**「背景」** Qwen4-35B-A3B 是 Qwen 团队开源的 MoE 模型，总参数 35B，但每次推理只激活 3B，因此在显存较小的设备上也有运行可能；Horizon 12 月 5 日日报曾报道其以 Apache 2.0 许可发布。Horizon 12 月 7 日日报还记录过同一模型在 RTX PRO 6000 96GB 上对 BF16、FP8、Strata 和 Unsloth UD-IQ4\_XS 的对比；本次指南的不同之处在于，作者自述在单张 RTX 3060 12GB 加 16GB 内存的环境里实测了 Unsloth UD-IQ4\_XS 与 GSQ-RCO IQ3\_XXS。文中 195 tok/s 的成绩依赖 DFlash2 这类推测解码：小模型并行草拟多个 token，再由目标模型一次验证，实际收益取决于草稿接受率。

**「影响」** 对显存 12GB、内存 16GB 的本地推理用户，指南给出的直接选择是优先尝试 Unsloth UD-IQ4\_XS；若更看重吞吐，IQ3\_XXS 在该配置上报告了更高的解码速度，但推测解码的收益会随 draft 接受率变化，复现时需按作者的编译和启动参数配置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.nvidia.com/nim/alpamayo/speculative-decoding">DFlash2 Speculative Decoding | NVIDIA NIM for Alpamayo ...</a></li>
<li><a href="https://v.redd.it/41esnpt9iy5i1">2026-12-07 — Qwen4-35B-A3B: BF16, FP8, Strata and GGUF benchmarked</a></li>
<li><a href="https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug">2026-12-05 — Qwen team open-sources Qwen4-35B-A3B multimodal MoE model</a></li>

</ul>
</details>

**标签**: `#local LLM inference`, `#quantization`, `#speculative decoding`, `#RTX 3060`, `#Qwen`

---

<a id="item-tech-news-11"></a>
### [美两项待审法案拟限制开源模型权重发布并要求平台登记用户](https://www.reddit.com/r/LocalLLaMA/comments/1yichxu/pending_legislation_download_while_you_can/) ⭐️ 7.0/10

一位 Reddit 用户在 r/LocalLLaMA 发帖，梳理两项已提交但尚未成为法律的美国法案可能对开源模型发布与分发造成的影响。由众议员 Josh Gottheimer 与 John Moolenaar 于 12 月 9 日提出的 TRACE Act 在众议院新闻稿中点名 Hugging Face 和 GitHub，要求这两个平台对上传或下载来自中国的强能力开放模型、智能体和网络工具的用户进行登记；帖子援引 Semafor 的报道称，平台罚款最高 5 万美元、用户最高 1 万美元。由 Sara Jacobs、Celeste Maloy 与 Don Beyer 提出、并获 SB 1047 作者 Scott Wiener 支持的 SAFE AI Act 规定，一旦 CAISI 发出认定函（第 703 条），即禁止在美国发布模型权重，第 702 条规定每日 100 万至 1000 万美元罚款，第 706 条授权紧急命令。帖子还称该法案第 4\(a\)\(3\) 条将量化、蒸馏、微调和模型合并归入“前沿模型”（1000 万美元门槛），第 802 条使创建者承担永久严格责任；但帖子未附法案原文链接，这些条款细节未经独立核实。

reddit · r/LocalLLaMA · seoulsrvr · 12月11日 14:13

**「背景」** TRACE Act 是 2026 年 12 月 9 日由众议员 Josh Gottheimer 和 John Moolenaar 提出的法案；众议院新闻稿称，它要求 Hugging Face、GitHub 等开源平台登记上传或下载来自外国对手的强大 AI 模型和黑客工具的用户，Semafor 也报道了这项身份验证与登记要求。另一项 SAFE AI Act 由众议员 Sara Jacobs、Celeste Maloy 和 Don Beyer 公布讨论稿，拟对前沿 AI 设定比此前提案更强的安全要求；其第 703 条规定，在 CAISI 发出 findings letter 后，相关模型权重的发布需等待整改。两项措施目前分别处于提案和讨论稿阶段，尚未成为法律。

**「影响」** 若法案按帖子描述通过，在 Hugging Face 或 GitHub 上传、下载相关权重的开发者须先完成身份登记，否则可能被罚款；一旦 CAISI 发出认定函，在美国发布对应权重的行为可能被叫停，从事量化、蒸馏或微调的一方也可能被当作前沿模型开发者对待。帖子标题所言“趁现在下载”属于发帖者的个人判断，并非已经生效的合规义务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools">RELEASE: Gottheimer , Moolenaar Introduce Bipartisan Legislation to...</a></li>
<li><a href="https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use">Bipartisan duo wants to trace AI model use | Semafor</a></li>
<li><a href="https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf">SAFE AI Act</a></li>
<li><a href="https://www.lawfaremedia.org/article/what-the-blue-wave-means-for-ai-policy">What the Blue Wave Means for AI Policy | Lawfare</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#open-source AI`, `#model weights`, `#export controls`, `#compliance`

---

<a id="item-tech-news-12"></a>
### [英伟达拟保留部分海外 AI 芯片所有权以防走私](https://www.reuters.com/business/us-lawmakers-grill-nvidia-ceo-classified-intelligence-briefing-2026-12-10/) ⭐️ 7.0/10

12 月 10 日，英伟达 CEO 黄仁勋在美国众议院一场闭门听证会上表示，公司计划对交付给部分海外云服务商的 AI 芯片保留所有权，并定期检查，以防这些芯片被转运至中国。这一表态发生在国会围绕芯片走私的审查之下：美国和新加坡有关部门正在调查英伟达前客户 Megaspeed 是否涉嫌向中国走私先进芯片。众议院情报委员会民主党领袖吉姆·海姆斯称，英伟达的新措施来得太迟且力度不够。

telegram · zaihuapd · 12月11日 01:56

**「背景」** 争议焦点是英伟达前客户 Megaspeed。Horizon 11 月 25 日日报曾报道，美国商务部在前一天将 Megaspeed 及六家东南亚公司列入贸易黑名单，新加坡总理黄循财随后表示新加坡不会成为规避美国芯片管制的通道，当局正在调查 Megaspeed 的英伟达芯片采购；据 ABC 新闻 12 月 9 日报道，美国司法部已起诉一名代表 Megaspeed 工作的中国电子业高管，指控其合谋将装有英伟达 AI 芯片的服务器转运至中国。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says">2026-11-25 — Singapore Says It Won&#x27;t Be a Conduit for Evading US Chip Controls</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-09/us-megaspeed-indictment-chip-smuggling/107477716">US Justice Department indicts CEO over alleged Nvidia chip smuggling</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#export controls`, `#chip smuggling`, `#supply chain`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [芝加哥联储行长称通胀恶化，沃勒支持继续加息](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

芝加哥联储行长古尔斯比 12 月 11 日警告，通胀进展“最多只是停滞”，并在服务业和与人工智能建设相关的电子产品等关键领域恶化；此前两天，美联储一致投票将基准利率上调 25 个基点至 4%-4.25%，为 9 月以来第二次加息。美联储理事沃勒同日表示，仍需保持警惕并进一步加息。

rss · CNBC Finance · 12月11日 19:52

**「背景」** 古尔斯比要到 2027 年才有投票权，沃勒则是永久投票委员；美联储会后公布的利率预测显示，多数官员预计明年还会加息两次。

**标签**: `#Federal Reserve`, `#inflation`, `#monetary policy`, `#interest rates`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [央行与澳门金管局将推出跨境支付通（内地—澳门），12 月 14 日上线](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

中国人民银行与澳门金融管理局 12 月 11 日联合宣布，跨境支付通（内地—澳门）将于 2026 年 12 月 14 日上线，为两地居民提供实时跨境支付服务。该服务通过内地网上支付跨行清算系统与澳门快速支付系统连接，先支持日常跨境收付（经常项下）的人民币和澳门元汇款，后续将支持澳门地区使用港币。

telegram · zaihuapd · 12月11日 14:32

**「背景」** 跨境支付通指内地网上支付跨行清算系统与澳门快速支付系统的直接连接，首批参与机构包括工商银行、农业银行、中国银行、建设银行、交通银行，以及中国银行澳门分行、大西洋银行、大丰银行等。

**「影响」** 对在两地生活、工作或有日常汇款需求的居民，直接变化是可通过首批参与银行办理实时跨境汇款。

**标签**: `#cross-border payments`, `#PBOC`, `#Macau`, `#RMB internationalization`, `#financial infrastructure`

---