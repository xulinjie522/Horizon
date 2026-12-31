---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 37 items, 12 important content pieces were selected

---

**Technology News**
1. [Ladybird Browser Engine Publishes Windows Alpha](#item-tech-news-1) ⭐️ 8.0/10
2. [Talk shows terminal emulators can be fingerprinted via escape sequences](#item-tech-news-2) ⭐️ 8.0/10
3. [Reported 26-Year-Old glibc Flaw Allows Root via Locale Settings](#item-tech-news-3) ⭐️ 8.0/10
4. [USB-C and Power Delivery compatibility quirks explained](#item-tech-news-4) ⭐️ 7.0/10
5. [Alibaba Releases Qwen-Audio-4 Speech Models, Claims Top TTS Rankings](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen releases Qwen-Image-3.5 image generation and editing model](#item-tech-news-6) ⭐️ 7.0/10
7. [Xiaomi Unveils Xiaomi-Robotics-2 Embodied Model, Claims 20-Hour Factory Run](#item-tech-news-7) ⭐️ 7.0/10
8. [China Sets First Mandatory L2 Driver-Assistance Standard, Effective January 2027](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Fed minutes signal more rate hikes, with some officials open to a 50-basis-point move](#item-finance-news-1) ⭐️ 8.0/10
2. [China Regulator Issues Ten Rules on Food-Delivery Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [Report: Oracle to borrow up to $15.7 billion from Broadcom for OpenAI chips](#item-finance-news-3) ⭐️ 7.0/10
4. [中国工信部与市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ladybird Browser Engine Publishes Windows Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird has published a Windows alpha of its independent browser engine, making the project available to Windows users and developers for testing. The supplied material does not list supported Windows versions, feature gaps, or a stable-release timeline, and the build is explicitly an alpha rather than a production release.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Horizon&\#x27;s November 24 digest reported Ladybird&\#x27;s first alpha, with installable macOS and Linux builds that removed the need for users to compile the engine themselves. The project implements HTML parsing, CSS, layout, JavaScript, and WebAssembly in-house while relying on external components such as HarfBuzz, Skia, ffmpeg, and SQLite. The Windows alpha extends that same early-access release to another platform.

**「Impact」** Windows developers can now evaluate Ladybird as a non-Chromium option for embedded web content or browser development. Because it is an alpha and the supplied material states no compatibility details, production use would require independent testing of Windows support and site behavior.

**「Community Discussion」** Commenters saw Ladybird as a promising non-Chromium option for embedding, citing its small runtime, APIs, and license, with one reporting it as a render backend in a terminal graphics framework. Practical alpha caveats also surfaced: one user measured memory rising from 112 MB at startup to about 1.5 GB with several heavy sites, another reported slower canvas and Wasm workloads than Chrome on macOS, and a third criticized bundling older copies of system libraries such as fontconfig on Linux.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/alpha/">2026-11-24 — Ladybird browser engine reaches alpha with macOS and Linux builds</a></li>

</ul>
</details>

**Tags**: `#browser engine`, `#open source`, `#Windows`, `#Ladybird`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Talk shows terminal emulators can be fingerprinted via escape sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

A 40C3 conference talk examines how terminal emulators can be fingerprinted through their handling of escape sequences and other observable behavior. It addresses the privacy and security implications of such identification; the supplied material does not include the talk&\#x27;s technical details or establish that its fingerprinting demo code has been released.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Terminal identification and escape sequences」** Terminal emulators commonly implement escape sequences for operations such as setting colors and cursor position, following standards including ECMA-48, ANSI X3.64, and ISO/IEC 6429. Tools such as ttyscan already query a terminal for its type, size, and capabilities, generating a terminfo entry when needed and exporting corrected TERM, COLORTERM, LINES, and COLUMNS values, so identification often depends on terminal responses rather than self-identification alone.

**「Impact」** If terminal behavior can serve as an identifying signal even when the software does not self-identify, privacy assessments should account for terminal-emulator escape-sequence responses alongside browser and operating-system fingerprinting.

**「Community discussion」** jquast reports years of work identifying terminals by unique Unicode character-width measurements and the latency of automatic Cursor Position Report responses, while piekvorst says their 9term/Acme setup leaks nothing because they use a textarea over standard streams rather than a terminal emulator. nuc1e0n argues that heuristic auto-detection of terminal capabilities is a privacy invasion and should be replaced by asking the user, and Bender asks whether the fingerprinting demo code will be released.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terminal_emulator">Terminal emulator - Wikipedia</a></li>
<li><a href="https://github.com/jquast/ttyscan">GitHub - jquast/ttyscan: Queries a terminal emulator for its ...</a></li>

</ul>
</details>

**Tags**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape sequences`

---

<a id="item-tech-news-3"></a>
### [Reported 26-Year-Old glibc Flaw Allows Root via Locale Settings](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 8.0/10

A glibc flaw said to be 26 years old, which allowed unprivileged users to gain root by changing locale settings, has reportedly been fixed, according to a secondhand sysxplore post. The post attributes the discovery to an AI agent run by Wakefield while testing German error messages, and says the issue involves the UTF-7 charset allowing error-message handling to write memory with root privileges. It claims the agent obtained root on Ubuntu, Debian, and Fedora and that producing an exploit cost &quot;a few cents,&quot; but provides no CVE, advisory link, or technical detail. The post also says the flaw was fixed on December 8 and urges anyone who has not updated to do so immediately.

telegram · zaihuapd · Dec 30, 05:37

**「Background」** glibc is the GNU C Library that provides core system and C-library functions for most Linux distributions. UTF-7 character-encoding support was added in glibc 2.2, released in November 2000, which explains the flaw&\#x27;s reported 26-year lifespan; the issue is tracked as CVE-2026-136270 and was reproduced on Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch.

**「Patching」** Ubuntu&\#x27;s advisory identifies the flaw as CVE-2026-136270: in glibc 2.2 through 2.44 the OUTPUT\_CHARSET environment variable is not sanitized before being passed to AT\_SECURE \(setuid\) programs, letting an unprivileged local user escalate privileges through a crafted value. Systems that have not yet taken the December 8, 2026 fix should update glibc, since the affected range covers every currently supported distribution the researchers tested, including RHEL 8 and Debian 11 where the underlying changes arrived as backports.

<details><summary>References</summary>
<ul>
<li><a href="https://www.neowin.net/news/a-26-year-old-linux-flaw-lets-attackers-gain-root-access-without-a-password/">A 26 - year -old Linux flaw lets attackers gain root access... - Neowin</a></li>
<li><a href="https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/">26 - year -old Linux glibc flaw gives hackers root on most distros</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://ubuntu.com/security/CVE-2026-136270">CVE- 2026 -136270 | Ubuntu</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#Linux security`, `#privilege escalation`, `#AI-assisted security research`, `#patch management`

---

<a id="item-tech-news-4"></a>
### [USB-C and Power Delivery compatibility quirks explained](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical deep dive documents USB-C and Power Delivery compatibility problems for hardware and systems engineers, covering non-compliant chargers, cable capabilities, and power renegotiation. It is an explanatory piece about implementation and interoperability quirks, not a new standard or product announcement. The accompanying Hacker News thread adds real-world reports and diagnostic tools.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「How USB-C negotiates power」** USB-C Power Delivery relies on the configuration channel \(CC\) pins: a charger keeps its 5 V off until it detects a device with 5.1 kΩ pull-down resistors from CC1 and CC2 to ground, then uses that presence to negotiate power. Cables also matter, since USB-A to USB-C cables handle CC differently, and multi-port chargers reallocate wattage across ports when devices are plugged in or removed.

**「Impact」** Engineers and users troubleshooting USB-C charging can use cable-diagnostic tools and workarounds cited in the discussion, such as a short USB-A-to-USB-C cable for devices that fail to charge from compliant PD supplies.

**「Community discussion」** Commenters reported that some cheap USB-C devices fail to charge from compliant PD chargers, which one commenter attributed to two resistors and worked around with a USB-A-to-USB-C cable. Another described an Anker 240W multi-port hub renegotiating all ports when a MacBook was unplugged, causing a HomePod mini to reboot; others recommended cable-inspection tools such as whatcable and usbeehive.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/dibyaprakash_pradhan/your-usb-c-board-gets-no-power-from-a-c-to-c-cable-its-two-51-ko-resistors-156m">Your USB - C Board Gets No Power From... - DEV Community</a></li>
<li><a href="https://plugable.com/blogs/news/understanding-usb-c-charging-issues">Why Some USB - C Cables Won&#x27;t Charge Your Device (and the Fix)</a></li>
<li><a href="https://industrialmonitordirect.com/blogs/knowledgebase/arduino-pro-micro-usb-c-not-detected-missing-cc-resistors-fix">Arduino Pro Micro USB - C Not Detected Missing CC Resistors Fix</a></li>
<li><a href="https://www.vecosys.com/usb-c-charger-wrong-wattage-fix/">USB - C Charger Wrong Wattage? Fix PPS, Cables, Port Sharing</a></li>

</ul>
</details>

**Tags**: `#USB-C`, `#power-delivery`, `#hardware-standards`, `#compatibility`, `#technical-explainer`

---

<a id="item-tech-news-5"></a>
### [Alibaba Releases Qwen-Audio-4 Speech Models, Claims Top TTS Rankings](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

Alibaba released the Qwen-Audio-4 speech model family, covering real-time interaction \(Live\), text-to-speech \(TTS\), and speech recognition \(ASR\), with all three available through the Qwen AI platform API; Live pricing starts at 0.18 yuan per minute. Alibaba said the TTS model ranks first on Artificial Analysis leaderboards for both speech synthesis and voice cloning, supporting 138 languages and 24 dialects with a reported 2.16% Chinese error rate. Some post-training was conducted on Alibaba&\#x27;s in-house Pingtouge Zhenwu 810 chip. The leaderboard and error-rate figures are vendor-reported, and the source does not provide evaluation methodology.

telegram · zaihuapd · Dec 30, 07:04

**「Earlier Qwen TTS models」** Qwen&\#x27;s speech synthesis work predates this family: Horizon&\#x27;s November 27 digest reported that Libra-TTS, a 0.3B-parameter multilingual model, was compressed with SVD from a Qwen TTS-1.7B base and post-trained for 16 languages, showing that earlier Qwen TTS checkpoints were already being adapted by outside developers for on-device use. The Qwen-Audio-4 release is Alibaba&\#x27;s own follow-up, splitting speech into three specialized models for live interaction, synthesis, and recognition.

**「Practical impact」** Developers needing multilingual speech synthesis can now evaluate Qwen-Audio-4 TTS through the Qwen API, which the source says covers 138 languages and 24 dialects with a 2.16% Chinese error rate. However, its two Artificial Analysis first-place claims come from blind user-vote leaderboards, and a third-party tracker lists other models as too close to call, so teams should benchmark the model on their own target languages, dialects, and voice-cloning use cases before switching.

<details><summary>References</summary>
<ul>
<li><a href="https://i.redd.it/b676zb44zv3i1.png">2026-11-27 — Libra-TTS compresses Qwen-based speech model to 0.3B for 16 languages</a></li>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice">Text to Speech Leaderboard - Top AI Speech Models ...</a></li>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice">Controlled Voice Leaderboard - Top AI Voice Cloning Models ...</a></li>
<li><a href="https://www.benchleader.com/leaderboards/text-to-speech">Text-to-Speech Leaderboard (Dec 2026) | BenchLeader</a></li>

</ul>
</details>

**Tags**: `#text-to-speech`, `#speech recognition`, `#multimodal AI`, `#AI chips`, `#Qwen`

---

<a id="item-tech-news-6"></a>
### [Qwen releases Qwen-Image-3.5 image generation and editing model](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

On December 30, Qwen released Qwen-Image-3.5, an image generation and editing model that handles text-to-image, image-to-image, and multi-round editing. According to the company&\#x27;s claims, the model maintains pixel-level consistency across more than 100 editing rounds—covering 100 or more, not 100 or fewer—accepts up to 10 reference images, natively outputs RGBA images with transparency, and renders text in dozens of languages. Input images are priced at $0.008 each, with 1K and 2K inputs charged the same; outputs cost $0.012 per 1K image and $0.024 per 2K image. The post provides no benchmarks, architecture details, or availability links, so the quality claims and release status remain unverified vendor statements.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Qwen-Image-3.5 is positioned by its documentation as a unified model that handles both image generation and editing, succeeding an earlier model in the line with what Qwen describes as significantly faster inference and improved visual consistency in a single request. Qwen&\#x27;s own model card and release blog frame the editing-longevity question as the point of the release, showcasing detail preservation out to the 100th edit alongside mixing up to 10 reference images.

**「Impact」** For teams budgeting image pipelines, the published rates put a 2K output at exactly twice the cost of a 1K one, while reference inputs are cheap relative to outputs. Because no benchmark results or availability details were included, practitioners would need to test the model themselves before relying on the claimed 100-round edit consistency or multilingual text rendering.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen-image-3.5 - Alibaba Cloud Documentation Center</a></li>
<li><a href="https://qwen.ai/blog?id=qwen-image-3.5">Qwen-Image-3.5: From Generation to the 100th Edit</a></li>

</ul>
</details>

**Tags**: `#image-generation`, `#Qwen`, `#generative-ai`, `#model-release`, `#multimodal`

---

<a id="item-tech-news-7"></a>
### [Xiaomi Unveils Xiaomi-Robotics-2 Embodied Model, Claims 20-Hour Factory Run](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied model it calls China&\#x27;s first &quot;out-of-the-box&quot; model for real-world scenarios, claiming an average task progress of 78.1% and a 54.2% success rate across 48 open-task evaluations. At a bin-unpacking station in Xiaomi&\#x27;s car factory, the model drove two robots to operate autonomously for 20 continuous hours and fold 3,294 bins, according to the company. Xiaomi also claims that one-fifth of the fine-tuning data needed by the previous generation is sufficient to match its full-data performance, and says it plans to open-source the model and offer an API service. These figures and deployment details are vendor claims from the announcement and have not been independently verified.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Xiaomi-Robotics-2 follows Xiaomi-Robotics-1, which Xiaomi describes as pretrained on 100,000 hours of embodiment-free UMI trajectories across more than 1,700 scenarios and later released as an open-source embodied foundation model. Horizon&\#x27;s December 3 digest also reported that Xiaomi claimed Robotics-U1-generated editing data raised Xiaomi-Robotics-1&\#x27;s average success rate on five unseen-environment tasks from 11.1% to 82.2% when only 1–8 hours of real demonstrations were available per task; those results were self-reported and used Xiaomi&\#x27;s own evaluation set.

**「Access remains unconfirmed」** For developers considering Xiaomi-Robotics-2, the immediate constraint is access uncertainty: Xiaomi has announced only plans to open-source the model and provide an API, with no release date or licensing terms, and an earlier Xiaomi embodiment model, Robotics-U0, was offered through a closed-source API with no local deployment rights and only partial open sourcing. Teams that need on-premises inference or model modification should therefore verify the terms before designing around it.

<details><summary>References</summary>
<ul>
<li><a href="https://card.weibo.com/article/m/show/id/2309405371737000247323">2026-12-03 — 小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1</a></li>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://www.zhixungeo.com/reports/xiaomi-robotics-1-open-source/">小 米 具 身 基座 模 型 Xiaomi - Robotics -1正式开源</a></li>
<li><a href="https://www.aipuzi.cn/ai-news/xiaomi-robotics-u0.html">Xiaomi - Robotics -U0：小米发布的 开 源 机器人仿真数据生成AI模型</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#benchmarks`, `#open source`

---

<a id="item-tech-news-8"></a>
### [China Sets First Mandatory L2 Driver-Assistance Standard, Effective January 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation announced on December 30 that GB 47955—2026, the country&\#x27;s first mandatory national standard for L2 combined driver assistance, will take effect on January 1, 2027. The standard divides functions into three categories: basic single-lane, basic multi-lane, and navigation-guided driver assistance. It also sets requirements for driver-state monitoring and human-machine interaction intended to clarify the responsibility boundary between driver and system, includes domestic road scenarios such as construction-zone recognition and response and roundabout passage in test requirements, and specifies data-recording obligations.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** The standard was approved and published on June 27, 2026 by the State Administration for Market Regulation and the Standardization Administration, having been organized and administered by the Ministry of Industry and Information Technology, with the December 30 announcement confirming its implementation date of January 1, 2027. An application guide from CATARC notes that GB 47955—2026 was drafted in relation to UN Regulation No. 171 on driver control assistance systems \(DCAS\), the UN technical regulation covering such functions.

**「Impact」** Automakers and suppliers offering L2 combined driver assistance in China will need to meet the standard&\#x27;s driver-monitoring, human-machine-interaction, test-scenario, and data-recording requirements before the January 1, 2027 effective date.

<details><summary>References</summary>
<ul>
<li><a href="https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=A606486C4B8AFC2BE009FE3705E31B2E">国家标准|GB 47955-2026</a></li>
<li><a href="https://wap.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>
<li><a href="https://www.catarc.org.cn/resources/file/2026/12/02/876818177192005.pdf">GB47955—2026 《智能网联汽车组合驾驶辅助系统安全要求》 应用指南</a></li>

</ul>
</details>

**Tags**: `#automotive`, `#autonomous driving`, `#regulation`, `#standards`, `#China`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed minutes signal more rate hikes, with some officials open to a 50-basis-point move](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

Minutes from the Federal Reserve&\#x27;s Dec. 8-9 meeting showed almost all officials expected further rate increases to fight persistent inflation, and a couple said a 50-basis-point move had some merit before they settled on 25 basis points. That increase took the benchmark federal funds rate to a range of 4%-4.25%.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** Inflation has remained above the Fed&\#x27;s 2% target for nearly six years, and officials raised their estimate of the neutral rate—the level that neither restricts nor boosts growth—to 3.4%, 0.2 percentage point above September&\#x27;s forecast.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [China Regulator Issues Ten Rules on Food-Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China&\#x27;s State Administration for Market Regulation issued ten rules on Dec. 30 governing food-delivery platform subsidies, barring platforms from forcing merchants or riders to bear subsidy costs and requiring at least seven days&\#x27; advance public disclosure of subsidy amounts, types and start and end times. The rules also prohibit long-term, large-scale subsidies used to exclude or restrict competition.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The State Administration for Market Regulation had already published a draft of the same ten rules for public comment in June 2026, so the December 30 notice marks the finalized version following that consultation.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260617A09B2100">news.qq.com/rain/a/20260617A09B2100</a></li>
<li><a href="http://news.cnhubei.com/content/2026-06/20/content_20044287.html">新闻周刊丨 外 卖 平 台 ，不得如此“ 补 贴 ”！ -荆楚网-湖北日报网</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#platform economy`, `#food delivery`, `#competition policy`, `#merchants and gig workers`

---

<a id="item-finance-news-3"></a>
### [Report: Oracle to borrow up to $15.7 billion from Broadcom for OpenAI chips](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

Oracle has reportedly arranged to borrow up to $15.7 billion from Broadcom to buy OpenAI&\#x27;s custom Jalapeño chips and lease them back to OpenAI, according to unnamed sources cited by The Information. The report is unconfirmed by the named companies, and the item&\#x27;s headline cites a roughly $10 billion figure, while the article says the two companies&\#x27; regulatory filings match in terms but do not name each other or the chip.

telegram · zaihuapd · Dec 30, 07:31

**「Background」** Jalapeño is OpenAI&\#x27;s first custom AI chip, designed with Broadcom to handle inference — running an already-trained model to answer queries — with the first units targeted for deployment by the end of 2026.

**「Market impact」** If confirmed, the borrowing would add to Oracle&\#x27;s debt-financed AI buildout, and the company&\#x27;s debt is already treated by bond investors as a key gauge of risk in the data-center boom — S&amp;P Global Ratings cut Oracle to one notch above junk in July 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lzei1PMEVSRWh4dTRvWnlNZ2VTZ0FQAQ?hl=en-IN&amp;gl=IN&amp;ceid=IN:en">OpenAI and Broadcom unveil Jalapeño custom AI chip - Overview</a></li>
<li><a href="https://www.spheron.network/blog/openai-jalapeno-chip-gpu-cloud-inference-2026/">OpenAI Jalapeño Chip Explained: What OpenAI &#x27;s First Custom ...</a></li>
<li><a href="https://www.useluminix.com/reports/company-overviews/oracle-ai-debt-openai-contract">Oracle Debt and the OpenAI Contract: Late-2026 Update</a></li>

</ul>
</details>

**Tags**: `#Oracle`, `#Broadcom`, `#OpenAI`, `#AI chips`, `#debt financing`

---

<a id="item-finance-news-4"></a>
### [中国工信部与市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

中国工业和信息化部会同市场监管总局近期组织专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业开展现场督导调研，检查企业货款支付方式、管理机制和实际付款周期，督促其落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将会同有关部门建立监督检查机制，常态化推动优化账期，并按“企业报送、专班核查、专家评议、公开发布”的思路，对汽车和动力电池企业的账款支付情况开展调研评估。

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The visits follow a revised version of the Regulation on Guaranteeing Payments to Small and Medium-sized Enterprises, published in March 2025, which requires large enterprises to pay SME suppliers within 60 days of delivery of goods, works or services.

**「Who&\#x27;s affected」** Suppliers to automakers and battery makers — many of them small and medium-sized firms — would be affected if the pledged 60-day payment cap is enforced, because the ministry says it will regularly assess companies&\#x27; payment records and publish the results publicly, making compliance visible.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nopss.gov.cn/n1/2025/0325/c432288-40446179.html">nopss.gov.cn/n1/ 2025 /0325/c432288-40446179.html</a></li>
<li><a href="https://k.sina.com.cn/article_7857201856_1d45362c001907kt6c.html">动 力 电 池 行 业 倡议“60...” | 新 浪网</a></li>
<li><a href="https://news.10jqka.com.cn/20260630/c677814752.shtml">动 力 和储能 电 池 行 业 账 期 治理再推进 多家 企 业 积极响应 | 同花顺财经</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#auto industry`, `#supply chain finance`, `#EV batteries`, `#SME payments`

---