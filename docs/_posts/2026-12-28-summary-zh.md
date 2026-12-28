---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 31 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告详解苹果触控板与采样率逆向工程](#item-tech-news-1) ⭐️ 8.0/10
2. [SK 海力士提前量产 HBM4E，八层 32GB 版本先行](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 称 AI 证明 BSD 猜想更强形式](#item-tech-news-3) ⭐️ 8.0/10
4. [JSON Huang：在 GPU 上用前缀和并行解析 JSON](#item-tech-news-4) ⭐️ 7.0/10
5. [Epoch AI：英伟达 AI 芯片占用全球 EUV 产能 6%–9%](#item-tech-news-5) ⭐️ 7.0/10
6. [dav1d 1.6.0「Concorde」发布，优化多线程任务调度](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [前 11 月工业企业利润同比增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告详解苹果触控板与采样率逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 项目发布 7.4 进展报告，面向关注 Apple Silicon 上 Linux 支持的开发者和用户，记录硬件行为与逆向工程方面的进展。报告详细拆解 Apple 触控板的 Taptic Engine 工作机制，并涉及采样率相关的疑难问题，提供了少见的底层技术文档。该条目目前仅能确认这是一份以技术说明为主的进展更新，具体功能状态与适用范围需以报告原文为准。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是一个致力于在 Apple Silicon Mac 上运行 Linux 的开源项目，除发布版本外，还定期发布进度报告，详述对触控板、音频等 Apple 硬件的逆向工程工作。据社区评论，其 7.4 报告中关于 Apple 触控板 Taptic Engine 振动波形的工作原理拆解和采样率相关工作，是这类文档的典型例子。评论还指出，Touch ID 目前仍未获支持，因此部分用户暂不安装。

**「社区讨论」** 评论普遍称赞报告的技术深度：有人称触控板拆解比其见过的材料都更深入，也有人特别推荐采样率章节，并认为这种沟通方式比代码本身更重要。另有使用 NixOS on M1 Pro 的用户表示更偏好 Asahi Linux，而一位用户称会等到 Touch ID 获得支持后再安装。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#open-source hardware support`

---

<a id="item-tech-news-2"></a>
### [SK 海力士提前量产 HBM4E，八层 32GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士 12 月 27 日宣布已完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产；先行投产的是八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠而成。公司称该产品采用第六代 10 纳米级 DRAM 工艺、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。SK 海力士此前已于 6 月开始为 12 层 48 GB 版本送样，彭博报道称此次提前量产正值其与三星电子的竞争加剧。上述工艺、速度和能效数据均为 SK 海力士公布的信息，报道未提供独立性能验证或大规模部署细节。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM 通过将多颗 DRAM 裸片垂直堆叠、与 GPU 同封装来为 AI 加速器提供高带宽，SK 海力士是英伟达的 HBM 供应商；按原文所述，该公司今年 6 月已开始送样 12 层 48 GB 的 HBM4E，此次先行投产的是层数更少、单颗容量 32 GB 的八层版本。据 SeDaily 报道，随着大型科技公司调整设计策略，八层产品的需求上升，提前量产八层 HBM4E 据估算可使 SK 海力士的 HBM 供应量提升至多约 50%。

**「对采购与设计的影响」** 首批量产的 HBM4E 只有八层 32 GB 规格，而 12 层 48 GB 版本自 6 月起仅处于送样阶段。因此，计划导入 HBM4E 的加速器设计方在早期只能按 32 GB 单堆栈容量进行选型和认证，高容量配置仍需等待后续量产。SK 海力士与 NVIDIA 已于 2026 年 6 月宣布多年内存技术合作，并在 7 月宣布涵盖 AI 存储供应的合作意向书；这类长期绑定可能使 HBM4E 的早期产能优先供应已签约的大型加速器客户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/sk-hynix-starts-hbm4e-chip-production-samsung-rivalry-intensifies-2026-12-27/">SK Hynix starts HBM4E chip production as Samsung rivalry ...</a></li>
<li><a href="https://en.sedaily.com/business/2026/12/27/sk-hynix-lifts-hbm-output-up-to-50-percent-with-early-8">SK hynix Lifts HBM Output Up to 50% With Early 8-Layer HBM4E</a></li>
<li><a href="https://news.skhynix.com/en/skhynix-nvidia-partnership-2026/">SK Group and NVIDIA Expand Strategic Partnership Across AI ...</a></li>
<li><a href="https://nvidianews.nvidia.com/news/sk-hynix-ai-factory">NVIDIA and SK hynix Announce Multiyear Technology Partnership ...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#DRAM`, `#semiconductor manufacturing`

---

<a id="item-tech-news-3"></a>
### [OpenAI 称 AI 证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 声称其内部 AI 已证明伯奇和斯温纳顿-戴尔（BSD）猜想的更强形式，并在 GitHub 上发布了相关结果；BSD 猜想是七大千禧年大奖难题之一。据 the-decoder 报道，这距离该公司 12 月 19 日提出较弱形式的证明仅隔 6 天，但两份证明仍需独立审查和验证。OpenAI 表示该模型在过程中提出两个新数学理论，其中一个单独横跨 4 篇配套长文；伦敦数学教授 Abhishek Saha 称，这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想（Birch 和 Swinnerton-Dyer 猜想）将椭圆曲线的有理点群秩与其 L 函数在 s=1 处的零点阶数联系起来，是克雷数学研究所列出的千禧年大奖难题之一。OpenAI 在 12 月 19 日已提出该猜想较弱形式的证明，此次更强形式的证明同样发布在 GitHub 上；两份证明均尚待独立审查。

**「验证前置负担」** 在独立审查完成前，数学研究者只能把 GitHub 上的证明视为待验证的预印本，而不应作为已确立定理引用或据此开展后续工作。由于 OpenAI 同时提出两个新理论，其中一个单独横跨四篇配套长文，验证者可能需要先消化这套新框架，而不能只检查主证明。

**标签**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#Research verification`, `#Millennium Prize`

---

<a id="item-tech-news-4"></a>
### [JSON Huang：在 GPU 上用前缀和并行解析 JSON](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

这篇技术文章介绍了一种在 GPU 上解析 JSON 的并行算法：用前缀和把状态机求值拆成可并行步骤，作者还借此展示本地项目 pleasant。作者表示正在本地优化，目标是在原始吞吐量和能效上超过 simdjson，但目前尚未给出与 simdjson 的基准对比，因此文章主要是算法讲解，而非已发布产品的性能结论。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** simdjson 利用 CPU 的 SIMD 指令和微并行算法解析 JSON，是衡量 JSON 解析性能的常用参照；本文作者也提到，读者多次要求将其 GPU 方案与 simdjson 对比（tool-1-1、tool-1-2）。该方案基于作者自己的 Rust GPU 原语库 pleasant，把原本需要顺序执行的 JSON 字符串状态机改写为可并行计算的前缀扫描（tool-1-1、tool-1-3）。

**「社区讨论」** 评论者要求补充与 simdjson 的对比，并提醒小文档的固定开销以及主机到 GPU 的数据传输可能抵消收益，需用大文件或批处理且结果留在 GPU 的场景衡量净效果。另有开发者称，其数据库引擎已使用 StringZilla v6 的 NVIDIA、AMD 与 Apple GPU 后端处理驻留 GPU 的数据，表明这类方案已有实际工作负载在探索。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chunkofcoal.com/posts/gpu-json/">JSON Huang: an algorithm for parsing JSON on GPUs Part 1 ...</a></li>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson/simdjson: Parsing gigabytes of JSON per ... JSON Huang: an algorithm for parsing JSON on GPUs A Rust GPU parser finds JSON string state with a monoid ... JSON Huang: Parsing JSON on GPUs with Maps, Monoids, and ... JSON Huang: an algorithm for parsing JSON on GPUs. Maps ... GitHub - simdjson/json_benchmark_results: Extensive benchmark ...</a></li>
<li><a href="https://daily.dev/posts/json-huang-an-algorithm-for-parsing-json-on-gpus-aznpmwvqu">JSON Huang: an algorithm for parsing JSON on GPUs</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#prefix sum`, `#performance engineering`

---

<a id="item-tech-news-5"></a>
### [Epoch AI：英伟达 AI 芯片占用全球 EUV 产能 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

根据 Epoch AI 的数据洞察，英伟达 AI 芯片目前占用全球极紫外（EUV）光刻产能的约 6%–9%，高于 2023 年的 1%。这一估算把 AI 硬件的制造足迹量化为全球 EUV 产能份额，涉及英伟达、台积电和 ASML 等供应链环节。由于原始来源正文未提供，报告的具体统计口径、涵盖的芯片范围和测算方法无法从现有材料核实。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外光刻）是先进制程芯片生产中的关键曝光环节，其产能分配直接影响高端 AI 芯片的供给。Horizon 12 月 1 日的日报曾报道，ASML 与台积电正探索把 EUV 光刻掩模从 6 英寸见方扩大到 6×12 英寸，以把曝光吞吐量提升至多一倍，但这是面向 2nm 之后制程的早期计划，预计 2031 年建立试点线、2033 年才让新设备实用化。

**「影响」** 由于 ASML 是 EUV 光刻机的唯一供应商，Nvidia AI 芯片对 EUV 产能占用的上升，使其出货规模更直接地受制于 ASML 的设备交付和 TSMC 的先进制程产能。对采购 Nvidia 加速器的组织而言，评估交付风险时应跟踪 ASML 的 EUV 扩产进度；据 2026 年 7 月的报道，ASML 已宣布未来两年每年增加 30% 的 EUV 产能，但这是扩产计划而非已投产能力，实际落地节奏仍会影响 AI 芯片供给。

**「社区讨论」** 评论中有人质疑其余约 91% 的 EUV 产能究竟由哪些产品占用，认为除 CPU、GPU 和矿机外很难直观想到其他大规模应用；也有人把 EUV 供应集中于单一荷兰厂商 ASML 视为脆弱点，认为这可能成为拖慢 AI 的瓶颈。另有评论者补充说明 EUV 指极紫外光刻，是这些高精度处理器量产所依赖的工艺。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html">2026-12-01 — ASML, TSMC reportedly plan larger EUV masks to double exposure throughput</a></li>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://siliconanalysts.com/market/tsmc-265b-us-capex-commitment-asml-30-euv-capacity-surge-signal-multi-year-ai-su-2026-07-16">TSMC $265B US CapEx Commitment + ASML 30% EUV Capacity Surge ...</a></li>
<li><a href="https://liveinthefuture.org/stories/asml-capacity-math-ai-chip-gap">ASML Just Announced 30% More EUV Capacity. Here&#x27;s How Many AI ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#EUV lithography`, `#AI hardware`, `#semiconductor supply chain`, `#ASML`

---

<a id="item-tech-news-6"></a>
### [dav1d 1.6.0「Concorde」发布，优化多线程任务调度](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

开源 AV1 解码器 dav1d 发布 1.6.0 版本，代号“Concorde”，改进重点是多线程与任务调度优化。该版本面向使用 dav1d 解码 AV1 的开发者，以及经常通过 FFmpeg 调用它的转码与播放场景，线程调度开销是此次发布最直接的关注点。现有信息未提供独立性能数据，相关改动的影响仍以项目发布说明和社区讨论为准。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 维护的开源 AV1 解码器。社区评论指出，在 1.5.5 版本中，每个线程取走任务后都会唤醒另一个线程，而被唤醒的线程常常发现队列为空并重新休眠，造成不必要的上下文切换；1.6.0 的调度器优化正是针对这一问题。

**「对软件 AV1 解码的影响」** dav1d 是 VideoLAN 与 FFmpeg 社区共同开发、供 FFmpeg 等工具调用的 AV1 解码器，其项目目标就是在缺少 AV1 硬件解码器的平台上尽可能提高解码速度；因此，减少多线程调度中无谓的线程唤醒与上下文切换，直接关系到这类设备能否高效播放 AV1 内容。使用系统软件包或内嵌 dav1d 的下游项目需要升级到 1.6.0 才能获得这项改动。

**「社区讨论」** 有评论者将 1.5.5 中“线程取任务后唤醒另一线程、后者却常无任务可做又休眠”的开销，类比为 PostgreSQL 19 之前 LISTEN/NOTIFY 的过度唤醒问题，认为 1.6.0 处理的是同类调度低效。另有评论者称赞其底层优化精细，并希望更多流媒体平台采用 AV1、甚至推进到全汇编实现，同时有人询问是否计划支持 AV2。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gadgetlistings.com/blog/videolan-dav1d-1-6-0-concorde-av1-decoder-scheduler-december-2026">VideoLAN&#x27;s dav1d 1.6.0 Concorde makes AV1 decoding faster on ...</a></li>
<li><a href="https://www.videolan.org/projects/dav1d.html">dav1d - dav1d is an AV1 decoder - VideoLAN</a></li>
<li><a href="https://github.com/videolan/dav1d">GitHub - videolan/dav1d: A read-only mirror of dav1d source ...</a></li>

</ul>
</details>

**标签**: `#dav1d`, `#AV1`, `#video codecs`, `#multithreading`, `#open source`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [前 11 月工业企业利润同比增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国规模以上工业企业利润同比增长 14.8%至 7.45 万亿元人民币，11 月当月同比增长 4.9%。其中电子设备制造业利润同比增长 103.1%，统计局称人工智能相关设备的持续需求带动了工业利润增长。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局在解读 1—10 月数据时曾表示，人工智能算力需求持续增加带动存储芯片及周边制造利润增长，当期电子行业利润同比增长 1.0 倍，拉动全部规模以上工业企业利润增长 9.7 个百分点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stats.gov.cn/sj/sjjd/202611/t20261127_1965950.html">国家统计局工业司首席统计师于卫宁解读2026年1—10月份工业企业利润数...</a></li>

</ul>
</details>

**标签**: `#中国宏观经济`, `#工业企业利润`, `#电子设备`, `#国家统计局`, `#人工智能需求`

---