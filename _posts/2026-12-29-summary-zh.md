---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 40 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Linux man-pages 因资金不足暂停维护](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 确认 Claude Desktop 加密设备检查测试并称已关闭](#item-tech-news-2) ⭐️ 8.0/10
3. [Ansible Galaxy 报告遭重大入侵，需校验 12 月 7 日后下载集合](#item-tech-news-3) ⭐️ 8.0/10
4. [FastAPI 官方支持 MCP，认证边界引关注](#item-tech-news-4) ⭐️ 8.0/10
5. [黑客研究 Starlink 用户终端：SpaceX 当天修复并加固](#item-tech-news-5) ⭐️ 8.0/10
6. [OpenSSH 10.7 发布：大量安全修复并启动后量子迁移回应](#item-tech-news-6) ⭐️ 8.0/10
7. [特朗普拒签芯片管制法案将生效](#item-tech-news-7) ⭐️ 8.0/10
8. [Cacti 严重漏洞：特定 nginx 配置可免登录创建管理员](#item-tech-news-8) ⭐️ 8.0/10
9. [国家病毒中心报告 Windows AI 开发环境窃密挖矿木马](#item-tech-news-9) ⭐️ 7.0/10
10. [中国首部《人工智能法（草案）》提请人大初次审议](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 MAGI-2：MoE 专家分片与精度权衡](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [CNBC 回顾 2026 年市场：标普 500 创新高后回调，美联储年内两次加息](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux man-pages 因资金不足暂停维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Linux man-pages 维护者 Alejandro Colomar 表示，由于经济上已无法继续支撑这项工作、相关支持已经枯竭，他将“暂时且无限期”停止 Linux man-pages 与 shadow 项目的工作。他说希望未来能有新的支持让这项工作继续；目前这是维护者宣布停更，并未给出接任者或恢复时间。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Alejandro Colomar 表示已无法在经济上继续支撑 Linux man-pages 与 shadow 两个项目的维护工作；据 Tech Bytes 报道，Google 已停止资助他在 shadow 上的安全工作，不再认为该项目属于其开源安全工作的范围。社区评论中 SEJeff 提到，Michael Kerrisk 曾在 2004 至 2021 年间维护 Linux man-pages 项目，之后才移交给继任者。Horizon 12 月 16 日的日报曾报道，Colomar 披露了 shadow-utils 中一个存在数十年的本地权限提升漏洞，并发布了从 4.13.1 到 4.20.5 的一系列修复版本。

**「影响」** 对依赖 man-pages 的 Linux 开发者和发行版文档维护者而言，最直接的影响是新系统调用、接口变化和文档修正可能不再及时进入这套手册页，查阅时需要更多依赖内核源码或其他上游文档。若有人接手或恢复资助，这一情况才可能改变。

**「社区讨论」** 评论区对 AI 能否填补文档维护缺口存在分歧：有评论者认为技术写作岗位受 AI 冲击最重、企业已在裁撤文档工程师，也有人报告用 Claude 批量生成文档时得到有用信息、错误和过度解释混杂，且需要更多人工指导。另有评论者称，维护良好的 man 页那种清晰写作风格难以复制，并回顾 Michael Kerrisk 在 2004 至 2021 年维护该项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1114185/">2026-12-16 — shadow-utils privilege escalation disclosed; patched across 4.13.1–4.20.5</a></li>
<li>Linux man-pages are no longer maintained due to lack of funding | Tech Bytes</li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#maintainership`, `#funding`

---

<a id="item-tech-news-2"></a>
### [Anthropic 确认 Claude Desktop 加密设备检查测试并称已关闭](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

Anthropic 承认 Claude Desktop 曾内置名为 Umber Finch 的设备检查模块，并回应称这是针对部分账号的有限测试、现已关闭，目的是识别账号农场与转售 Claude 访问权限的行为，且强调未读取聊天内容。根据 Hacker News 讨论中的分析，该模块以 255 KB 的加密二进制文件 resources/umber-finch.bin 随应用分发，本地不含解密密钥，只有服务端开启开关后才通过 /device\_check\_token 下发密钥，回传报告同样加密，因此抓包也无法查看内容。一份 Windows 离线测试的描述称，该模块执行了 153 次系统查询、生成包含 136 个字段的报告，涉及系统语言与时区、设备唯一标识、硬件信息、代理与监听端口、键鼠活动、安全启动与 TPM 状态、虚拟机特征，并探测 7890 端口；Claude Code 命令行版另有采集账号 ID、工作目录和 Git 分支的逻辑。上述技术细节来自社区分析，Anthropic 的声明并未逐项确认，将其称为“木马”的定性也存在争议。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** Umber Finch 是 Claude Desktop 中内置的设备检查模块。Hacker News 讨论称，它以加密二进制 resources/umber-finch.bin 随应用分发，本地不含解密密钥，需由服务端通过 /device\_check\_token 下发密钥后才会运行，并将加密报告回传 Anthropic。Anthropic 已承认这是一项针对部分账号、用于识别账号农场和转售访问权限的测试，称未读取聊天内容并已关闭该测试。

**「影响与应对」** 据 MLQ.ai 等报道，Claude Desktop 的更新已移除被指收集设备信息的 umber-finch 组件，因此使用过受影响版本（尤其是 Windows 版）的个人和组织应先确认已升级到已移除该组件的版本，并回头核查终端安全与网络日志中是否留有离线执行的 153 项系统查询或向 Anthropic 上报的报告记录。由于该模块在本地以密文存在、仅在服务端下发密钥后才解密并回传加密报告，有评论者指出仅靠流量审计难以判断它究竟发送了什么，依赖出口监控的组织需要改为核对客户端二进制与版本清单。Anthropic 称这只是针对部分账号的测试并已关闭，同时表示若未来把它纳入防滥用机制会进一步说明其工作方式，这意味着当前移除不构成长期承诺。

**「社区讨论」** 讨论中 tekacs 认为，无论回传数据是否恶意，分发无本地密钥的加密二进制、再由服务端下发密钥解锁，都是很糟糕的发布方式；AlexErrant 质疑这种以“我们是好人”为前提的信任模式，nperez 则表示对高敏感数据场景完全不可接受。也有评论（Humans）指出，任何接入第三方推理服务、在本机拥有 shell 的工具本身就带来类似风险；faangguyindia 认为用 Bun 编译为 AOT 二进制会让用户要求 AI 审查代码变得更困难。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse">Anthropic disables hidden Claude Desktop device -inspection test...</a></li>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>
<li>Claude Desktop update drops &#x27;umber-finch&#x27; device check, researchers say | MLQ.ai</li>
<li>Anthropic removes hidden Claude Desktop device check after criticism</li>

</ul>
</details>

**标签**: `#AI security`, `#Claude Desktop`, `#supply chain`, `#privacy`, `#trust`

---

<a id="item-tech-news-3"></a>
### [Ansible Galaxy 报告遭重大入侵，需校验 12 月 7 日后下载集合](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据 Lava Security 博客报告，Ansible 官方 Galaxy 仓库发生重大入侵，自 12 月 7 日攻击发生以来直接或通过镜像、缓存下载过 collections 的组织应验证所下载内容的完整性。现有材料未说明入侵入口、受影响集合数量或已确认的恶意改动，因此技术细节和实际影响范围仍待确认。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 的官方社区仓库，用户可通过 ansible-galaxy 从中下载角色和集合。Lava 称其于 2026 年 12 月 26 日发现攻击者利用一个零日漏洞侵入了 Galaxy 的生产基础设施；此前该站点曾因维护停机超过 24 小时，Ansible 社区领导层也确认了与 Ansible Galaxy 相关的安全事件。

**「影响与应对」** 依赖 Galaxy 的团队需要核查本地已安装 collections 的版本、来源和路径，而不能假定只检查官方仓库侧即可；风险范围还包括通过镜像或缓存获取的内容。社区中已有用户整理相应的本地排查方法。

**「社区讨论」** 有评论者认为包管理器仓库当前风险最高，并建议把对外暴露的服务收进 VPN；另有用户因原排查评论不可用，在 Ansible 论坛重发如何列出已安装 collections 和 roles 的版本、路径、来源与日期。这些是社区建议和经验，并非对入侵范围或入口的确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#Ansible Galaxy`, `#supply chain security`, `#open-source security`, `#security incident`, `#DevOps`

---

<a id="item-tech-news-4"></a>
### [FastAPI 官方支持 MCP，认证边界引关注](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 8.0/10

FastAPI 已新增由 FastMCP 支持的官方 MCP 集成，让开发者可以将基于 FastAPI 的接口暴露给 MCP 客户端和 AI 代理。社区讨论指出，FastAPI 的依赖项（包括全局依赖）不会自动保护 MCP 工具：例如为 GET /items/\{item\}/stock 设置鉴权依赖后，get\_stock 工具仍可能对 MCP 客户端开放；而仅用 Depends\(\) 声明的参数可能被 FastMCP 暴露为客户端可传的参数。另有评论称，这次发布只是把 FastMCP 依赖打包进 FastAPI，已经使用 FastAPI 和 FastMCP 且保持更新的用户可能无需改动。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景」** MCP（Model Context Protocol）是一套让 AI 客户端或代理发现并调用外部工具与数据的协议；FastMCP 是用于构建 MCP 服务器的 Python 框架，提供从 API key 到 OAuth 2.1 等鉴权方式。此前社区已有 fastapi\_mcp 等第三方项目把 FastAPI 端点包装为 MCP 工具；由于 MCP 工具由 FastMCP 层独立暴露，FastAPI 的依赖注入与全局认证并不会自动覆盖这些工具调用。

**「安全边界」** 对同时暴露 REST 与 MCP 接口的开发者来说，最直接的影响在鉴权边界：有评论指出，FastAPI 的依赖（包括全局依赖）不会自动作用于 MCP 工具，用于保护 GET /items/\{item\}/stock 的认证依赖并不能阻止 MCP 客户端调用对应的 get\_stock 工具；另外，若参数仅以 FastAPI 的 Depends\(\) 声明，FastMCP 可能把它暴露成 MCP 客户端可自行提供的参数（例如获取当前用户的依赖）。因此，在把现有接口接入 MCP 时，需要为工具单独配置认证和参数校验，不能假定原有的 FastAPI 鉴权策略会自动沿用。

**「社区讨论」** 多位评论者担心把现有 FastAPI 鉴权直接套到 MCP 工具上会产生误用风险，其中有人主张代理不应持有长期令牌，而应通过令牌交换把用户认证换成短期、细粒度的凭据。也有人希望 WebMCP 这类浏览器端方案能解决安全缺口，并质疑 MCP 与普通 REST 接口加 API 文档相比究竟多出什么价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/docs/servers/auth/authentication">Authentication - FastMCP</a></li>
<li><a href="https://github.com/tadata-org/fastapi_mcp">GitHub - tadata-org/fastapi_mcp: Expose your FastAPI ...</a></li>

</ul>
</details>

**标签**: `#FastAPI`, `#MCP`, `#FastMCP`, `#API security`, `#AI agents`

---

<a id="item-tech-news-5"></a>
### [黑客研究 Starlink 用户终端：SpaceX 当天修复并加固](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

一场 CCC 会议演讲披露了对 Starlink 用户终端的安全研究，并称 SpaceX 在收到报告当天修复了其中被指出的 TFTP 守护进程。SpaceX 还支付了 10 万美元奖励，并对终端软件栈实施 PAC、MDWE 和 seccomp 加固。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端（常被称为 Dish）是接入卫星星座的入口，SpaceX 为防止未授权设备连入，广泛采用带硬件绑定客户端凭据的双向 TLS（mTLS）。这项工作由维也纳工业大学（TU Wien）的学生完成，并在 2026 年 12 月 27 日于汉堡举行的第 40 届混沌通信大会（40C3）上发表，演讲标题为《A SpaceX Odyssey: Hacking the Starlink User Terminal》。

**「社区讨论」** 有评论者强调，SpaceX 当天修复了 TFTP 守护进程并支付 10 万美元，认为多数 IoT 和路由器厂商的响应速度远不能与之相比；另有人质疑研究者为何向 SpaceX 披露，而不是向乌克兰方面披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40 C 3</a></li>
<li><a href="https://www.tuwien.at/en/tu-wien/news/news-articles/news/starlink-gehackt-studierende-der-tu-wien-uebernehmen-die-volle-kontrolle-ueber-die-satellitenantenne">Starlink hacked : TU Wien students take full control of the... | TU Wien</a></li>

</ul>
</details>

**标签**: `#security research`, `#Starlink`, `#embedded security`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-6"></a>
### [OpenSSH 10.7 发布：大量安全修复并启动后量子迁移回应](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，项目称此次包含“空前数量”的缺陷修复，其中一些具有安全影响；在 10.6 到 10.7 之间的 2.5 个月里，提交的变更数量超过了整个 2025 年。该版本还构成 OpenSSH 项目对经典密码学不确定性上升的首次回应，尤其针对有限域密码学和 256 位素数域上的椭圆曲线密码学。项目表示，其重点是尽快推动向后量子密码学迁移，在尚不可行时优先选择安全余量更大的过渡性经典算法，并加速弃用从安全余量最小的经典算法开始。此次发布还包含一些新密码算法以及对安全性的普遍收紧。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码学指目前被认为能抵御量子计算机密码分析、但尚未被证明安全的算法。OpenSSH 项目在 12 月初已提供后量子密码学的说明页面，但 12 月 3 日的 Horizon 日报在报道时指出，该页面只是文档与指引，并未确认哪些后量子算法已启用、哪些版本支持或任何时间表；12 月 6 日的 Horizon 日报还记录了一项把 OpenSSH 默认生成的密钥类型改为 NIST P-384 上 ECDSA 的提交，该提交同样未说明对应的发布版本。

**「实际影响」** 由于 SSH 连接需要客户端和服务器两端都升级，分发渠道的滞后会使这些安全修复的覆盖时间被拉长，运维方需要同时关注两端的更新进度以及算法弃用带来的配置调整。

**「社区讨论」** 有评论者欢迎在该层移除压缩，认为这符合关注点分离，并指出压缩此前带来了严重的密码学影响。另有评论者关注实际部署难点：安全补丁传播到各发行版可能需要数月，而且通信两端都必须升级；也有人询问在转向 ECDSA 后是否需要重新警惕 nonce 重用及虚拟机熵源配置等操作问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">2026-12-03 — OpenSSH Post-Quantum Cryptography Page and Compatibility Reports</a></li>
<li><a href="https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8">2026-12-06 — OpenSSH switches default generated key type to ECDSA P-384</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#security`, `#open source`, `#post-quantum`

---

<a id="item-tech-news-7"></a>
### [特朗普拒签芯片管制法案将生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普拒绝签署《2026 年出口管制现代化法案》，称其“没有必要”、损害美中关系且对美国国家安全“极其有害”，但表示不会行使否决权；按法案正文，该法将于 2027 年 1 月 1 日自动生效。法案将总处理性能（TPP）、DRAM 带宽等芯片性能门槛从行政规则写入联邦法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，未来放松管制须经国会修法。管制还延伸到远程算力租赁（商务部须在 60 天内出台最终规则）、受控芯片位置验证与转运追踪、代工产能逐笔许可，以及对华和澳门累计出货量不得超过美国境内交付量 50%；ASML 光刻机、东京威力科创设备等关键设备的已售设备维护与技术服务也被纳入许可。法案要求盟友在 150 天内（最多延长 90 天）对齐管制，纳入打击“模型提取攻击”（模型蒸馏）的条款，将单次违规民事罚款上限从 30 万美元提高至 120 万美元或交易额的 4 倍，并要求商务部在发证前 15 天向国会提交申请及拟发许可证副本；三星电子和 SK 海力士在华存储芯片工厂获豁免，但仍需每年申请特定设备许可。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华 AI 芯片限制多依赖商务部行政规则。Horizon 12 月 19 日日报曾报道，11 月 19 日生效的规则限制中国企业远程访问先进 AI 芯片，随后英伟达要求云合作伙伴核查下游用户并报告可疑的出口管制违规。此次法案把芯片性能门槛、远程算力租赁许可等写入联邦法律，意味着放松管制需经国会修法，行政部门难以单方面调整。

**「影响」** 2027 年 1 月 1 日自动生效后，英伟达等受管制 AI 芯片厂商以及依赖中国市场的云服务商，在对华硬件销售、第三国转运和远程算力租赁方面将面临许可要求；出口许可证还须提前 15 天提交国会审查，合规周期与不确定性随之上升。法案消息传出后，亚洲芯片股走低，SK 海力士和三星电子领跌。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc">2026-12-19 — Nvidia asks cloud partners to vet downstream chip users and report suspected export-control violations</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1377042.shtml">US president reverses stance on chip export control ... - Global Times</a></li>
<li><a href="https://finance.biggo.com/news/c6f3b78b-5bb6-4be2-9602-816affdb19bd">4000-Page US Defense Authorization Act Draws the Sword: Nvidia ...</a></li>

</ul>
</details>

**标签**: `#芯片出口管制`, `#英伟达`, `#AI芯片`, `#美国科技政策`, `#半导体供应链`

---

<a id="item-tech-news-8"></a>
### [Cacti 严重漏洞：特定 nginx 配置可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 1.2.0 至 1.2.31 存在评分 9.8 的严重漏洞：当 nginx 在未先检查文件是否存在的情况下把请求交给 PHP-FPM 时，攻击者可不经登录创建永久管理员账户。研究人员已在实验室复现该问题，目前尚无修复版本，概念验证代码已公开；暂未发现确认的在野攻击，也尚无 CVE 编号，相关公告以 GHSA-qpc4-4j9q-wc9g 跟踪。报告还列出三种可阻止攻击的配置，并建议限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 依据可由 URL 影响的页面名称来决定渲染哪个页面，属于 CWE-288「认证绕过」类问题：只要外部请求能带着攻击者构造的路径直接进入 PHP 执行，就可能跳过原本的登录与权限检查。标准加固做法是让 nginx 在把请求交给 PHP-FPM 之前确认目标脚本存在，或在 php.ini 中设置 cgi.fix\_pathinfo=0，从而阻止不存在的路径被当作 PHP 脚本解析。12 月 27 日公开的 GHSA-qpc4-4j9q-wc9g 公告描述的正是缺少这一检查的 nginx 配置，并将 Cacti 1.2.0 至 1.2.31 列为受影响版本。

**「影响与应对」** 在上述配置下运行受影响版本的 Cacti 实例，可能被未认证攻击者创建管理员账户并接管；管理员应在补丁发布前限制访问，添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户和 SNMP 字符串以排查异常。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">Cacti 1.2.31 and develop: a stranger without a login creates ...</a></li>
<li><a href="https://phoenix.security/cacti-authentication-bypass-ghsa-qpc4-4j9q-wc9g/">Cacti Authentication Bypass (GHSA-qpc4-4j9q-wc9g ...</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#open source`

---

<a id="item-tech-news-9"></a>
### [国家病毒中心报告 Windows AI 开发环境窃密挖矿木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构报告，中国境内发现一款针对 Windows 平台人工智能开发环境的木马，可伪装成系统服务长期驻留后台。该木马通过延时休眠和反调试规避检测，能运行 7 款挖矿程序、挖掘 30 余个币种，并窃取 Claude Code、Cursor IDE 等 AI 编程助手、Telegram、Discord 及 18 款浏览器中保存的登录凭据。报告称这可能造成敏感信息泄露和经济损失，但未披露受影响范围或样本数量。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 编程助手、浏览器和即时通信软件通常在本机保存登录会话或缓存的登录凭据，因此一旦设备被长期驻留的木马控制，这些客户端内的凭据就成为直接可被读取的目标。据央视报道，此次预警由国家计算机病毒应急处理中心与计算机病毒防治技术国家工程实验室依托国家计算机病毒协同分析平台发布。

**「影响」** 对在 Windows 上使用这些工具的开发者和组织而言，被窃凭据可能被用于访问 AI 编程助手、即时通信和浏览器账户，同时 CPU 与 GPU 算力会被用于挖矿；相关用户应检查异常算力占用并轮换相关登录凭据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nodeloc.com/t/124679">[快讯] 我 国 境 内 发 现针对 人 工 智 能 开 发 环 境 的 木 马 病 毒 - NodeLoc</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#malware`, `#AI developer tools`, `#credential theft`, `#cryptomining`

---

<a id="item-tech-news-10"></a>
### [中国首部《人工智能法（草案）》提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，并为各行业应用发展预留制度空间。草案要求统筹发展和安全，建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系，并明确不履行安全义务、导致安全风险或严重后果等行为的法律责任。该草案目前仅进入初次审议，最终条款和实施安排尚未确定。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 作为中国首部人工智能法，草案意味着此前尚无一部覆盖人工智能发展、治理和国际合作的综合性法律框架。草案共 6 章 81 条，拟建立统筹发展和安全的协调机制、分级分类治理机制及覆盖全生命周期的安全风险防治体系；12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，目前仍处于立法早期阶段，尚未通过或生效。

**「对产业的影响」** 对在华开展人工智能研发和应用的组织而言，草案提出的全生命周期安全风险防治、分级分类治理及不履行安全义务的法律责任，一旦最终通过，将要求其在产品开发、上线和运行环节预留合规评估与风险处置流程；不过具体义务、分类标准和罚则仍须以最终文本为准。

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#legislation`, `#technology policy`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 MAGI-2：MoE 专家分片与精度权衡](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，同时生成视频和立体音频；其 36 个 MoE 层使专家权重与跨卡通信成为 vLLM-Omni 首日部署的主要约束。

**「方案」** 作者按路由头对专家分片：八卡 Ulysses 下每张卡持有 2 个路由头及各自 256 个专家。MoE 计算前先把 token 投影为每头 512 维向量并 all-to-all 到负责该头的卡，计算后再交换回原卡；由于交换发生在专家选择之前，每方向每头载荷始终只是一个 512 维向量，不会因每头激活 8 个专家而膨胀。在 8×B300 上，FlashInfer 专家由 BF16 换为 NVFP4 使峰值显存从 173.42 降至 89.41 GiB，耗时仅从 113.36 秒变为 111.58 秒；但每种配置只测一次，作者不把这 1.78 秒当作可复现加速，且 RGB 误差从 1.44 升至 7.23，未评音频质量。卸载实验还显示，H100 上 Sol-Attn 将 4 秒请求从 62.16 秒降至 39.81 秒，却有 256/4096 次预取在计算流等待时未完成，说明与集合通信重叠的拷贝仍可能错过计算截止；B200 上常驻层从 8 增至 22 虽使每步传输减少 43.6%，一步只快 0.9%（16.9 毫秒），启动却多花 608.7 毫秒，且仅分析三步。

**「启示」** 作者的工作表明，MoE 扩散模型的部署优化不能只看峰值显存或单个加速核，而要把按路由头的通信布局、量化误差和卸载调度放在端到端时延、启动成本与输出质量的共同约束下评估。

**标签**: `#MoE inference`, `#quantization`, `#expert parallelism`, `#diffusion models`, `#GPU memory offloading`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 回顾 2026 年市场：标普 500 创新高后回调，美联储年内两次加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 的 2026 年市场回顾显示，标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的收盘纪录，但随后在 11 月进入回调；同时，美联储在 9 月和 12 月加息，将基准利率区间上调至 4.00%—4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 霍尔木兹海峡承担全球逾 20%的石油贸易；2026 年 2 月底伊朗战争爆发后，这条关键的能源运输要道基本被阻断，因此海峡航运量骤降并在全球引发油价与通胀压力。美联储则在凯文·沃什 5 月接任主席后将重心转回抗击通胀，并于 9 月和 12 月两次加息。

**「影响」** 伊朗战争导致霍尔木兹海峡航运骤降，推动美国汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元，加重了驾车家庭和运输企业的燃油成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Iran_war_fuel_crisis">2026 Iran war fuel crisis - Wikipedia</a></li>
<li>The Fed under Kevin Warsh raised rates twice in 2026 after cuts</li>

</ul>
</details>

**标签**: `#2026 market review`, `#S&amp;P 500`, `#AI stocks`, `#Federal Reserve`, `#oil prices`

---