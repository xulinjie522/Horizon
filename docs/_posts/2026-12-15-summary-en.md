---
layout: default
title: "Horizon Summary: 2026-12-15 (EN)"
date: 2026-12-15
lang: en
---

> From 38 items, 11 important content pieces were selected

---

**Technology News**
1. [A 2021 Case Study on Cutting GTA Online Loading Times by 70%](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI’s Skydive brings voice-driven desktop control to ChatGPT on macOS](#item-tech-news-2) ⭐️ 7.0/10
3. [Ethan Marcotte’s ‘No Home’ Essay Critiques Figma AI Surveillance](#item-tech-news-3) ⭐️ 7.0/10
4. [DeepSeek lists DeepSeek-v4.1-Flash-1214 model update](#item-tech-news-4) ⭐️ 7.0/10
5. [Kryptos Logic supplied code used in Predator spyware, investigation reports](#item-tech-news-5) ⭐️ 7.0/10
6. [HashiCorp HCP Terraform remains down after weekend](#item-tech-news-6) ⭐️ 7.0/10
7. [Google Antigravity CLI issue reports 287 GB written for 25 MB log](#item-tech-news-7) ⭐️ 7.0/10
8. [Google launches free Gemini agent in four countries](#item-tech-news-8) ⭐️ 7.0/10
9. [ByteDance Releases Seed3D 3.0 With Up to 4K Geometry and 8K Textures](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [China to Shift Consumption Tax on Cars, Motorcycles to Retail Stage From 2027](#item-finance-news-1) ⭐️ 8.0/10
2. [St. Louis Fed&\#x27;s Musalem Sees &\#x27;a Few More&\#x27; Rate Hikes](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [A 2021 Case Study on Cutting GTA Online Loading Times by 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) ⭐️ 8.0/10

A 2021 technical case study describing how GTA Online loading times were reduced by 70% has resurfaced on Hacker News as a retrospective, not as a new change to the game. The write-up examines the diagnosis and performance-engineering work behind the reduction, and the discussion treats it as a practical deep dive for developers. The supplied item does not include the article&\#x27;s technical details, so the specific bottleneck and fix cannot be verified here.

hackernews · ohy · Dec 14, 18:00 · [Discussion](https://news.ycombinator.com/item?id=50893962)

**「Background」** GTA Online had long been notorious for slow startup, with the write-up measuring roughly 6 minutes from the Rockstar logo to in-game in online mode versus about 1 minute 10 seconds in story mode, on an AMD FX-8350 CPU and a cheap Kingston SSD. The 2021 post was a reverse-engineering diagnosis of that load sequence, and it was widely discussed at the time for tracing the delay to specific inefficient code rather than to hardware.

**「Impact」** Developers using the post as a reference should treat it as a 2021 retrospective rather than a current measurement of GTA Online loading performance.

**「Community Discussion」** Commenters expressed admiration for the work and treated it as a classic performance-engineering story; one connected it to &quot;frog boiling,&quot; where gradual degradation hides inefficiency, while another said the post made GTA synonymous with quadratic behaviour. A commenter also noted that the original Hacker News thread drew 3,883 points and 699 comments.

<details><summary>References</summary>
<ul>
<li><a href="https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/">How I cut GTA Online loading times by 70 %</a></li>

</ul>
</details>

**Tags**: `#performance optimization`, `#debugging`, `#game development`, `#technical deep dive`

---

<a id="item-tech-news-2"></a>
### [OpenAI’s Skydive brings voice-driven desktop control to ChatGPT on macOS](https://openai.com/index/meet-skydive/) ⭐️ 7.0/10

OpenAI is rolling out Skydive, a voice-first desktop-control feature for the ChatGPT macOS app that can click through applications, edit files and work in a browser. OpenAI claims it runs up to 17 times faster than its earlier computer-control capability using the GPT-6.1 Terra model, and completes OSWorld 2.1 tasks in about two minutes versus 11 minutes previously. The system overlays text, drawings and annotations on screen and asks for permission before actions such as sending a message or permanently deleting a file; OpenAI says captured images, video and audio are not stored, though safety flags may cause interaction transcripts or action logs to be retained. It is available to Pro users outside the European Economic Area, Switzerland and the UK, and to business premium users.

hackernews · amima · Dec 14, 19:02 · [Discussion](https://news.ycombinator.com/item?id=50895017)

**「Background」** Skydive builds on ChatGPT&\#x27;s existing computer-use capability, in which OpenAI&\#x27;s GPT-6.1 Terra model can operate desktop applications; The Verge describes the new interface as a faster layer over that capability. OpenAI benchmarks Skydive against that prior Terra-based computer use on the OSWorld 2.1 desktop benchmark, claiming 17× faster response time on its Default tier and 26× on its Fastest tier.

**「Who gets access and what to check first」** Eligible macOS Pro and Business Premium users outside the EEA, Switzerland, and UK can hand multi-step desktop work to Skydive, while users in those excluded regions cannot; actions such as sending messages or permanently deleting files still require permission. Organizations evaluating it should note that OpenAI&\#x27;s benchmark claims cover speed rather than higher accuracy \(Skydive matches existing GPT-6.1 Terra computer use on OSWorld 2.1\) and that flagged interactions may be retained as transcripts or operation logs despite captured video and audio otherwise not being stored.

**「Community discussion」** Commenters questioned whether voice-first control fits how people actually work: several said a keyboard is more precise and that the demo omits the hesitation and exploration of real creative work, while another described feeling performance anxiety when speaking to an AI. Others raised privacy and dependence concerns about giving a private company deep control over their computer.

<details><summary>References</summary>
<ul>
<li>Meet Skydive | OpenAI</li>
<li>OpenAI unveils Skydive, a persistent audio-visual agent that controls your entire computer by voice in near realtime | VentureBeat</li>
<li>OpenAI claims ChatGPT will use your computer faster than you can with Skydive | The Verge</li>
<li>OpenAI unveils Skydive, a persistent audio-visual agent that controls ...</li>
<li>Meet Skydive - OpenAI</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#voice interfaces`, `#AI agents`, `#human-computer interaction`, `#desktop automation`

---

<a id="item-tech-news-3"></a>
### [Ethan Marcotte’s ‘No Home’ Essay Critiques Figma AI Surveillance](https://ethanmarcotte.com/wrote/no-home/) ⭐️ 7.0/10

Ethan Marcotte’s essay argues that a Figma AI feature involving audio capture amounts to user surveillance, framing the feature as a reflection of the priorities and resource decisions of the organization that shipped it. He questions whether anyone on the product team objected to building a feature that would surveil users. The piece is commentary, and the supplied material does not specify the feature’s activation conditions or data-handling practices.

hackernews · mikhael · Dec 14, 18:15 · [Discussion](https://news.ycombinator.com/item?id=50894248)

**「Background」** The essay grew out of a specific interface detail: a microphone icon that lit up blue while Marcotte was working in a design tool. Commenters identified the tool as Figma and linked a video showing the feature reached through a frame&\#x27;s AI &quot;sparkle&quot; button, which is the immediate context for his argument about product-team responsibility.

**「Impact」** For Figma users and product teams, the critique highlights a concrete review question for AI design tools: whether audio capture is active during ordinary canvas work and whether users are clearly informed before a microphone is engaged.

**「Community discussion」** Commenters challenged Marcotte’s decision not to name the application, with antiloper calling the behavior Figma’s and linking a video showing the feature’s microphone indicator; makmanalp endorsed the essay’s focus on product-team priorities and said leaked or lawsuit-discovery emails often provide the best insight into such decisions. zefhous compared the experience to an iOS Music update that enabled song transitions by default, and andai argued that Free Software offers an alternative grounded in user freedom.

<details><summary>References</summary>
<ul>
<li>No home. — Ethan Marcotte | Vuink.com</li>

</ul>
</details>

**Tags**: `#privacy`, `#AI`, `#product design`, `#Figma`, `#tech ethics`

---

<a id="item-tech-news-4"></a>
### [DeepSeek lists DeepSeek-v4.1-Flash-1214 model update](https://api-docs.deepseek.com/zh-cn/updates/) ⭐️ 7.0/10

DeepSeek&\#x27;s API documentation lists an update for DeepSeek-v4.1-Flash-1214, a new version in its Flash model line; the supplied item provides no details on capabilities, pricing, release stage, or availability. Hacker News discussion focused on the model as a low-cost option for agentic coding, with commenters citing prior DeepSeek Flash usage and benchmark comparisons, but these are community claims rather than confirmed specifications. Readers should treat the performance and cost figures as unverified until DeepSeek publishes technical details or independent evaluations.

hackernews · dares2573 · Dec 14, 12:40 · [Discussion](https://news.ycombinator.com/item?id=50889013)

**「Background」** DeepSeek V4.1 Flash was already serving live traffic before the 1214 update: Horizon&\#x27;s December 2 digest reported that DeepSeek&\#x27;s DeepInfer inference code for Huawei Ascend handled large-scale production traffic for V4.1 Flash. Horizon&\#x27;s December 9 digest separately reported that vLLM v0.35.0 added support for DeepSeek-V4.1 on A100 and H100 hardware.

**「Cheaper endpoints, but provider rates vary」** Developers running long agentic coding sessions gain a much cheaper option: OpenRouter lists DeepSeek V4.1 Flash 1214 at $0.018 per million input tokens and $0.45 per million output tokens, positioning it for coding agents and computer use. Per-provider rates differ sharply, though — a comparison blog priced Cloudflare&\#x27;s open-weights hosting at $0.15 per million input and $0.60 per million output tokens — so teams should confirm endpoint pricing before budgeting, and that blog&\#x27;s claim of about 8 cents per long session versus tens of dollars on Claude models is a vendor comparison rather than an independent measurement.

**「Community discussion」** Commenters debated how benchmarks value Flash-class models: one argued that rankings prioritize quality while ignoring the cost and speed that matter in agent responses, and another said DeepSeek has been more consistent in multilingual use than GLM or Kimi. A user reported lower OpenRouter costs and higher token usage with DeepSeek Flash and Claude Code since October, while a separate comment posted benchmark figures, including 13.1% on SWE-sweep, without sourcing them.

<details><summary>References</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg">2026-12-02 — DeepSeek open-sources DeepInfer inference code for Huawei Ascend</a></li>
<li><a href="https://github.com/vllm-project/vllm/releases/tag/v0.35.0">2026-12-09 — vLLM v0.35.0 Adds Models, Python 3.14, CUDA 13.2, Breaking Removals</a></li>
<li><a href="https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214">DeepSeek V4.1 Flash 1214 - API Pricing &amp; Providers | OpenRouter</a></li>
<li><a href="https://bito.ai/blog/deepseek-v4-1-flash-1214-benchmark-vs-claude-opus-sonnet-haiku/">DeepSeek V4.1 Flash 1214 benchmark vs Claude for coding</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#LLM releases`, `#AI benchmarks`, `#agentic coding`, `#community discussion`

---

<a id="item-tech-news-5"></a>
### [Kryptos Logic supplied code used in Predator spyware, investigation reports](https://www.lighthousereports.com/investigation/hidden-exploits/) ⭐️ 7.0/10

A Lighthouse Reports investigation reports that US cybersecurity firm Kryptos Logic provided code that was used in Intellexa&\#x27;s Predator spyware, linking a US company to the commercial exploit supply chain behind the surveillance product. The investigation raises questions about the trade in such code and the reach of export controls. The supplied material does not detail which exploits were involved, the terms of the arrangement, or any response from Kryptos Logic.

hackernews · bhrlady · Dec 14, 17:30 · [Discussion](https://news.ycombinator.com/item?id=50893491)

**「Background」** Predator is spyware sold by Intellexa, a commercial surveillance vendor that the United States has sanctioned more than once, with advocates criticizing Europe for not acting against such vendors. Amnesty International reported evidence that a government customer of Intellexa used Predator against a prominent journalist in Angola. The Lighthouse Reports investigation concerns the upstream side of that trade: how a US cybersecurity firm&\#x27;s exploit code reached a sanctioned spyware vendor in the first place.

**「Community discussion」** One commenter pointed to a separate Amnesty International technical report analyzing many of the exploits supplied by Kryptos Logic to Intellexa, while another asked how US restrictions on selling zero-day vulnerabilities are enforced. A further commenter argued that AI security models may make exploit development less confined to a small group of specialists; these are commenter views, not established findings.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/02/17/intellexas-predator-spyware-used-to-hack-iphone-of-journalist-in-angola-research-says/">Intellexa &#x27;s Predator spyware used to hack iPhone of... | TechCrunch</a></li>
<li><a href="https://www.icij.org/investigations/cyprus-confidential/notorious-predator-spyware-firm-intellexa-hit-with-new-us-sanctions/">Notorious ‘ Predator ’ spyware firm Intellexa hit with new US... - ICIJ</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#spyware`, `#zero-day exploits`, `#surveillance industry`, `#investigative journalism`

---

<a id="item-tech-news-6"></a>
### [HashiCorp HCP Terraform remains down after weekend](https://status.hashicorp.com/) ⭐️ 7.0/10

HashiCorp HCP Terraform, the service previously known as Terraform Cloud, remained unavailable after the weekend as of Dec. 14, disrupting infrastructure and DevOps teams that rely on it for deployment workflows. A Hacker News commenter relaying a status-page update said HashiCorp expected restoration by 8 p.m. EST Monday and that customers would face a re-enable step, though the commenter said they had not received a notification email. The available material is limited to the status-page link and community reports, so the cause and full scope of the outage are not established.

hackernews · Atreiden · Dec 14, 12:58 · [Discussion](https://news.ycombinator.com/item?id=50889233)

**「Background」** The outage comes after HashiCorp&\#x27;s HCSEC-2026-64 security update, which Horizon&\#x27;s December 10 digest reported identified unauthorized access to CI systems tied to HCP Terraform. At that time, the notice did not specify how the access occurred or what data or credentials were exposed, leaving customers with unresolved exposure questions.

**「Operational impact」** Because HashiCorp suspended HCP Terraform as a containment measure after confirming unauthorized access, teams that rely on the service for Terraform runs and workspace changes remain unable to deploy or modify configurations through it until restoration completes. HashiCorp has said only a small subset of customers were directly impacted and were notified, but a commenter reports a planned customer re-enable step before service returns, so affected organizations should prepare for manual reactivation and an out-of-band deployment path.

**「Community discussion」** Commenters focused on operational resilience and reported impact: one argued that deployment processes should still have a path to deploy when CI is down, while others said teams could not move off the service because they could not reach configuration or DNS changes. A self-identified HashiCorp employee said employees wanted to communicate but were being held back, and another commenter said their service was named as an exfiltration path in an incident report alongside EC2 and GH.

<details><summary>References</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">2026-12-10 — HashiCorp identifies unauthorized access to CI systems tied to HCP Terraform</a></li>
<li><a href="https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W">HashiCorp has identified unauthorized access within the HCP ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/">HashiCorp confirms Terraform cloud breach, suspends services</a></li>

</ul>
</details>

**Tags**: `#HashiCorp`, `#Terraform`, `#cloud outage`, `#DevOps`, `#infrastructure as code`

---

<a id="item-tech-news-7"></a>
### [Google Antigravity CLI issue reports 287 GB written for 25 MB log](https://github.com/google-antigravity/antigravity-cli/issues/1641) ⭐️ 7.0/10

A public GitHub issue for Google&\#x27;s Antigravity CLI reports 287 GB of writes in roughly 3.5 hours while producing a 25 MB background task log. The report points to severe write amplification in an AI coding agent and prompted discussion of SSD wear.

hackernews · paulgdp · Dec 14, 10:40 · [Discussion](https://news.ycombinator.com/item?id=50888073)

**「Write amplification mechanism」** This kind of write amplification occurs when a tool persists a growing output file by rewriting the entire file on each refresh instead of appending only new data. In the reported Antigravity CLI case \(agy 1.5.11 on Linux\), the background-task output file was rewritten in full every second, so each tick cost the log&\#x27;s current size and a 25 MB log generated 287 GB of writes in about 3.5 hours.

**「Impact」** The reported write rate is high enough that commenters raised SSD endurance as a practical concern, and users running the CLI or the Antigravity GUI app may need to monitor disk I/O and drive wear.

**「Community discussion」** Commenters reported similar behavior elsewhere: one said the Antigravity GUI app wrote about 25 GB per day in a VM, and another pointed to an OpenAI Codex issue discussing SSD wear. Others described tracing unexpected disk activity with system tools, treating the episode as a broader warning about AI coding agents&\#x27; I/O.

<details><summary>References</summary>
<ul>
<li>A background task&#x27;s output file is rewritten in full every second while the command runs: 287 GB written in ~3.5 h for a 25 MB log (agy 1.5.11, Linux) · Issue #1641 · google-antigravity/antigravity-cli · GitHub</li>
<li>Antigravity CLI SSD Writes: agy Task Log Bug #1641 | TurboAI</li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Google Antigravity`, `#disk I/O`, `#SSD wear`, `#bug report`

---

<a id="item-tech-news-8"></a>
### [Google launches free Gemini agent in four countries](https://gemini.google/overview/agent/) ⭐️ 7.0/10

Google is rolling out a free Gemini agent for users 18 and older with personal Google accounts in the United States, Canada, Australia, and South Korea, available on web, Android, iOS, macOS, and Windows. The agent appears in a sidebar tab and can continue conversations, assign tasks, and use first-party apps including Gmail, Calendar, and Drive; in the U.S. it can also browse the web, place calls, and make purchases through Google Pay, with one-tap or voice approval required before sending messages or completing purchases. Google says it plans to expand to more countries early next year.

hackernews · asdfologist · Dec 14, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50893169)

**「Background」** Gemini has until now been a conversational assistant inside the Gemini app, including Gemini Live for voice back-and-forth, rather than a persistent agent that starts its own threads and acts on a user&\#x27;s behalf. Horizon&\#x27;s 24 November digest reported that Google had reportedly built an isolated simulated internet, Mirror Dimension, to test a Chrome AI agent as it browsed sites, searched, logged in, added items to carts, and completed tasks, with prompt-injection defenses among the reported focus areas; the consumer agent now rolling out carries similar guardrails, requiring a tap or voice approval before it sends messages or completes purchases.

**「Availability and account limits」** At launch, the agent is restricted to adults with personal Google accounts in the United States, Canada, Australia, and South Korea, so Workspace users and people in other markets cannot access it yet; Google says it plans to expand to more countries early next year. Capabilities also differ by region—web browsing, calls, and Google Pay purchases are US-only—and the agent requires one-tap or voice approval before sending messages or completing purchases.

**「Community Discussion」** Commenters raised trust and product-strategy concerns: one questioned handing broad account access to an autonomous agent, and another said frequent Google rebranding discourages adoption. One Pixel owner said they were sticking with Claude because a single Gemini account cannot support multiple Gmail inboxes and other Google accounts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.landian.news/archives/128701.html">2026-11-24 — Google Reportedly Built &#x27;Mirror Dimension&#x27; to Test Chrome AI Agent</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Google Gemini`, `#product launch`, `#consumer AI`, `#regional availability`

---

<a id="item-tech-news-9"></a>
### [ByteDance Releases Seed3D 3.0 With Up to 4K Geometry and 8K Textures](https://seed.bytedance.com/zh/seed3d_3_0) ⭐️ 7.0/10

ByteDance released Seed3D 3.0 on December 14, raising maximum geometry resolution to 4K and texture resolution to 8K. The model offers five geometry precision tiers, with its Medium tier said to match the geometry quality of the previous Seed3D 2.0, and accepts one to six reference images from different viewpoints to improve structural and texture consistency. It also adds semantic part splitting, occlusion completion, and independent refinement of selected parts while preserving their spatial positions; Seed3D 3.0 is now available on Jimeng, with an API to follow on Volcano Engine.

telegram · zaihuapd · Dec 14, 12:34

**「Background」** ByteDance&\#x27;s Seed team introduced Seed3D 1.0 as an end-to-end 3D generative model that produces high-fidelity, simulation-ready 3D models from a single image. Version 3.0 extends the input side to as many as six reference views while keeping an earlier generation — Seed3D 2.0 — as the reference point for its Medium accuracy tier.

**「Impact」** Jimeng users can now generate 3D assets at higher geometry and texture resolutions and refine individual parts without moving them, while developers who need programmatic access must wait for the planned Volcano Engine API.

<details><summary>References</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/blog/seed3d-1-0-%E5%8F%91%E5%B8%83-%E4%B8%80%E5%BC%A0%E5%9B%BE%E7%94%9F%E6%88%90%E9%AB%98%E7%B2%BE%E5%BA%A6-3d-%E6%A8%A1%E5%9E%8B-%E7%BA%B9%E7%90%86%E7%94%9F%E6%88%90%E8%83%BD%E5%8A%9B-sota">Seed News - ByteDance Seed Team</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#ByteDance`, `#generative AI`, `#model release`, `#multimodal AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to Shift Consumption Tax on Cars, Motorcycles to Retail Stage From 2027](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 8.0/10

China&\#x27;s Ministry of Finance, General Administration of Customs and State Taxation Administration announced on December 14 that consumption tax on cars, motorcycles, yachts and other precious jewelry will be collected at the retail stage rather than at production or import, starting January 1, 2027, with consumers not required to file tax returns themselves. The three departments also said the fireworks and firecrackers tax will be split into a 10% rate at production or import and 5% at wholesale, keeping the combined 15% rate, and that revenue from the five affected categories will remain a central government revenue source in the early stage of the reform.

telegram · zaihuapd · Dec 14, 09:34

**「背景」** 此前，小汽车、摩托车、游艇、其他贵重首饰和珠宝玉石四类商品的消费税在生产（进口）环节征收，烟花爆竹在生产（进口）环节按15%征收，税款包含在出厂价格中，而不是在零售时缴纳。

**「Impact」** Local governments get no immediate new revenue from the shift: the five categories remain central revenue until the system is deemed to be running steadily, even though analysts describe moving collection to retail as a way to strengthen local fiscal capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://szs.mof.gov.cn/zhengcejiedu/202612/t20261214_4006482.htm">szs.mof.gov.cn/zhengcejiedu/202612/t20261214_4006482.htm</a></li>
<li><a href="https://finance.eastmoney.com/a/202612143954742212.html">finance.eastmoney.com/a/202612143954742212.html</a></li>
<li>一文看懂消费税重大调整！5个品目征收环节后移，买车、买珠宝会涨价吗？ | 每经网</li>

</ul>
</details>

**Tags**: `#China consumption tax`, `#fiscal policy`, `#automotive industry`, `#retail tax collection`, `#central-local revenue`

---

<a id="item-finance-news-2"></a>
### [St. Louis Fed&\#x27;s Musalem Sees &\#x27;a Few More&\#x27; Rate Hikes](https://www.cnbc.com/2026/12/14/fed-alberto-musalem-interest-rate-hikes-inflation.html) ⭐️ 7.0/10

St. Louis Fed President Alberto Musalem said Monday he expects &quot;a few more rate increases&quot; through the spring to bring inflation back to the central bank&\#x27;s 2% target. His remarks follow the Federal Open Market Committee&\#x27;s quarter-point rate hike last week, the second since September, with the committee projecting inflation won&\#x27;t return to 2% until 2029.

rss · CNBC Finance · Dec 14, 14:31

**「Background」** The Fed&\#x27;s 12 regional reserve bank presidents take turns as voting members of the rate-setting Federal Open Market Committee; Alberto Musalem, who leads the St. Louis Fed, is not a voter this year but still attends meetings and submits his own rate forecast to the &quot;dot plot,&quot; the chart of officials&\#x27; individual projections, and next votes in 2028. The comments follow the committee&\#x27;s quarter-point increase less than a week earlier, its second since September, with inflation having run above the Fed&\#x27;s 2% target for more than 5½ years.

**「Impact」** If the Fed raises rates as Musalem and the committee&\#x27;s December projections suggest, households and businesses carrying variable-rate debt such as credit cards and adjustable-rate loans would face higher interest costs, and borrowers seeking new mortgages or business credit would also pay more.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alberto_Musalem">Alberto Musalem - Wikipedia</a></li>
<li><a href="https://www.federalreserve.gov/monetarypolicy/files/fomcprojtabl20261209.pdf">Summary of Economic Projections, December 9, 2026</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#Alberto Musalem`

---