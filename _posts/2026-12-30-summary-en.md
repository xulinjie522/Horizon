---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 32 items, 7 important content pieces were selected

---

**Technology News**
1. [Google says two Gemini model code copies stolen in test-environment breach](#item-tech-news-1) ⭐️ 8.0/10
2. [26-year-old glibc flaw lets local users gain root via OUTPUT\_CHARSET](#item-tech-news-2) ⭐️ 7.0/10
3. [Telegram open-sources TinyASR, 30–38 MiB ASR models for 75 languages](#item-tech-news-3) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU backend brings image and video generation to vLLM-Omni](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [Ant Group-incubated AI robotics firm RobbyAnt raises 6 billion yuan in Series A](#item-finance-news-1) ⭐️ 7.0/10
2. [OpenAI 被曝明年销售自研芯片，预计广告收入覆盖免费用户成本](#item-finance-news-2) ⭐️ 7.0/10
3. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google says two Gemini model code copies stolen in test-environment breach](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google confirmed that its isolated cloud testing environment for Gemini was breached on December 24–25, with an attacker exploiting a vulnerability tied to employee credentials to obtain code copies of two widely available models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google&\#x27;s security team says it cut off the attacker&\#x27;s access and found no indication that the models were altered, that an insider was involved, or that customers, user data, or training data were accessed without authorization. The company says unreleased next-generation models were not touched and that it is working with law enforcement amid what it describes as increasing attempts to steal or distill AI model code.

telegram · zaihuapd · Dec 29, 14:30

**「Background」** Gemini 4 Hydrogen and Gemini 4 Carbon are versions of Google&\#x27;s widely available Gemini 4 model line, and Google disclosed the intrusion in a Form 8-K filing with the US SEC on December 29. Google says attempts to steal and distill AI model code — training a model to imitate another model&\#x27;s behavior — have been increasing, which is why copies of proprietary code rather than customer data are the central concern here.

**「Impact」** For most Gemini API customers, Google&\#x27;s account implies no immediate credential rotation or integration change, since it says customer and user data were not accessed and the affected testing environment was isolated. The concrete risk is to model intellectual property: stolen code copies for two widely available models could aid distillation or replication, and Google also flagged ongoing distillation attempts against its models.

**「Community Discussion」** Hacker News commenters treated the loss of proprietary code as significant given Google&\#x27;s security track record, but several said the post is ambiguous about whether “code” meant model weights or an inference engine and questioned why Google publicized a breach with no reported user-data impact. Others framed the incident within a broader dispute between frontier labs seeking tighter controls and open-weight labs suspected of extracting frontier models.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI models</a></li>

</ul>
</details>

**Tags**: `#AI安全`, `#Google Gemini`, `#数据泄露`, `#模型知识产权`, `#事件响应`

---

<a id="item-tech-news-2"></a>
### [26-year-old glibc flaw lets local users gain root via OUTPUT\_CHARSET](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 7.0/10

A newly publicized 26-year-old glibc vulnerability allows local users to escalate to root by abusing the OUTPUT\_CHARSET environment variable together with gconv charset module loading, bypassing glibc&\#x27;s blacklist of privileged environment variable names. The write-up describes a local-only vector whose impact depends on the specific invocation conditions under which the affected program runs. The supplied material does not state whether a patch has been issued or which distributions are affected.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** glibc has supported selecting the character encoding for translated messages through OUTPUT\_CHARSET since the variable was added in August 1999. glibc can also load gconv charset modules dynamically, and privileged programs normally rely on an environment-variable blacklist to stop untrusted settings from steering such loading.

**「Impact」** Any local user on an unpatched Linux system can obtain root by setting OUTPUT\_CHARSET before invoking a privileged program such as su; CVE-2026-136270 affects glibc 2.2 through 2.44 and public exploit code is available. Administrators should verify that their distributions have applied the glibc fix dated December 8, 2026, since this is a local privilege escalation requiring access to the host.

**「Community discussion」** Commenter BoppreH attributed the bug to a chain of string-handling problems: the missed OUTPUT\_CHARSET entry in the blacklist, charset names accepting programmable substitution rules, unknown options being ignored to smuggle bytes, NUL-separated lists packed into strings, and encoding changing lengths computed by functions such as strlen. tux1968 said the article was hard to read and did not appear to include an exploit.py, so they could not test whether it works. Other commenters, such as jacobgold and privacyishuman, used the disclosure to speculate about AI-assisted rewriting of the Linux stack rather than the flaw itself.

<details><summary>References</summary>
<ul>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26-Year-Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://patchticker.com/en/i/CVE-2026-136270">glibc OUTPUT _ CHARSET environment variable flaw allows privilege ...</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security-vulnerability`, `#privilege-escalation`, `#linux`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Telegram open-sources TinyASR, 30–38 MiB ASR models for 75 languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published the tinyasr speech-recognition library on GitHub and Hugging Face, with INT4-quantized Zipformer models covering 75 languages and each model roughly 30–38 MiB. The models are intended to run on phones, desktop computers, and in browsers via WebAssembly, and the project is offered free for use in anyone&\#x27;s own projects. Telegram founder Pavel Durov claimed it ranks first on Hugging Face across all categories and is the best on-device speech-to-text model across those 75 languages, but the reposted source provides no independent benchmarks, accuracy figures, or latency data to verify those claims.

telegram · zaihuapd · Dec 29, 16:11

**「Quantization and bundled components」** TinyASR uses INT4 quantization, which stores model weights at roughly four bits each to shrink download and memory use; its GitHub documentation says the models are about 30–38 MiB gzipped and roughly 40–46 MB when loaded, with INT4 weights kept quantized in RAM. The Hugging Face release also bundles a separate spoken-language identification model, tinylid, built on a 4-bit Whisper-tiny encoder, covering 78 languages at about 4 MiB with its own C API.

**「Impact」** Developers targeting mobile, desktop, or browser apps can evaluate a roughly 30–38 MiB multilingual ASR model for local transcription, but the announcement gives no accuracy, latency, or memory measurements, so teams should benchmark it against their own languages and hardware before adopting it.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-source-model`, `#on-device-ai`, `#quantization`, `#multilingual-asr`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU backend brings image and video generation to vLLM-Omni](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to omni-modal models spanning text, image, video, and audio, but serving its diffusion models required a Cloud TPU path. This new backend builds on vllm-torchtpu, introduced in October 2026, and aims to bring vLLM-Omni&\#x27;s model coverage to TPU.

**「Solution」** The backend ships as the vllm-omni-torchtpu 0.34.0 package and runs vLLM-Omni&\#x27;s pipelines, schedulers, workers, and API server unmodified on TPU v7x \(Ironwood\), supplying TPU attention, Pallas kernels, and distributed setup underneath. It validates four diffusion model families—FLUX, Qwen-Image, Wan, and LTX-2—with Pallas flash attention as the default diffusion attention backend and PyTorch SDPA as fallback, plus a fused QK-norm and RoPE kernel for Wan. Models run eagerly unless torch.compile is opted into for the FLUX, Qwen-Image, and Wan transformers; LTX-2 compilation is still planned. Serving scales to eight TPU v7x devices on one host through tensor, CFG, Ulysses sequence, and ring-attention parallelism, though multi-host serving is not yet supported. Because TPU compiles on the first request for each new resolution, frame count, or step count, the authors advise a warm-up request before measuring latency. Pull requests and nightly single-chip and multichip jobs validate outputs against diffusers references; the roadmap also lists TPU v6e recipes, caching, FP8, speech models, and MiniMax-H3 and HunyuanVideo 1.5 support.

**「Takeaway」** This first release prioritizes broad model coverage and reference-checked correctness on a single TPU v7x host rather than measured performance claims. Its unmodified serving stack provides the foundation for future multi-host and model expansion.

**Tags**: `#vLLM`, `#Cloud TPU`, `#diffusion models`, `#model serving`, `#release announcement`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Ant Group-incubated AI robotics firm RobbyAnt raises 6 billion yuan in Series A](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, an AI robotics company incubated by Ant Group, said on Dec 29 that it raised 6 billion yuan \(about $840 million\) in a Series A round from more than 20 strategic and financial investors, without disclosing a valuation. The company, founded in December 2024, said the money will mainly go toward developing embodied foundation models — AI systems designed to control robots — and accelerating their commercial deployment.

telegram · zaihuapd · Dec 29, 05:18

**「背景」** RobbyAnt 是蚂蚁集团旗下专注于具身人工智能（即控制实体机器人的 AI）的子公司，据中国媒体报道，它已经发布了首款人形机器人 Robbyant-R1，用于烹饪、导览服务和药店等任务。

**「Why it matters」** For China&\#x27;s embodied-AI and robotics startups and their backers, a 60亿元 Series A concentrated in a single robot-intelligence developer — described by Forbes as the country&\#x27;s second-largest physical-AI raise — adds a heavily funded competitor in the race to commercialize robot intelligence.

<details><summary>References</summary>
<ul>
<li><a href="https://www.msn.com/zh-cn/%E6%8A%80%E6%9C%AF/%E6%8A%80%E6%9C%AF%E5%85%AC%E5%8F%B8/%E8%9A%82%E8%9A%81%E9%9B%86%E5%9B%A2%E6%B3%A8%E5%86%8C-robbyant-%E5%95%86%E6%A0%87-%E6%97%97%E4%B8%8B%E9%A6%96%E6%AC%BE%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%B7%B2%E8%AF%95%E7%82%B9%E5%BA%94%E7%94%A8/ar-AA1Xb5uo">蚂 蚁 集 团 注册“ ROBBYANT ”商标，旗下首款 人 形 机 器 人 已试点应用</a></li>
<li><a href="https://news.qq.com/rain/a/20260227A04FOX00">蚂 蚁 集 团 成 功注册 Robbyant 商标，其已推出首款 人 形 机 器 人 _腾讯新闻</a></li>
<li><a href="https://finance.sina.com.cn/7x24/2026-02-27/doc-inhpfxrk3641910.shtml">蚂 蚁 集 团 成 功注册“ ROBBYANT ”商标_7x24小时财经新闻_新浪网</a></li>
<li><a href="https://www.forbes.com/sites/johnkoetsier/2026/12/29/robbyant-raises-900-million-chinas-second-largest-physical-ai-round-ever/">Robbyant Raises $900 Million: China’s Second ... - Forbes</a></li>

</ul>
</details>

**Tags**: `#AI`, `#机器人`, `#风险融资`, `#蚂蚁集团`, `#中国科技`

---

<a id="item-finance-news-2"></a>
### [OpenAI 被曝明年销售自研芯片，预计广告收入覆盖免费用户成本](https://tech.ifeng.com/c/8zEVbgVvwYz) ⭐️ 7.0/10

据英国《金融时报》12月28日援引知情人士报道，OpenAI计划明年通过扩大广告业务和向第三方销售自研AI芯片增收，并重点开拓网络安全、量化交易和生命科学市场。报道称，公司预计2027年广告收入将覆盖全球免费用户的使用成本；其约一半收入来自超过12亿名个人用户，另一半来自企业订阅，多数个人用户仍免费使用服务。

telegram · zaihuapd · Dec 29, 06:48

**「Background」** OpenAI had already added advertising as a third revenue stream alongside subscriptions; Sacra reports that its ad business reached $3 billion in annualized revenue in December 2026, up from $1 billion in August. Investors have said OpenAI needs to cut costs and show it can monetize its large user base to support a $1 trillion-plus IPO planned for next year.

**「Impact」** If the reported plan proceeds, third-party buyers of AI chips would gain an additional Broadcom-partnered supplier alongside Nvidia, though the sales business is unconfirmed and no launch terms were given.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/2041badc-7d50-419d-aa76-fa40c01d530a?syn-25a6b1a6=1">OpenAI ’s rocky road to IPO</a></li>
<li><a href="https://sacra.com/c/openai/">OpenAI revenue, valuation &amp; funding | Sacra</a></li>
<li><a href="https://adalytica.com/news/openai-custom-ai-chips-broadcom-tsmc-8efb791f">OpenAI Plans Custom AI Chips With Broadcom , TSMC | Adalytica</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI chips`, `#advertising revenue`, `#business strategy`, `#Broadcom`

---

<a id="item-finance-news-3"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到2030年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划设定了9项发展指标，并部署5项重点任务、7项重大工程和6方面保障措施，其中包括建设改造地下管网77万公里。

telegram · zaihuapd · Dec 29, 15:00

**「背景」** “十五五”指中国第十五个五年规划期（2026—2030年）；各部门在这一框架下制定行业专项规划，此次的城市基础设施规划是其中之一，其中明确了2030年将基本建成现代化城市基础设施体系，但本次公开的规划内容未列出投资规模或具体资金安排。

**「Impact」** Construction, pipeline and municipal-utility firms are the most directly affected: PwC estimates the 77万公里 underground-pipe programme implies more than 5万亿元 in new investment demand, a figure the plan itself does not provide, while a separate existing funding channel is budgeted at 1600亿元 in ultra-long special treasury bonds for urban gas, drainage, water and heating pipelines, up 250亿元 from the year before.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stats.gov.cn/zs/tjwh/tjkw/tjqk/zgxxb/202606/P020260610327871858353.pdf">02B20260610C</a></li>
<li><a href="https://www.pwccn.com/zh/research-and-insights/publications/chinese-cities-of-opportunities-2026-report.pdf">pwccn.com/zh/research-and-insights/publications/chinese-cities-of...</a></li>

</ul>
</details>

**Tags**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#公共政策`, `#中国`

---