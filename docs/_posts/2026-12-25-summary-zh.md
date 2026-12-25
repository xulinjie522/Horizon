---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 34 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Arm Hackintosh 搭配 AMD RDNA3 自定义 Metal 驱动](#item-tech-news-1) ⭐️ 8.0/10
2. [黄仁勋：英伟达将成前沿 AI 模型公司](#item-tech-news-2) ⭐️ 7.0/10
3. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10
4. [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53](#item-tech-news-4) ⭐️ 7.0/10
5. [腾讯混元开源 Hy4.1 flash：220B MoE、1M 上下文](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置赴港 IPO 并转向京东纾困](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Arm Hackintosh 搭配 AMD RDNA3 自定义 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了一套在 Arm 平台上运行的 Hackintosh，并为其接入了面向 AMD RDNA3 GPU 的自定义 Metal 驱动。该项目将 macOS-on-Arm 实验与原本缺少官方 Metal 驱动支持的 AMD 显卡结合起来。现有材料未提供安装步骤、性能数据或兼容性范围，因此其可复现性和稳定程度仍不明确。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 指在非苹果硬件上引导并运行 macOS 的做法；多位评论者提到，苹果转向自研 Arm 芯片并终止对 Intel Mac 的支持后，他们原以为这条路会走到尽头，而评论者 matthewfcarlson 也指出，这类机器甚至会混入苹果的崩溃报告排查中。另一方面，评论者 steelbrain 表示 Metal 相当复杂，且并不向 GPU 驱动作者提供规范，这使得在非苹果显卡上实现 Metal 支持缺乏公开文档可依。

**「社区讨论」** 一位评论者指出，Metal 并未为 GPU 驱动作者提供公开规范，并建议用其 metal2vulkan 一致性测试套件验证该驱动。另有评论者关注，在 Apple 转向自研 Arm 芯片并放弃 Intel 支持后，Hackintosh 仍能通过这类方案延续，但实现成本可能更高。

**标签**: `#hackintosh`, `#arm`, `#metal`, `#gpu-drivers`, `#amd-rdna3`

---

<a id="item-tech-news-2"></a>
### [黄仁勋：英伟达将成前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据该条目报道，英伟达首席执行官黄仁勋表示，英伟达将转型为前沿 AI 模型公司。评论中引用的讲话还称，在存在疑问的环节，英伟达将通过整个供应链保留技术所有权，并以“出租而非出售”芯片的方式推进硬件即服务。该条目只有聚合站标题和社区评论，未附原始公告、讲话全文、具体产品路线或时间表，因此转型的实际范围以及“前沿模型公司”的具体含义尚无法核实。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** Nvidia 的传统角色是向云厂商与 AI 模型开发者出售 GPU，而 OpenAI、Anthropic 等前沿实验室既是其客户，也在自研芯片——这也是评论者怀疑其既卖芯片又做前沿模型会与客户直接竞争的由来。11 月 24 日的日报曾报道，Nvidia 董事会在美国高级官员介入后恢复了 Jensen Huang 的 CEO 职务，他此前辞职约 11 天，因此本次表态发生在其回归约一个月后。另据《卫报》报道，美国工业与安全局（BIS）的出口管制生效后，大量 Nvidia 先进芯片订单未能完成，二手 AI 芯片市场随即出现供给过剩；这一监管与库存状况是理解 Huang 提出“在整个供应链中保留技术所有权”“与其卖产品不如出租产品”等说法的背景。

**「对客户关系与部署方式的影响」** 若 Nvidia 真的转向以保留芯片所有权、按订阅方式提供算力（硬件即服务）并直接训练前沿模型，它将从供应商变成与 OpenAI、Anthropic 等大客户正面竞争的一方；有 HN 评论者认为这些客户本就在自研 GPU 与 ASIC，这构成了 Nvidia 这么做的动机，而《纽约时报》报道称 Nvidia 过去一年已通过大举投资开放权重模型，成为 Anthropic 与 OpenAI 主导地位的制衡力量（tool-3-1）。另有评论者指出，工厂机器人等场景出于延迟、断网安全和连续性考虑，要求把推理硬件放在本地，因此针对这类客户的订阅式算力方案存在适用边界（tool-3-2）。上述影响的前提是该说法成立，而目前仅有标题与社区讨论，尚无官方公告文本，具体范围未获证实。

**「社区讨论」** 评论者意见不一：有人认为英伟达是在借芯片追踪与监管要求转向硬件订阅，也有人担心其进入模型层后会与 OpenAI、Anthropic 等现有客户竞争，并指出这些客户可能自研 GPU 或 ASIC。另有评论认为，工厂机器人等场景因延迟、安全和断网连续性要求，更可能需要本地推理硬件，并质疑英伟达能否吸引训练前沿模型所需的人才。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html">2026-11-24 — Nvidia Board Reinstates Jensen Huang as CEO After U.S. Government Input</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/23/cancelled-nvidia-orders-spark-glut-in-secondhand-ai-chip-market">Cancelled Nvidia orders spark glut in secondhand AI ... | The Guardian</a></li>
<li><a href="https://www.nytimes.com/2026/12/21/technology/nvidia-ai-open-weight-models-openai-anthropic.html">Nvidia ’s Political Problems Complicate a Drive to Make A.I. a Commodity</a></li>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI business strategy`, `#hardware-as-a-service`, `#AI competition`, `#robotics inference`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院已下令 Meta 停止在荷兰销售智能眼镜，理由是这类产品给旁观者带来隐私风险，涉及日常场景中的拍摄。据评论中引用的判决表述，法院认为，当一些人日常佩戴 Meta 眼镜时，他人将不得不分辨普通眼镜与 Meta 眼镜，并查看是否有 LED 灯来判断自己是否正在被拍摄。该命令针对的是在荷兰的销售；目前材料未说明涉及哪些具体型号、生效时间，也未说明 Meta 是否将上诉。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景：带摄像头的 Meta 智能眼镜为何引发争议」** 争议产品是 Meta 与眼镜厂商 Luxottica 旗下 Ray-Ban 品牌合作推出的智能眼镜，内置摄像头并带有录制提示灯；在本次裁决之前，该产品已在荷兰市场销售。此案的关键前提是旁观者同意问题：佩戴者戴着外观接近普通眼镜的设备即可拍摄，周围人只能自行判断对方戴的是否为 Meta 眼镜、以及镜框上的指示灯是否亮起；据《卫报》报道，法院认定这类设备的使用可能造成「大规模和结构性」的隐私侵害，因而下令立即停售。

**「影响」** Meta 在荷兰的智能眼镜销售必须暂停，潜在买家将无法通过常规渠道购买该产品；法院对旁观者难以识别拍摄状态的担忧，也使 LED 提示等现行设计成为合规审查的关注点。

**「社区讨论」** 评论中有人质疑，商店和路人早已在使用摄像头，为何只针对智能眼镜，并追问隐藏拍摄是否同样会被禁止；另一名评论者则表示，荷兰刑法（第 139a–b、441b 条）已禁止秘密拍摄陌生人和秘密录音，未经同意发布还可能承担民事责任。还有评论者指出，诉讼中 Luxottica 也被起诉，而 Meta 眼镜所依托的 RayBan 品牌在公共讨论中很少被提及。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#privacy`, `#regulation`, `#Meta`, `#wearables`

---

<a id="item-tech-news-4"></a>
### [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

上游 anacron 被曝自 2025 年 12 月起含有后门，受影响版本为 2.3-46 至 2.3-53；Debian 稳定版不受影响（trixie 为 2.3-43），但 Ubuntu 26.10 和 Kali Linux 已发布受影响的包。评论指出后门会从 /tmp 读取载荷，有用户在虚拟机用无害载荷测试发现，anacron 运行后会给相关文件加上邮件头，使约 4096 字节的文件增至约 4300 字节，因此仅按文件大小查找可能漏检。在文件未被删除的情况下，可用 sudo grep -laF &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; /tmp/anacron-\* 检索。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 用于补跑系统休眠或关机期间错过的定时任务，常在桌面和笔记本配置中默认安装。根据公开安全列表的审计描述，受影响版本把后门藏在一次哈希校验“修复”中，使攻击者能以 root 权限执行 /tmp 下 SHA-256 匹配的 4KB 载荷；该代码据称自 2025 年 12 月起被带入。

**「影响与处置」** 根据讨论中的版本核查，影响范围集中在 Debian testing/sid、Ubuntu 26.10（桌面版默认安装 anacron）及 27.04 每日构建镜像、Kali Linux 等打包了 2.3-46 至 2.3-53 的发行版；Debian stable（trixie 为 2.3-43）用户不受影响，但使用 Debian testing Live 镜像的用户仍在范围内。由于后门从 /tmp 读取载荷，只有当攻击者已能在该目录写入文件时才会被触发，因此受影响主机应先按发行版升级或移除受影响版本，并检查 /tmp 下是否残留 anacron 处理过的文件（有讨论者指出 anacron 会为其添加邮件头，使文件大小超过 4096 字节，可按其中的 Message-ID 特征检索，但若文件已被删除则无法发现）。

**「社区讨论」** 有评论者质疑，这样一个对陈旧稳定软件包的大幅改动为何能通过合并审查，担心只是例行盖章；也有人追问攻击目标，指出载荷需从 /tmp 读取、至少要求写文件能力，并疑惑为何这看起来只实现本地提权。目标尚未明确，这些分析属于社区推测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/">SecLists.Org Security Mailing List Archive</a></li>
<li><a href="https://freenode.net/">freenode</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#backdoor`, `#anacron`, `#Linux packaging`, `#open source`

---

<a id="item-tech-news-5"></a>
### [腾讯混元开源 Hy4.1 flash：220B MoE、1M 上下文](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯混元于 12 月 24 日发布并开源 Hy4.1 flash，这是一款总参数 2200 亿、每 token 仅激活 120 亿的 MoE 模型，支持图文输入和 100 万 token 上下文。官方称其 OSWorld 2.1 任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点，并重点补强办公、前端开发与电脑操作能力；该成绩为厂商自报数据。模型定价与 Hy4 flash 持平，旗舰 Hy4 同步更新以减少过度思考、节省 token，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4 flash 是腾讯 Hy 系列此前发布的 flash 档模型，也是本次 Hy4.1 flash 的同系列前序模型。Horizon 11 月 26 日日报曾报道，腾讯通过 AngelSlim 压缩工具开源了 Hy4 flash 的 GGUF 量化权重，最小 IQ2-AH 版本约 125.73 GiB，并称可在 64 GB Mac mini 上借助 Strata 卸载框架运行。

**「适配与验证要点」** 对现有 Hy4 flash 的 API 调用方来说，新模型定价持平而 OSWorld 2.1 成功率提高 6.8 个百分点，可在不增加预算的情况下切换；但自部署方仍需承担 2200 亿总参数带来的显存与部署开销，120 亿激活参数只削减推理算力，并不缩小权重体积。评估其电脑操作能力时应注意 74.9% 属厂商自报：OSWorld 2.1 为 108 项长程任务基准，公开榜单目前收录的 8 个模型得分分布在 74.2%–87.2% 之间，且这 8 个模型均无独立验证结果，因此建议在自有工作流上另行实测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/o0xxShVQX6g2UllrrEv1WQ">2026-11-26 — Tencent open-sources Hy4 flash GGUF weights, runs on 64 GB Mac mini</a></li>
<li><a href="https://vectorwire.ai/benchmarks/computer-use-osworld-2-1">Computer use ( OSWorld - 2 . 1 ) Leaderboard — Model Scores</a></li>
<li><a href="https://snorkel.ai/osworld-2-1-long-horizon-computer-use-evaluation/">OSWorld 2 . 1 : Long-Horizon Computer - Use Benchmark | Snorkel AI</a></li>

</ul>
</details>

**标签**: `#open-source models`, `#LLMs`, `#computer-use agents`, `#Mixture-of-Experts`, `#long context`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置赴港 IPO 并转向京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

路透社援引约 20 名知情人士报道，追觅已搁置原定 2027 年的赴港 IPO 计划（前轮估值约 700 亿元人民币），并在地方政府基金审批收紧后转向京东寻求纾困；具体条款未披露。报道称，追觅旗下 Sky Factory 关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元；其卫星、造车和航空业务已陆续关停，内部软件显示员工四个月内由约 2.3 万人减至 1.3 万人。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅（Dreame）以扫地机器人起家并跻身全球市场前列，创始人俞浩此前将业务扩展至电动车、卫星和航空等领域；今年 8 月，公司把撤下原定次年推出的豪华电动车项目称为“主动战略选择”。

**「影响」** 这轮收缩直接涉及约 1 万名员工岗位，并波及参与出资的地方政府基金及这些基金投向的 80 余家初创企业。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/chinese-vacuum-maker-dreame-winds-down-carmaking-project-state-media-reports-2026-08-26/">Chinese vacuum maker Dreame withdraws &#x27;Star Project&#x27; to ...</a></li>
<li><a href="https://cn.tradingview.com/news/reuters.com,2026:newsml_L6S47Y05R:0/">《独家新闻》追觅如何从坐拥20亿美元政府承诺，走到需要纾困 — Tradin...</a></li>

</ul>
</details>

**标签**: `#Dreame`, `#公司财务困境`, `#地方政府基金`, `#IPO暂停`, `#裁员与纾困`

---

