---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 48 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [WireGuard 邮件列表讨论后量子加密与 v2](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 后量子密钥遭遇版本兼容摩擦](#item-tech-news-2) ⭐️ 8.0/10
3. [腾讯拟削减英伟达预算，阿里字节加码国产芯片](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA 后量子密码迁移时间表解读](#item-tech-news-4) ⭐️ 7.0/10
5. [呼吁 Anthropic 与 OpenAI 公开内部前沿模型](#item-tech-news-5) ⭐️ 7.0/10
6. [英伟达与 SpaceX 据报合作发射太空数据中心](#item-tech-news-6) ⭐️ 7.0/10
7. [Amber Eye：瞄准顶级《杀戮尖塔》对局的引擎](#item-tech-news-7) ⭐️ 7.0/10
8. [Mastodon 5.0 发布：界面更新与审核工具整合](#item-tech-news-8) ⭐️ 7.0/10
9. [UiPath 论文称 ReAct 智能体以约四分之一成本匹敌 GEPA 提示优化器](#item-tech-news-9) ⭐️ 7.0/10
10. [Looped DeepSeek-V4.1：552B 模型循环深度与 1.75 位 Mac 推理](#item-tech-news-10) ⭐️ 7.0/10
11. [RecursiveSI 发布 Flint 1.1：40B-MoE 编码代理模型](#item-tech-news-11) ⭐️ 7.0/10
12. [微软称 11 月 Outlook 近一天中断或拖累 M365 营收增速](#item-tech-news-12) ⭐️ 7.0/10
13. [中科院空天院演示 1 Tbps 激光通信](#item-tech-news-13) ⭐️ 7.0/10
14. [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](#item-tech-news-14) ⭐️ 7.0/10
15. [OpenAI 模型可经 AWS AI Factories 在客户自有数据中心运行](#item-tech-news-15) ⭐️ 7.0/10

**财经新闻**
1. [沃伦·巴菲特去世，享年 96 岁](#item-finance-news-1) ⭐️ 9.0/10
2. [中国对大型人形机器人及相关技术实施出口管制](#item-finance-news-2) ⭐️ 7.0/10
3. [智库预计美国总人口 2026 年或现 1790 年以来首次年度下降](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [WireGuard 邮件列表讨论后量子加密与 v2](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) ⭐️ 8.0/10

2026 年 12 月 2 日，WireGuard 邮件列表上出现一篇讨论后量子 WireGuard、WireGuard v2 以及“持续进行的 AI 相关发现”的帖子，评论者多次向 Jason 致谢，并称其沟通方式令人对项目方向感到放心。现有可获取的摘录不包含协议设计、版本号、发布时间表或兼容性说明，因此这属于方向性讨论，不能当作已发布的功能、已确认的路线图或已完成的抗量子改造。

hackernews · cpach · 12月2日 21:26 · [社区讨论](https://news.ycombinator.com/item?id=50736464)

**「背景」** WireGuard 是一个自由及开源的加密 VPN 协议与软件实现，目标是比 IPsec 和 OpenVPN 更轻量、性能更好，因此被大量用于服务器与终端之间的加密隧道。所谓“后量子 WireGuard”，要解决的是让这类隧道在量子计算机足以威胁现有公钥密码之后仍能保持机密性；相关改动会涉及协议握手与密钥交换的设计，这也是它需要先在开发者邮件列表上讨论的原因。该邮件列表本身也是 WireGuard 项目发布版本公告的渠道，2026 年 4 月的 WireGuardNT v0.11 与 Windows 版本消息即出自同一列表。

**「影响」** 由于帖子没有公布握手设计、版本号或时间表，现有 WireGuard 部署目前没有明确的兼容性变更或迁移步骤可执行。

**「社区讨论」** 有评论者表示自己一直在 WireGuard 服务端启用可选的预共享密钥（PSK）选项，认为这是让公网开放端口保持安全的关键；IVPN 员工 burnaway 则贴出该公司较早完成的抗量子 VPN 工作供审阅，并称正在修订改进。另有评论者希望 Tailscale 尽快跟进。这些均为个人经验与诉求，不构成对后量子 WireGuard 现状的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/WireGuard">WireGuard - Wikipedia</a></li>
<li><a href="https://lists.zx2c4.com/pipermail/wireguard/2026-April/009561.html?ref=upstract.com">[ANNOUNCE] WireGuardNT v0.11 and WireGuard for Windows...</a></li>

</ul>
</details>

**标签**: `#WireGuard`, `#post-quantum cryptography`, `#VPN`, `#network security`, `#open source`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 后量子密钥遭遇版本兼容摩擦](https://www.openssh.org/pq.html) ⭐️ 8.0/10

对 macOS 用户而言，后量子 SSH 密钥的可用性受客户端版本影响：macOS 27 自带的 OpenSSH\_10.5p1 可用 ssh-keygen -t mldsa44-ed25519 生成密钥，却无法与运行 OpenSSH 10.6 的服务器配合。该用户改在 10.6 上重新生成同一类密钥后连接成功；由于 OpenSSH 后量子密码学页面正文未提供，具体支持条件和官方建议仍无法核实。

hackernews · pmontra · 12月2日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50734745)

**「背景」** OpenSSH 从 9.0（2022 年）起就把抗量子的密钥协商作为默认选项，以降低“先存储、后解密”的风险。10.4 又引入 Ed25519 与 ML-DSA44 的混合主机/客户端密钥，连接成功时两部分都必须验证；10.6 则加入基于 ML-DSA-44 与 Ed25519 的混合抗量子签名。

**「影响」** 计划使用 mldsa44-ed25519 的 macOS 用户应先核对客户端和服务器版本，不能仅凭密钥生成成功判断互通；上述单一案例中升级客户端并重新生成密钥有效，但并非通用修复。

**「社区讨论」** 另一名评论者报告，Tinyssh 仅实现 DJB 系 NTRU Prime，而不支持 Kyber/Dilithium；其工厂环境中的 Reflections 和 Rocket Bluezone 终端也未实现 NTRU Prime，说明后量子 SSH 迁移还受终端客户端生态制约。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://brnrd.eu/security/2026-08-13/ml-dsa44-ed25519-hybrid-in-openssh.html">ML-DSA44 Ed25519 hybrid in OpenSSH | brnrd - Bernard Spil</a></li>
<li><a href="https://www.c-sharpcorner.com/article/openssh-10-6-adds-post-quantum-signatures-what-server-admins-need-to-know">OpenSSH 10.6 Adds Post-Quantum Signatures: What Server Admins ...</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#post-quantum cryptography`, `#SSH`, `#cryptographic migration`, `#interoperability`

---

<a id="item-tech-news-3"></a>
### [腾讯拟削减英伟达预算，阿里字节加码国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

据路透社报道，因美国收紧海外数据中心高端算力租用限制，腾讯、阿里巴巴和字节跳动正把部分英伟达芯片及算力预算转向国产芯片。腾讯原计划明年投入至少 300 亿元采购英伟达芯片，现拟将其中至多一半转投国内供应商，并加大华为和燧原科技采购；英伟达预算更高的阿里和字节也在同步转移，阿里增持自研平头哥，字节继续采购华为及寒武纪芯片并加码自研。报道同时指出，受先进制程代工收紧和国内扩产受限影响，国产产能短期仍难满足需求，腾讯明年总支出预计回落，阿里也可能下调 20 吉瓦数据中心长期目标。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 此次预算转向的直接背景是美国对海外数据中心算力租用的新限制：据 11 月 27 日的日报报道，英伟达已要求主要制造伙伴暂停向马来西亚、新加坡、泰国和印度尼西亚发运 AI 服务器，新规要求区域云服务商在 90 天内取得出口许可，并核实客户不含受限的中国实体；这四个国家此前是中国 AI 公司获取英伟达处理器的中转地。执法层面同期也在收紧：11 月 25 日的日报提到，美国商务部已将 Megaspeed 及另外 6 家东南亚企业列入贸易黑名单，阿里巴巴在新加坡的子公司 Apex Enterprise Solutions 同样在列，阿里巴巴回应称从未转移受管制的先进计算芯片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says">2026-11-25 — 黄循财：新加坡不会成为规避美国芯片管制的通道</a></li>
<li><a href="https://www.ft.com/content/7838a715-07d4-4605-aa60-21f5af2b2370">2026-11-27 — 英伟达据报暂停对东南亚四国 AI 服务器出货</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#China AI chips`, `#US export controls`, `#cloud infrastructure`, `#semiconductor supply chain`

---

<a id="item-tech-news-4"></a>
### [NSA 后量子密码迁移时间表解读](https://words.filippo.io/nsa-advisory/) ⭐️ 7.0/10

Filippo 的博文对 NSA 的后量子密码建议做了工程解读，重点在于迁移时间表对 TLS、SSH、根证书和硬件信任根的影响，而非发布新算法。评论区引述的 NSA 文本称，RSA 仍被临时允许但须至少 3072 位；2027 年起，新的 NSS 产品不应再内置依赖非抗量子原语的信任根；2030 年底，所有可用设备应完整支持抗量子算法。对运维工程师而言，目前可直接执行的动作主要集中在密钥交换，例如启用混合 ML-KEM/X25519；有评论者指出，Let&\#x27;s Encrypt 尚未提供后量子认证，商用硬件 SSH 密钥也尚不支持 ML-DSA 或混合方案。因此，这篇分析更适合作为迁移规划清单；对非 NSS 环境来说，眼下能执行的环节仍受 CA 和硬件支持限制。

hackernews · jvdheyden · 12月2日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50734452)

**「背景」** 后量子密码（PQC）迁移的核心，是把 TLS、SSH、根证书和硬件信任根中依赖 RSA/ECC 的密钥交换与签名，换成能抵御量子计算攻击的算法。NSA 发布新闻稿及《Immediate Actions to Push Toward Post-Quantum》指南，要求国家安全系统（NSS）立即加速迁移，并设定了 2027 年与 2030 年的节点；这篇博客即是对这些时间表及其工程含义的解读。

**「对产品与运维的影响」** 对产品团队而言，最直接的合规节点是 2027 年：新 NSS 产品不能再把依赖非后量子算法的根证书烧录进设备。对运维团队而言，可先在 TLS/SSH 中优先启用 X25519MLKEM768 混合密钥交换（Chrome 131 已采用该组），但证书链和商用硬件 SSH 密钥仍缺后量子支持，完整迁移受 CA 与硬件厂商进度制约。

**「社区讨论」** 评论区最实质的分歧在于这份建议是否带来新变化：BoppreH 指出，NSA 自 2016 年以来对经典算法的取舍基本一致，即 RSA-3k、避开 256 位曲线，因此认为分析可能过度解读；adrian\_b 则强调，2027 年新产品的信任根限制仍是新的实质约束。另有运维者 ramblurr 认为，当前能做的只有 TLS 密钥交换等少数环节，硬件 SSH 密钥和证书认证仍缺后量子支持，实际迁移更像是在等待生态补齐。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post - Quantum Cryptography ...</a></li>
<li><a href="https://www.qvhinc.com/news/the-nsa-2027-pqc-requirement-changes-what-defense-systems-need-to-be-designed-for-today">The NSA &#x27;s 2027 PQC Requirement Changes What Defense Systems...</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post - Quantum</a></li>
<li><a href="https://guptadeepak.com/post-quantum-key-and-signature-sizes/">PQC Key and Signature Sizes: ML-KEM, ML - DSA , SLH-DSA, Falcon</a></li>
<li><a href="https://proxycove.com/en/blog/post-quantum-tls-scraping-fingerprint-2026">Post-quantum TLS : why JA4 no longer saves</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NSA advisory`, `#cryptography policy`, `#TLS/SSH`, `#software security`

---

<a id="item-tech-news-5"></a>
### [呼吁 Anthropic 与 OpenAI 公开内部前沿模型](https://www.dwarkesh.com/p/no-internal-external-gap) ⭐️ 7.0/10

一篇发表于 Dwarkesh 的观点文章主张，Anthropic 和 OpenAI 应公开发布其内部前沿模型，以缩小实验室内部最强模型与外部可用模型之间的差距。文章将透明度、安全风险以及模型开发者与社会之间的权力不对称作为核心议题。现有信息表明，这只是一项政策倡议，并非两家公司已宣布的模型发布、版本更新或技术披露。

hackernews · jekude · 12月2日 20:28 · [社区讨论](https://news.ycombinator.com/item?id=50735572)

**「背景：所谓“内部—外部差距”」** 文章讨论的“内部—外部差距”，指前沿实验室在内部使用或保留比对外公开发布更强的模型。Horizon 2026 年 11 月 25 日的摘要曾提到，Axios 援引匿名消息人士称，Anthropic 与 OpenAI 的员工正在讨论是否停止公开发布最强模型、改为仅在内部部署（tool-1-1）；12 月 1 日的摘要则记录了 Anthropic CEO Dario Amodei 的说法：每个推进前沿的新模型在最初 14 天内不得用于下一代模型的研究（tool-1-2），这正是评论区所称“递归自我改进公司”论点所针对的做法。

**「社区讨论」** 多位评论者认同应缩小模型实验室与社会之间的权力不对称，但在具体路径上有分歧：有人主张公开最强模型，并批评行业屡次夸大风险、过度封闭；也有人更希望公开架构细节以便学习和评估，同时担心强制公开后的定价规避问题。另有评论指出文章的立场存在逻辑张力——若禁止实验室用新模型继续研发 90 天，却允许公众立即使用这些模型，两者并不一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.axios.com/2026/11/24/anthropic-openai-unreleased-ai-safety-risks">2026-11-25 — Anthropic, OpenAI Staff Discuss Whether Unreleased Models Are Too Risky to Release</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">2026-12-01 — Anthropic bars new frontier models from next-gen R&amp;D for 14 days, delays pretraining</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#frontier models`, `#AI safety`, `#open weights`, `#industry analysis`

---

<a id="item-tech-news-6"></a>
### [英伟达与 SpaceX 据报合作发射太空数据中心](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) ⭐️ 7.0/10

据 The Next Platform 报道，英伟达与 SpaceX 计划合作把数据中心送入轨道，面向 AI 计算负载。报道未披露部署时间、卫星或站点数量、单站功率、轨道参数，以及供电、辐射散热和星间通信方案。因此这目前仍是被报道的合作计划，而非已部署或已独立测得的轨道算力容量。

hackernews · jonbaer · 12月2日 15:41 · [社区讨论](https://news.ycombinator.com/item?id=50730556)

**「背景」** 据 Horizon 2026 年 11 月 27 日的日报收录的报道，FCC 批准 SpaceX 部署最多 100 万颗 Starmind 卫星，在 500 至 1,002 公里高度组成在轨数据处理网络，并要求首颗卫星不晚于 2033 年运行、提交轨道碎片减缓计划。这使“轨道数据中心”从概念进入有明确监管条件的星座部署阶段；评论者则指出，此类设施只能靠辐射排热和太阳能供电，散热与发电面积是必须先算清的物理约束。

**「影响」** 如果该合作进入试点，AI 基础设施团队首先需要拿到每瓦算力的散热面积、供电面积和发射成本，才能判断轨道节点是否适合训练或推理；在此之前，它不能作为地面数据中心的兼容替代容量。

**「社区讨论」** 评论者主要从物理和经济性提出质疑：cloudie78 按 Stefan–Boltzmann 定律估算，维持 1 GW 计算负载在 40°C 约需 2.04 km² 辐射散热面，并以 30% 光伏效率另需约 2.45 km² 太阳能收集面；dasKrokodil 则追问其相对地面可再生能源加闭环冷却的数据中心有何可持续性或盈利优势。另有评论提到轨道卫星对暗夜和射电天文的影响，以及英伟达持有 SpaceX 股份可能带来的财务激励，这些均属评论者观点而非已证实结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geekwire.com/2026/fcc-clears-spacex-million-satellites-starmind-data-center/">2026-11-27 — FCC clears SpaceX for up to one million Starmind data-center satellites</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#SpaceX`, `#space datacenters`, `#AI infrastructure`, `#cooling`

---

<a id="item-tech-news-7"></a>
### [Amber Eye：瞄准顶级《杀戮尖塔》对局的引擎](https://8e9f.github.io/amber_eye/) ⭐️ 7.0/10

Amber Eye 的项目页面公开，介绍了一个以《杀戮尖塔》顶级对局为目标的引擎/模型，并在 Hacker News 上引发讨论。讨论重点包括宏观策略建模和游戏 AI 的可行性，而不只是单场战斗操作。评论还提到，该项目学习的是随机结果真正随机的“理想尖塔”，而非依赖种子 RNG 的“真实尖塔”。

hackernews · gcmeplz · 12月2日 18:38 · [社区讨论](https://news.ycombinator.com/item?id=50733552)

**「背景：种子随机与“理想尖塔”」** 《杀戮尖塔》（Slay the Spire）是一款单人卡牌构筑类 roguelike，抽牌顺序、遗物掉落和敌人行动等随机结果都由带种子的随机数决定，因此熟练玩家可以围绕已知种子提前规划整局路线。评论区有人转述项目页面的说法：Amber Eye 的目标是学习“理想尖塔”，也就是把随机结果当作真正随机抽取，并非针对某个种子逆向求解；这与实战玩家利用种子的思路不同。

**「影响」** 对开发卡牌游戏 AI 的开发者来说，评论中关于 Searing Blow 的争论显示，单卡评分需要把升级路径和构筑条件纳入，否则容易与高水平玩家的策略判断不一致。

**「社区讨论」** 有评论认为，模型把 Searing Blow 评为最差卡，忽略了连续升级带来的边际收益；另有评论解释“理想尖塔”与种子 RNG 的差异，并讨论同类引擎用于《暗黑地牢》或移植到移动端的可能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://slaythespire.wiki.gg/">Welcome to the Slay the Spire Wiki, a collaborative wiki resource that...</a></li>

</ul>
</details>

**标签**: `#game AI`, `#Slay the Spire`, `#AI agents`, `#Hacker News discussion`

---

<a id="item-tech-news-8"></a>
### [Mastodon 5.0 发布：界面更新与审核工具整合](https://lwn.net/Articles/1111126/) ⭐️ 7.0/10

Mastodon 5.0 已发布，这是该 fediverse 开源社交平台的一次大版本更新。官方公布的改动包括若干用户界面调整、把审核工具集中到单一页面，以及一项性能修复：在账户被删除时减少向其他服务器发送的通知数量。来源摘要仅列出这些方向，未给出具体的界面改动清单、升级步骤或兼容性说明。

rss · LWN.net · 12月2日 17:57

**「背景」** Mastodon 是开源的去中心化微博客平台，各实例由不同运营者自行架设，并通过联邦协议与其他实例交换内容和通知，因此像删除账号这样的本地操作也会牵涉向其他服务器发出的消息。5.0 属于项目的大版本号更新，改动同时涉及普通用户界面和站务管理工具两个方面。

**「影响」** 对实例管理员而言，审核工具集中到单一页面意味着处理举报和账户管理的操作入口发生调整；而删除账户时减少跨服务器通知，则直接降低其他实例接收和处理这类通知的负担。

**标签**: `#Mastodon`, `#fediverse`, `#open source`, `#social media`, `#release`

---

<a id="item-tech-news-9"></a>
### [UiPath 论文称 ReAct 智能体以约四分之一成本匹敌 GEPA 提示优化器](https://i.redd.it/8tbdbicv325i1.jpeg) ⭐️ 7.0/10

Reddit 用户 Hairy-Entertainer-79 发帖称，UiPath 的一篇论文提出名为 ReAPO 的方法：只用一个 ReAct 智能体，借助工具运行系统、读取失败样例并直接修改提示词，再根据训练分数决定保留还是回滚这次改动。帖子称，在 6 个公开基准上，ReAPO 与 GEPA 持平或更好，评测运行次数减少 2 至 7 倍，API 花费为 17.4 美元，而 GEPA 为 64.5 美元；在 5 个企业智能体任务中，有 3 个任务优于 GEPA。该说法源自社交平台上的二手摘要，帖子互动量很低，目前未见独立复现或验证，具体结果应以原论文为准。

reddit · r/MachineLearning · Hairy-Entertainer-79 · 12月2日 02:22 · [社区讨论](https://www.reddit.com/r/MachineLearning/comments/1yamipu/react_agent_matches_complex_prompt_optimizers_at/)

**「背景」** GEPA 是 2025 年 7 月提出的反思式提示优化器，它把自然语言反思与多目标进化搜索结合起来：根据新一轮 rollout 产生的反馈反复变异提示，再按帕累托前沿挑选候选（tool-2-1、tool-2-2）；其开源实现强调用尽量少的评估次数进化出高性能变体（tool-2-3）。这类进化式方法通常需要成千上万次评估运行，而 ReAct 式智能体循环让模型在推理与调用工具之间交替，因而有可能由单个智能体直接读取失败样例、改写提示，并依据训练得分保留或回退改动。UiPath 的 ReAPO 论文（arXiv 2611.36061）正是在同一批基准上把这种智能体循环与 GEPA 直接对比；相关数字目前来自论文自述和 Reddit 转述，尚无独立验证。

**「影响」** 对于正在评估提示词优化的团队，这项结果的直接含义是：在引入依赖进化搜索、帕累托前沿和变异规则、需要数千次评测的复杂优化器之前，可以先测试一个带工具的智能体循环，并在自己的任务上多次运行验证其稳定性。帖子也明确建议这样做，而不是直接照搬基准数字。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2507.19457">GEPA: Reflective Prompt Evolution Can Outperform ...</a></li>
<li><a href="https://arxiv.org/pdf/2507.19457">GEPA: Reflective Prompt Evolution Can Outperform ...</a></li>
<li><a href="https://github.com/gepa-ai/gepa">GitHub - gepa-ai/gepa: Optimize prompts, code, and more with ...</a></li>

</ul>
</details>

**标签**: `#prompt optimization`, `#ReAct agents`, `#LLM evaluation`, `#AI research`, `#cost efficiency`

---

<a id="item-tech-news-10"></a>
### [Looped DeepSeek-V4.1：552B 模型循环深度与 1.75 位 Mac 推理](https://blog.tiltastech.com/projects/looped-deepseek-v41-recurrent-depth/) ⭐️ 7.0/10

一篇在 Reddit 分享的项目文章声称，Looped DeepSeek-V4.1 通过循环/递归深度改造，让 552B 参数的 DeepSeek-V4.1 同时变得更聪明、更快，并可在 Mac 上以 1.75 位量化进行本地推理。该条目目前只提供标题和元数据，未见基准测试、代码或复现结果，因此上述效果与 1.75 位 Mac 推理仍属项目作者/分享者的主张，尚未得到独立验证。对想在本地运行超大模型的用户，潜在意义是极低位宽能否抵消 552B 模型的内存与算力门槛，但实际内存占用、吞吐和精度损失均未披露。

reddit · r/LocalLLaMA · EvolvingDior · 12月2日 05:34 · [社区讨论](https://www.reddit.com/r/LocalLLaMA/comments/1yaqe44/looped_deepseekv41_making_a_552b_frontier_model/)

**「背景」** 所谓循环深度（recurrent depth），是指冻结主干模型，只让其中间若干层解码器反复执行，从而在不增加参数量的情况下提高有效计算深度。该项目正是用一个约 3500 万参数的可训练适配器，让 552B 的 DeepSeek-V4.1 循环重跑其中 12 层。至于把模型压到极低位宽、再在本机运行，11 月 25 日的日报曾报道三元量化模型 Bonsai 2.5 27B：它以 1.76 bit、5.93 GB 权重在 llama.cpp 的 Metal、CPU 后端本地运行，厂商称其基准表现接近 FP16 版本，可作为理解此次宣称的 1.75-bit Mac 推理的参照。

**「对本地部署者的实际影响」** 对本地推理用户而言，这个项目的价值取决于 1.75 位量化能否在真实 Mac 上兑现：按 llama.cpp 生态的通用做法，量化是把权重从 16 位浮点压到 8 位、4 位等更低精度以降低内存占用并提升速度，而 1.75 位比常见的 4 位激进得多，质量损失也更难预测。因此在项目方给出可复现的评测之前，打算尝试的人应先在自己的机器上实测内存占用与输出质量，再决定是否用它替代现有的 4 位方案，而不宜仅凭“更聪明、更快”的说法就直接切换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tldr.tech/story/30af643e-36fb-41c0-a9ed-2852c9ceb406">Looped DeepSeek-V4.1: Making a 552B Model Smarter and… | TLDR</a></li>
<li><a href="https://pasqualepillitteri.it/en/news/38443/looped-deepseek-v41-552b-model-runs-on-a-mac">Looped DeepSeek 4.1 arrives, a 552B model that runs on a Mac</a></li>
<li><a href="https://prismml.com/news/bonsai-2-5-27b">2026-11-25 — 三元量化 Bonsai 2.5 27B 发布：5.93GB 本地跑智能体</a></li>
<li><a href="https://llama-cpp.com/">Llama.cpp - Run LLM Inference in C/C++</a></li>

</ul>
</details>

**标签**: `#local LLMs`, `#model optimization`, `#low-bit quantization`, `#recurrent depth`, `#DeepSeek`

---

<a id="item-tech-news-11"></a>
### [RecursiveSI 发布 Flint 1.1：40B-MoE 编码代理模型](https://huggingface.co/RecursiveSI/flint-v1.1) ⭐️ 7.0/10

RecursiveSI 发布 Flint 1.1，这是一个面向编码代理的混合专家模型，总参数 39.8B、每 token 约激活 2.5B；仓库提供 BF16 检查点、模型配置、分词器、聊天模板和 SGLang 服务套件，量化版本则另行面向 NVIDIA 与 Apple Silicon 运行时准备。发布说明称，该版本相较 Flint 提升了代理式编码、工具调用和跨执行框架泛化能力，并给出 Terminal-Bench 2.1 64.5%、SWE-bench Pro v2 91.5%、SWE-bench Verified 76.6%、MCP-Atlas（过滤后）66.8%、WideSearch 66.6% 和 IFEval 96.2% 的成绩，同时称其显著减少编码代理框架中的工具调用错误，并在 4-bit 量化下保持准确率。上述基准与量化表现均为发布方自报，尚无可用的独立复现结果。

reddit · r/LocalLLaMA · Skyline34rGt · 12月2日 17:28 · [社区讨论](https://www.reddit.com/r/LocalLLaMA/comments/1yb4rik/recursivesiflintv11_moe_40ba25b/)

**「背景」** Flint 1.1 是 Recursive（Hugging Face 组织名 RecursiveSI）对初代 Flint 的更新版本。根据 Recursive 的发布说明，初代 Flint 同样是总参数约 400 亿、每 token 激活约 25 亿的 MoE 模型，定位是在本地硬件上快速完成智能体编码，并称由一支小团队“从零构建”，耗时不到四个月。第三方模型目录则把 2026 年 10 月 21 日的 Flint 版本标注为 Apache 2.0 许可。1.1 版沿用相同的参数规模，改进集中在智能体编码、工具调用和跨 harness 泛化上。

**「影响」** 希望本地或私有环境部署编码代理的开发者，可以先用 BF16 加 SGLang 服务套件，或使用另行准备的 NVIDIA、Apple Silicon 量化版本及 unsloth 的 GGUF 版本进行评估；但由于基准和 4-bit 表现均为自报，投入生产前应在自己的代理框架和代码库上复测工具调用兼容性与实际准确率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://recursive.com/updates/introducing-recursive-flint">Introducing Flint - Recursive</a></li>
<li><a href="https://www.namoclaw.ai/models/recursive/flint-v1.0-20261021">Recursive Flint: Free 40B MoE Coding Agent Model (2.5B Active ...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#coding-agents`, `#mixture-of-experts`, `#open-models`, `#SWE-bench`

---

<a id="item-tech-news-12"></a>
### [微软称 11 月 Outlook 近一天中断或拖累 M365 营收增速](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

微软商业业务 CEO 阿尔托夫 12 月 1 日表示，11 月 Outlook 服务中断近一天，预计将拖累 Microsoft 365 商业云业务营收同比增速 1 至 2 个百分点。CNBC 报道称，此次中断造成的营收损失可能接近 5 亿美元，微软股价当天因此下跌 2%。阿尔托夫称，欧洲和亚洲用户受影响更重，微软将按服务级别协议承担相应代价。

telegram · zaihuapd · 12月2日 07:30

**「Microsoft 365 商业云」** Outlook 是 Microsoft 365 套件中的邮件与日历服务，企业客户通常通过 Microsoft 365 商业云订阅使用。该订阅业务的营收增速因此与 Outlook 等在线服务的可用性直接相关；微软表示此次中断将按服务级别协议承担相应代价。

**「影响」** 受此次近一天中断影响的 Microsoft 365 商业客户可按服务级别协议获得服务抵扣，微软已表示将承担相应代价；其中欧洲和亚洲客户受影响更重，相关企业应核对自身是否符合抵扣条件，并将这次中断纳入对 Outlook 可用性的评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://qz.com/microsoft-outlook-outage-cloud-revenue-growth-120226">Microsoft Outlook outage should cut cloud growth 1 to 2 points</a></li>
<li><a href="https://www.newsmax.com/us/microsoft-outlook-tech-outage/2026/12/02/id/1278179/">Microsoft: Outlook Outage May Cost Nearly $500 Million - Newsmax</a></li>

</ul>
</details>

**标签**: `#Microsoft 365`, `#Outlook outage`, `#cloud reliability`, `#SLA`, `#tech industry news`

---

<a id="item-tech-news-13"></a>
### [中科院空天院演示 1 Tbps 激光通信](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中国科学院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信实验，最高下行速率达到 1 Tbps，并称刷新国内激光通信速率纪录。实验在较强大气湍流条件下进行，实现小时级稳定零误码传输，传输效率保持在 95%以上。研究团队表示，该方案可为遥感卫星和 6G 卫星网络提供 Tbps 级通信技术方案；但这是一次地面实验，并非已部署的卫星通信服务，目前也没有独立验证结果。

telegram · zaihuapd · 12月2日 10:40

**「背景」** 星地激光通信利用激光束在卫星与地面站之间传输数据，速率潜力大，但激光需要穿过大气层，湍流会造成信号起伏，因此长时间维持稳定链路是工程难点。IT 之家相关报道指出，Tbps 级星地激光通信目前国内外尚无成熟的工程技术方案，是激光通信领域的重点攻关方向。

**「影响」** 如果该方案后续与星载光通信终端结合，卫星单次过境可下传的遥感数据量有望显著提高；但现阶段仍需验证星载终端的体积、功耗、跟瞄精度及与地面站的兼容性，1 Tbps 不代表现役卫星已具备这一能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫星网络，我 国 完成 Tbps ...</a></li>

</ul>
</details>

**标签**: `#laser communications`, `#satellite networks`, `#6G`, `#optical wireless`, `#China research`

---

<a id="item-tech-news-14"></a>
### [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

小米于 12 月 2 日发布具身智能模型 Xiaomi-Robotics-U1，将多视角生成与编辑统一在一个模型中，支持迁移、替换、添加、移除、移动五类编辑操作。小米称，在自建评测集上，该模型的总分、指令遵循和多视角一致性三项得分最高；当每项任务仅有 1—8 小时真实示范数据时，用编辑数据训练 Xiaomi-Robotics-1 后，其在未见环境中的五项任务平均成功率从 11.1%升至 82.2%。上述结果均为小米自报，评测集由小米自建，来源未提供论文或独立验证。

telegram · zaihuapd · 12月2日 11:42

**「背景」** 论文摘要指出，视觉多样性对于从有限示范中学习机器人策略至关重要，因此用生成模型合成或编辑多视角观测，成为扩充训练数据的一条路径。Xiaomi-Robotics-U1 的项目页面和论文摘要称，它是 34B 参数的自回归模型，是此前 Xiaomi-Robotics-U0 的后继；它直接对机器人头部和双腕三个相机的视觉 token 做下一 token 预测来生成目标图像，而不依赖任务特定的扩散去噪。这也有助于理解本次“统一生成与编辑”的定位：在同一个模型中完成场景生成和五类多视角编辑，再把编辑后的示范用于策略训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>
<li><a href="https://arxiv.org/abs/2612.01730">[2612.01730] Xiaomi-Robotics-U1: Controllable Multi-View ...</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#multiview generation`, `#data augmentation`, `#Xiaomi`

---

<a id="item-tech-news-15"></a>
### [OpenAI 模型可经 AWS AI Factories 在客户自有数据中心运行](https://x.com/OpenAI/status/2128193948124619259) ⭐️ 7.0/10

OpenAI 于 12 月 2 日宣布，客户可通过 AWS AI Factories，在自有数据中心内借助 Amazon Bedrock 运行 OpenAI 模型。按照这一安排，亚马逊云科技负责搭建并运营专用基础设施，模型推理在客户的安全边界内完成。客户还可以继续使用其在 AWS 区域中使用的 Amazon Bedrock API。这一消息属于厂商公告，未披露可用的具体模型、定价、上线时间或适用区域等细节。

telegram · zaihuapd · 12月2日 19:49

**「背景」** Amazon Bedrock 是亚马逊云科技的托管基础模型服务，客户通过统一 API 调用模型。12 月 2 日 TechCrunch 报道称，AWS 首次让 Anthropic Claude 通过 AI Factories 和 Bedrock 在客户本地环境运行，即把专用 AWS 基础设施部署到客户数据中心；这表明 Bedrock 的模型分发已从 AWS 区域延伸到客户自有设施。

**「影响」** 对于受数据驻留或合规要求约束、模型推理必须在自有设施内完成的企业，这一方式可以让它们在不把推理移出自身安全边界的前提下调用 OpenAI 模型，并沿用现有的 Bedrock API 调用方式，从而降低改造客户端的成本。不过在公告未说明具体模型清单、计费方式和可用时间的情况下，有部署意向的团队需要先向 AWS 或 OpenAI 确认这些条件，再决定是否迁移现有工作负载。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on-premises... | TechCrunch</a></li>
<li><a href="https://aws.amazon.com/bedrock/">Amazon Bedrock – Build genAI applications and agents at production...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AWS`, `#Amazon Bedrock`, `#enterprise AI`, `#data sovereignty`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [沃伦·巴菲特去世，享年 96 岁](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 9.0/10

伯克希尔·哈撒韦宣布，沃伦·巴菲特于周二去世，享年 96 岁。他执掌伯克希尔六十年，年化复合回报接近 20%，约为标普 500 指数的两倍。

rss · CNBC Finance · 12月2日 01:10

**「背景」** 他已于 2025 年底卸任 CEO，由格雷格·阿贝尔接任；今年 9 月又改任名誉董事长，董事长一职由其子霍华德接任。

**标签**: `#Warren Buffett`, `#Berkshire Hathaway`, `#obituary`, `#investing`, `#corporate leadership`

---

<a id="item-finance-news-2"></a>
### [中国对大型人形机器人及相关技术实施出口管制](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

中国商务部和海关总署联合公告，自 12 月 29 日起对重量至少 80 公斤（含电池；不含电池为 65 公斤）的大型人形机器人，以及数据采集、模型训练系统、操作系统等专有技术实施出口管制，出口需向商务部申请许可证；公告以国家安全为由，并指出这些物项可能被他国民用和军用。

rss · CNBC Finance · 12月2日 13:11

**「背景」** 中国此前已在其他技术领域实施出口管制，并从 9 月起限制违反技术出口管制的人员出境；美国联邦通信委员会则在 7 月下旬以网络安全为由，限制进口人形机器人等“先进机器人设备”。中国是全球人形机器人硬件的主要供应国（据一项搜索结果约占全球产量的 85%），但本土整机厂商仍依赖美国等国家的零部件。

**「影响」** 此举直接影响中国人形机器人厂商及其供应链：Counterpoint 分析师 Shaochen Wang 表示，这不是全面禁令、合规的出口许可申请仍会获批，但预计供应链多元化将加快，合规成本上升会迫使企业更谨慎地设计产品。

<details><summary>参考链接</summary>
<ul>
<li>China is tightening its grip on robotics technology. Beginning December 29, 2026, China will ...</li>

</ul>
</details>

**标签**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#national security`, `#supply chains`

---

<a id="item-finance-news-3"></a>
### [智库预计美国总人口 2026 年或现 1790 年以来首次年度下降](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

美国企业研究所和布鲁金斯学会预计，受特朗普政府收紧移民政策影响，美国总人口 2026 年可能出现自 1790 年有统计以来的首次年度下降，全年移民净流出 61.5 万人，超过同期人口自然增量。这一数字是智库预测，而非官方统计数据。

telegram · zaihuapd · 12月2日 11:59

**「背景」** 布鲁金斯学会与美国企业研究所分别是中间偏左和中间偏右的智库；美国人口普查局 2023 年曾预测，美国人口到 2081 年才会开始下降，晚于两家智库当前估算的 2026 年。

**「影响」** 两家智库估计，与每年净流入约 100 万人的基准情形相比，移民减少或将使 2026 年美国 GDP 增速降低 0.16 至 0.21 个百分点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6251474-us-population-set-shrink-migration-impact/">US population to decline for first time: Analysis - The Hill</a></li>

</ul>
</details>

**标签**: `#US demographics`, `#immigration policy`, `#GDP growth`, `#population decline`, `#think tank forecast`

---