---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 51 items, 12 important content pieces were selected

---

**Technology News**
1. [Cockroach Labs to Move New CockroachDB Releases to Closed Source](#item-tech-news-1) ⭐️ 8.0/10
2. [Why AI Benchmarks Are Hard to Design and Trust](#item-tech-news-2) ⭐️ 8.0/10
3. [Google releases Gemini Helium for throughput and multi-step agent tasks](#item-tech-news-3) ⭐️ 8.0/10
4. [chonk.cpp v1.1 claims 107.9 tok/s Mistral 5 Nano on one RTX 3090](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI releases GPT-Live-1.2 with full-duplex video](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic Open-Sources Rattle, a Rust-Style Language for End-to-End Verification](#item-tech-news-6) ⭐️ 7.0/10
7. [Libjpeg-turbo Maintainer Opens Discussion on Funding and Future](#item-tech-news-7) ⭐️ 7.0/10
8. [New LiteRT accelerators speed Gemma 4 desktop inference](#item-tech-news-8) ⭐️ 7.0/10
9. [Git 2.98.0 RC2 includes preparatory work for Git 3.0](#item-tech-news-9) ⭐️ 7.0/10
10. [Huawei targets over 2 million AI chips in 2027 as HBM shortage looms](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [New York Fed&\#x27;s Williams says AI spending likely requires higher rates](#item-finance-news-1) ⭐️ 7.0/10
2. [Nvidia asks cloud partners to vet downstream chip users and report suspected export-control violations](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cockroach Labs to Move New CockroachDB Releases to Closed Source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs is moving new versions of CockroachDB to closed source, according to the company&\#x27;s blog post. Users who rely on source access—including operators, fork maintainers, and downstream vendors—will no longer be able to obtain or inspect new releases as open-source code. The supplied announcement does not specify which releases are affected, the new license terms, or an effective date.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Background」** CockroachDB and its Pebble storage engine have both been developed in public repositories. As one commenter noted, CockroachDB 23.1.28 was the last Business Source-licensed release before being relicensed under Apache-2.0 in April 2026, while Oxide Computer has maintained a separate fork of version 22.1.

**「Impact」** Teams that inspect CockroachDB source to understand internals, file issues, or reference implementation details will need to use Cockroach Labs’ FAQ and revised support workflows rather than public code. Downstream operators may also need to track separate forks: Oxide, which runs CockroachDB in its rack control plane, has said it will seek to integrate its carried patches into a repository in the oxidecomputer GitHub organization so others can run the database as Oxide does.

**「Community discussion」** One commenter says 23.1.28 was the last Business Source release and was re-licensed as Apache-v2 in April 2026, that Oxide maintains a 22.1 fork, and that Cloudflare has another fork whose status the commenter marks as unclear; a second commenter links a Cloudflare job posting for engineers to work on its CockroachDB fork, which the posting calls a foundational service used by Durable Objects. Another commenter argues the change is simply better for Cockroach Labs&\#x27; business, while a third contends that closed source is a weaker form of security through obscurity, particularly as AI makes compiled code easier to reverse-engineer.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.dev/posts/new-versions-of-cockroachdb-are-going-to-be-closed-source-qlsmvurnf">New versions of CockroachDB are going to be closed source</a></li>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>
<li><a href="https://simonwillison.net/2024/Aug/16/whither-cockroachdb/">Whither CockroachDB? - Simon Willison</a></li>
<li><a href="https://rfd.shared.oxide.computer/rfd/0508">RFD 508 Whither CockroachDB? | Oxide</a></li>

</ul>
</details>

**Tags**: `#CockroachDB`, `#open source licensing`, `#databases`, `#industry news`, `#community debate`

---

<a id="item-tech-news-2"></a>
### [Why AI Benchmarks Are Hard to Design and Trust](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

This critical analysis examines how AI benchmarks are constructed and where their use can mislead, focusing on coding and capability evaluations rather than a new model or benchmark release. It argues that benchmark scores are difficult to make trustworthy and should not be treated as straightforward rankings of model ability.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Background」** The item is a critique co-authored by Hamel Husain and Antaripa Saha and published on December 18, 2026, whose stated target is narrower than benchmarking in general: using public benchmark scores in place of product-specific evals to make business decisions, a framing the authors contrast with traditional ML benchmarks that they treat as indispensable for research. The authors&\#x27; summary of the argument is blunt — &quot;Don&\#x27;t use somebody else&\#x27;s score to choose a model&quot; — which is the claim the Hacker News thread responds to with practitioner accounts of test leakage and hidden-test guessing.

**「Impact」** For teams selecting models, a single benchmark ranking can misclassify capability because evaluation design, test visibility, and hidden-test guessing can dominate the score.

**「Community Discussion」** One commenter argues that frontier models are too jagged for benchmarks to guide practical use, while another explains how coding benchmarks can reward code that trivially passes visible tests or guesses hidden ones. A further commenter proposes using signal-to-noise ratios from repeated runs, and another calls for more controlled variation in evaluation experiments.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/HamelHusain/status/2133598108437316080">Hamel Husain on X: &quot;Lies, Damned Lies, and AI Benchmarks&quot; / X</a></li>
<li><a href="https://hamelhusain.substack.com/p/lies-damned-lies-and-ai-benchmarks">Lies, Damned Lies, and AI Benchmarks - hamelhusain.substack.com</a></li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#LLM evaluation`, `#ML methodology`, `#benchmark design`, `#AI research`

---

<a id="item-tech-news-3"></a>
### [Google releases Gemini Helium for throughput and multi-step agent tasks](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google announced Gemini Helium, a new Gemini model targeting high-throughput workloads, parallel sub-agents, and complex multi-step tasks. Google claims that under default thinking settings Helium matches the highest intelligence level of Hydrogen while producing more than 40% fewer output tokens, and that medium thinking mode is projected to cut costs by 20% to 30% in internal real-time programming tests. Helium supports a 1-million-token context window and is priced at $1.50 per million input tokens and $7.50 per million output tokens, with availability starting today in the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprise, the Gemini app, and Google AI Pro and Ultra subscriptions.

telegram · zaihuapd · Dec 18, 15:49

**「Background」** Gemini Helium succeeds Gemini Hydrogen, Google&\#x27;s previous model in the lineup. According to 9to5Google, Helium keeps Hydrogen&\#x27;s pricing of $1.50 per million input tokens and $7.50 per million output tokens.

**「Practical impact」** Teams running high-volume or multi-step agent workloads can immediately route them through the Gemini API and AI Studio at $1.50 per million input tokens and $7.50 per million output tokens, with a 1M-token context window. Because Google&\#x27;s claimed 20–30% cost reduction for medium thinking mode comes from internal coding tests, organizations should validate their own token usage and latency before budgeting around those savings.

**「Community discussion」** Commenters debated Google&\#x27;s model naming, with several saying the cryptic names make it difficult to compare Gemini models with other providers, while one argued that perceptions formed from Google Search and Assistant obscure Gemini&\#x27;s competitiveness and value. A practitioner reported on a Minecraft-based multi-agent benchmark that Helium was the best-performing Google model and well suited to latency-sensitive work, though this is a self-reported result rather than independent verification.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/google/gemini-helium">Gemini Helium - API Pricing &amp; Providers | OpenRouter</a></li>
<li><a href="https://9to5google.com/2026/12/18/gemini-helium/">Google announces Gemini Helium to replace Hydrogen</a></li>

</ul>
</details>

**Tags**: `#Gemini`, `#Google AI`, `#LLM inference efficiency`, `#AI agents`, `#API pricing`

---

<a id="item-tech-news-4"></a>
### [chonk.cpp v1.1 claims 107.9 tok/s Mistral 5 Nano on one RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

V3sr released v1.1 of chonk.cpp, a GitHub implementation for running Mistral 5 Nano \(95B\) locally, with a Show HN claim of 107.9 tok/s on a single RTX 3090. In the author&\#x27;s update, 32K-context runs on the 3090 raised prefill from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s, using Q8\_0 and MTP-2 on a prompt that repeats a paragraph and a Python function with changing record numbers; a Q6\_K run reached 1,605 tok/s prefill at 4K with mixed prose cycling through 12 paragraphs. These figures are author-reported and tied to those configurations and prompts, not independent measurements.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Mistral 5 Nano has 95B parameters with about 7B active, according to Mistral&\#x27;s launch page, which is what makes high per-token throughput plausible despite the total model size. Running it on consumer GPUs has involved splitting weights between VRAM and system RAM; one report demonstrated the split on 16 GB of VRAM using llama.cpp&\#x27;s --fit option.

**「Impact」** Prospective users on 16–24GB GPUs should verify memory requirements and compatibility before expecting similar throughput: the model is 95B, and one commenter describes the benchmarks as including offloading of MoE to system RAM.

**「Community discussion」** Commenters raised hardware and OS compatibility questions, including whether the project can run on a 16GB RTX 5070 Ti and on Linux; one 4090 user reported reaching about 70 tok/s after getting it working and said further tuning was needed. Another local-LLM user asked whether Mistral 5 Nano offers a better real-world coding experience than Qwen3.8 or Inkling-2-Mini \(Q4\), noting that the benchmarks mention vision-multimedia projection and MoE offloading to system RAM.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=Hrsyt-1VQ2w">Mistral 5 Nano 95 B on 16 GB VRAM: Fast, Broken? - YouTube</a></li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5 . Nano and Flash</a></li>

</ul>
</details>

**Tags**: `#local LLM inference`, `#GPU optimization`, `#Mistral`, `#performance benchmarks`, `#GitHub project`

---

<a id="item-tech-news-5"></a>
### [OpenAI releases GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI has released GPT-Live-1.2, a real-time multimodal model whose ChatGPT voice mode can listen, speak, and see simultaneously, including live camera video and phone screen sharing on iOS and Android. Plus, Pro, Business, and Enterprise users default to GPT-Live-1.2, while Free and Go users default to GPT-Live-1.2 Quip. Developers can use the model and its video features through the API, and ChatGPT adds 15 voices for a total of 41.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Background」** GPT-Live-1.2 extends OpenAI&\#x27;s GPT-Live line, whose earlier full-duplex voice design let the model listen and speak simultaneously, handle interruptions, and hand complex questions to a background reasoning model. A day earlier, Horizon&\#x27;s December 17 digest reported that Google had announced Gemini Live 1 and Gemini Live Duplex 1, the latter described as a full-duplex audio-visual model available for testing through its Live Interactions API.

**「Impact」** Developers can now build live video input into API applications with GPT-Live-1.2, while organizations standardizing on ChatGPT must account for the tier split between the full model and the Quip variant for Free and Go users, with video and screen sharing offered in the iOS and Android apps.

**「Community discussion」** One commenter reports wiring GPT-Live-1.2 into a PS5 MCP gaming companion that receives a full H.264 stream and can take control through a Raspberry Pi Zero, while another questions who the model is for and what problem it solves. A separate tester says recent OpenAI audio models have felt less natural than earlier versions despite added capabilities, and others note confusion over what “full-duplex video” means.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aixploria.com/en/ai-radar/openai-gpt-live-voice-stops-interrupting-you/">OpenAI &#x27;s GPT - Live Wants ChatGPT to Stop Interrupting You - AIxploria</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">2026-12-17 — Google Announces Gemini Live 1 and Gemini Live Duplex 1</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#multimodal AI`, `#real-time video`, `#AI agents`

---

<a id="item-tech-news-6"></a>
### [Anthropic Open-Sources Rattle, a Rust-Style Language for End-to-End Verification](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic has open-sourced Rattle, a Rust-style dependently typed language, as an Apache 2.0 research preview that it says is not maintained and not accepting contributions. Rattle targets end-to-end verification down to executable bytes on a target processor, and the project states goals of debug builds 10x faster than Rust and under 100 ms from an edit to an incremental binary. Those speed and verification targets are project claims, not independently measured results.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Background」** Dependently typed languages encode properties in types so that type-checking can double as proof-checking, but systems languages generally do not carry such guarantees through compilation to machine code. Rattle&\#x27;s repository targets that gap with a Rust-like dependently typed language and an end-to-end verification goal down to executable bytes on the target processor, while an earlier Anthropic research post separately described AI-assisted assembly-level proofs for over 100 open-source libraries on RISC-V.

**「Practical impact」** Rattle is currently an unsupported research preview—Anthropic says it is not maintained and does not accept contributions—so teams cannot treat it as a production-ready Rust replacement, even though its Apache 2.0 license permits experimentation and forks. Developers assessing its end-to-end verification claims must also inspect the refinement theorem&\#x27;s assumptions; one commenter noted that the documentation lists unsupported cases without clearly stating the fairness model, making applicability difficult to judge.

**「Community Discussion」** In the Hacker News thread, commenter johnbender argued that the documentation makes the refinement theorem&\#x27;s assumptions, such as the notion of fairness, hard to evaluate, presenting unsupported cases instead of a clear account of applicability. Commenter nyc\_pizzadev suggested that human understanding should be a fourth pillar of language design in the AI era, while the creators described Rattle as an early research artifact and invited feedback; other commenters also announced their own verification-focused language projects.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>

</ul>
</details>

**Tags**: `#programming-languages`, `#anthropic`, `#formal-verification`, `#research-artifact`, `#hacker-news`

---

<a id="item-tech-news-7"></a>
### [Libjpeg-turbo Maintainer Opens Discussion on Funding and Future](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

Libjpeg-turbo&\#x27;s maintainer has opened a GitHub discussion about the project&\#x27;s future, citing funding, maintenance burden, and open-source sustainability concerns. The item does not announce a release, fork, or funding commitment; it raises the question of whether companies that depend on the library will help sustain it. For users and downstream projects, this is a governance and sustainability discussion rather than a new technical capability.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「About libjpeg-turbo」** libjpeg-turbo is an independent open-source JPEG codec that uses SIMD instructions to accelerate compression and decompression by roughly 2–6x relative to libjpeg while maintaining backward API and ABI compatibility with libjpeg v6b. According to the project, it relies on patronage and funded development to preserve that independence, which makes the maintainer&\#x27;s funding and sustainability discussion central to its future.

**「Impact」** Organizations that embed libjpeg-turbo should plan for the possibility that upstream fixes and security review will slow or become conditional on funding or vetted participation, rather than assuming the maintainer will absorb that work indefinitely. Affected teams should decide whether to fund the maintainer directly, contribute vetted engineers, or support a fork if the funding appeal goes unanswered.

**「Community Discussion」** Commenters debated possible sustainability models: one predicted “one-way open source” with vetted contributors and fees for companies seeking fixes, while another urged the maintainer to exit early rather than burn out and let forks compete. A commenter also disputed the characterization that browser developers had not sent security reports in years, saying they filed a report in 2024 and that a fix eventually landed after a requested rewrite; that is the commenter&\#x27;s account, not an established fact in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>
<li><a href="https://sponsors.ecosyste.ms/accounts/libjpeg-turbo">libjpeg - turbo | Ecosyste.ms: Sponsors</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#libjpeg-turbo`, `#maintainership`, `#sustainability`, `#software-engineering`

---

<a id="item-tech-news-8"></a>
### [New LiteRT accelerators speed Gemma 4 desktop inference](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google&\#x27;s developer blog presents new LiteRT accelerators for running Gemma 4 on desktop, including an Apple Neural Engine path for document summarization. The reported benchmark runs a portable Gemma 4 E2B model on an M4 Pro MacBook Pro, finishing 1.5x faster with 13.2x less energy than LiteRT&\#x27;s GPU path. The example is a summarization workload, so the supplied account does not establish performance for decode-heavy generation.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「Background」** Gemma 4 is Google&\#x27;s model lineup segmented by deployment target: the compact E2B and E4B variants are positioned for mobile and edge devices, while 26B-class models target consumer GPUs and workstations. LiteRT is Google&\#x27;s runtime for running those models on-device, and the newly added accelerator routes inference to the Apple Neural Engine through a Core AI backend instead of LiteRT&\#x27;s default GPU backend.

**「Impact」** For Mac developers, the benchmark justifies testing the Neural Engine for prefill-heavy summarization, but it does not show an advantage for decode-heavy generation; one commenter suggests using the NPU for preprocessing and the GPU for decode on a shared-memory device.

**「Community discussion」** Commenters focused on what the benchmark measures: one noted that summarizing 16k tokens to 128 is prefill-heavy and that NPUs can trail GPUs on decode, suggesting a split NPU-prefill and GPU-decode setup. Another argued that smaller Gemma models are underappreciated because discussion centers on coding, while others asked about Gemma 5.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>
<li><a href="https://developers.google.com/edge/litert-lm/models/gemma-4">Gemma 4 | Google AI Edge | Google for Developers</a></li>

</ul>
</details>

**Tags**: `#LiteRT`, `#Gemma 4`, `#on-device AI`, `#NPU acceleration`, `#LLM inference`

---

<a id="item-tech-news-9"></a>
### [Git 2.98.0 RC2 includes preparatory work for Git 3.0](https://lwn.net/Articles/1113183/) ⭐️ 7.0/10

Junio C. Hamano announced on December 15 the second release candidate for Git 2.98.0. The release candidate adds new features and substantial preparatory work for the long-planned Git 3.0. That plan includes making SHA-256 hashes the default, a change the source notes the surrounding ecosystem may not yet be ready for.

rss · LWN.net · Dec 18, 14:53

**「Background」** Git object IDs identify commits, trees, and blobs, and Git has historically used SHA-1 for them. Git 3.0 has been planned for some time to make SHA-256 the default for newly created repositories, but Git&\#x27;s documentation lists no planned release date, and tooling that parses or assumes 40-character SHA-1 object IDs may need testing and updates before that change.

**「Impact」** Developers and maintainers of tools that integrate with Git may need to assess their readiness for a SHA-256 default, which remains a planned part of Git 3.0 rather than a capability shipped in 2.98.0.

<details><summary>References</summary>
<ul>
<li><a href="https://audiotale.net/articles/github-sha-256-repositories-in-public-preview-how-to-try-them-what-breaks-and-wh">GitHub SHA - 256 repositories in public preview: how to try them, what...</a></li>

</ul>
</details>

**Tags**: `#Git`, `#open source`, `#version control`, `#SHA-256`, `#software releases`

---

<a id="item-tech-news-10"></a>
### [Huawei targets over 2 million AI chips in 2027 as HBM shortage looms](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Reuters reported on December 18, citing three people familiar with the matter, that Huawei has given suppliers planning guidance targeting shipments of more than 2 million AI chips in 2027, roughly double this year&\#x27;s volume; the figure is a planning target, not a confirmed delivery forecast. Huawei rotating chairman Xu Zhijun previously said Ascend chip shipments exceeded 1 million in 2026. The sources said high-bandwidth memory \(HBM\) shortages could prevent Huawei from meeting the 2027 goal, and that Huawei has asked some customers to supply their own HBM while warning that some products may use older HBM2, HBM2E or LPDDR5 memory instead.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** The 2027 goal builds on Huawei&\#x27;s Ascend base: Horizon&\#x27;s December 13 digest, citing rotating chairman Xu Zhijun, reported that Ascend shipments had already exceeded 1 million chips in 2026. The memory constraint reflects a wider supply gap — Horizon&\#x27;s November 27 digest reported that Huawei planned to detail a next-generation HBM chip with a data-pin density twice that of Samsung&\#x27;s and SK Hynix&\#x27;s mass-produced parts, part of a push to produce HBM domestically under U.S. sanctions restrictions.

**「Impact」** The reported memory fallback means some Huawei AI-chip customers may have to procure HBM themselves and could receive products configured with older HBM2, HBM2E or LPDDR5 memory, a specification change buyers would need to account for when planning systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-26/huawei-teases-next-gen-ai-memory-chip-to-take-on-samsung-hynix">2026-11-27 — 华为拟披露双倍引脚密度 HBM 芯片</a></li>
<li><a href="https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml">2026-12-13 — 华为徐直军：2026 年营收或首破 1 万亿元，升腾发货超百万</a></li>

</ul>
</details>

**Tags**: `#Huawei`, `#AI chips`, `#HBM`, `#semiconductor supply chain`, `#China tech`

---

## Financial News

<a id="item-finance-news-1"></a>
### [New York Fed&\#x27;s Williams says AI spending likely requires higher rates](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

New York Fed President John Williams said Friday that AI-related investment is creating a persistent demand shock that is pushing up consumer and business prices and will likely require &quot;somewhat higher&quot; interest rates.

rss · CNBC Finance · Dec 18, 19:54

**「Background」** His comments come about a week after the Fed&\#x27;s rate-setting committee unanimously raised its benchmark rate by a quarter percentage point, the second such move since September, and they clash with the White House, where National Economic Council Director Kevin Hassett cited fading supply shocks from tariffs and the Iran war as grounds for cuts. Consumer prices rose 3.7% in the year through November, well above the Fed&\#x27;s 2% target.

**「Impact」** According to CME Group&\#x27;s FedWatch tool, markets are pricing an 85% probability of another quarter-point hike at the Fed&\#x27;s January meeting, a move that would lift costs on borrowing linked to the benchmark rate.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#AI`, `#interest rates`

---

<a id="item-finance-news-2"></a>
### [Nvidia asks cloud partners to vet downstream chip users and report suspected export-control violations](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia has asked cloud companies that rent its chips to check who is using that computing power beyond their direct customers and to report suspected export-control violations, according to CNBC. The request came after US rules effective November 19 restricting Chinese firms&\#x27; remote access to advanced AI chips, and after CEO Jensen Huang told a Senate hearing on December 3 that chipmakers can barely tell who is using their chips several layers down the supply chain.

telegram · zaihuapd · Dec 18, 14:24

**「Background」** The requests follow a U.S. Bureau of Industry and Security rule effective Nov. 19 that created new controls on remote access to advanced U.S. chips, and Nvidia CEO Jensen Huang’s Dec. 3 Senate testimony that chipmakers struggle to track who uses their chips several layers downstream.

**「Who is affected」** The requirement lands on the cloud companies that rent out Nvidia chips, including non-US &quot;neocloud&quot; operators, which Nvidia says must use its Fleet Intelligence tool to verify GPU identity and location and keep records showing they vetted users beyond their direct customers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/26/neoclouds-nvidia-china-ai.html">Nvidia chip buyers told to rule out Chinese renters to purchase GPUs</a></li>
<li><a href="https://www.npr.org/2026/12/03/nx-s1-6062183/takeaways-nvidia-jensen-huang-senate-testimony">Four takeaways from Nvidia CEO Jensen Huang’s Senate ... - NPR</a></li>
<li><a href="https://www.kucoin.com/blog/es-nvidia-tightens-chip-export-controls-fleet-intelligence">NVIDIA Expands National Security and Export Control Measures...</a></li>
<li><a href="https://interestingengineering.com/culture/nvidia-expands-export-controls-gpu-tracking">NVIDIA tracks 100,000+ GPUs as it tightens global export controls</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#Nvidia`, `#AI chips`, `#US-China tech policy`, `#cloud computing`

---