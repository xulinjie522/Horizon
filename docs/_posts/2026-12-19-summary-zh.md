---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
---

> 从 51 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [CockroachDB 新版本将转为闭源](#item-tech-news-1) ⭐️ 8.0/10
2. [AI 基准测试为何难以可信](#item-tech-news-2) ⭐️ 8.0/10
3. [Google 发布 Gemini Helium：面向高吞吐量与多步骤任务](#item-tech-news-3) ⭐️ 8.0/10
4. [chonk.cpp 称单张 RTX 3090 运行 95B 模型达 107.9 tok/s](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI GPT-Live-1.2 为 ChatGPT 语音加入全双工视频](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 开源依赖类型语言 Rattle 研究预览版](#item-tech-news-6) ⭐️ 7.0/10
7. [libjpeg-turbo 维护者讨论项目未来与资助](#item-tech-news-7) ⭐️ 7.0/10
8. [谷歌为桌面端 Gemma 4 推出 LiteRT 新加速器](#item-tech-news-8) ⭐️ 7.0/10
9. [Git 2.98.0 候选版为 3.0 与默认 SHA-256 铺路](#item-tech-news-9) ⭐️ 7.0/10
10. [华为目标 2027 年 AI 芯片出货超 200 万颗，HBM 短缺成变数](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [纽约联储主席威廉姆斯：AI 需求推高通胀，利率可能需略升](#item-finance-news-1) ⭐️ 7.0/10
2. [英伟达要求云客户核查下游算力使用方](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [CockroachDB 新版本将转为闭源](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs 宣布，新版本的 CockroachDB 将转为闭源，不再以开源形式发布，这将影响依赖新版本的现有用户、下游项目和分支维护者。所提供的材料未给出具体版本范围、许可证条款或生效时间。社区评论显示，围绕旧版本和现有分支的维护仍在进行：有评论者称 Oxide 的 fork 维护 22.1 系列，Cloudflare 也维护自己的 fork，并正在为该分支招聘工程师。

hackernews · aghuang · 12月18日 20:50 · [社区讨论](https://news.ycombinator.com/item?id=50957123)

**「许可与分支背景」** 此前 CockroachDB 采用 Business Source License，社区评论指出 23.1.28 是最后一个 Business Source 版本，并在 2026 年 4 月被重新以 Apache 2.0 授权；Oxide 的 fork 仍维护 22.1 分支。Cockroach Labs 的公告摘要显示，现有公共仓库将保留为不再更新的历史快照，CockroachDB Software License、定价和现有客户权利不变。

**「对下游用户与分支维护者的影响」** Cockroach Labs 承认，部分客户和社区成员依赖公开源码来理解 CockroachDB 内部实现、提交 issue 或引用具体实现细节，并表示已准备 FAQ 说明这些工作流今后如何获得支持；这意味着依赖新版本源码做代码审阅或问题排查的团队需要转向厂商提供的支持渠道。像 Oxide 这样把 CockroachDB 随产品交付给客户的下游厂商则要自行维护分支，Oxide 已表示会把自身补丁整合进 oxidecomputer 的仓库，让其他人能按他们的方式运行 CockroachDB。

**「社区讨论」** 评论者主要盘点仍可依赖的版本和分支：有人称 23.1.28 是最后一个 Business Source 许可版本，并于 2026 年 4 月被重新许可为 Apache-2.0；Oxide 维护 22.1 分支，Cloudflare 也在维护自己的分支并招聘相关工程师。另有评论认为，这一决定更多是商业选择，并指出 AI 可能降低反编译和漏洞分析的门槛，因此闭源并不等同于安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>
<li><a href="https://readmex.ai/story/new-versions-of-cockroachdb-are-going-to-be-closed-source-fc391c66">CockroachDB and Pebble Move to Private Development · ReadmeX</a></li>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>
<li><a href="https://rfd.shared.oxide.computer/rfd/0508">RFD 508 Whither CockroachDB? | Oxide</a></li>

</ul>
</details>

**标签**: `#CockroachDB`, `#open source licensing`, `#databases`, `#industry news`, `#community debate`

---

<a id="item-tech-news-2"></a>
### [AI 基准测试为何难以可信](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

这篇文章批评性地分析 AI 基准测试如何被构造和误用，重点讨论编码与通用能力评测为何很难做到可信。社区讨论用具体例子说明问题：模型可能写出仅以取巧方式通过测试的代码，而隐藏测试又可能把评分变成猜测题意；也有评论者认为前沿模型的能力分布参差，单一基准分数不足以指导选型。这些内容属于方法论批评与实践经验，而非经独立验证的新测量结果。

hackernews · matt\_d · 12月18日 08:44 · [社区讨论](https://news.ycombinator.com/item?id=50948647)

**「背景」** 公共基准测试与实际业务场景中的产品评估（product evals）是两种不同用途的工具：Hamel Husain 在文中把基准测试视为推动 AI 研究不可或缺的手段，但认为用它代替产品评估来做商业或选型决策是另一回事，并明确主张“不要用别人的分数来选模型”。该文由 Hamel Husain 与 Antaripa Saha 发布，文中还包含可交互查看的表格。

**「实际影响」** 对需要选型的开发者和团队而言，这些经验意味着不能只依赖单一排行榜分数：应检查基准的任务构造、测试是否对模型可见以及重复运行的波动，并在自身任务上验证模型表现。

**「社区讨论」** 有评论者认为前沿模型能力参差，基准测试因此难以指导实际使用，并主张按编码、多模态或研究写作等具体任务选择模型；另有评论者以编码测试为例指出，公开测试容易被取巧通过，隐藏测试则会诱导模型猜测题意。还有评论者主张以受控变体和信噪比来筛选基准，而不是仅寻找个别错误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/HamelHusain/status/2133598108437316080">Hamel Husain on X: &quot;Lies, Damned Lies, and AI Benchmarks&quot; / X</a></li>
<li><a href="https://hamelhusain.substack.com/p/lies-damned-lies-and-ai-benchmarks">Lies, Damned Lies, and AI Benchmarks - hamelhusain.substack.com</a></li>

</ul>
</details>

**标签**: `#AI benchmarks`, `#LLM evaluation`, `#ML methodology`, `#benchmark design`, `#AI research`

---

<a id="item-tech-news-3"></a>
### [Google 发布 Gemini Helium：面向高吞吐量与多步骤任务](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google 宣布发布 Gemini Helium，面向高吞吐量工作负载、并行子智能体和复杂多步骤任务，即日起在 Gemini API、Google AI Studio、Google Antigravity、面向企业的 Gemini、Gemini 应用以及 Google AI Pro 与 Ultra 订阅中开放。Google 称，在默认思考设置下，Helium 达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%；在内部实时编程测试中，中等思考模式的成本预计降低 20% 至 30%，并支持 100 万 token 上下文窗口。定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元；这些效率数据均为 Google 的单方面说法，公告未提供独立基准结果。

telegram · zaihuapd · 12月18日 15:49

**「背景」** Gemini Helium 是 Gemini Hydrogen 的继任模型；Google 在说明 Helium 的效率时，以 Hydrogen 的最高智能水平作为对比基准。9to5Google 报道称，Helium 延续了 Hydrogen 的定价，为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元；OpenRouter 的模型条目也将其标注为 Hydrogen 的继任者。

**「对开发者的影响」** 由于 Helium 当天就在 Gemini API、Google AI Studio 和 Antigravity 等入口开放，开发者可以按每百万输入 token 1.50 美元、每百万输出 token 7.50 美元的价格，直接把它用于高吞吐量编码、文档分析和并行子智能体工作流。但 Google 所说的输出 token 减少逾 40%、中等思考模式成本下降 20% 至 30% 都来自内部测试，公告没有提供独立的第三方基准，因此团队在从现有模型迁移前应先以自身负载实测。

**「社区讨论」** 评论中有多人批评 Gemini 的模型命名过于晦涩，认为这使用户难以与其他厂商的模型比较，并称 Google 在搜索和助手产品上的品牌形象拖累了外界对 Gemini 能力的认知。也有用户报告 Helium 在其自建的多智能体、长时程 Minecraft 基准中表现最佳，另有用户称其在音频感知与标注任务上表现突出；这些均为个人测试与使用体验，而非独立验证结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/google/gemini-helium">Gemini Helium - API Pricing &amp; Providers | OpenRouter</a></li>
<li><a href="https://9to5google.com/2026/12/18/gemini-helium/">Google announces Gemini Helium to replace Hydrogen</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#Google AI`, `#LLM inference efficiency`, `#AI agents`, `#API pricing`

---

<a id="item-tech-news-4"></a>
### [chonk.cpp 称单张 RTX 3090 运行 95B 模型达 107.9 tok/s](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

Show HN 项目 chonk.cpp 宣称可在单张 RTX 3090 上以 107.9 tok/s 运行 Mistral 5 Nano（95B）。作者表示已推送 v1.1，在 32K 上下文、Q8\_0 量化和 MTP-2 配置下，预填充速度从 412.51 提升至 1,625.37 tok/s，解码速度从 67.63 提升至 79.33 tok/s；另称在 Q6\_K 下处理 4K 混合文本时达到 1,605 tok/s。上述基准均为作者自报，尚未经过独立验证。

hackernews · V3sr · 12月18日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50956530)

**「背景」** Mistral 5 Nano 是 Mistral 发布的 95B 参数混合专家（MoE）模型，其中约 7B 参数处于激活状态。官方将其定位为可在单张 NVIDIA Hopper GPU 上运行，同时也通过 API 提供访问。

**「复现条件」** 对希望复现这些结果的使用者，实际吞吐取决于显存容量、上下文长度、量化格式和参数调优；评论中关于 16GB 显卡能否运行的疑问尚未得到作者确认，而一名 RTX 4090 用户报告的约 70 tok/s 也表明默认配置未必达到项目标称速度。

**「社区讨论」** 评论者主要关心硬件兼容性和真实使用体验：有人询问 16GB RTX 5070 Ti 能否运行以及是否支持 Linux，也有人想知道它与 Qwen3.8、Inkling-2-Mini（Q4）在 24GB 显存预算下的实际差异。一名 RTX 4090 用户更新称已成功运行，但当前约为 70 tok/s，仍需继续调优。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5 . Nano and Flash</a></li>

</ul>
</details>

**标签**: `#local LLM inference`, `#GPU optimization`, `#Mistral`, `#performance benchmarks`, `#GitHub project`

---

<a id="item-tech-news-5"></a>
### [OpenAI GPT-Live-1.2 为 ChatGPT 语音加入全双工视频](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI 发布 GPT-Live-1.2，为实时多模态语音模型加入全双工视频能力，使 ChatGPT 语音模式可同时听、说、看，并支持摄像头实时视频和手机屏幕共享。Plus、Pro、Business 和 Enterprise 用户默认使用该模型，视频与屏幕共享在 iOS 和 Android 上提供；Free 和 Go 用户默认使用 GPT-Live-1.2 Quip。开发者可在 API 中使用该模型及视频功能，ChatGPT 还新增了 15 种语音，总计 41 种。

hackernews · ilkkao · 12月18日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50953208)

**「背景」** 全双工语音指模型可以在持续聆听用户的同时说话，并自然处理打断；据 AIxploria 对 GPT-Live 的介绍，该模型还可在不暂停对话的情况下把复杂问题转交给后台推理模型。GPT-Live-1.2 将这种并行交互扩展到实时视频和屏幕共享，使模型在听和说的同时看到用户分享的画面。

**「影响」** 开发者现在可通过 API 把 GPT-Live-1.2 的实时视频能力接入语音应用或代理，不再只依赖文本或音频输入；但现有材料未给出延迟、视频规格、价格和可用范围，生产部署前仍需向 OpenAI 核实这些条件。

**「社区讨论」** 有开发者报告已把 GPT-Live-1.2 接入自制的 PS5 MCP，用完整 H.264 视频流替代抽帧和分层模型方案，把它当作随时可召唤的游戏助手。另有长期测试 OpenAI 音频模型的用户认为最新版本的实时语音表现出现明显退步，也有评论质疑该产品的目标用户和要解决的问题不清楚。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aixploria.com/en/ai-radar/openai-gpt-live-voice-stops-interrupting-you/">OpenAI &#x27;s GPT - Live Wants ChatGPT to Stop Interrupting You - AIxploria</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#multimodal AI`, `#real-time video`, `#AI agents`

---

<a id="item-tech-news-6"></a>
### [Anthropic 开源依赖类型语言 Rattle 研究预览版](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic 已在 GitHub 以 Apache 2.0 许可证开源 Rust 风格的依赖类型语言 Rattle，面向关注程序验证和低延迟编译的开发者。项目主打端到端验证，声称可一直验证到在目标处理器上运行的可执行字节；其目标是让调试构建比 Rust 快 10 倍，并使增量模式下从修改到生成二进制耗时低于 100 毫秒。当前版本被明确标为研究预览版， Anthropic 不维护该版本，也不接受外部贡献，因此这些性能数字仍是项目目标而非已验证的结果。

hackernews · guybedo · 12月18日 16:15 · [社区讨论](https://news.ycombinator.com/item?id=50953345)

**「背景」** 依赖类型语言允许在类型中表达值级约束，使“程序满足某项规格”本身成为可在编译期检查的命题；据公开项目资料，Rattle 除语言本身外还包含证明助手 AnTT 和运行 Linux 的 x86 处理器形式模型，以支撑其从源码验证到目标可执行字节的目标。此前 Anthropic 在 2026 年 10 月公布的研究中称，已用 Claude 在 RISC-V 汇编层对 100 多个真实开源库的安全属性做过形式化验证，Rattle 是该公司在这一方向上的又一公开研究产物。

**「采用影响」** Rattle 的定位包括形式化验证 AI 模型生成的代码，但它目前是不维护、也不接受贡献的研究预览版，因此团队不应将其作为生产构建链或长期依赖，否则无法期待兼容性修复或持续支持。现阶段它更适合用于评估验证思路和反馈设计；若要依据“调试构建比 Rust 快 10 倍、增量生成二进制低于 100 毫秒”的目标做选型，仍需等待独立基准和稳定版本。

**「社区讨论」** 创建者在讨论中确认，Rattle 是作为早期研究产物分享，以征求对语言设计的反馈。一名评论者指出，细化定理相关文档更多是在罗列不支持的情况，而缺少对公平性等前提假设的清晰说明，因此难以判断验证能力的适用范围；另一名评论者则建议把“人类理解”列为 AI 时代新语言设计的第四支柱。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/anthropic-rattle-verified-rust-like-language-antt-proof-checker-x86-model-research-preview-december-2026">Anthropic Rattle: Verified Rust-Like Language Explained ...</a></li>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>
<li><a href="https://cryptobriefing.com/anthropic-rattle-rust-like-language-ai-verification/">Anthropic introduces Rattle , a Rust-like language for verifying ...</a></li>

</ul>
</details>

**标签**: `#programming-languages`, `#anthropic`, `#formal-verification`, `#research-artifact`, `#hacker-news`

---

<a id="item-tech-news-7"></a>
### [libjpeg-turbo 维护者讨论项目未来与资助](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

libjpeg-turbo 维护者发表公开讨论帖，谈论项目在资助、维护与开源可持续性方面的前景；帖中被评论引用的一句话称，这更像是呼吁受益企业决定其 17 年维护经验是否“有价值”。现有材料未提供讨论原文全文，也未说明是否已有具体方案或时间表。评论则围绕贡献准入、安全报告处理和替代治理模式展开争论。

hackernews · Y-bar · 12月18日 14:18 · [社区讨论](https://news.ycombinator.com/item?id=50951802)

**「背景」** libjpeg-turbo 是一个独立的开源 JPEG 编解码库，利用 SIMD 指令将压缩和解压速度提升至 libjpeg 的 2–6 倍，同时保持与 libjpeg v6b 的 API 和 ABI 兼容。其 GitHub 仓库说明，该项目依靠赞助和资助开发来维持独立性。

**「对下游用户的影响」** 对于随应用、发行版或服务一起分发 libjpeg-turbo 的团队来说，维护者公开表示，他是否继续进行这项持续 17 年的维护工作，取决于受益公司是否提供支持。因此，依赖这条维护路径的人不应再假定惯常的维护和安全处理会自然持续，而应评估资助该维护者、参与维护项目或自行准备分支等替代方案。一位评论者还提到，自己 2024 年提交的安全报告被改写后以维护者名义提交；这说明，即使报告接收情况如维护者所说那样，贡献者与维护者围绕安全修复的协作方式仍是实际存在的摩擦点。

**「社区讨论」** glimshe 预测开源将转向只接受经审核贡献者的“单向开源”，fessguid 建议采用 SQLite 式模式、把测试套件和基准作为付费内容，ballmerpoint 则建议尽早选择“选项 3”让各分支竞争。StilesCrisis 对维护者所称“多年未收到浏览器开发者安全报告”提出异议，称自己在 2024 年提交过报告，修复最终落地，但维护者坚持先重写并以自己名义提交。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>
<li><a href="https://sponsors.ecosyste.ms/accounts/libjpeg-turbo">libjpeg - turbo | Ecosyste.ms: Sponsors</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg-turbo/libjpeg-turbo: Main libjpeg-turbo ...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#libjpeg-turbo`, `#maintainership`, `#sustainability`, `#software-engineering`

---

<a id="item-tech-news-8"></a>
### [谷歌为桌面端 Gemma 4 推出 LiteRT 新加速器](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

谷歌开发者博客介绍了用于在桌面端运行 Gemma 4 的新 LiteRT 加速器，并称 Apple Neural Engine 上的文档摘要基准显示，可移植的 Gemma 4 E2B 模型在 M4 Pro MacBook Pro 上比 LiteRT GPU 完成速度快 1.5 倍、能耗低 13.2 倍。该测试将 16k token 摘要为 128 token，因此更侧重 prefill 阶段。这是厂商公布的基准结果，现有材料未说明独立复测情况，也未覆盖其他上下文长度或以 decode 为主的场景。

hackernews · xnx · 12月18日 14:57 · [社区讨论](https://news.ycombinator.com/item?id=50952346)

**「背景」** Gemma 4 是 Google 面向从移动与边缘设备到消费级 GPU 和工作站的多尺寸模型系列，其中 E2B 属于面向端侧部署的小尺寸版本。LiteRT 是 Google AI Edge 的端侧推理运行时；此次新增的 Apple Core AI 后端让 Gemma 4 E2B 可以调用 Apple Neural Engine，而此前默认使用 GPU 后端。

**「影响」** 对在 Mac 上部署文档摘要等 prefill 较重任务的开发者，这一结果提供了优先评估 Apple Neural Engine 的具体依据；但该基准仅覆盖 16k 到 128 token 的摘要场景，不应直接外推到 decode 占比较高的聊天或生成任务。

**「社区讨论」** 有评论者指出，该基准更偏向 prefill 而非 decode，正好落在 NPU 相对擅长的区间，而 NPU 在 decode 上通常不如 GPU；其还提出，在共享内存设备上可以让 NPU 负责预处理、GPU 负责 decode。另有评论认为小尺寸 Gemma 模型的能力被低估，并称 1.5 倍速度和 13.2 倍能耗改善很有吸引力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>
<li><a href="https://developers.google.com/edge/litert-lm/models/gemma-4">Gemma 4 | Google AI Edge | Google for Developers</a></li>

</ul>
</details>

**标签**: `#LiteRT`, `#Gemma 4`, `#on-device AI`, `#NPU acceleration`, `#LLM inference`

---

<a id="item-tech-news-9"></a>
### [Git 2.98.0 候选版为 3.0 与默认 SHA-256 铺路](https://lwn.net/Articles/1113183/) ⭐️ 7.0/10

Git 维护者 Junio C. Hamano 于 12 月 15 日宣布 Git 2.98.0 的第二个候选版本，其中加入多项新功能，并包含为 Git 3.0 所做的大量准备工作。已规划一段时间的 3.0 计划包括将 SHA-256 哈希设为默认值，而 LWN 指出生态系统可能尚未为此做好准备。当前发布的是 2.98.0 的候选版本，并非 Git 3.0 本身。

rss · LWN.net · 12月18日 14:53

**「背景」** Git 3.0 的计划之一是把新建仓库的默认哈希算法切换为 SHA-256；Git 文档目前尚未给出 3.0 的发布日期。由于 Git 用哈希值标识仓库对象，读取对象 ID 的工具链需要适配新的默认算法，因此相关准备工作成为 2.98.0 发布候选周期中的关注点。

**「影响」** 对围绕 Git 构建工具或工作流的开发者与组织而言，3.0 将 SHA-256 设为默认值的计划可能要求提前检查兼容性，因为相关生态系统可能尚未准备好应对默认哈希的这一变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://audiotale.net/articles/github-sha-256-repositories-in-public-preview-how-to-try-them-what-breaks-and-wh">GitHub SHA - 256 repositories in public preview: how to try them, what...</a></li>

</ul>
</details>

**标签**: `#Git`, `#open source`, `#version control`, `#SHA-256`, `#software releases`

---

<a id="item-tech-news-10"></a>
### [华为目标 2027 年 AI 芯片出货超 200 万颗，HBM 短缺成变数](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

路透社 12 月 18 日援引三名知情人士报道，华为已向供应商发出规划指引，目标 2027 年出货超过 200 万颗 AI 芯片，约为今年的两倍；这一数字是规划指引，而非确定的交付预测。华为轮值董事长徐直军此前称，升腾芯片 2026 年出货量已超过 100 万颗。知情人士表示，高带宽内存（HBM）短缺可能使上述目标落空，华为已要求部分客户自备 HBM，并警告部分产品可能改用较旧的 HBM2、HBM2E 或 LPDDR5 内存。

telegram · zaihuapd · 12月18日 10:37

**「背景」** 据 Horizon 12 月 13 日日报，华为轮值董事长徐直军称升腾 2026 年出货量已超过 100 万颗、高于年初预期，这为 2027 年逾 200 万颗的目标提供了基数参照。另据 Horizon 11 月 27 日日报，华为计划发表论文披露一款新 HBM 芯片的细节，论文标题显示其数据引脚密度是三星和 SK 海力士量产产品的两倍，华为同时推动 HBM 在中国本土投产；该部件目前受美国制裁限制，且尚无经核实的性能数据。

**「影响」** 若 HBM 供应持续紧张，相关客户可能需要自行采购内存，并在系统设计中考虑部分产品改用旧代 HBM 或 LPDDR5 所带来的带宽和性能差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-26/huawei-teases-next-gen-ai-memory-chip-to-take-on-samsung-hynix">2026-11-27 — 华为拟披露双倍引脚密度 HBM 芯片</a></li>
<li><a href="https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml">2026-12-13 — 华为徐直军：2026 年营收或首破 1 万亿元，升腾发货超百万</a></li>

</ul>
</details>

**标签**: `#Huawei`, `#AI chips`, `#HBM`, `#semiconductor supply chain`, `#China tech`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [纽约联储主席威廉姆斯：AI 需求推高通胀，利率可能需略升](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

纽约联储主席威廉姆斯周五表示，人工智能相关投资和支出带来的需求冲击正在推高物价，未来几年可能加大通胀压力，因此利率可能需要“略高一些”。他发表上述言论时，美联储已在本月早些时候一致投票加息 25 个基点，这是自 9 月以来的第二次加息；据 CME Group 的 FedWatch 工具，市场预计美联储 1 月再次加息的概率为 85%。

rss · CNBC Finance · 12月18日 19:54

**「背景」** 美国 11 月消费者价格指数（CPI）同比上涨 3.7%，通胀已近六年高于美联储 2%的目标；白宫认为关税和伊朗战争等供给冲击正在减弱、应降息，而威廉姆斯等官员认为 AI 带来的需求更需要通过加息来应对。

**标签**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#AI`, `#interest rates`

---

<a id="item-finance-news-2"></a>
### [英伟达要求云客户核查下游算力使用方](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

据 CNBC 报道，英伟达要求租用其芯片的云公司核查直接客户之外的下游算力使用方，上报疑似出口管制违规，并在被要求时提供核查记录。相关文件在美国 11 月 19 日生效的限制中国企业远程访问先进 AI 芯片规则之后提供；黄仁勋 12 月 3 日在参议院作证时称，芯片商几乎无法知道芯片经多层转手后由谁使用。

telegram · zaihuapd · 12月18日 14:24

**「背景」** 美国商务部工业与安全局（BIS）自 11 月 19 日起生效的规则，首次对中国企业远程访问先进美国 AI 芯片的算力施加重大新限制。12 月 3 日，黄仁勋在参议院银行委员会就出口管制监督作证时表示，芯片商几乎不可能知道芯片经数层转手后由谁使用。

**「影响」** 出租英伟达芯片算力的云服务商需追溯直接客户之外的下游使用方并留存核查记录；非美国服务商还被要求使用 Fleet Intelligence 核验 GPU 身份与位置，合规负担随之上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/26/neoclouds-nvidia-china-ai.html">Nvidia chip buyers told to rule out Chinese renters to purchase GPUs</a></li>
<li><a href="https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls/">Protecting America’s AI Advantage: Oversight of U.S. Export ...</a></li>
<li><a href="https://interestingengineering.com/culture/nvidia-expands-export-controls-gpu-tracking">NVIDIA tracks 100,000+ GPUs as it tightens global export controls</a></li>
<li><a href="https://www.cnbc.com/2026/11/26/neoclouds-nvidia-china-ai.html">Nvidia chip buyers told to rule out Chinese renters to purchase GPUs</a></li>

</ul>
</details>

**标签**: `#export controls`, `#Nvidia`, `#AI chips`, `#US-China tech policy`, `#cloud computing`

---