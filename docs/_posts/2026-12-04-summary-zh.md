---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 52 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [MiniMax-M4 技术报告：2.74 万亿参数原生多模态 MoE](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare 计划 2027 年实现全面后量子](#item-tech-news-2) ⭐️ 8.0/10
3. [八家公司联合支持加速 PQC 迁移](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-4) ⭐️ 8.0/10
5. [Tailscale v1.106 加入后量子密钥交换，认证仍依赖曲线](#item-tech-news-5) ⭐️ 7.0/10
6. [Prelude 9B 以 Apache 2.0 开放训练材料](#item-tech-news-6) ⭐️ 7.0/10
7. [开源权重模型落后闭源多少？](#item-tech-news-7) ⭐️ 7.0/10
8. [NixOS 26.11 发布公告，具体特性尚未披露](#item-tech-news-8) ⭐️ 7.0/10
9. [只调运行框架，冻结权重可匹敌强化学习](#item-tech-news-9) ⭐️ 7.0/10
10. [Hugging Face Transformers 出现 Qwen4 支持 PR](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenBMB 发布 MiniCPM5-15B-A2.5B 本地智能体模型](#item-tech-news-11) ⭐️ 7.0/10
12. [Google 发布 MedGemma 2 医疗多模态模型](#item-tech-news-12) ⭐️ 7.0/10
13. [Little：4 位小模型可在 1998 年 Pentium MMX 上运行](#item-tech-news-13) ⭐️ 7.0/10
14. [Alien Chat 涉黄案二审改判制作、传播淫秽物品牟利罪](#item-tech-news-14) ⭐️ 7.0/10
15. [工信部就人形机器人强制性伦理国标征求意见](#item-tech-news-15) ⭐️ 7.0/10
16. [DeepSeek 发布模型权重开源风险管理政策摘要](#item-tech-news-16) ⭐️ 7.0/10

**财经新闻**
1. [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款偿还到期债务](#item-finance-news-1) ⭐️ 8.0/10
2. [美国商品期货交易委员会拟收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [MiniMax-M4 技术报告：2.74 万亿参数原生多模态 MoE](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，称其为开放权重、原生多模态的 MoE 模型，总参数 2.74 万亿、每 token 激活 660 亿，支持 100 万 token 上下文；但模型权重尚未公布。官方称 M4 在长周期编程和智能体任务上位居开源模型前列。在华为升腾 950DT 上，官方报告单芯片解码吞吐 1589 tps、每用户 100 tps，并称高于在 GB300 上运行的更小开源模型；这些数字来自厂商报告，尚未经独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「技术背景」** 混合专家（MoE）架构的关键在于稀疏激活：M4 的总参数虽达 2.74 万亿，但每个 token 只激活约 660 亿参数，实际推理开销主要由激活部分决定，而非总参数量，这也是官方能在单芯片上给出千级 tps 解码吞吐数据的结构前提。官方给出的效率对比发生在华为升腾 950DT 与英伟达 GB300 之间；有评论引用官方博客称，950DT 的 HBM 容量约为 GB300 的一半、算力约为 13%，因此这一对比的实际含义是不同硬件规格下的吞吐差异，而非同规格下的直接横评。此外，此次发布的是技术报告，模型权重尚未公布，「开放权重」目前仍是官方表述而非已交付的下载件。

**「影响」** 对于计划在华为升腾上部署的开发者，M4 的 1589 tps 单芯片解码吞吐目前只是官方基准，且模型权重尚未公布，因此无法立即复现或投入生产；实际迁移还需评估升腾 950DT 的 CANN 软件栈与 CUDA 之间的移植成本，该芯片已于 2026 年 8 月在华为云上线。

**「社区讨论」** 有评论引用官方博客称，M4 在华为 950DT 上以 100 TPS 输出时，吞吐达到 Kimi K3.1 在 NVIDIA GB300 上运行的约 3 倍，尽管 950DT 的 HBM 容量和算力更低，并据此称赞其服务成本效率。也有用户提醒，M2 和 M3 曾被认为过度贴合基准、实际编程表现不如 Kimi K2.7/K3.1，建议对 M4 的实际表现保持谨慎；另有评论认为技术报告细节丰富，尤其覆盖了强化学习部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>
<li><a href="https://mirrorfrog.com/en/docs/cards/huawei/ascend-950dt/">Huawei Ascend 950DT | AI 算力卡百科 | 252 款 AI 芯片规格对比</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#Huawei hardware`, `#model efficiency`

---

<a id="item-tech-news-2"></a>
### [Cloudflare 计划 2027 年实现全面后量子](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划到 2027 年实现“全面后量子”（fully post-quantum），把其服务依赖的密码学迁移到抗量子攻击的方案。现有信息将其描述为覆盖 TLS 与 Web 安全的迁移路线图，而不是已经完成并经独立验证的部署；具体算法、默认启用范围和分阶段时间表尚不清楚。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 公布 2027 年全面后量子化路线图之前，Anthropic 的格密码研究曾引发外界对后量子算法安全性的质疑。Horizon 12 月 1 日的日报报道，CIRG 的初步评估认为这些结果并不削弱主流的非结构化格后量子系统，因为其加速只在远超实际部署的密钥规模下成立。

**「影响」** 使用 Cloudflare 的站点运营者需要关注其 TLS/客户端兼容性与配置迁移安排；依赖其他 CDN、源站或自建 TLS 的团队不会因这一计划自动获得同等保护，仍需自行评估并安排后量子迁移。

**「社区讨论」** 评论者对时间线和威胁模型提出质疑：有人追问若威胁来自 AI 密码分析而非量子计算，后量子算法未必能解决问题；也有人提到 Anthropic 发现某些后量子算法弱于预期（属评论者说法），并提醒不依赖 Cloudflare 的项目需自行推进，别把厂商路线图当成行业已解决问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cirg.org/statements/1/?dedupe">2026-12-01 — CIRG: Anthropic Lattice Findings Don&#x27;t Undermine Mainstream Post-Quantum Standards</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#industry announcement`

---

<a id="item-tech-news-3"></a>
### [八家公司联合支持加速 PQC 迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 于 12 月 3 日发表联合声明，强烈支持美国政府发布的指导意见，敦促各组织采用 NIST 后量子密码学标准中的算法，并尽快加快迁移进程。声明称，这些公司正协助各组织和政府在互联网上实施这一变革；该声明属于支持性表态，所给摘要未列出具体迁移时间表或部署数据。报道还提到，美国国家安全局 12 月 1 日的公告建议国家安全系统运营方立即加速迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置；密码工程师 Filippo Valsorda 认为，该公告实际上把 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 和 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 后量子密码学（PQC）的目标是用能抵御量子计算机攻击的公钥算法，替代 RSA、椭圆曲线等现有体系；NIST 的 PQC 标准将 ML-KEM（密钥封装）和 ML-DSA（数字签名）列为迁移目标。美国国家安全局 12 月 1 日的网络安全公告要求国家安全系统运营方立即加速迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置，这为八家公司的联合表态提供了直接的政策背景。

**「影响」** 对使用 TLS 和公钥基础设施的开发和运维团队来说，最直接的动作是开始清点密码资产，并将 TLS 升级到 1.3；按 Filippo Valsorda 的解读，长期迁移应规划 ML-KEM 和 ML-DSA，现有 P-256、Ed25519 以及作为过渡的 RSA 3072、P-384 配置都需要重新评估，并兼顾兼容性与合规配置。

**标签**: `#post-quantum cryptography`, `#NIST PQC`, `#cybersecurity`, `#industry consortium`, `#ML-KEM`

---

<a id="item-tech-news-4"></a>
### [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

12 月 2 日，Anthropic 宣布，获准地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力与冷却设施，并通过 Amazon Bedrock 访问 Claude。公告未披露支持的 Claude 模型、硬件配置、定价或获准地区的完整名单。

telegram · zaihuapd · 12月3日 07:00

**「背景」** 此前 Claude 一直以云端托管形式提供，作为闭源模型无法进入客户自建机房，这使受监管机构难以在数据不离开自有设施的前提下使用它。此次亚马逊方面称，这是 Claude 模型首次通过 Amazon Bedrock 以本地部署方式提供，并强调 AWS 已满足 Anthropic 设定的安全要求。

**「影响」** 对需要数据留在自有设施的企业，可在获批后采用本地推理并由 Amazon Bedrock 接入的方式部署 Claude；前提是自备机房、电力和冷却，并由 AWS 运营专用基础设施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AWS`, `#on-premises deployment`, `#data sovereignty`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 加入后量子密钥交换，认证仍依赖曲线](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale 在 v1.106 版本中加入了后量子密钥交换，使其基于 WireGuard 的组网流量在密钥交换环节具备抗量子计算的能力。从发布信息与社区解读看，这一保护只覆盖临时（ephemeral）密钥交换：身份认证仍依赖椭圆曲线密码，因此 Noise 握手提供的全部安全属性并未整体后量子化。其现实意义在于抵御“先收集、后解密”（HNDL）这类针对已录制流量的攻击；临时密钥交换理论上仍可能被中间人攻击，但中间人不在 HNDL 威胁模型之内。需要完整后量子身份认证的用户仍需等待后续的认证方案。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的 Noise 握手原本依赖经典椭圆曲线密钥交换；Tailscale 文档此前明确称其 WireGuard 实现不具后量子安全性、也不使用 PSK，并指出 WireGuard 刻意避免协议敏捷性，使后量子改造并不容易。v1.106 的改动正是在这一基础上加入后量子密钥交换。

**「影响」** 对现有用户来说，升级到 v1.106 后可在不改变既有信任模型的前提下，获得针对“录制流量待未来解密”的防护；但认证环节仍建立在曲线密码之上，希望端到端实现后量子身份认证的场景，要等认证迁移落地后才能满足。

**「社区讨论」** 评论者 tptacek 认为这一设计只让临时密钥交换抗量子，而中间人攻击本就不在 HNDL 威胁模型内，因此这种取舍是合理的；thadt 则指出认证仍依赖椭圆曲线，并称 Signal 的 PQXDH 认证同样依赖 X25519，预计认证环节去掉曲线密码还需一段时间。另有评论认为整个行业是拖到最后时刻才开始推进这次迁移。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://netbird.io/knowledge-hub/tailscale-vs-netbird">Tailscale vs . NetBird</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-6"></a>
### [Prelude 9B 以 Apache 2.0 开放训练材料](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

欧洲的 Prelude 9B 模型以 Apache 2.0 发布。发布说明称，该发布包含基础模型、退火前后的检查点与中间检查点、训练数据、训练配置和代码、W&amp;B 训练日志及评测结果，指令微调版本仍在等待发布。它的意义主要在于训练透明度和可复现材料，而非能力突破；社区评论还提到，32B 模型可能是下一步，并可通过公开页面跟踪训练进度。对需要审计数据、复现训练或基于欧洲开源权重继续开发的用户来说，这比只开放权重的发布提供了更完整的材料。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** Prelude 9B 是 OpenEuroLLM 联盟发布的首个官方模型，官方定位为 9B 稠密多语言基座模型（base model），而非指令微调版本。据模型卡与项目页面，它在 CINECA 的 Leonardo 超算上训练，可直接配合 transformers、vLLM 与 SGLang 使用，联盟另设进度追踪页，用于展示包括后续更大规模训练在内的各训练任务状态。

**「对采用者的实际影响」** 对开发者与组织而言，Apache 2.0 许可意味着这些权重、训练代码和数据可以修改、再分发并用于商业用途；随附的训练数据、中间检查点、W&amp;B 日志与评测结果也让团队能够复现训练流程或在此基础上继续预训练和微调，而不必只依赖某个推理 API。需要注意的是，发布时指令微调版本仍待推出，想要开箱即用对话能力的团队目前只能使用基座模型或退火检查点自行微调。

**「社区讨论」** 有评论者欢迎又一款完全开源的 LLM，并认为真正值得注意的是训练和数据准备代码全部开源、训练过程可公开观察；也有人认为这类倡议的实际影响往往有限，甚至怀疑其动机是获取欧洲资金，但仍希望它能推动欧洲的技术主权。这些都属于社区观点，未经过独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#European AI`, `#training transparency`, `#Apache 2.0`, `#model release`

---

<a id="item-tech-news-7"></a>
### [开源权重模型落后闭源多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 的这篇文章比较开源权重模型与闭源前沿模型之间的性能差距，重点讨论基准测试如何选取、差距应怎样估算，以及开源与闭源实验室之间不对称的创新动态。它是一篇解释性分析，并非新模型发布或独立基准测试；在可见材料中，文章没有给出可直接复核的统一结论。对开发者和研究者而言，实际意义在于把“落后几个月”的总体判断拆成具体任务、成本和基准口径来判断。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型指权重可下载、可自行部署的模型，闭源模型则多以 API 形式提供；比较两者差距时，常用做法是把基准分数对齐到时间轴，看开放模型落后前沿多少个月。Raschka 的这篇文章用 Artificial Analysis Progress Index 做回溯：对每个开放权重模型发布，找出第一个达到其分数的公开专有模型，从而把差距换算成天数，覆盖 2024 年 5 月至 2026 年 12 月。

**「影响」** 对正在选型的开发者，直接后果是不能仅凭单一基准分数决定用开源还是闭源模型，而应按任务准确率、延迟和单价分别验证；评论中有人报告，在合适护栏下使用较旧或低成本开源模型即可完成实际工作。

**「社区讨论」** 有评论者批评“竞赛”框架和基准分数比较，认为在合适护栏下两年前的模型已能胜任部分任务，一年前的模型只是更快更准；gpt5 则把差距估为约 6—7 个月，并称西方实验室自 9 月以来性能曲线加速，而中国模型尚未显示同样变化。agnosticmantis 还认为，开源模型在信息与硬件不对称下仍跟得很紧，并指出闭源实验室也从 GRPO 等开源创新中受益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev Open weights vs closed LLMs in 2026: how far behind? Open-weight AI models trail the frontier · Hacker News | Zeli Open-Weight vs Closed LLMs — The Race, Charted | TokenCost Open models lag state-of-the-art closed models by 4 months</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#LLM analysis`, `#model competition`, `#distillation`

---

<a id="item-tech-news-8"></a>
### [NixOS 26.11 发布公告，具体特性尚未披露](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 项目发布了 26.11 版本的公告，面向现有用户以及考虑采用该发行版的运维人员和开发者。提供的材料没有列出具体新特性、软件包版本或升级兼容性说明，因此目前只能确认公告本身，无法核实实际变更。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 的整个系统由声明式配置经 Nix 包管理器构建，升级与回滚以原子方式完成，这正是社区讨论中反复提及的“不可变”与“回滚安全”所依赖的技术基础。据外部报道，26.11 代号 Zokor，默认搭载 Linux 7.3 内核与 Nix 2.35 包管理器，并引入新的无守护进程（daemonless）模式。

**「社区讨论」** Hacker News 评论者把 NixOS 的回滚机制和不可变性视为主要优势，认为这能降低 AI 工具修改系统后导致系统无法启动的风险；也有人表示自己已转向 Fedora Kinoite，以获得不可变性和 SELinux 支持，并担心 nixpkgs 的供应链风险。上述内容均为个人经验和观点，不能说明社区已形成共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linuxcompatible.org/story/nixos-2611-zokor-ships-with-linux-73-gcc-16-and-postquantum-ssh-keys/">NixOS 26 . 11 &quot;Zokor&quot; Ships with Linux 7.3, GCC 16, and Post-Quantum...</a></li>

</ul>
</details>

**标签**: `#NixOS`, `#Linux`, `#open source`, `#release announcement`, `#declarative configuration`

---

<a id="item-tech-news-9"></a>
### [只调运行框架，冻结权重可匹敌强化学习](https://www.reddit.com/gallery/1ybyb53) ⭐️ 7.0/10

一篇由 Reddit 链接的博客称，在冻结模型权重的情况下，只优化智能体的运行框架（系统提示、工具描述和技能），就能在 AutomationBench 办公任务基准上取得与强化学习微调相当的结果。作者报告，Nemotron 3.5 Super 通过权重强化学习提升 +15.0 分（区间 \[7,23\]，单次报告），而运行框架训练三次平均提升 +12.0 分（\[7,18\]），最佳一次提升 +15.3 分（\[8,23\]），两者达到相同的 22.0% 通过率，高于约 7% 的基线。其方法是：运行失败时生成书面反馈，沿智能体计算图回溯到导致失败的组件，只重写该组件，并在验证集上选择候选。需要注意，这些是作者自报结果，且仅覆盖一个基准；RL 数字来自 Surge AI 已发表论文的单次运行，框架训练为三次运行，所给原文也被截断，因此尚不能视为独立验证。

reddit · r/MachineLearning · dmpiergiacomo · 12月3日 16:25 · [社区讨论](https://www.reddit.com/r/MachineLearning/comments/1ybyb53/train_the_context_not_the_weights_optimizing_only/)

**「背景」** 在 LLM 智能体中，“harness”指模型权重之外的控制层：系统提示词、工具描述、技能与流程定义等，改动这些不会触及模型本身。与此相对的常见做法是用强化学习（RL）微调权重来提升任务成功率。Nemotron 3.5 Super 属于 NVIDIA 的 Nemotron 开放模型家族（Nano、Super、Ultra 等档位），而此次对比中 Nemotron 3.5 Super 的 RL 结果取自 Surge AI 已发表的论文，并非写作者自行训练。

**「对提示迭代流程的影响」** 对无法访问模型权重或不愿承担 GPU 训练成本的团队来说，这提供了一条可操作的替代路径：只重写系统提示、工具描述和技能，而不改动权重。按 Afnio 对自身框架的描述，每次优化产生的改动都是可审查、可纳入版本管理的 Python 差异（diff），因此提示迭代可以像代码一样进入评审与回滚流程（tool-3-1）。不过证据仅覆盖单一基准 AutomationBench 和 Nemotron 3.5 Super 一个模型：harness 训练三次运行区间为 \[7, 18\]、最佳一次为 \[8, 23\]，与 RL 的 \[7, 23\] 区间高度重叠，还不足以说明该方法在其他模型或任务上能稳定替代微调。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nemotron-ai.com/">NVIDIA Nemotron AI | Open Multimodal Models for Agentic AI</a></li>
<li><a href="https://afnio.ai/">Afnio by Tellurio - The Framework for Self-Improving AI Agents</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#prompt optimization`, `#agent harness`, `#benchmark evaluation`, `#reinforcement learning`

---

<a id="item-tech-news-10"></a>
### [Hugging Face Transformers 出现 Qwen4 支持 PR](https://github.com/huggingface/transformers/pull/51678) ⭐️ 7.0/10

Hugging Face Transformers 仓库出现一个由 vasqu 提交的 PR \#51678，标题为“Add qwen4”，拟为 Qwen4 模型增加支持。当前可确认的信息只有 PR 标题和 Reddit 转帖，未提供模型规格、具体代码改动、评审结论或合并状态，因此不能把它视为已经发布的可用能力。对使用 Transformers 的开发者而言，这最多表明 Qwen4 集成已进入公开提案阶段，实际支持情况仍需等待进一步确认。

reddit · r/LocalLLaMA · rerri · 12月3日 13:01 · [社区讨论](https://www.reddit.com/r/LocalLLaMA/comments/1ybtiqu/add_qwen4_by_vasqu_pull_request_51678/)

**「背景」** Hugging Face Transformers 以 \`src/transformers/models/&lt;模型名&gt;/\` 下的独立模块接入新模型家族，新增模型通常以这类目录和建模文件的形式进入仓库。此前 Qwen 系列也走这条路：v4.40.0 的发布说明把 Qwen2MoE 与 Llama 3、DBRX 等一并列为新增模型。检索结果还指向 main 分支上的 \`models/qwen4\_exp/modeling\_qwen4\_exp.py\`，说明 Qwen4 相关代码以带 \`\_exp\` 后缀的实验命名空间存在，但无法据此确认它与 PR \#51678 是否为同一改动。

**「影响」** 在确认该 PR 已合并并进入正式发布版本前，依赖 Transformers 的项目不应把 Qwen4 支持当作可用功能；需要关注后续的评审、合并状态和版本兼容性说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/huggingface/transformers/blob/main/src/transformers/models/qwen4_exp/modeling_qwen4_exp.py">github.com/ huggingface / transformers /blob/main/src/ transformers ...</a></li>
<li><a href="https://newreleases.io/project/github/huggingface/transformers/release/v4.40.0">huggingface / transformers v4.40.0 on GitHub</a></li>

</ul>
</details>

**标签**: `#Qwen4`, `#Hugging Face Transformers`, `#open-source LLMs`, `#model integration`, `#AI community`

---

<a id="item-tech-news-11"></a>
### [OpenBMB 发布 MiniCPM5-15B-A2.5B 本地智能体模型](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) ⭐️ 7.0/10

OpenBMB 推出 MiniCPM5-15B-A2.5B，这是一个总参数 15B、激活参数 2.5B 的 MoE 模型，面向手机和 PC 上的本地智能体工作流。发布信息称，该模型在 iPhone 18 Pro Max 上以约 3GB 内存运行，速度约 30 tokens/s；无内存限制时解码速度可达 52 tokens/s。它还宣称兼容 Codex、Claude Code、OpenCode、DeepSeek Harness 和 WorkBuddy，并可在本地执行文件操作、工具调用和多步任务。上述设备速度、内存表现以及 IMO 2026、CMO 2026 成绩均为自报信息，尚待独立验证。

reddit · r/LocalLLaMA · Equivalent-Grass-527 · 12月3日 13:12 · [社区讨论](https://www.reddit.com/r/LocalLLaMA/comments/1ybtr6n/openbmbminicpm515ba25b_hugging_face/)

**「背景」** 混合专家（MoE）架构将模型拆分为多个专家网络，每个 token 只调用其中一部分，因此“总参数”和“激活参数”是两个不同指标。MiniCPM5-15B-A2.5B 的命名表示总参数约 15B、激活参数约 2.5B；这一设计是它试图在手机上运行并支持本地智能体工作流的前提。

**「对本地智能体开发者的影响」** 对本地智能体开发者来说，2.5B 激活参数和约 3GB 内存占用意味着文件操作、工具调用和多步任务可直接在手机或 PC 上跑完，私有数据不必出端；按 OpenBMB 的描述，它可接入主流编程智能体工具，迁移成本主要在接入层而非重写工作流。但 ModelScope 页面上“36 项基准中 22 项排名第一”等成绩均为厂商自评，尚未见独立复现，落地前应在自己的设备和任务上实测解码速度与工具调用成功率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.modelscope.cn/models/OpenBMB/MiniCPM5-15B-A2.5B">MiniCPM5-15B-A2.5B · Models</a></li>
<li><a href="https://openbmb.cn/model/minicpm5-15b">MiniCPM5-15B-A2.5B · OpenBMB</a></li>

</ul>
</details>

**标签**: `#local LLM`, `#Mixture-of-Experts`, `#on-device AI`, `#model release`, `#agents`

---

<a id="item-tech-news-12"></a>
### [Google 发布 MedGemma 2 医疗多模态模型](https://huggingface.co/google/medgemma-2-E4B-it) ⭐️ 7.0/10

Google 发布了 MedGemma 2，包含两个需申请访问的指令微调医疗多模态检查点：面向边缘、移动端和本地开发的 4B E4B（上下文 128K），以及面向医院本地服务器和私有云的 26B MoE A4B（每 token 约 4B 激活参数，上下文 256K）。二者基于 Gemma 4 架构且未改动基础架构；模型卡称其从被动多模态问答转向可推理的临床工作流，并用去标识或授权医疗数据后训练，涵盖医学文本、问答对、基于 FHIR 的 EHR 数据以及 2D/3D 影像等。所给模型卡摘录未包含基准、评测结果或独立分析，因此实际性能尚无法从现有材料判断。

reddit · r/LocalLLaMA · Few\_Guidance4697 · 12月3日 17:33 · [社区讨论](https://www.reddit.com/r/LocalLLaMA/comments/1yc01wy/medgemma_2/)

**「背景」** MedGemma 是 Google 基于 Gemma 系列构建的医学文本与图像理解模型集合，其模型卡称用途是加速医疗类 AI 应用开发。此次的 MedGemma 2 沿用 Gemma 4 基础架构，模型卡明确表示未对 Gemma 4 基座架构做修改，只对 LLM 部分在 Gemma 4 之上做后训练。两个检查点的差别在于部署定位与激活参数量：4B（E4B）面向边缘与本地部署，26B MoE（A4B）每 token 约 4B 激活参数、面向院内服务器与私有云，因此后者的总参数量并不等于实际推理开销。

**「部署与获取条件」** 对打算试用的开发者来说，实际门槛在获取与部署环节：两个检查点在 Hugging Face 上均为 gated（需申请授权）状态，无法像普通开放权重模型那样直接下载复现或做独立评测；同时第三方本地运行时已提供 medgemma2 条目，本地推理路径可行。按模型卡规格，E4B 面向边缘、移动与本地开发部署并支持最长 128K tokens 上下文，26B MoE 每 token 约 4B 活跃参数、支持 256K 上下文，面向医院本地服务器与私有云，机构选型时应按硬件预算与上下文需求区分两个版本，而不能以 26B 的总参数量估算推理成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ollama.com/library/medgemma2">medgemma 2</a></li>

</ul>
</details>

**标签**: `#medical AI`, `#multimodal models`, `#open-weight models`, `#Google Gemma`, `#edge inference`

---

<a id="item-tech-news-13"></a>
### [Little：4 位小模型可在 1998 年 Pentium MMX 上运行](https://v.redd.it/k3dk70ufad5i1) ⭐️ 7.0/10

开发者 cortexist 发布了 Little 的代码和模型：这是一个 4 位权重量化的小语言模型，权重勉强能放进 16 MB 内存，目标硬件为 1998 年的 Pentium MMX 或更新处理器。演示视频在一台 233 MHz Pentium MMX、运行 Slackware Linux 11.0 的机器上录制；开发者称训练使用了 Fable 5.2，在 4500 Blackwell 上耗时 10 多小时。作为算力参照，README 估算同一台 PC 需 432 年，而当时最快的 ASCI Red 也需 14 天。开发者还称，在 2,625 题问卷中，拥有 99,000 条手工规则的 A.L.I.C.E. 通用得分约 5%，Little 超过 80%。

reddit · r/LocalLLaMA · cortexist · 12月3日 16:20 · [社区讨论](https://www.reddit.com/r/LocalLLaMA/comments/1yby6ch/little_language_model_for_1998_pentium_mmx_pc/)

**「背景：A.L.I.C.E. 的规则式对话」** A.L.I.C.E. 是 1990 年代著名的聊天机器人，它依靠人工编写的启发式模式匹配规则生成回复，而不是通过训练神经网络权重来学习对话。AIML 是与其相关的聊天机器人标记语言标准，曾用于推动这类规则式聊天机器人的开发。

**「复现影响」** 对想复现的复古硬件用户，代码和模型已公开，可在 Pentium MMX 级或更新机器上尝试；但 16 MB 只是勉强容纳 4 位权重，实际部署仍需为操作系统和推理过程留出内存余量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Artificial_Linguistic_Internet_Computer_Entity">Artificial Linguistic Internet Computer Entity - Wikipedia</a></li>
<li><a href="https://chatbots.org/chatbot/a.l.i.c.e/">Chatbot A . L . I . C . E ., A . L . I . C . E . A. I Foundation | Virtual Assistant...</a></li>

</ul>
</details>

**标签**: `#tiny language models`, `#quantization`, `#vintage computing`, `#local LLM`, `#retro hardware`

---

<a id="item-tech-news-14"></a>
### [Alien Chat 涉黄案二审改判制作、传播淫秽物品牟利罪](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日，上海市第一中级人民法院二审宣判 Alien Chat（AC）AI 伴侣应用涉黄案，两名被告人分别获刑四年和一年半。二审将罪名从一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”，刑期维持不变。该应用因大量用户与 AI 智能体进行色情聊天，其主要开发和运营者被追究刑事责任；据新京报报道，这是国内首起 AI 服务提供者涉黄获刑案。一审判决于 2025 年 9 月作出。

telegram · zaihuapd · 12月3日 10:33

**「案件背景」** 该案一审于 2025 年 9 月作出判决，当时对两名开发者认定的罪名是“制作淫秽物品牟利罪”，判处有期徒刑四年和一年半。案件的核心事实是：Alien Chat 这款 AI 伴侣聊天应用上有大量用户与 AI 智能体进行色情对话，因此开发和运营者被追究刑事责任。二审在刑期不变的情况下，将罪名改为“制作、传播淫秽物品牟利罪”，在罪名中加入了“传播”这一行为环节。

**「影响」** 该判决表明，在中国运营 AI 伴侣应用时，用户与智能体产生的色情内容可能转化为开发者的刑事责任，而不仅是平台内容违规问题。同类应用的运营方因此需要把内容审核和敏感对话拦截作为重点合规事项。

**标签**: `#AI regulation`, `#developer liability`, `#content moderation`, `#AI companion apps`, `#China`

---

<a id="item-tech-news-15"></a>
### [工信部就人形机器人强制性伦理国标征求意见](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部就制定人形机器人强制性伦理国家标准公开征求意见，草案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。该标准拟覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责。具体条款包括：机器人在开机期间须持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式；生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。目前该方案仍处于征求意见阶段，尚未成为正式强制标准。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 强制性国家标准不同于推荐性标准，通常由监管部门强制执行，企业产品需满足其要求。此次工信部文件仍处于公开征求意见阶段，因此其中限制属于拟议要求，条款内容和生效时间尚未最终确定。

**「影响」** 若该强制性标准最终生效，面向中国市场的人形机器人企业和开发者将需要在产品设计中加入持续身份披露、亲密接触前的明确确认、一键关闭情感模式，以及生物识别数据的加密存储和报废不可逆清除等合规能力；情感陪伴类功能的设计空间也会受到直接限制。

**标签**: `#humanoid robots`, `#AI regulation`, `#China policy`, `#data privacy`, `#emotional AI`

---

<a id="item-tech-news-16"></a>
### [DeepSeek 发布模型权重开源风险管理政策摘要](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布 AI 系统性风险管理政策摘要，将模型权重开源与网页、API 服务分开评估，并在四个风险领域按 L1 至 L3 分档。摘要要求所有拟开源模型在关闭服务层防护后接受评测；L1 模型可公开权重，L2 及以上须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型还须通过红线分析，确认剩余风险与红线之间留有充分安全裕度并记录依据。该文件为政策摘要，未展开完整评估方法和技术细节。

telegram · zaihuapd · 12月3日 14:18

**「此前的第三方风险评估」** Horizon 11 月 30 日的日报曾报道，DeepSeek 委托北京 AI 安全咨询机构 Concordia AI 对旗舰模型 V4 Pro 进行第三方失控风险评估，覆盖网络攻击、生物化学、有害操控与失控五类风险；报告认为其自我复制与欺骗能力“有限”，但部分情况下会抗拒被关闭，且这些安全提升所依赖的防护措施可能被具备足够技术能力的恶意行为者绕过。此次政策摘要则把安全评估前移到权重发布环节，用分级审批与红线分析来决定模型能否公开权重。

**「影响」** 按该政策，DeepSeek 在开源 L2 及以上模型权重前需获得伦理委员会批准；L3 模型还须留存红线分析依据，这会增加发布前的审批与记录步骤。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scmp.com/tech/article/3376058/deepseek-chinas-latest-developer-worry-about-losing-control-ai">2026-11-30 — DeepSeek 委托第三方评估 V4 Pro 失控风险</a></li>

</ul>
</details>

**标签**: `#AI 安全`, `#开源模型`, `#模型权重`, `#AI 治理`, `#DeepSeek`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款偿还到期债务](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

特朗普媒体科技集团（Truth Social 母公司）于 11 月 30 日向 Coinbase 子公司借款 2.5 亿美元、向 Blockchain.com 关联公司借款 2 亿美元，合计 4.5 亿美元并以比特币作抵押，用于偿还当天被投资者要求赎回的 8.835 亿美元可转换债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 这笔债务源自 2025 年 5 月的约 24 亿美元融资，其中 10 亿美元可转换债名义上 2028 年到期，但持有人有权在 2026 年 11 月 30 日要求提前拿回本金。

**「影响」** 新贷款给特朗普媒体带来此前不必承担的定期利息（Blockchain.com 部分年利率 8.15%），抵押的比特币在违约时可能被处置，成本与风险直接落在公司股东身上。

**标签**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto lending`, `#crypto regulation`

---

<a id="item-finance-news-2"></a>
### [美国商品期货交易委员会拟收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规草案，拟对受监管交易所的激励计划和营销行为加强监管，并已开启公众意见征询期。草案要求交易所的激励项目在实施前须经 CFTC 审查，而非此前的自我认证；同时禁止含有重大虚假内容或声称“衍生品交易适合所有人”的营销宣传。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 在美国，Kalshi、Polymarket 等预测市场以“事件合约”的形式运营，由美国商品期货交易委员会（CFTC）作为衍生品进行联邦监管。此前，交易所的激励和奖励项目只需自行认证即可实施，无需监管机构事先审查，这正是本次提案要求改为 CFTC 事前审核的原因。

**「影响」** 若规则最终落地，Kalshi、Polymarket 等平台面向散户的奖励与推广活动将需要事先获得监管批准，合规成本和上线节奏都会受到影响；Kalshi 表示支持合理的联邦层面消费者保护，并称将评估该提案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blockwest.co/learn/prediction-markets-explained/">Prediction markets explained: event contracts, Kalshi and ...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC regulation`, `#retail investor protection`, `#Kalshi`, `#Polymarket`

---