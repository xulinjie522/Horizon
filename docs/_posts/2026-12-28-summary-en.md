---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 31 items, 7 important content pieces were selected

---

**Technology News**
1. [Asahi Linux 7.4 Progress Report Details Apple Trackpad and Sample-Rate Work](#item-tech-news-1) ⭐️ 8.0/10
2. [SK Hynix Starts Early HBM4E Mass Production With 8-High 32 GB Version](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI claims its AI proved a stronger BSD conjecture form](#item-tech-news-3) ⭐️ 8.0/10
4. [GPU JSON parsing with parallel prefix-sum state machines](#item-tech-news-4) ⭐️ 7.0/10
5. [Nvidia&\#x27;s AI Chips Use 6–9% of Global EUV Capacity](#item-tech-news-5) ⭐️ 7.0/10
6. [dav1d 1.6.0 “Concorde” released with threading discussion](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [中国前11月工业企业利润增长14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 Progress Report Details Apple Trackpad and Sample-Rate Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

The Asahi Linux project has published its 7.4 progress report on Linux support for Apple Silicon. The report includes detailed reverse-engineering documentation of Apple trackpad behavior and sample-rate work, according to the item summary and commenters. No source text was included in the supplied material, so specific kernel changes, device-support additions, and availability cannot be verified.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is an open-source project that ports Linux to Apple Silicon Macs, and it publishes periodic progress reports documenting how it reverse-engineers hardware Apple does not document. The report&\#x27;s detailed sections, such as its breakdown of the trackpad&\#x27;s Taptic Engine and audio sample-rate handling, reflect that incremental, documentation-heavy approach, with features like Touch ID still outstanding for some users.

**「Community discussion」** Commenters praised the report&\#x27;s reverse-engineering depth, singling out the Apple trackpad breakdown and the sample-rate section as unusually detailed technical communication. One commenter said they are delaying installation until Touch ID is supported, while another reported using Asahi Linux for NixOS on an M1 Pro.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#open-source hardware support`

---

<a id="item-tech-news-2"></a>
### [SK Hynix Starts Early HBM4E Mass Production With 8-High 32 GB Version](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix said on December 27 that it has completed development of HBM4E and begun mass production ahead of its original schedule, starting with an eight-high 32 GB part made from eight vertically stacked 32 Gb DRAM dies. The product uses sixth-generation 10nm-class DRAM, a 12nm base die and Advanced MR-MUF packaging, and the company claims per-pin speeds above 16 Gbps with more than 20% better energy efficiency than HBM4. SK Hynix began sampling a 12-high 48 GB variant in June, and Bloomberg reports the early launch comes amid intensifying competition with Samsung Electronics. The speed and efficiency figures are vendor claims that have not been independently verified, and no customer deployments have been disclosed.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** HBM4E is the successor to SK Hynix&\#x27;s HBM4 high-bandwidth memory for AI accelerators; these devices stack multiple DRAM dies vertically over a base die, so layer count and packaging determine capacity and bandwidth. SK Hynix said in June that it had begun sampling a 12-layer, 48 GB HBM4E version, and its December mass-production start prioritizes the eight-layer, 32 GB configuration.

**「Impact」** For AI accelerator and system designers, the first HBM4E configuration in volume production is the 8-high, 32 GB stack, built from eight 32 Gb DRAM dies, so designs that need 32 GB per stack can move to qualification sooner. The 12-high, 48 GB version that SK hynix began sampling in June has not been announced as entering mass production, so products requiring 48 GB per stack still depend on that variant&\#x27;s qualification, and the new 10nm-class DRAM, 12nm base die, and Advanced MR-MUF packaging mean customers must validate a new stack rather than reuse HBM4 qualification work.

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#DRAM`, `#semiconductor manufacturing`

---

<a id="item-tech-news-3"></a>
### [OpenAI claims its AI proved a stronger BSD conjecture form](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI says its internal AI has proved a stronger form of the Birch and Swinnerton-Dyer conjecture, one of the seven Millennium Prize Problems. The result was posted to GitHub six days after the company announced a proof of a weaker form, and both proofs still require independent review and verification. The model reportedly proposed two new mathematical theories during the work, one of which spans four companion papers; mathematician Abhishek Saha said this shows signs resembling recursive self-improvement.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture is one of the seven Millennium Prize problems. OpenAI&\#x27;s stronger-form claim comes six days after it released a proof of a weaker version; both remain subject to independent review, so the new work extends an unverified claim rather than confirming the earlier one.

**「Verification remains the gating step」** Mathematicians and number theorists should treat the stronger BSD claim as an unverified preprint: both this proof and its accompanying theories, one spanning four long papers, still require independent review before the result can be relied on in research.

**Tags**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#Research verification`, `#Millennium Prize`

---

<a id="item-tech-news-4"></a>
### [GPU JSON parsing with parallel prefix-sum state machines](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

Matthew \(matthewmatthew\) published a write-up on parsing JSON on GPUs by evaluating state machines in parallel with prefix sums, presented as an explanation of the algorithm behind the \`pleasant\` project. The work is an algorithmic exploration rather than a reported benchmark win: the author says readers have asked for comparisons with simdjson and that he is working locally to beat simdjson in throughput and energy efficiency. The discussion leaves measured GPU performance open, particularly for small documents and workloads that include data-transfer costs.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** The post is part of a series that aims to explain a GPU JSON-parsing algorithm and benchmark it against simdjson, the CPU parser built on SIMD instructions and microparallel algorithms. It also relies on pleasant, the author&\#x27;s Rust library of composable GPU primitives. The core technique treats JSON string-state tracking as a finite state machine evaluated with a parallel prefix scan: each thread computes its byte&\#x27;s outgoing state for all three possible incoming states—outside a string, inside a string, or escaped.

**「Impact」** For developers considering GPU JSON parsing, the discussion points to large documents or batched workloads, and especially pipelines that keep data GPU-resident, as the cases where parallelism can help; small documents may lose any gain to overhead, and end-to-end comparisons need to account for host–device transfers.

**「Community discussion」** Commenters focused on practical limits: resarytrew argued that small documents are unlikely to benefit and that benchmarks must count data-transfer costs, while ashvardanian said he already uses SIMD and GPU backends in StringZilla v6&\#x27;s release candidate to stage row-like JSON documents into GPU-resident batches for analytics in UStore. In a separate experiment, GodelNumbering reported a Metal-based implementation that was 3.4–3.8× faster than stock ripgrep on selective searches over a 256 MiB cache-warm synthetic log; halflife praised the prefix-sum/state-machine explanation.

<details><summary>References</summary>
<ul>
<li><a href="https://chunkofcoal.com/posts/gpu-json/">JSON Huang: an algorithm for parsing JSON on GPUs Part 1 ...</a></li>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson/simdjson: Parsing gigabytes of JSON per ... JSON Huang: an algorithm for parsing JSON on GPUs A Rust GPU parser finds JSON string state with a monoid ... JSON Huang: Parsing JSON on GPUs with Maps, Monoids, and ... JSON Huang: an algorithm for parsing JSON on GPUs. Maps ... GitHub - simdjson/json_benchmark_results: Extensive benchmark ...</a></li>
<li><a href="https://daily.dev/posts/json-huang-an-algorithm-for-parsing-json-on-gpus-aznpmwvqu">JSON Huang: an algorithm for parsing JSON on GPUs</a></li>

</ul>
</details>

**Tags**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#prefix sum`, `#performance engineering`

---

<a id="item-tech-news-5"></a>
### [Nvidia&\#x27;s AI Chips Use 6–9% of Global EUV Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI estimates that Nvidia&\#x27;s AI chips now use roughly 6–9% of global extreme-ultraviolet \(EUV\) lithography capacity, up from 1% in 2023. The increase means AI accelerators account for a larger share of a key leading-edge chip-production step, a supply-chain consideration for Nvidia and semiconductor capacity planners. The figure is an Epoch AI estimate rather than a disclosed Nvidia allocation.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Why EUV capacity matters」** Extreme ultraviolet \(EUV\) lithography is the exposure process used to pattern the most advanced chip layers, and ASML is effectively the only company that builds EUV scanners — a single-supplier dependency commenters on the item flagged as a vulnerability. Horizon&\#x27;s 1 December digest reported that ASML and TSMC were said to be developing larger EUV photomasks, growing from 6-inch squares to 6-by-12-inch rectangles for processes after 2nm, with a simple size-based estimate of up to twice the current exposure throughput, a pilot line targeted for 2031 and practical equipment by 2033 — an early-stage plan, not a shipped capability.

**「Impact」** Since ASML is the only maker of EUV lithography machines, Epoch AI&\#x27;s 6–9% estimate means Nvidia&\#x27;s accelerators now claim a material share of a constrained tool set, at levels that compete with other leading-edge customers for advanced-node wafer capacity at TSMC. That pressure is being met with expansion: ASML said in its Q2 2026 earnings it would add roughly 30% more EUV capacity in each of the next two years, while TSMC confirmed 2026 capital spending at the high end of its $52B–$56B guidance and increased its US investment commitment to $265B for advanced-node and CoWoS capacity.

**「Community Discussion」** Commenters questioned what consumes the other 91% of EUV capacity and flagged reliance on a single Dutch lithography supplier as a potential vulnerability. Another commenter speculated that in a far-future scenario the main compute constraints would be energy and heat dissipation rather than silicon cost.

<details><summary>References</summary>
<ul>
<li><a href="https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html">2026-12-01 — ASML, TSMC reportedly plan larger EUV masks to double exposure throughput</a></li>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://siliconanalysts.com/market/tsmc-265b-us-capex-commitment-asml-30-euv-capacity-surge-signal-multi-year-ai-su-2026-07-16">TSMC $265B US CapEx Commitment + ASML 30% EUV Capacity Surge ...</a></li>
<li><a href="https://liveinthefuture.org/stories/asml-capacity-math-ai-chip-gap">ASML Just Announced 30% More EUV Capacity. Here&#x27;s How Many AI ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#EUV lithography`, `#AI hardware`, `#semiconductor supply chain`, `#ASML`

---

<a id="item-tech-news-6"></a>
### [dav1d 1.6.0 “Concorde” released with threading discussion](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

The open-source AV1 decoder dav1d has released version 1.6.0, codenamed “Concorde.” Discussion around the release centers on multithreading and scheduling optimizations, as well as the decoder’s role in AV1 adoption. The supplied material does not include further release-note details such as measured performance gains or platform availability.

hackernews · ksec · Dec 27, 06:48 · [Discussion](https://news.ycombinator.com/item?id=51071146)

**「Background」** dav1d is VideoLAN&\#x27;s open-source AV1 decoder, used by FFmpeg for AV1 decoding. The 1.6.0 &quot;Concorde&quot; release changes how work is distributed across CPU threads; in the preceding 1.5.5 implementation described by commenters, a thread that took a task woke another thread, which often found an empty queue and went back to sleep.

**「Impact」** Because dav1d is developed by the VideoLAN and FFmpeg communities and is used by FFmpeg for AV1 decoding, the threading and scheduling work in 1.6.0 reaches applications that decode AV1 through FFmpeg&\#x27;s software path, including platforms that still lack AV1 hardware decoders and rely on dav1d to make playback practical. The benefit is concentrated in multithreaded software decoding rather than in any change to the AV1 format or stream compatibility.

**「Community discussion」** Commenter JoelJacobson described dav1d 1.5.5 waking another thread whenever one took a task, only for that thread to usually find an empty queue and go back to sleep, and likened the pattern to PostgreSQL’s LISTEN/NOTIFY work before PostgreSQL 19. Other commenters asked how close the decoder is to a theoretical maximum speed and whether AV2 support is planned, while one said more streaming platforms should adopt AV1 and praised FFmpeg’s use of dav1d.

<details><summary>References</summary>
<ul>
<li><a href="https://gadgetlistings.com/blog/videolan-dav1d-1-6-0-concorde-av1-decoder-scheduler-december-2026">VideoLAN&#x27;s dav1d 1.6.0 Concorde makes AV1 decoding faster on ...</a></li>
<li><a href="https://www.videolan.org/projects/dav1d.html">dav1d - dav1d is an AV1 decoder - VideoLAN</a></li>
<li><a href="https://github.com/videolan/dav1d">GitHub - videolan/dav1d: A read-only mirror of dav1d source ...</a></li>

</ul>
</details>

**Tags**: `#dav1d`, `#AV1`, `#video codecs`, `#multithreading`, `#open source`

---

## Financial News

<a id="item-finance-news-1"></a>
### [中国前11月工业企业利润增长14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局12月27日公布，2026年前11个月中国工业企业利润同比增长14.8%，利润总额达7.45万亿元人民币；其中电子设备制造业利润同比增长103.1%。统计局称，11月当月工业企业利润同比增长4.9%，并指出人工智能相关设备的持续需求带动了工业利润增长。

telegram · zaihuapd · Dec 27, 04:27

**「背景」** 这些数据来自国家统计局每月发布的“规模以上工业企业”利润统计，该统计覆盖达到规定规模的工业企业。此前公布的1—10月数据显示，电子行业利润同比增长1.0倍，拉动全部规模以上工业企业利润增长9.7个百分点，统计局当时将电子行业利润增长归因于人工智能算力需求持续增加，并带动存储芯片和周边制造等相关行业利润增长。

<details><summary>References</summary>
<ul>
<li><a href="https://www.stats.gov.cn/sj/sjjd/202611/t20261127_1965950.html">国家统计局工业司首席统计师于卫宁解读2026年1—10月份工业企业利润数...</a></li>

</ul>
</details>

**Tags**: `#中国宏观经济`, `#工业企业利润`, `#电子设备`, `#国家统计局`, `#人工智能需求`

---