---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 54 items, 17 important content pieces were selected

---

**Technology News**
1. [Astral releases Ty 1.0 Python type checker and language server](#item-tech-news-1) ⭐️ 8.0/10
2. [Amazon releases Ergo open-weights agentic model with restrictive license](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol launches Spaces public beta for private group data](#item-tech-news-3) ⭐️ 8.0/10
4. [Math findings challenge RSA and elliptic-curve assumptions](#item-tech-news-4) ⭐️ 8.0/10
5. [DeepSeek open-sources DeepInfer inference code for Huawei Ascend](#item-tech-news-5) ⭐️ 8.0/10
6. [NVIDIA unveils SpaceX co-designed space computing platform based on Vera Rubin NVL72](#item-tech-news-6) ⭐️ 8.0/10
7. [Claude&\#x27;s 5-minute prompt cache vs GPT&\#x27;s 30-minute cache](#item-tech-news-7) ⭐️ 7.0/10
8. [Linux 5.15 and 5.10 stable kernels reach end of life](#item-tech-news-8) ⭐️ 7.0/10
9. [TMLR plans review overhaul with agenda-fit statements and automated interviews](#item-tech-news-9) ⭐️ 7.0/10
10. [Map organizes 9,000 NeurIPS 2026 papers by 882 research questions](#item-tech-news-10) ⭐️ 7.0/10
11. [Baidu&\#x27;s Unlimited-SVG redraws images as editable SVGs](#item-tech-news-11) ⭐️ 7.0/10
12. [Malaysia Asks U.S. for Nvidia AI-Chip Buyer List](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [Berkshire Hathaway Announces Warren Buffett&\#x27;s Death at 96](#item-finance-news-1) ⭐️ 9.0/10
2. [Nscale Reportedly Signs ~$3 Billion Compute Leases With Tencent and ByteDance](#item-finance-news-2) ⭐️ 8.0/10
3. [China to require licenses for large humanoid robot exports from Dec. 29](#item-finance-news-3) ⭐️ 7.0/10
4. [中国将49国单方面免签政策延长至2028年底](#item-finance-news-4) ⭐️ 7.0/10
5. [China Regulator Tightens Micro-Drama Rules After 195,000 Takedowns](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Astral releases Ty 1.0 Python type checker and language server](https://astral.sh/blog/ty-1.0) ⭐️ 8.0/10

Astral has released Ty 1.0, its Python type checker and language server, and now recommends it for production use. Astral says Ty is the default and most widely deployed type checker at OpenAI, covering many millions of lines, and that migrating internally produced a median 24x speedup and a 73% reduction in peak memory use. Ty includes built-in Django support when the django-types package is installed.

hackernews · burntsushi · Dec 1, 16:55 · [Discussion](https://news.ycombinator.com/item?id=50717444)

**「Context: what ty is and what 1.0 changes」** ty is Astral&\#x27;s type checker and language server for Python: it statically analyzes type annotations and reports inconsistencies, and the language-server component feeds diagnostics into editors. The 1.0 release is the point at which Astral moves it from beta to a version it explicitly recommends for production use, a step up from the pre-1.0 builds that some teams had already adopted. It enters a field with established options, including mypy and Pyright, against which the release is being compared.

**「Impact」** Teams migrating from mypy or Pyright can expect substantially faster checks and lower memory use—Astral reports OpenAI&\#x27;s migration delivered a median 24x speedup and 73% lower peak memory—but Django projects need the separate django-types package, and community reports indicate that fully typed Django or SQLAlchemy code requires changing how the code is written.

**「Community Discussion」** Commenters reported mixed migration experiences: one said their team moved from Pyright to Ty during beta and stayed for the speed, while another said Ty lagged Pyrefly at the time and wants a fresh comparison. A Django user noted that type-checking Django requires adapting how code is written, not just installing stubs.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.astral.sh/ty/">ty is an extremely fast Python type checker .</a></li>

</ul>
</details>

**Tags**: `#Python`, `#type-checking`, `#developer-tools`, `#language-server`, `#Astral`

---

<a id="item-tech-news-2"></a>
### [Amazon releases Ergo open-weights agentic model with restrictive license](https://www.aboutamazon.com/amazon-ergo) ⭐️ 8.0/10

Amazon released Ergo, an agentic reasoning model aimed at enterprise agent and software-development work, publishing weights on Hugging Face in MXFP4 \(626 GB\), MXFP8 \(1.17 TB\) and BF16 \(2.22 TB\) formats plus a DSpark draft head, and serving it on Amazon Bedrock at $1 per million input tokens, $0.03 per million cached input tokens and $3 per million output tokens. Amazon claims throughput above 400 output tokens per second on AWS Trainium3 and reports DeepSWE 74.2%, FrontierSWE v2 31.5%, Terminal-Bench 4.0 46.2% and a score of 70.0 on AutomationBench-AA, which it labels independent — though the FMR-Bench SWE figure of 65.4% is explicitly internal, and none of these results has been independently verified here. The Hugging Face license prohibits using the weights to &quot;intentionally circumvent safety measures or model alignment,&quot; a restriction commenters say disqualifies Ergo from open-weight definitions. Amazon also states that prompts and outputs are not stored or used for training, with zero operator access under the AWS Nitro System.

hackernews · r/LocalLLaMA · mtw14 · Dec 1, 17:52 · [Discussion](https://news.ycombinator.com/item?id=50718402)

**「What &quot;open weights&quot; means here」** Ergo is distributed as downloadable checkpoints rather than only as an API: Amazon publishes the weights on Hugging Face and says the model can be run on Bedrock or deployed on the customer&\#x27;s own hardware. It ships under the Amazon Ergo Open Weight License, a custom license that permits commercial use subject to an acceptable-use policy, rather than a standard open-source license. Amazon&\#x27;s own materials describe Ergo as a frontier open-weights model for software engineering and agentic workflows, and the release is being reported as the company&\#x27;s first such open-weights model.

**「Impact」** Teams can use Ergo through Amazon Bedrock at more than 400 output tokens per second on Trainium 3 for $1 per million input tokens and $3 per million output tokens, or download the open weights from Hugging Face to self-host. Developers planning to customize or fine-tune it should review the license first: the posted terms prohibit circumventing Amazon&\#x27;s safety measures, so the open-weights release does not grant unrestricted modification.

**「Community Discussion」** Commenters pushed back hardest on the license: one argued that barring modification of the weights to disable refusals means Ergo is not open-weight &quot;even by the generous neo-definitions of open.&quot; Others focused on the technical picture, noting a conventional architecture \(8192 hidden dimensions, 262k vocabulary, standard MoE and attention\) and crediting pre-training and post-training RL for the benchmark numbers, while one tester reported that the low-to-max reasoning-effort settings did not map cleanly to elapsed time or token counts.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Ankushbl6/Ergo">Ankushbl6/ Ergo · Hugging Face</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Amazon Ergo : Fast, Low-Cost AI on AWS - AWS</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open - weight Ergo AI model after China crackdown...</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html">Amazon Ergo -1.0 - Amazon Bedrock</a></li>
<li><a href="https://www.aboutamazon.com/amazon-ergo">Introducing Amazon Ergo : A fast, cost-effective open-weights model</a></li>

</ul>
</details>

**Tags**: `#amazon-ergo`, `#open-weights`, `#model-licensing`, `#llm-inference`, `#bedrock`

---

<a id="item-tech-news-3"></a>
### [AT Protocol launches Spaces public beta for private group data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol has opened a public beta of Spaces, a model for private and selectively shared data on a network where published content has until now been public and widely mirrored. Data remains on a user&\#x27;s own Personal Data Server—including the free Bluesky-hosted bsky.social—and can be attached to a space whose members are granted permission to read it from that PDS. The project describes Spaces as a platform for developers to build on rather than an end-user feature, and it is still in beta.

rss · Simon Willison · Dec 1, 20:48

**「Prior workarounds for private data」** AT Protocol keeps each account&\#x27;s records on a Personal Data Server \(PDS\), with the free bsky.social host the most widely used, and until now that content was public and mirrored across the network. Private data had been attempted outside the protocol: a community &quot;bsky-private-profile&quot; project added Instagram-style private profiles through PDS modifications and Pinata IPFS private gateways, while Atmosphere community discussion floated proposals such as separate &quot;private data PDS endpoints&quot; for shared private posting. Spaces turns those application-level workarounds and proposals into a protocol-supported model for private and group-shared records.

**「Impact」** Developers can now build applications that keep private or group-shared records on each user&\#x27;s PDS and grant read access through membership in a space, rather than publishing everything to the public network. Because the capability is a public beta and described as a platform rather than an end-user feature, teams adopting it will need to build or integrate the client experience themselves.

**「Community discussion」** Commenters were broadly positive, with one reporting use of the alpha to build simple apps for a friend group and another asking whether client-side encrypted archives could provide similar privacy without Spaces. A separate question about per-PDS storage limits and enforcement went unanswered in the supplied comments.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/CommunityStream-io/bsky-private-profile">GitHub - CommunityStream-io/bsky- private -profile: Private profiles...</a></li>
<li><a href="https://discourse.atmosphere.community/t/proposal-shared-private-data-for-social-posting/459">[Proposal] Shared private Data for social posting - WG Private Data ...</a></li>

</ul>
</details>

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#data portability`

---

<a id="item-tech-news-4"></a>
### [Math findings challenge RSA and elliptic-curve assumptions](https://lwn.net/Articles/1110270/) ⭐️ 8.0/10

LWN reports that new mathematical results could undermine the hardness assumptions behind RSA and elliptic-curve cryptography: a cited result finds integer factorization easier than previously thought, and Zhejiang University researchers may have solved the discrete-logarithm problem in sub-exponential time on a classical computer. A separate advance may expose theoretical flaws in common lattice-based post-quantum encryption. The article says none of these results poses a practical risk to existing cryptosystems, but argues that increasing key sizes alone will not keep cryptography secure in the long term. The discrete-logarithm and lattice claims remain qualified as possible advances rather than demonstrated breaks.

rss · LWN.net · Dec 1, 14:03

**「Hardness assumptions under pressure」** RSA encryption rests on the assumed difficulty of factoring large integers, while elliptic-curve cryptography rests on the assumed difficulty of the discrete logarithm problem. The Zhejiang University discrete-log preprint presents its result as following the October 2026 refutations of the Exponential Time Hypothesis, the complexity-theory assumption that had previously ruled out sub-exponential-time classical algorithms for such problems.

<details><summary>References</summary>
<ul>
<li><a href="https://postquantum.wiki/integer-factorization">Integer factorization - postquantum.wiki</a></li>
<li><a href="https://eprint.iacr.org/2026/3020">A Deterministic Subexponential -time Algorithm for the Discrete ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#RSA`, `#elliptic-curve cryptography`, `#integer factorization`, `#discrete logarithm`

---

<a id="item-tech-news-5"></a>
### [DeepSeek open-sources DeepInfer inference code for Huawei Ascend](https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg) ⭐️ 8.0/10

DeepSeek has reportedly open-sourced DeepInfer, a production-grade inference codebase for Huawei Ascend hardware, with optimizations covering core operators, communication and memory management, the inference pipeline, and task scheduling. According to the relayed report, the system already handles large-scale live traffic for DeepSeek V4.1 Flash. On an Ascend 950DT-PC16 UBL128 machine, it claims an average online input length of 98K tokens, a 277 ms P50 time-to-first-token, 138 tokens/s single-stream output, and 118 yuan of revenue per card-hour at idle pricing. These figures come from a second-hand Telegram relay of a WeChat post and have not been independently verified.

telegram · zaihuapd · Dec 1, 12:34

**「Context」** DeepInfer is DeepSeek&\#x27;s high-performance inference project for its own models; the open-source repository lists support for DeepSeek-V4.1-Flash on both Nvidia SM100 GPUs and Huawei Ascend 950 NPUs. That dual-hardware scope is the prerequisite for viewing the Ascend release as a portability effort rather than a standalone demo.

**「Deployment implication」** Teams deploying LLMs on Huawei Ascend gain a concrete production reference: DeepSeek says DeepInfer already serves V4.1 Flash traffic on an Ascend 950DT-PC16 UBL128 node. Operators should treat the 277 ms P50 TTFT at a 98K-token average input and 138 tokens/s single-stream output as configuration-specific, self-reported results and benchmark their own topology and software stack; the 950DT&\#x27;s 144 GB, 4 TB/s HBM is positioned for decode-stage inference, where the single-stream throughput figure applies.

<details><summary>References</summary>
<ul>
<li><a href="https://solo.xin/topic/6105">DeepSeek 突然 开 源 推 理 框架！AI圈又炸了，后端 开 发这次真的</a></li>
<li><a href="https://mirrorfrog.com/docs/cards/huawei/ascend-950dt/">Huawei Ascend 950DT (昇腾 950DT) | AI 算力卡百科 | 252 款 AI 芯片...</a></li>

</ul>
</details>

**Tags**: `#open source`, `#Huawei Ascend`, `#LLM inference`, `#AI infrastructure`, `#DeepSeek`

---

<a id="item-tech-news-6"></a>
### [NVIDIA unveils SpaceX co-designed space computing platform based on Vera Rubin NVL72](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex) ⭐️ 8.0/10

NVIDIA announced a space-data-center computing platform whose core is Kyber Galaxy, a system co-designed with SpaceX and based on Vera Rubin NVL72. The company says the orbital version is one-third the volume of the ground-based system. Under the plan, SpaceX solar-powered satellites would carry it into low Earth orbit to process satellite observation data and handle AI inference tasks originating on the ground. NVIDIA&\#x27;s announcement describes a planned system, not an operational deployment.

telegram · zaihuapd · Dec 1, 13:46

**「Background」** Horizon&\#x27;s Nov. 27 digest reported that the FCC had approved SpaceX to deploy up to one million Starmind satellites for an in-orbit data-processing network at altitudes of 500–1,002 km, with conditions including a first operating satellite by 2033 and orbital-debris mitigation. That decision was described as the first U.S. approval of a space data-center constellation, the category NVIDIA is now targeting with a platform planned to run on SpaceX solar satellites. The approval covers SpaceX&\#x27;s Starmind constellation, not NVIDIA&\#x27;s Kyber Galaxy system specifically.

**「Impact」** Satellite operators and AI developers evaluating orbital workloads now have a concrete target architecture: a one-third-scale Vera Rubin NVL72 system called Kyber Galaxy, described as space-qualified, for on-orbit satellite-data processing and ground-originated inference. Because NVIDIA presents it as intended for a SpaceX launch rather than an operational service, teams cannot yet deploy on it and must wait for launch, availability, and integration details.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geekwire.com/2026/fcc-clears-spacex-million-satellites-starmind-data-center/">2026-11-27 — FCC clears SpaceX for up to one million Starmind data-center satellites</a></li>
<li><a href="https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Vera-Rubin-NVL72-Space-Computing-Platform-in-Partnership-With-SpaceX/default.aspx">NVIDIA Corporation - NVIDIA Launches Vera Rubin NVL72 Space ...</a></li>
<li><a href="https://www.nvidia.com/en-us/edge-computing/space-computing/">Space Computing: On-Orbit AI &amp; Accelerated Computing | NVIDIA</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#SpaceX`, `#space computing`, `#AI infrastructure`, `#Vera Rubin`

---

<a id="item-tech-news-7"></a>
### [Claude&\#x27;s 5-minute prompt cache vs GPT&\#x27;s 30-minute cache](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) ⭐️ 7.0/10

A Hacker News discussion examines a blog post comparing Claude&\#x27;s 5-minute API prompt-cache lifetime with GPT&\#x27;s 30-minute cache, focusing on how pauses in coding and build workflows can cause cache misses and higher costs. Commenters report that Anthropic&\#x27;s subscription plans use a 1-hour cache and that Claude Code defaults to 1 hour for the main conversation but 5 minutes for subagents, with both configurable. One commenter quotes the blog&\#x27;s keep-alive workaround: resend the last request with max\_tokens set to 0 about every 4.5 minutes to restart the cache timer, which the blog says cut a Claude coding bill by roughly 8–9% net in a replay. The discussion does not provide independent confirmation of that saving.

hackernews · danvdb · Dec 1, 16:27 · [Discussion](https://news.ycombinator.com/item?id=50717029)

**「Background」** Prompt caching lets an API reuse previously processed input tokens at a discount instead of charging the full input price on every request. Anthropic&\#x27;s Claude API uses a 5-minute cache by default and offers an optional 1-hour TTL, though writing to the longer cache costs more \(2x base input versus 1.25x\), while cache reads are priced the same. OpenAI, the comparison point in the article, applies prompt caching automatically with a 50% discount on reused input tokens for supported models.

**「Impact」** For developers paying API rates, any pause longer than five minutes—such as a compile, test run, or review—can drop the cached prefix and force the next request to reprocess context, so cache duration belongs in cost planning alongside token prices. Subscription users have more room because the main conversation can use a 1-hour cache, but subagents default to 5 minutes unless changed; keep-alive pings only help if their added requests and cache-read costs still net a saving.

**「Community discussion」** Commenters question why Anthropic&\#x27;s API cache lasts only five minutes when subscription plans use one hour, arguing that compiles and tests often exceed five minutes; others clarify that Claude Code&\#x27;s main conversation and subagent defaults differ and can be configured. A separate thread compares keep-alive pings to older OS scheduler tricks and asks whether such workarounds are practical.

<details><summary>References</summary>
<ul>
<li><a href="https://www.respan.ai/articles/claude-prompt-caching">Anthropic Claude Prompt Caching: Pricing, 5-Min vs 1-Hour TTL</a></li>
<li><a href="https://platform.claude.com/docs/en/build-with-claude/prompt-caching">Prompt caching - Claude Platform Docs</a></li>
<li><a href="https://openai.com/index/api-prompt-caching/">Prompt Caching in the API - OpenAI</a></li>

</ul>
</details>

**Tags**: `#prompt caching`, `#LLM APIs`, `#Claude`, `#GPT`, `#cost optimization`

---

<a id="item-tech-news-8"></a>
### [Linux 5.15 and 5.10 stable kernels reach end of life](https://lwn.net/Articles/1110634/) ⭐️ 7.0/10

Linux 5.15.227 and 5.10.276 are the final stable releases in their series, marking the end of life for the 5.15.x and 5.10.x long-term kernels. Greg Kroah-Hartman advised users to move to a newer kernel series and cited 2,264 unfixed CVEs in 5.15.227 and 2,366 in 5.10.276 at the time of the announcement, a count he said would only increase. No further stable updates are planned for these trees.

rss · LWN.net · Dec 1, 13:25

**「Background」** Stable kernel branches backport selected fixes to older release lines, allowing systems to remain on a fixed major version while receiving maintenance updates. End of life means those backports stop, so fixes made in newer kernels are no longer expected to be applied to the retired 5.15.x and 5.10.x trees.

**「Impact」** Administrators running 5.10 or 5.15 kernels should plan migration; remaining systems will not receive stable fixes for newly disclosed vulnerabilities, and the cited CVE backlog will not be addressed in these branches.

**Tags**: `#Linux kernel`, `#security`, `#end-of-life`, `#CVEs`, `#open source`

---

<a id="item-tech-news-9"></a>
### [TMLR plans review overhaul with agenda-fit statements and automated interviews](https://www.reddit.com/r/MachineLearning/comments/1ya8kym/tmlr_is_changing_their_review_process_d/) ⭐️ 7.0/10

TMLR is announcing a set of peer-review changes: all authors must explain how each paper fits their broader research agenda, and the journal says it will expect more ambitious projects while encouraging interactive, public-facing research artifacts, with anonymity restrictions relaxed for those artifacts. Some authors will be interviewed about their submissions before full review, and TMLR is rolling out an automated system to conduct that interview. The changes are described in a Reddit post linking to TMLR&\#x27;s blog announcement rather than in the post itself, and the post gives no timeline, no details on how the automated interview works, or which submissions the interview requirement covers. The poster calls the changes forward-looking and &quot;much needed&quot; while predicting they will make &quot;quite a few \(senior\) folks grumpy.&quot;

reddit · r/MachineLearning · nihilisticdick · Dec 1, 16:58

**「Prior AI-review pilot at TMLR」** TMLR had already been layering automated assessment onto its process: its September 16, 2026 announcement described an experimental deployment in which every submission receives one AI-generated review restricted to assessing soundness, and an October 15, 2026 post said that from October each submission also receives an AI review judging whether the paper&\#x27;s claims are backed by convincing evidence, which the action editor can use in the decision. CSPaper is the AI reviewer for that pilot. TMLR&\#x27;s standing author rules required double-blind review with anonymized submissions, the constraint the new plan relaxes for public-facing research artifacts.

**「What authors must prepare」** Authors submitting to TMLR will need to explain how each paper fits their broader research agenda, and some will be interviewed about their submission—possibly by an automated system—before it enters full review. Because anonymity restrictions are relaxed for public-facing artifacts, authors planning to release code, demos, or similar materials should expect different disclosure norms than under the current process.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.tmlr.org/2026/adapting-our-processes-to-the-changing-world-of-scientific-publication/">Adapting Our Processes to the Changing World of Scientific ...</a></li>
<li><a href="https://jmlr.org/tmlr/author-guide.html">Transactions on Machine Learning Research TMLR Blog | News and editorial notes from TMLR TMLR Selects CSPaper as the AI Reviewer for Its Soundness ... Transactions on Machine Learning Research Transactions on Machine Learning Research Transactions on Machine Learning Research</a></li>
<li><a href="https://blog.tmlr.org/">TMLR Blog | News and editorial notes from TMLR</a></li>

</ul>
</details>

**Tags**: `#machine learning`, `#peer review`, `#TMLR`, `#research publishing`, `#automated review`

---

<a id="item-tech-news-10"></a>
### [Map organizes 9,000 NeurIPS 2026 papers by 882 research questions](https://i.redd.it/3vkyh5rc4y4i1.png) ⭐️ 7.0/10

An interactive guide now organizes roughly 9,000 accepted NeurIPS 2026 papers by the research questions they address, rather than by topic alone. Its main Questions map contains 882 questions each asked by at least three papers; clicking a question shows the papers that tackle it, and the most-asked questions include a drafted answer based on what those papers report. A separate Papers map plots all ~9k papers using problem- or method-based embeddings, with plain-language summaries, ELI5 versions, abstracts, and links to NeurIPS, OpenReview, and alphaXiv, while 26 area maps provide focused views such as LLM Reasoning \(923 papers\) and Safety &amp; Security. The guide is an organizational and discovery interface, not a new peer-reviewed research result.

reddit · r/MachineLearning · jayalammar · Dec 1, 13:01 · [Discussion](https://www.reddit.com/r/MachineLearning/comments/1ya2pmu/an_explorable_map_of_neurips_2026_882_research/)

**「Background」** Paper embeddings represent each paper as a vector so semantically similar work lands near one another, and clustering can then group those neighbors without predefined topic labels. NeurIPS 2026&\#x27;s roughly 9,000 accepted papers make such automated organization useful because manual browsing is impractical.

**「What this means for users」** Researchers using the guide to triage the conference should expect its scope to be broader than some indexes: the map covers roughly 9,000 accepted papers across tracks, matching Paper Digest&\#x27;s count of over 9,000 \(main track alone above 7,900\), while at least one listing reports only 6,437 — so cross-checking the map against a narrower list will show papers that list omits. Because each entry&\#x27;s plain-language summary and ELI5 version are model-generated, the abstract and OpenReview link should be treated as the citable record before any claim from a summary is reused.

<details><summary>References</summary>
<ul>
<li><a href="https://www.paperdigest.org/2026/10/neurips-2026-papers-highlights/">Paper Digest: NeurIPS 2026 Papers &amp; Highlights</a></li>
<li><a href="https://paperlist.ai/en/conferences/neurips/2026">NeurIPS 2026 accepted papers: full list (6,437 papers)</a></li>

</ul>
</details>

**Tags**: `#NeurIPS`, `#research discovery`, `#paper visualization`, `#machine learning`, `#interactive tools`

---

<a id="item-tech-news-11"></a>
### [Baidu&\#x27;s Unlimited-SVG redraws images as editable SVGs](https://huggingface.co/baidu/Unlimited-SVG) ⭐️ 7.0/10

Baidu&\#x27;s Hugging Face model card presents Unlimited-SVG, a multimodal model for redrawing images as structured, editable SVG files. Built on DeepSeek-OCR, the card says it compresses a 2048×2048 image into 1,024 vision tokens and uses a mixture-of-experts architecture that activates about 0.5B parameters per token, sustaining real-time generation beyond 10,000 tokens. The model is listed as baidu/Unlimited-SVG on Hugging Face, with inference requiring x86-64 Linux, uv, a compatible NVIDIA driver, and an available BF16-capable GPU; the efficiency claims have no independent validation in the supplied material.

reddit · r/LocalLLaMA · pmttyji · Dec 1, 03:14 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1y9sacx/baiduunlimitedsvg_hugging_face/)

**「Background」** A complete SVG for a complex image can exceed 10,000 tokens, placing image-to-vector conversion in a long-context regime where decoding becomes slow and expensive. Unlimited-SVG is presented as addressing that constraint by combining DeepSeek-OCR&\#x27;s DeepEncoder visual compression with sparse MoE activation.

**「Impact」** For developers, the practical entry point is local deployment on an available BF16 NVIDIA GPU rather than a frontier API, but the claimed efficiency and real-time generation remain vendor-provided and unbenchmarked.

**Tags**: `#SVG generation`, `#multimodal models`, `#mixture-of-experts`, `#DeepSeek-OCR`, `#model release`

---

<a id="item-tech-news-12"></a>
### [Malaysia Asks U.S. for Nvidia AI-Chip Buyer List](https://www.bloomberg.com/news/articles/2026-12-01/malaysia-asks-us-for-nvidia-chip-buyer-list-to-aid-enforcement) ⭐️ 7.0/10

Malaysia has asked the United States for a list of companies importing Nvidia AI chips, with Investment, Trade and Industry Minister Johari Abdul Ghani telling parliament on Tuesday that the government and customs lack the basic information needed to enforce Washington&\#x27;s tightened advanced-technology export restrictions. He said data on Nvidia data-center customers would let Malaysia build records in a public registry and monitor whether the equipment is later transshipped elsewhere. The item does not say whether Washington has agreed to provide the list or supplied any buyer data.

telegram · zaihuapd · Dec 1, 08:41

**「Background」** The request comes amid a wider Southeast Asian enforcement push. Horizon&\#x27;s Nov. 27 digest reported that Nvidia had asked major manufacturing partners to pause AI server shipments to Malaysia, Singapore, Thailand and Indonesia, and that assemblers including Dell and Supermicro told buyers in those countries their orders could not leave the factory; the report linked the freeze to a new round of US export controls and said it was unclear whether the suspension was temporary. Horizon&\#x27;s Nov. 25 digest also reported that Singapore&\#x27;s prime minister said the country would not be a conduit for evading US chip controls and that authorities were investigating Megaspeed&\#x27;s Nvidia purchases, after the US added Megaspeed and six other Southeast Asian firms to a trade blacklist.

**「Impact」** If granted, the request would subject Nvidia data-center chip buyers importing through Malaysia to registry checks and closer scrutiny of onward shipments, making accurate end-use and re-export documentation more important for importers and customs brokers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says">2026-11-25 — Singapore Says It Won&#x27;t Be a Conduit for Evading US Chip Controls</a></li>
<li><a href="https://www.ft.com/content/7838a715-07d4-4605-aa60-21f5af2b2370">2026-11-27 — Nvidia Reportedly Pauses AI Server Shipments to Four Southeast Asian Nations</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#export controls`, `#Nvidia`, `#Malaysia`, `#supply chain`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Berkshire Hathaway Announces Warren Buffett&\#x27;s Death at 96](https://www.businesswire.com/news/home/20261201817704/en/Berkshire-Hathaway-Announces-the-Passing-of-Warren-E.-Buffett-its-Chairman-Emeritus) ⭐️ 9.0/10

Berkshire Hathaway announced that Warren Buffett, its chairman emeritus, died on Dec. 1 at age 96. Buffett stepped down as chairman in September and was succeeded by his son Howard Buffett; Greg Abel had become CEO at the end of 2025.

telegram · zaihuapd · Dec 1, 23:16

**「Background」** Buffett had led Berkshire Hathaway since 1965; he stepped down as CEO at the end of 2025, handing the role to Greg Abel, and moved from chairman to chairman emeritus in September 2026, when his son Howard became chairman.

**Tags**: `#Berkshire Hathaway`, `#Warren Buffett`, `#executive succession`, `#obituary`, `#market impact`

---

<a id="item-finance-news-2"></a>
### [Nscale Reportedly Signs ~$3 Billion Compute Leases With Tencent and ByteDance](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 8.0/10

Nscale reportedly signed undisclosed AI compute leases with Tencent and ByteDance covering at least 30MW, which the Financial Times estimated at roughly $3 billion. Tencent is to receive 6,000 Nvidia GB300 chips at Nscale&\#x27;s Indonesia site — half that site&\#x27;s initial 24MW capacity — for delivery in early 2027, while ByteDance is a customer at Nscale sites in Iceland and Norway; the leases fall under US licensing rules effective November 19 for renting chip compute to Chinese customers and are reported to be under review.

telegram · zaihuapd · Dec 1, 09:18

**「Background」** Nscale is a UK-based “neocloud”—a smaller cloud provider focused on AI computing—and its Chinese lease agreements are more extensive than previously understood, the FT reported. The deals fall under a US rule effective Nov 19 that requires licenses to rent chip compute to Chinese customers.

**「Licensing exposure」** Tencent’s 6,000-GB300 tranche in Indonesia and ByteDance’s Iceland and Norway leases now depend on US export licences, so their delivery could be delayed or conditioned; Tencent’s share is half of that site’s initial 24MW capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f?syn-25a6b1a6=1">Nscale ’s Chinese AI deals face scrutiny amid new US chip controls</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#Nscale`, `#Tencent`, `#ByteDance`, `#US export controls`

---

<a id="item-finance-news-3"></a>
### [China to require licenses for large humanoid robot exports from Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China announced it will require export licenses starting Dec. 29 for large humanoid robots weighing at least 80 kilograms with a battery or 65 kilograms without one, along with related software and technology, citing national security.

rss · CNBC Finance · Dec 1, 15:37

**「Background」** The robot-specific controls follow Chinese rules that took effect in September and restrict people from leaving the country if they violate technology export controls. Beijing has also been trying to regulate a humanoid robot industry that authorities said a year earlier had more than 150 companies.

**「Who is affected」** Foreign factories, research labs and industrial buyers that source large Chinese-made humanoid robots or the related model-training and operating software will now need a Chinese export license, which can delay or block procurement — a meaningful exposure given that China&\#x27;s more than 400 humanoid robot models make up over half the global total, according to the State Council Information Office.

<details><summary>References</summary>
<ul>
<li><a href="https://www.yahoo.com/news/world/articles/know-china-tightens-export-controls-095853615.html">What to know as China tightens export controls on advanced robots ...</a></li>

</ul>
</details>

**Tags**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#national security`, `#technology policy`

---

<a id="item-finance-news-4"></a>
### [中国将49国单方面免签政策延长至2028年底](https://cs.mfa.gov.cn/zyxx/202612/t20261201_12070696.html) ⭐️ 7.0/10

中国外交部12月1日宣布，将对法国、德国、日本、英国等49国的单方面免签政策延长至2028年12月31日24时。外交部发言人毛宁表示，此举旨在进一步扩大高水平对外开放、便利中外人员往来。

telegram · zaihuapd · Dec 1, 11:10

**「Background」** The 49-country scheme is unilateral: China waives visa requirements for short visits by citizens of these countries without requiring matching treatment for Chinese passport holders, and the December 1 announcement extends that existing arrangement to the end of 2028 rather than creating a new one. The list spans Europe, Asia, Latin America and the Middle East, including Japan, Canada, Brazil and Russia alongside France and Germany.

**「Who is affected」** Travellers from the 49 listed countries — which include every EU member state except the Czech Republic and Lithuania — can plan tourist and business trips to China without a visa through end-2028, easing a cost and paperwork barrier for airlines and hospitality businesses that depend on inbound visitors; DW reported that Beijing is seeking to boost tourism.

<details><summary>References</summary>
<ul>
<li><a href="https://www.straitstimes.com/asia/east-asia/china-extends-visa-free-policy-to-end-2028">China extends visa-free policy to end-2028 - The Straits Times</a></li>
<li><a href="https://www.dw.com/en/china-extends-visa-free-policy-for-49-countries-including-germany/a-80103191">China extends visa - free policy for 49 countries</a></li>

</ul>
</details>

**Tags**: `#China`, `#visa-free policy`, `#international travel`, `#tourism`, `#foreign relations`

---

<a id="item-finance-news-5"></a>
### [China Regulator Tightens Micro-Drama Rules After 195,000 Takedowns](https://content-static.cctvnews.cctv.com/snow-book/index.html?toc_style_id=feeds_default&amp;amp;item_id=5963897379788121646&amp;amp;channelId=1119) ⭐️ 7.0/10

China&\#x27;s National Radio and Television Administration said on Dec. 1 that 195,000 low-quality micro-dramas were taken offline this year as it launched a special governance campaign, and that all newly released micro-dramas must be reviewed before broadcast. The regulator also set eight measures, including reducing the share of &quot;boss&quot; and &quot;rebirth&quot; genres and ending &quot;watch dramas for cash&quot; rewards by year-end.

telegram · zaihuapd · Dec 1, 16:12

**「Background」** Micro-dramas are short, vertically shot serialized videos distributed on Chinese streaming and social platforms, and the National Radio and Television Administration is the regulator that sets their content-review rules.

**「What it means」** Micro-drama producers and streaming platforms now face pre-release review of every new title and must end &quot;watch-for-cash&quot; rewards by year-end, which raises compliance work and forces a shift away from the &quot;domineering CEO&quot; and &quot;rebirth&quot; genres that dominate short-form slates.

**Tags**: `#微短剧监管`, `#广电总局`, `#内容审核`, `#低俗内容治理`, `#网络视听行业`

---